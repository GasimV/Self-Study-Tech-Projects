# LLM Inference and Serving

## Table of Contents

- [From Prompt to Stream](#from-prompt-to-stream)
- [Model Weights and KV Memory](#model-weights-and-kv-memory)
- [Choosing a Serving Design](#choosing-a-serving-design)
  - [Replicas and Model Parallelism](#replicas-and-model-parallelism)
  - [Scheduling and Inference Optimizations](#scheduling-and-inference-optimizations)
- [Worked Design: A Slow Answer for Order 481](#worked-design-a-slow-answer-for-order-481)
- [Measuring Serving Performance](#measuring-serving-performance)
- [Further Reading](#further-reading)

## From Prompt to Stream

**Inference** is running a trained model on a new input. A **model server** loads the model weights, manages incoming inference requests and their memory, and returns results to the application. In a support assistant, the application retrieves the order and policy evidence and assembles the prompt. The model server turns that prompt into output tokens. See [AI Systems Design](AI-Systems-Design.md#reference-architecture) for the application around the model server.

![An assembled prompt enters the queue. Prefill builds attention state and produces the first output token. Decode then generates more tokens using that state. The server sends output as it becomes available.](assets/llm-serving-request-path.svg)

| Stage | What happens | What can slow it down |
| --- | --- | --- |
| **Queue** | After admission, the request waits until the scheduler can assign compute and memory. The serving runtime tokenizes the assembled prompt if it receives text. | Many requests arrive together, memory is already occupied, or model replicas are still warming up. |
| **Prefill** | The model processes the input tokens, builds the attention state it needs later, and computes the scores used to select the first output token. | Longer prompts increase work. The runtime can process many input positions together, and the cost depends on the attention implementation and workload. |
| **Decode** | The model uses the prompt and the tokens generated so far to produce the next token. Each ordinary decode step depends on the previous tokens in that sequence. | Many active sequences, long histories, and moving model weights and attention state through memory can slow each step. |
| **Stream** | The runtime converts token IDs to text. The application forwards eligible output as it becomes available, often in chunks. | Buffering, output checks, network delays, or a slow client can delay delivery. |

A long input can delay the first token. A long output can take time to finish even when the stream starts promptly. Prefill often uses substantial compute, while decode can be limited by memory bandwidth. Batch size, sequence length, model structure, and hardware affect which limit matters. [NVIDIA inference metrics](https://docs.nvidia.com/nim/benchmarking/llm/metrics) · [vLLM optimization](https://docs.vllm.ai/en/stable/configuration/optimization/)

> **When a response feels slow, first ask where the time went.** Queueing, processing the prompt, generating each token, and sending output to the client have different remedies.

## Model Weights and KV Memory

**Weights** are the learned parameters shared by requests served by a model replica. **KV** means **key and value**. For a typical transformer, the KV cache holds intermediate attention data for tokens already processed. The model reuses that data when computing the next token. The state grows as a request processes input and generates output. Capacity planning needs room for the weights, active KV state, and runtime overhead. [PagedAttention paper](https://arxiv.org/abs/2309.06180)

| What is reused | Scope | What it saves |
| --- | --- | --- |
| **KV state during the request** | This sequence and the tokens processed so far | Recomputing the earlier tokens’ keys and values at each decode step. |
| **Prefix cache across requests** | A compatible model and matching tokenized prompt prefix, within the allowed sharing scope | Repeating prefill work for the cached portion. The remaining prompt and the new answer still need processing. |
| **Application answer cache** | Requests for which the stored answer is still valid and authorized | Running generation again, and sometimes repeating retrieval. |

For example, several support requests might share the same approved instruction prefix while each has its own order details. Use a serving cache isolation policy appropriate to the trust boundary. Handle answer expiry, authorization, and data freshness at the application layer. Track KV occupancy, concurrent sequences, and prompt and output lengths alongside GPU utilization. [vLLM prefix caching](https://docs.vllm.ai/en/stable/design/prefix_caching/) · [AI application caching](AI-Systems-Design.md#caching-and-request-coalescing)

## Choosing a Serving Design

### Replicas and Model Parallelism

![Replication places a complete model on each replica and routes independent requests. Tensor parallelism splits operations within the same layer across devices and combines results. Pipeline parallelism puts successive layer groups on separate devices and passes activations between stages.](assets/llm-serving-parallelism.svg)

| Requirement | Option to evaluate | Trade-off to check |
| --- | --- | --- |
| The model fits with enough memory for active sequences and more independent traffic is expected | **Replicas**. Route different requests to separate copies of the model. A replica can itself span multiple devices. | Extra copies consume memory. Check imbalance, warm-up time, and available capacity during failure. |
| One model replica needs multiple devices with fast links | **Tensor parallelism**. Split tensor operations inside a layer across devices and combine partial results as needed. | Communication inside layers can dominate when links are slow. |
| The model can be split into groups of successive layers | **Pipeline parallelism**. Give each stage its own group and pass intermediate results, called activations, to the next stage. | The slowest stage and idle gaps can limit throughput. Measure whether concurrent work keeps stages busy. |
| Very long sequences create a context-processing or KV-memory bottleneck | **Context parallelism**. Distribute sequence-related work or state across devices using a runtime-supported approach. | Devices need to exchange information. Check that the gains justify coordination for the actual sequence lengths. |
| A mixture-of-experts model routes tokens to different expert networks | **Expert parallelism**. Place different experts on different devices and route tokens to them. | Uneven routing can overload an expert. Check communication and load balance. |

First check which model meets the quality target and whether one replica fits under realistic concurrency. Add replicas to handle more independent requests. Use model parallelism when the memory or computing needs of one replica justify the added communication. [vLLM parallelism and scaling](https://docs.vllm.ai/en/stable/serving/parallelism_scaling/) · [Context parallel deployment](https://docs.vllm.ai/en/stable/serving/context_parallel_deployment/) · [Expert parallel deployment](https://docs.vllm.ai/en/stable/serving/expert_parallel_deployment/)

### Scheduling and Inference Optimizations

| Bottleneck or goal | Technique | What to verify |
| --- | --- | --- |
| Short requests wait while other requests in a batch finish | **Continuous batching**. The scheduler can change which requests participate between inference iterations. | Measure time to first token and token gaps under mixed short and long requests. Bound waiting work and reserve capacity for active streams. |
| A long prefill interrupts token generation for other requests | **Chunked prefill**. Schedule smaller sections of the prompt alongside ongoing decode work. | Check how scheduling changes affect both prompt start time and the gaps between output tokens. |
| Weight memory or memory traffic is limiting capacity | **Quantization**. Represent weights or other supported tensors at lower precision. | Test task quality and measured latency on hardware that can use the chosen representation efficiently. |
| Ordinary token-by-token generation takes too many target-model passes | **Speculative decoding**. Draft several tokens and have the target model verify them together. | Measure accepted drafts and total latency. The drafting and verification work can offset the gains. |

Start diagnosis with queue depth and wait time, active tokens, KV memory, and the mix of prompt and output lengths. High GPU utilization can coexist with long queues. Choose bounds for queued work, concurrency, and input and output lengths. Where supported, propagate client cancellations to the serving runtime so it can stop the request and reclaim its resources. [vLLM optimization](https://docs.vllm.ai/en/stable/configuration/optimization/) · [Speculative decoding paper](https://arxiv.org/abs/2211.17192)

## Worked Design: A Slow Answer for Order 481

A shopper asks whether they can return an item from **Order 481**. After checking the shopper’s access to the order, the assistant fetches live order details and looks up the approved policy for the storefront. The example lets those reads run in parallel because that policy search can start with information the app already has. If the policy depends on a seller discovered only during the order lookup, run the dependent lookup afterward and measure the added time.

```mermaid
sequenceDiagram
    participant U as Shopper
    participant A as Support app
    participant O as Order API
    participant P as Policy retrieval
    participant M as Model server
    U->>A: Ask about returning an item from Order 481
    Note over A: Admit and authorize in 20 ms
    par Live order lookup
        A->>O: Read Order 481
        O-->>A: Current order facts in 45 ms
    and Approved policy lookup
        A->>P: Find policy for the storefront
        P-->>A: Authorized evidence in 80 ms
    end
    Note over A: Select evidence and assemble prompt in 10 ms
    A->>M: Send prompt and output budget
    Note over M: Queue for 70 ms
    M-->>A: Prefill and first output in 110 ms
    A-->>U: First visible output after 30 ms for checks and delivery
    M-->>A: Continue generating
    A-->>U: Stream remaining eligible text
```

The first visible output takes **320 ms** in this single illustrative trace. The parallel reads contribute **80 ms** to the request path, so the sum is **20 + 80 + 10 + 70 + 110 + 30 = 320 ms**. With **40 subsequent token intervals averaging 25 ms**, the last visible token arrives at **320 + 40 × 25 = 1,320 ms**, or **1.32 s**. The example contains 41 visible tokens and treats streaming overhead after the first token as part of those intervals.

| What the trace shows | What to inspect next |
| --- | --- |
| Long time before the app sends the prompt | Compare order lookup, retrieval, reranking, and prompt assembly. Identify which tasks can safely overlap. |
| Long model-server queue wait | Check arrivals, active token budgets, cold replicas, and whether admission or added capacity would help. |
| Long prefill after admission | Check prompt length, retrieved context, and prefix-cache eligibility. Trim low-value input while preserving required instructions and evidence. |
| Large or uneven gaps after streaming starts | Check decode load, long prompts sharing the scheduler, batching, and any app or network buffering. Compare server token timings with client-visible timings. |

If the model queue is full, reject excess work or use an approved fallback before sending text, within the request deadline. If an answer requires a check over the entire output, buffer it until the check completes. For a stream that already started, end it with a clear incomplete status if generation fails, and cancel downstream work when the shopper disconnects. If live order details are unavailable, use only verified general policy or offer support. Tool permissions, confirmation before requesting a refund review, and recovery after a lost write response are covered in the [agentic Order 481 walkthrough](Agentic-Systems-Design.md#worked-design-an-agent-for-order-481).

## Measuring Serving Performance

| Metric | How to interpret it |
| --- | --- |
| **Time to first token (TTFT)** | Time from sending a request to receiving its first output token. Specify the measurement boundary. An app trace from the shopper’s request to the first visible text can include retrieval and validation beyond the inference endpoint’s TTFT. |
| **Inter-token latency and time per output token (TPOT)** | Inter-token latency measures a gap between consecutive output tokens. TPOT averages the gaps after the first token for a request. Streaming chunks can contain multiple tokens, so report whether the measurement uses engine tokens or client chunks. |
| **End-to-end latency** | Time until the response completes. Report any trailing validation or status work separately when comparing it with time to last visible output. |
| **Throughput and requests meeting the latency target** | Track input and output tokens per second separately, requests completed per second, and the share that meets the user-facing targets. |

Set latency targets from the interaction’s requirements. Evaluate p50, p95, and p99 under realistic arrival patterns, prompt and output lengths, and concurrency. Include overload and cancellation tests when evaluating a serving design. Use stage timings to diagnose individual requests and compute end-to-end percentiles from complete traces. [NVIDIA inference metrics](https://docs.nvidia.com/nim/benchmarking/llm/metrics)

## Further Reading

- [System Design Handbook, LLM System Design](https://www.systemdesignhandbook.com/guides/llm-system-design/)
- [NVIDIA NIM, Inference Benchmarking Metrics](https://docs.nvidia.com/nim/benchmarking/llm/metrics)
- [vLLM, Optimization and Tuning](https://docs.vllm.ai/en/stable/configuration/optimization/)
- [vLLM, Parallelism and Scaling](https://docs.vllm.ai/en/stable/serving/parallelism_scaling/)
- [Kwon et al., Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180)
- [Leviathan et al., Fast Inference from Transformers via Speculative Decoding](https://arxiv.org/abs/2211.17192)
