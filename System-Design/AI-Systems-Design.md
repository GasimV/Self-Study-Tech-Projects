# AI Systems Design

## Table of Contents

- [Overview](#overview)
- [Core Building Blocks](#core-building-blocks)
  - [LLM Requests and Context](#llm-requests-and-context)
  - [Embeddings and Modalities](#embeddings-and-modalities)
  - [Model Failure Modes](#model-failure-modes)
- [Reference Architecture](#reference-architecture)
- [Predictive ML and the Model Lifecycle](#predictive-ml-and-the-model-lifecycle)
  - [Offline Training and Online Inference](#offline-training-and-online-inference)
  - [Feature Freshness and Training–Serving Skew](#feature-freshness-and-trainingserving-skew)
  - [Model Registry and Safe Rollout](#model-registry-and-safe-rollout)
  - [Worked Design for Product Recommendations](#worked-design-for-product-recommendations)
- [Reliability and Resilience](#reliability-and-resilience)
  - [LLM Gateway](#llm-gateway)
  - [Timeouts, Circuit Breakers, and Fallbacks](#timeouts-circuit-breakers-and-fallbacks)
  - [Distributed Agreement vs. AI Answer Correctness](#distributed-agreement-vs-ai-answer-correctness)
- [Latency and Throughput](#latency-and-throughput)
  - [Synchronous, Asynchronous, and Streaming Work](#synchronous-asynchronous-and-streaming-work)
  - [Caching and Request Coalescing](#caching-and-request-coalescing)
- [Cost and Model Routing](#cost-and-model-routing)
- [Grounding and Retrieval](#grounding-and-retrieval)
  - [RAG Request Flow](#rag-request-flow)
  - [Knowledge Ingestion and Retrieval](#knowledge-ingestion-and-retrieval)
  - [Hybrid Retrieval and Reranking](#hybrid-retrieval-and-reranking)
  - [Context Engineering](#context-engineering)
  - [Choosing Prompting, RAG, or Fine-Tuning](#choosing-prompting-rag-or-fine-tuning)
- [Tools and Agentic Workflows](#tools-and-agentic-workflows)
  - [Coordinator, Tools, and Workers](#coordinator-tools-and-workers)
- [Evaluation and Observability](#evaluation-and-observability)
  - [Evaluating Quality](#evaluating-quality)
  - [Measuring Production Behavior](#measuring-production-behavior)
    - [Example Dashboard for a Developer Assistant](#example-dashboard-for-a-developer-assistant)
  - [Langfuse: Tracing and Evaluating LLM Applications](#langfuse-tracing-and-evaluating-llm-applications)
- [Security, Privacy, and Data Residency](#security-privacy-and-data-residency)
  - [Threats and Controls](#threats-and-controls)
  - [Data Handling and Deployment Choices](#data-handling-and-deployment-choices)
- [Worked Design: An Internal Developer Assistant](#worked-design-an-internal-developer-assistant)
  - [Scope and Token Budget](#scope-and-token-budget)
  - [Request Flow and Model Routing](#request-flow-and-model-routing)
  - [Interview Walkthrough](#interview-walkthrough)
- [Design Checklist](#design-checklist)
- [Key Takeaways](#key-takeaways)
- [Further Reading](#further-reading)

## Overview

**AI systems design** is the design of complete applications that use models as components: clients, APIs, orchestration, retrieval, tools, storage, monitoring, and operations. It assumes the usual distributed systems foundations, then addresses the behavior and cost of model inference.

For how AI architecture overlaps with system and software architecture, see [Architecture Scope and Overlap](Understanding-System-Design.md#architecture-scope-and-overlap).

> The model is one dependency in the application. The system around it determines whether the result is useful, safe, fast, affordable, and reliable.

Unlike ordinary deterministic code, an LLM can produce different responses to the same request. Even when output is constrained, quality depends on the prompt, available context, model, and external data. Design therefore combines **deterministic controls** (validation, permissions, budgets, tests) with **probabilistic evaluation** (task success, groundedness, human review).

| Design concern | Question to answer |
| --- | --- |
| **Quality** | Does the output solve the user's task and use trustworthy evidence? |
| **Latency** | How quickly does the user see a useful result? |
| **Cost** | How many tokens, model calls, and retrieval operations does each task consume? |
| **Reliability** | What happens when a model or provider slows down, fails, or returns unusable output? |
| **Security and privacy** | Which data and tools can the model access, and where does data go? |
| **Scale** | Can the architecture handle concurrent requests and background work? |

| Workload | What the application produces | Example |
| --- | --- | --- |
| **Predictive ML** | A score, class, or ranked list | Recommend products likely to be useful to a shopper. |
| **Generative AI** | An answer or other generated content | Draft a support answer from approved policy documents. |
| **Agentic workflow** | A result from several steps chosen as the task progresses | Review a support case by gathering evidence and checking order status. |

**Scope the workload before choosing components.** Decide what users should get, how much traffic to expect, which data is available, and what quality and latency targets matter. Ask how fresh the inputs must be, when feedback becomes reliable enough to evaluate, and what would justify retraining. For an LLM application, also decide what fits in the context window and whether users need the application to remember anything across sessions.

## Core Building Blocks

### LLM Requests and Context

An LLM processes **tokens** (pieces of text or other encoded input) and predicts an output from the supplied context. An application request commonly contains:

- **Instructions:** The task, format, and behavior expected of the model.
- **User input:** The current question or action request.
- **Context:** Relevant conversation history, retrieved records, and tool results.
- **Output constraints:** A schema, length limit, or allowed tool list.

The **context window** limits what can be supplied in one request. Long histories and retrieved documents compete for that space. More context can increase cost and latency, and irrelevant context can reduce quality.

A **tokenizer** breaks text into pieces and represents them as numerical IDs that its model can read. The two model calls in a retrieval-augmented application may use different tokenizers.

```text
Search query → embedding tokenizer → query token IDs
             → embedding model → vector used to find relevant passages

Assembled prompt → generation tokenizer → prompt token IDs
                 → language model → output token IDs → text
```

The search query is the input to retrieval. The assembled prompt is the input to generation and can also include instructions, authorized evidence, and conversation history. Use the generation model’s tokenizer to budget space for the prompt and its reply.

> <u>Prompting is an interface design task.</u> Specify the job clearly, keep trusted instructions separate from untrusted content, and validate the result in application code. A prompt alone is not an access-control boundary.

### Embeddings and Modalities

An **embedding** is a vector representation used to compare the meaning or similarity of items. It is useful for search and retrieval; it is not a secure substitute for the underlying data or for access control.

| Modality | Typical input or output | Example use |
| --- | --- | --- |
| Text | Documents, messages, code | Summarization, chat, code assistance |
| Image | Pictures, screenshots | Visual question answering |
| Audio | Speech and sound | Transcription, spoken assistants |
| Video | Frames, often with audio | Clip analysis |
| Spatial or structured signals | Coordinates, sensor data, 3D features | Navigation and scene understanding |

Different modalities change storage, bandwidth, latency, privacy, and evaluation requirements. A text-only system and a real-time voice assistant need different architectures.

### Model Failure Modes

| Failure mode | What it looks like | Design response |
| --- | --- | --- |
| **Hallucination** | A plausible but unsupported claim | Ground in evidence, require citations where useful, and verify critical facts. |
| **Stale knowledge** | An answer based on outdated information | Retrieve from an authoritative current source. |
| **Bias or harmful output** | Unequal, unsafe, or inappropriate treatment | Test across affected groups and scenarios; review high-impact decisions. |
| **Invalid format or instruction drift** | Missing fields, broken JSON, or ignored constraints | Use structured output, schema validation, and bounded repair or retry. |
| **Dependency failure** | Timeout, rate limit, or provider outage | Apply deadlines, backoff, circuit breakers, and tested fallbacks. |

RAG can help with missing or stale facts, but it does not solve every failure mode. Bias, unsupported reasoning, and unsafe actions need their own controls and evaluations.

## Reference Architecture

```mermaid
flowchart LR
    C[Client] --> A[API: auth and rate limits]
    A --> O[Application orchestrator]
    O --> R[Retrieval service]
    R --> D[(Knowledge stores)]
    O --> T[Approved tools]
    O --> G[LLM gateway]
    G --> M[Hosted or self-hosted models]
    O --> Q[Background queue]
    Q --> W[Workers]
    W --> G
    O --> X[Metrics, traces, evaluations]
    G --> X
```

- The **client** handles interaction and may receive a streamed answer or track a background job.
- The **API** authenticates users, enforces quotas, and establishes tenant identity.
- The **orchestrator** builds context, applies business rules, calls tools, and validates outputs.
- The **retrieval layer** supplies authorized, current information.
- The **LLM gateway** chooses models and centralizes provider calls, telemetry, and limits.
- **Workers** handle tasks that need more time than an interactive request allows.

This is a reference layout, not a rule that every application needs separate services. A small system can combine components while retaining clear responsibilities.

## Predictive ML and the Model Lifecycle

See [ML Systems Design](ML-Systems-Design.md) for distributed training, batch and online scoring, and a worked transaction fraud-review example.

A **feature** is an input the model uses, such as how many running shoes a shopper viewed in the past week. **Training** learns model parameters from historical examples. **Inference** applies a deployed model to a new input. A feature can change after a new click while the model continues to serve with the same parameters.

### Offline Training and Online Inference

![Two-lane recommendation lifecycle. Historical events feed feature preparation, training, evaluation, and registration. An approved model version serves live requests using current features. Impressions, clicks, and purchases update online features and feed future offline evaluation.](assets/ai-predictive-ml-lifecycle.svg)

| Layer | Component | What it does | Example choice |
| --- | --- | --- | --- |
| **Data** | Ingestion and preprocessing | Collect events, validate fields, and prepare inputs that later stages can reuse. | Kafka carries click and purchase events. Batch or streaming jobs transform them. |
| **Data** | Feature management | Reconstruct historical feature values for training and make current values available to serving. | A warehouse can hold history. Feast is one option for coordinating offline retrieval and online feature lookup. |
| **Model** | Training and evaluation | Fit a model from versioned data and measure it on held-out examples. | Train a retrieval model with TensorFlow Recommenders and compare it with a simple baseline. |
| **Model** | Model registry | Track the model version, training run, evaluation results, and approval status. | Register approved builds in MLflow and record which feature and index versions they use. |
| **Serving** | Inference | Load the approved model and apply it within the request deadline. | TensorFlow Serving can serve a trained model. The recommendation API owns the cache and eligibility checks. |
| **Serving and feedback** | Monitoring and feedback | Measure live behavior and collect outcomes for later evaluation. | Monitor latency and feature lag. Record which items were shown, clicked, and purchased. |

A small system can compute features from a warehouse or export them in batches. Add low-latency feature serving when the request deadline or freshness target requires it. See [Batch, Streaming, and Interactive Queries](Data-Engineering-for-Solution-Architecture.md#batch-streaming-and-interactive-queries) and [Data Contracts, Quality, and Lineage](Data-Engineering-for-Solution-Architecture.md#data-contracts-quality-and-lineage). [Google Cloud MLOps architecture](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning) · [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)

### Feature Freshness and Training–Serving Skew

Suppose the store records an impression at **10:00**. In training, the shopper's features must reflect what the service could have known at **10:00**. A click at **10:02** can help label whether the shopper clicked the recommendation. Including it in the **10:00** input would leak future information into training. For late events and backfills, check when data became available as well as when the event occurred. [Feast point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins)

**Training–serving skew** occurs when training and live inference use different input values or transformations. For example, training may count purchases from the past calendar week while serving counts the previous seven days. Use shared, versioned feature definitions, compare training calculations with sampled serving values, and define how serving handles missing or stale features. Point-in-time joins support historical correctness. An online store can make fresh features available quickly when the application needs them. [Google’s Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml)

### Model Registry and Safe Rollout

Record the dataset snapshot, training code and configuration, feature definitions, model artifact, and evaluation results with each model version. For retrieval models, also record the compatible item embeddings and vector index.

| Rollout | Choose it when | What to check |
| --- | --- | --- |
| **Shadow** | You need to observe a candidate on live inputs before showing its results. | The stable model still serves the request. Keep shadow outputs out of user responses and prevent shadow work from creating user-visible side effects. |
| **Canary** | You are ready to expose a small group to the candidate. | Compare quality signals, failures, and latency with the stable version. Stop the rollout if agreed thresholds are breached. |
| **A/B test** | You want to measure which version improves a user outcome. | Randomly assign comparable groups, define the success metric and guardrails up front, and allow time for delayed outcomes. |

Roll back the release as a compatible set. If the new model changes embedding dimensions or semantics, restore its predecessor together with that version's feature definitions and index. Keep old artifacts available while the rollback window is open and keep cached predictions scoped to their release version. See [Safe Releases and GitOps](Understanding-System-Design.md#safe-releases-and-gitops). [Google Cloud MLOps architecture](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)

### Worked Design for Product Recommendations

The store wants to show up to **10 eligible products** on a page. Use **p99 response time at or below 200 ms** and **p95 feature update lag at or below five minutes** as study targets. Measure response time from request to completed response and feature lag from acceptance of a valid event to visibility in serving. Use representative traffic and measure the fallback path as well.

| Requirement | Design choice | What to check |
| --- | --- | --- |
| Find relevant products quickly in a large catalog | Use a **two-tower model**. A user tower encodes the shopper and an item tower encodes products in the same embedding space. Use the shopper vector to retrieve up to **1,000** candidate items from an index of precomputed item vectors. | Compare candidate recall and lookup latency against a baseline before changing the candidate count or index. |
| Put the most useful candidates first | Use a ranker with richer inputs on the retrieved items. Check catalog eligibility before returning up to 10 results. | Measure ranking quality and watch whether richer features add too much latency. |
| Reflect new activity without training on the request path | Stream valid events into recent features. Use batch jobs for heavier historical calculations. | Monitor feature lag and define behavior when the required features are stale or missing. |
| Reuse safe results and meet the deadline on failures | Use a prediction cache scoped to the shopper and release. Check expiry and recheck eligibility on hits. Reserve time for an eligible popular-items fallback if personalization cannot finish. | Test a hit, a miss, stale data, changing catalog eligibility, and an inference timeout. |

The two stages control how much work the service does per request. Candidate retrieval narrows the search, and ranking spends more work on the smaller list. Eligibility checks apply to both cached and newly ranked results. Give feature lookup, retrieval, and scoring their own time budgets so an eligible fallback can still finish before the response deadline. [Google’s recommendation system overview](https://developers.google.com/machine-learning/recommendation/overview/types) · [TensorFlow Recommenders retrieval example](https://www.tensorflow.org/recommenders/examples/basic_retrieval)

```mermaid
sequenceDiagram
    participant UI as Storefront
    participant API as Recommendation API
    participant Cache as Prediction cache
    participant Features as Online features
    participant Index as Item vector index
    participant Ranker as Ranker
    participant Catalog as Catalog and eligibility
    participant Events as Feedback events
    UI->>API: Request recommendations
    API->>Cache: Read shopper and release key
    Cache-->>API: Cached list or miss
    alt Fresh hit
        API->>Catalog: Recheck cached items
        Catalog-->>API: Eligible items
    else Miss, stale entry, or previously invalidated entry
        API->>Features: Read current shopper features
        Features-->>API: Values and freshness
        opt Features available within budget
            API->>Index: Retrieve up to 1,000 candidates
            Index-->>API: Candidate IDs or failure
            opt Candidates available
                API->>Ranker: Score candidates within deadline
                Ranker-->>API: Ranked items or failure
                opt Ranking succeeds
                    API->>Catalog: Check eligibility of ranked items
                    Catalog-->>API: Eligible items
                    API->>Cache: Save eligible list with expiry
                end
            end
        end
    end
    opt Personalization unavailable or no eligible personalized items
        API->>Catalog: Get eligible popular items within remaining budget
        Catalog-->>API: Fallback list or empty result
    end
    API-->>UI: Return up to 10 eligible items
    opt Items displayed
        UI-->>Events: Record impressions and later clicks
        Note over UI,Events: Order service records purchases
        Events-->>Features: Update recent features asynchronously
    end
```

**Review the trade-offs.** Start with batch updates if they meet the freshness target, and stream the features that actually need a faster update. Compare changes in candidate recall and ranking quality with tail latency before spending more compute. Personalization limits which requests can share a cached answer. Reuse within the allowed scope and recheck availability and eligibility after a cache hit.

Feedback can update features as events arrive. Purchases can take longer to observe and may need time to mature as evaluation labels. Track feature drift as a signal to investigate and compare outcomes before approving new weights. See [Measuring Production Behavior](#measuring-production-behavior) and the [graph-based recommendation example](Databases-and-Storage.md#e-commerce-recommendations-collaborative-filtering).

## Reliability and Resilience

### LLM Gateway

An **LLM gateway** gives application services a shared interface for model calls. It can manage credentials, model selection, request limits, retries, logging, and provider-specific formats.

| Without a shared gateway | With a shared gateway |
| --- | --- |
| Each service integrates with providers independently. | Services use one internal contract. |
| Limits, retries, and telemetry differ by service. | Common policies are applied in one place. |
| Credentials are spread across services. | Credentials can be managed centrally. |

Centralization also creates a critical dependency: scale the gateway, isolate failures, and keep its API small enough to evolve. A gateway can make provider changes easier, but model behavior and features may still require application changes.

### Timeouts, Circuit Breakers, and Fallbacks

- **Deadlines:** Set an end-to-end time budget, then allocate smaller budgets to retrieval, tools, and model calls.
- **Bounded retries:** Retry only transient failures when safe; add jitter and respect rate-limit responses.
- **Circuit breaker:** Stop sending traffic to an unhealthy dependency, then probe it after a cooldown.
- **Fallback:** Use another model, a narrower feature, a cached *safe* result, or a clear error.
- **Bulkhead:** Keep one expensive or failing workload from exhausting capacity for all users.

> A fallback model must be tested against the task and data policy. A faster model that produces an incorrect reservation, leaks data, or violates a required format is not a useful fallback.

For interactive requests, fail or degrade within the user's deadline. Background jobs can retry for longer, provided duplicate execution is handled through idempotency.

### Distributed Agreement vs. AI Answer Correctness

**Agreement and correctness are different questions:**

- **Distributed agreement:** Do participants consistently record the same decision?
- **AI answer correctness:** Is the answer supported by evidence and suitable for the task?

For example, three AI agents may all invent the same nonexistent refund policy. Recording their answer consistently does not make that policy real.

**Choose controls for the actual failure:**

- **Unsupported answers:** Retrieve authoritative evidence and verify important claims.
- **Agent disagreement:** Compare evidence, apply explicit decision rules, or escalate unresolved cases.
- **Consequential actions:** Validate permissions, arguments, and application constraints outside the model.
- **Compromised coordination replicas:** Consider BFT when the threat model requires it.

Multiple agents, voting, and debate may improve results, but they are not guarantees of truth or substitutes for a BFT protocol. [Multiagent debate research](https://arxiv.org/abs/2305.14325)

> **More agents agreeing is not necessarily more independent evidence.** Agents using the same model, context, or sources can repeat the same mistake.

For the protocol guarantees and the four-robot example, see [BFT and AI/LLM-Based Systems](Distributed-Systems-Theorems-and-Data-Structures.md#bft-and-aillm-based-systems).

## Latency and Throughput

See [LLM Inference and Serving](LLM-Inference-and-Serving.md) for how queueing, prefill, decode, and batching affect a streamed answer.

### Synchronous, Asynchronous, and Streaming Work

| Pattern | Use when | User experience |
| --- | --- | --- |
| **Synchronous** | The task can finish within the interaction deadline | Client waits for the complete result |
| **Streaming** | Partial output is useful, such as chat or drafting | Client sees output as it arrives |
| **Asynchronous** | The task is long running, batchable, or multi-step | Client receives a job ID and later polls or gets a notification |

Streaming reduces *perceived* waiting time; it does not necessarily reduce total completion time. For HTTP streaming, server-sent events (SSE) are one option. Long-running jobs should be queued, persisted, retried safely, and given a status that the client can query.

Useful latency measures are:

- **TTFT (time to first token):** Time from sending the request to receiving the first output token. State where you measure it. The app’s time to first visible output can also include retrieval and validation.
- **TPOT (time per output token):** Average interval between output tokens after the first token arrives. Track individual gaps when users notice pauses within a stream.
- **End-to-end latency:** Time from request to complete, validated result.
- **Throughput:** Requests or generated tokens completed per unit time.

Measure p50, p95, and p99, because averages can hide slow user experiences.

### Caching and Request Coalescing

| Technique | Idea | Main caution |
| --- | --- | --- |
| **Exact cache** | Reuse a result for identical normalized inputs | Include model, prompt version, tenant, permissions, and data version in the cache key. |
| **Semantic cache** | Reuse an answer for sufficiently similar requests | Similar wording may still require different answers; validate equivalence and freshness. |
| **Precomputation** | Generate predictable results before users ask | Regenerate when source data changes. |
| **Request coalescing** | Let concurrent identical misses share one in-flight call | Share only across requests with equivalent authorization and context. |

Caching saves model calls only when reuse is correct. Personalized, time-sensitive, or sensitive outputs require especially careful scope and expiry rules.

**Feature, prediction, and model reuse in serving**

| What stays ready | Work saved | What to manage |
| --- | --- | --- |
| **Feature cache** | Recomputing or rereading frequently used feature values | Track feature age and version. Refresh or bypass entries that fail the freshness rule. |
| **Prediction cache** | Repeating inference or ranking for an eligible request | Scope reuse to the shopper or authorized cohort and release. Set expiry and recheck changing facts such as item availability. |
| **Warm model replica** | Loading model weights on the first request | Keep the model loaded in memory or on the accelerator. Budget for idle capacity and measure cold starts. |

A serving runtime can group nearby arrivals into a **microbatch** and run them together. This can improve throughput and add queue wait. Cap the wait and measure end-to-end p99 latency under representative traffic. [NVIDIA Triton batching documentation](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/user_guide/batcher.html)

## Cost and Model Routing

Model cost is variable because requests have different input lengths, output lengths, tool calls, and retries. For a token-priced model, an approximate request cost is:

$$
C_{request} \approx \frac{T_{in}P_{in} + T_{out}P_{out}}{10^6}
              + C_{retrieval} + C_{tools} + C_{infrastructure}
$$

where $T$ is token count and $P$ is price per million tokens. Actual billing depends on the provider and deployment model.

**Cost controls:**

- Route simple tasks to a model that meets the required quality at lower cost.
- Set input, output, tool-call, time, and per-user budget limits.
- Retrieve only relevant context; summarize history when it is safe to do so.
- Cache reusable work and batch work that need not run immediately.
- Track cost per successful task, not only cost per model call.

> Model routing is a quality decision as well as a cost decision. Test each route with representative tasks and watch for regressions when models or prompts change.

## Grounding and Retrieval

LLMs may produce unsupported statements and may lack recent or private facts. **Grounding** supplies relevant external information at request time. Retrieval-augmented generation (**RAG**) is a common grounding pattern.

### RAG Request Flow

1. **Authorize** the user and determine which records they may access.
2. **Retrieve** relevant records using keywords, vectors, filters, or structured queries.
3. **Rank and select** the best evidence within a context budget.
4. **Augment** the model request with that evidence and its provenance.
5. **Generate** an answer, then check citations, format, and any domain rules.

> RAG can improve factual grounding and freshness, but retrieval can miss evidence and the model can still misread or invent claims. High-stakes answers need explicit validation or human review.

For a live order status, query the authoritative order database. A vector search over old documents is a poor substitute for current transactional state.

### Knowledge Ingestion and Retrieval

An ingestion pipeline usually **collects → cleans → chunks → embeds/indexes → stores → refreshes** documents. Each stored chunk should retain a link to its source, version, timestamp, and access policy.

| Retrieval method | Strength | Useful for |
| --- | --- | --- |
| **Keyword search** | Exact terms and identifiers | Error codes, product IDs, names |
| **Vector search** | Semantic similarity | Paraphrased questions and concept matches |
| **Structured query** | Exact current fields and relations | Account balances, order state, permissions |
| **Graph traversal** | Explicit relationships | Connected entities and dependency paths |
| **Hybrid retrieval** | Combines methods and reranks results | Mixed search workloads |

Enforce tenant and user permissions **during retrieval**, before results enter the prompt. Recheck permissions when accessing the source and when serving cached results.

Choose the index based on what the query knows about the item it needs.

| Lookup | Index to evaluate | Example |
| --- | --- | --- |
| **Prefix** | A trie, a tree that shares common prefixes | Type `run` to suggest `running shoes`. |
| **Keyword** | An inverted index that maps terms to matching records | Find a document containing the exact product code `SH-104`. |
| **Vector similarity** | A vector index that retrieves nearby embeddings | Find related policy passages or retrieve products for a shopper. |

A feature store can look up the current feature values for a known shopper ID. A vector index can find similar items whose IDs the caller does not yet know. The [product recommendation example](#worked-design-for-product-recommendations) uses both roles.

### Hybrid Retrieval and Reranking

Suppose a shopper asks about the return rule **RET-30** and describes the situation in their own words. Keyword search can find the exact code. Vector search can find passages that describe a similar situation using different words. Run both against evidence the shopper is allowed to access.

**Reciprocal Rank Fusion (RRF)** merges the ranked lists. It gives each passage more points for a higher place in a list and adds its points across lists. A missing passage contributes zero for that list. For example, use `1 / (60 + rank)` for each list that returned the passage.

| Passage | Keyword rank | Vector rank | Fused score |
| --- | --- | --- | --- |
| **Return policy RET-30** | 1 | 2 | 0.03252 |
| **Returning a delivered item** | 3 | 1 | 0.03227 |
| **Returns glossary** | 2 | — | 0.01613 |
| **Delivery delay FAQ** | — | 3 | 0.01587 |

The policy passage ranks first after fusion. An optional **cross-encoder** can then read the question and each shortlisted passage together and score how well the passage answers the specific question. This adds work per candidate, so compare relevance and latency with a short list before expanding it. Check policy scope and freshness before adding a passage to the prompt. [Microsoft’s RRF documentation](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking) · [Sentence Transformers retrieve and rerank](https://www.sbert.net/examples/sentence_transformer/applications/retrieve_rerank/README.html)

### Context Engineering

**Context engineering** selects and organizes what the model sees: instructions, conversation, retrieved evidence, tool results, and output schema.

- Put the task and expected output format in clear terms.
- Distinguish trusted instructions from documents and user-provided text.
- Prefer relevant, current, attributable evidence over large undifferentiated dumps.
- Reserve space for the model's answer and possible tool responses.
- Define what to do when evidence is missing or conflicting.
- Version prompts and retrieval settings so evaluations are reproducible.

### Choosing Prompting, RAG, or Fine-Tuning

| Requirement | Approach to evaluate | Example and check |
| --- | --- | --- |
| The model needs clearer instructions or a predictable response format | **Prompting**. Improve the instructions, examples, or output schema. | Ask for a code explanation in three sections. Validate the required fields in application code. |
| The answer needs current or private facts | **RAG**. Fetch authorized sources at request time and include them in the prompt. | Retrieve the current engineering policy and cite the passage used. Check retrieval on a labeled set and check that citations support the claims. |
| A recurring behavior gap persists across representative tests | **Fine-tuning**. Train a candidate on suitable, authorized examples. | Teach a consistent explanation style, then compare the candidate with the existing prompt on held-out tasks. Keep current facts in the retrieval path. |

Start with a prompt baseline and diagnose the failure before choosing a remedy. Missing source material points to retrieval or ingestion. A repeated behavior problem with good context can justify testing a fine-tuned candidate. User feedback can help select examples after review. Train, evaluate, and release the candidate through a controlled process. [Microsoft Foundry fine-tuning overview](https://learn.microsoft.com/en-us/azure/foundry-classic/concepts/fine-tuning-overview) · [Model Registry and Safe Rollout](#model-registry-and-safe-rollout)

**Temperature** adjusts how strongly sampling favors higher-scoring token options. **Top-p** limits sampling to the highest-probability options whose cumulative probability reaches the chosen cutoff. Tune these against representative tasks, and verify factual claims against the evidence they cite. [Hugging Face generation controls](https://huggingface.co/docs/transformers/main/en/main_classes/text_generation)

**Follow a document change.** Suppose the Billing runbook moves from version 7 to version 8. The source records version 8 as current. The ingestion pipeline indexes its eligible passages and retires version 7 from normal search. A deletion or access revocation removes eligibility at the source, then the pipeline removes or restricts the affected index entries. Until those background updates finish, check source version and access before using retrieved text or returning a cached answer. Invalidate cached answers that cite changed versions. If verified material is unavailable, say so or fetch the current authorized source directly when the design supports it.

## Tools and Agentic Workflows

A **tool call** lets the model request an operation through a defined schema; the application validates and executes it. An **agentic workflow** uses repeated model decisions and tool results to pursue a goal whose exact path is not fixed in advance.

```text
Goal → choose next step → request tool → validate and execute → observe result
  ↑                                                     │
  └──────────── continue, revise, or finish ────────────┘
```

Agentic workflows can search, read files, query databases, or run code. They also add cost, latency, and more opportunities for mistakes. Use a fixed workflow when the steps are known; use an agent when the system must choose steps dynamically.

For goals, tool authority, control-flow choices, and a worked example of pausing and resuming an agent run, see [Agentic Systems Design](Agentic-Systems-Design.md).

For a worked example of caching tool results, distributing tasks, and saving checkpoints so a workflow can resume, see [Redis vs. Memcached for Agentic AI](Distributed-Cache.md#redis-vs-memcached-for-agentic-ai).

**Agent controls:**

- Give each tool the minimum permissions needed for the current task.
- Validate tool arguments and results outside the model.
- Limit steps, time, tokens, and spending per run.
- Record tool calls and outcomes for debugging.
- Require approval before consequential actions such as sending messages, modifying records, or deleting data.
- Make retries and writes idempotent where possible.

### Coordinator, Tools, and Workers

A **coordinator** decides which work to run and checks the results before replying. In a support application, looking up a known order can follow a fixed path. Finding which policy applies to an unusual return can go to a worker that chooses which authorized sources to search. Independent work can run in parallel within the request deadline and call budget.

```mermaid
flowchart TD
    C["Support coordinator"] -->|"Known order lookup"| O["Order-status tool"]
    C -->|"Open-ended policy question"| E["Evidence worker"]
    E -->|"Search authorized sources"| S["Search tool"]
    S -->|"Source results"| E
    O -->|"Current order status"| V["Validate and combine results"]
    E -->|"Policy evidence with citations"| V
    V --> U["Support answer"]
```

**Session state** holds the steps and results needed for the current conversation or run. Add **cross-session memory** when a later session needs a saved fact, such as a customer's preferred language. Store it with access controls and a retention limit, and let the user review or delete it. Use vector search when the application needs to find relevant, authorized memories by meaning.

**Model Context Protocol (MCP)** gives an application a standard way to connect to servers that expose tools and resources. The application still checks the user's permissions, validates tool inputs, and enforces approval rules. [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)

## Evaluation and Observability

### Evaluating Quality

Exact string comparisons are useful for strict formats but too brittle for most open-ended answers. Build a **golden set** of representative tasks, edge cases, and expected behavior, then evaluate the full system after model, prompt, retrieval, or tool changes.

| Evaluation method | Best use | Limitation |
| --- | --- | --- |
| **Programmatic checks** | Schema, citations, tool permissions, factual fields | Cannot judge all nuanced quality |
| **Human review** | High-impact or subjective tasks | Slower and more expensive |
| **LLM as judge** | Scoring many responses for groundedness, relevance, or tone | Can be biased or inconsistent; calibrate against human ratings |
| **Task outcome checks** | Whether an agent actually completed the objective | Requires a reliable external success signal |

For a multi-criterion task, define weights that sum to $1$:

$$
S_{task} = \sum_{i=1}^{k} w_i s_i, \qquad \sum_{i=1}^{k} w_i = 1
$$

Here $s_i$ is the score for criterion $i$ and $w_i$ is its importance. Report the distribution of task scores and the percentage above an agreed threshold; a single average hides failures on critical cases.

Example tests include incomplete code for code completion, source-backed repository questions for coding assistants, multi-step tasks for agents, and adversarial or ambiguous requests for safety controls. Review results after each material change and block releases when critical checks fail.

### Measuring Production Behavior

| Area | Metrics to track |
| --- | --- |
| **Quality** | Task success, groundedness, user corrections, human escalation |
| **Latency** | p95/p99 TTFT, total latency, TPOT, queue wait |
| **Cost** | Tokens and cost per request, user, tenant, and successful task |
| **Reliability** | Timeouts, invalid outputs, retries, fallback use, provider errors and rate limits |
| **Retrieval** | Search hit rate, evidence relevance, stale content, permission-filter failures |
| **Agents** | Tool failures, steps per run, budget exhaustion, approval rate |

Trace a request across API, retrieval, tools, gateway, and model calls. Log enough to diagnose problems while avoiding unnecessary storage of prompts, outputs, and personal data.

For the recommendation system, measure each stage and compare it with a baseline.

| What to measure | What it tells you |
| --- | --- |
| **Candidate recall at K** | What fraction of known relevant items made it into the first K candidates? A ranker can only score items that reach it. |
| **Ranking quality** | **Normalized discounted cumulative gain (NDCG) at K** gives more credit when relevant items appear near the top. |
| **User outcomes** | Connect displayed items to later clicks and purchases. Use an agreed observation window so recent impressions have time to produce outcomes. |
| **Input drift and feature lag** | Check whether feature distributions changed or values arrived late. Compare measured quality by relevant slices, such as new and returning shoppers, before deciding whether to retrain. |

[Google’s Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml) · [TensorFlow Ranking metrics](https://www.tensorflow.org/ranking/api_docs/python/tfr/keras/metrics)

#### Example Dashboard for a Developer Assistant

![Illustrative dashboard comparing 09:00–10:00 with 10:00–11:00 UTC. Generation use rises from 2.25 to 2.70 million tokens and estimated spend rises from $2.75 to $3.30. p99 completion latency stays at 2.2 seconds. Overdue index changes rise from 1 of 50 to 9 of 50. Unsupported claims rise from 1 of 100 to 6 of 100 reviewed claims.](assets/genai-developer-assistant-dashboard.svg)

| Panel | What it counts | How to investigate |
| --- | --- | --- |
| **Token usage and estimated spend** | Input and output tokens for generation calls observed in each hour. Apply separate assumed prices of $1 per million input tokens and $3 per million output tokens. | Compare request counts, prompt lengths, retries, and model routes before attributing a change to one cause. |
| **p99 completion latency** | The 99th percentile of client-observed time to the completed answer among successful requests that finished in the hour. Track failures and partial streams separately. | Compare request traces across retrieval, prompt assembly, model queueing, generation, and output checks. |
| **Overdue index changes** | Changes due to be searchable or removed during the hour that are still pending at window end, divided by all changes due in that hour. | Compare active source versions and deletion records with the index watermark and the age of the oldest pending update. |
| **Unsupported claims in review** | Factual claims without support in the cited, applicable sources divided by the factual claims checked by reviewers in that hour’s answer sample. | Check retrieved and cited source versions. The example uses 100 reviewed claims per window. Report the sample size and selection method alongside the rate. |

**Investigate a stale answer.** A developer asks which retry policy applies to the Billing client. After version 8 became active, one answer still cites version 7. In this illustrative incident, latency is steady while overdue index changes and unsupported claims rise. The redacted trace for that answer shows an answer-cache hit linked to version 7 and a missing version check on the cache-hit path. An indexing backlog is also delaying version 8. The cache hit explains this answer, while the backlog explains why a fresh retrieval may still miss the current policy. Restore the version check, invalidate the affected entries, and replay the pending updates. Test edits, deletions, and access revocations through both the cache-hit and fresh retrieval paths. [OpenTelemetry GenAI metrics](https://github.com/open-telemetry/semantic-conventions/blob/main/docs/gen-ai/gen-ai-metrics.md)

### Langfuse: Tracing and Evaluating LLM Applications

**Langfuse helps you inspect and improve an LLM application.** A **trace** records one request's path; its individual steps can include retrieval, model calls, and agent/tool actions. Your application or integrations must instrument the steps you want to observe.

| Capability | What it helps you understand |
| --- | --- |
| **Tracing** | Which steps ran, their timing, and recorded inputs, outputs, or errors |
| **Usage and cost tracking** | Token usage and estimated model costs; accuracy depends on captured usage and pricing information |
| **Prompt management** | Which prompt version produced a result, and how a proposed version compares |
| **Evaluation** | How outputs score against defined checks, datasets, or human feedback |

See the official [observability overview](https://langfuse.com/docs/observability/overview), [prompt management](https://langfuse.com/docs/prompt-management/overview), and [evaluation overview](https://langfuse.com/docs/evaluation/overview).

**Example: “Why was this chatbot answer slow, expensive, or incorrect?”**

Follow one request: **Question → retrieval → model call → answer**.

| Problem | What to inspect | Possible finding |
| --- | --- | --- |
| **Slow answer** | Time spent in each traced step | Retrieval took most of the request time |
| **Expensive answer** | Token counts and repeated model calls | The application repeatedly sent a large conversation history |
| **Incorrect answer** | Retrieved evidence, prompt version, output, and evaluation results | Retrieval supplied an outdated policy, or the model ignored relevant evidence |

These are illustrative findings, not automatic diagnoses. A trace shows what was recorded; it does not prove an answer is true. Use the [quality-evaluation methods](#evaluating-quality) above to assess correctness.

**Deployment:** Langfuse Cloud is managed by the provider; self-hosting gives you control over its deployment while making your team responsible for operation, upgrades, access, and recovery. Feature availability can depend on the edition. See [self-hosting and deployment choices](https://langfuse.com/self-hosting).

**Protect trace data:** Minimize captured content and redact secrets or personal information **before exporting it**. Configure access, retention, and processing/storage locations for both traces and evaluation data. Self-hosting does not automatically make collection safe. See [Langfuse masking](https://langfuse.com/docs/observability/features/masking) and [these data-handling notes](#data-handling-and-deployment-choices).

> **Recall:** Trace what happened; measure time and usage; evaluate quality; compare changes.

## Security, Privacy, and Data Residency

### Threats and Controls

Treat user input, retrieved pages, tool results, and model output as **untrusted data**. The model may help interpret them, but the application must enforce permissions and validate actions.

| Risk | Control |
| --- | --- |
| **Prompt injection** in a document or tool result | Keep instruction and data roles distinct; restrict tools; verify actions in code. Filters may help but are not a complete defense. |
| **Unsafe output** such as HTML, code, or SQL | Validate schemas; encode or sanitize for the destination; use parameterized queries; never execute raw model output blindly. |
| **Excessive agency** | Scope credentials and tool access; cap steps; require human approval for high-impact actions. |
| **Sensitive-data disclosure** | Minimize data sent to models, enforce retrieval permissions, redact where appropriate, and control logs and retention. |
| **Resource abuse** | Rate-limit users, cap tokens and concurrency, apply budgets and backpressure. |
| **Poisoned data or dependencies** | Track source provenance, review ingestion, and assess models, libraries, and tools before use. |

### Data Handling and Deployment Choices

Data residency concerns **where data is processed and stored**, including prompts, outputs, embeddings, logs, caches, and backups. Retention and provider access are separate questions.

| Deployment choice | Main benefit | Main responsibility |
| --- | --- | --- |
| **Hosted model API** | Fast adoption and less infrastructure work | Verify processing locations, retention, contracts, and permitted data use. |
| **Managed model service in a chosen cloud environment** | Closer integration with existing cloud controls | Check actual region routing, network path, logging, and provider terms. |
| **Self-hosted model** | More control over deployment and data path | Operate GPUs, scaling, patching, model updates, and security. |

Minimize transferred context, encrypt data in transit and at rest, apply tenant-level access controls, and set retention rules for every data store. **Embeddings can leak information** and should be protected like other derived sensitive data; they are not guaranteed to be irreversible or anonymous.

> No deployment option is automatically compliant. Verify the concrete service configuration and legal requirements for the application and data involved.

## Worked Design: An Internal Developer Assistant

### Scope and Token Budget

A developer can highlight a code snippet in an IDE and ask for an explanation, or ask a question such as “Which retry policy applies to our Billing client?” The assistant reads authorized code and engineering docs, then answers with citations when the answer depends on those sources. If there is no current, authorized evidence for an internal policy answer, it asks for clarification or says which fact it could not verify. The workflow is read-only. See [Agentic Systems Design](Agentic-Systems-Design.md#goals-authority-and-tool-contracts) for tools that can perform actions.

Estimate the generation workload using **100,000 requests per day**, an assumed busy-period peak of **10 requests/s**, and **2,000 input tokens plus 250 output tokens per request**. The input includes the question, instructions, and any retrieved context. Assume one generation call per request for this baseline.

| Estimate | Calculation | Result |
| --- | --- | --- |
| Daily input | 100,000 × 2,000 | **200 million tokens/day** |
| Daily output | 100,000 × 250 | **25 million tokens/day** |
| Peak input and output rates | 10 × 2,000 input and 10 × 250 output | **20,000 input tokens/s** and **2,500 output tokens/s** |
| Daily generation cost | 200 million at $1 per million input plus 25 million at $3 per million output | **$275/day** at the assumed rates |

The prices are illustrative. Estimate retrieval, embeddings, and service infrastructure separately. A cache hit can avoid generation, while retries and multi-step flows can add calls. Load-test the expected mix of short code explanations and longer documentation questions, including long prompts, bursts, and concurrent streams. Use measured time to first output, completion latency, and requests meeting the target to size each model route. [LLM serving metrics](LLM-Inference-and-Serving.md#measuring-serving-performance)

### Request Flow and Model Routing

![The IDE sends a request to the API gateway and orchestrator. The orchestrator fetches authorized evidence when needed and builds a bounded prompt. The router dispatches to an eligible hosted or internal model. Output checks run before the app returns the answer.](assets/genai-developer-assistant-routing.svg)

1. **Admit and authorize.** The API gateway authenticates the developer and applies request and token quotas. The orchestrator checks repository access and what data the task may send to external services.
2. **Gather and assemble.** Fetch current, authorized sources when the question needs evidence. Build the prompt with instructions, the question, and cited passages within an input budget. Reserve room for the output.
3. **Choose an eligible model.** Restrict the route using the data policy for the complete payload. Apply it before sending text to an embedding service, too. Among eligible routes, choose one tested for the task’s quality, latency, and cost.
4. **Check and return.** Validate the output shape and verify any required citations and source versions. If the task needs whole-answer validation, buffer the answer before release. If the stream can begin after incremental checks, make incomplete responses visible to the user. [LLM request lifecycle](LLM-Inference-and-Serving.md#from-prompt-to-stream) · [OWASP guidance on prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

| Request | Route choice | If it cannot finish |
| --- | --- | --- |
| Explain a short snippet that the data policy permits sending to a hosted model | Use a tested low-latency eligible model. Use the snippet as context. | Try another eligible route within the deadline or report that the explanation is temporarily unavailable. |
| Explain a behavior that depends on the current Billing runbook | Retrieve authorized passages from the applicable version, then choose an eligible model that meets the answer-quality checks. | Ask for missing details or say the policy could not be verified. |
| Explain code whose data policy allows internal inference only | Keep the prompt and any needed retrieval or embedding calls on approved internal services. | Use an eligible internal fallback if available. Otherwise report that the internal assistant is temporarily unavailable. |

> **Match the route to policy first, then to the task.** A fallback needs the same authorization checks as the primary route.

### Interview Walkthrough

1. **Scope the task.** Name supported questions, allowed sources, and when the assistant should ask or decline to answer.
2. **Size the load.** State peak request rate, separate input and output token rates, and the latency and cost assumptions to test.
3. **Trace a request.** Show where access is checked, evidence is retrieved, the prompt is assembled, a route is chosen, and the answer is validated.
4. **Show a failure and recovery.** Explain how an internal-only request fails safely if the model is down, and how a stale citation leads to a version or cache fix. Point to the [example dashboard](#example-dashboard-for-a-developer-assistant).
5. **State what you would improve next.** Use measured quality and latency to decide whether to refresh the retrieval pipeline, revise prompts, test model routing, or evaluate a fine-tuned candidate.

## Design Checklist

1. **Task:** What outcome must the user achieve, and what does a correct answer look like?
2. **Model:** Which model meets the quality target at an acceptable cost and latency?
3. **Context:** Which information is necessary, current, and authorized?
4. **Flow:** Is the task synchronous, streamed, or a background job?
5. **Failure:** What are the deadlines, retry rules, fallbacks, and user-visible errors?
6. **Tools:** Which operations are allowed, and which require approval?
7. **Data:** Where do prompts, outputs, embeddings, logs, and backups live?
8. **Evaluation:** Which representative and adversarial tasks run before release?
9. **Operations:** Which metrics reveal quality, cost, latency, and provider incidents?
10. **Scale:** What happens under concurrent requests, cache misses, and queue growth?
11. **Model lifecycle:** Which dataset, feature, model, and index versions belong together? How do we test, release, and roll them back?
12. **Freshness and feedback:** How fresh must serving inputs be, and when do outcomes become reliable enough to use for evaluation or retraining?

## Key Takeaways

- Build the application around a model with explicit contracts for data, tools, output, latency, and cost.
- For predictive ML, keep historical features correct, live features fresh, and each model release compatible with its features and index.
- Use retrieval for relevant external facts, but verify evidence and permissions before generation.
- Keep interactive work within a deadline; stream useful partial output and queue long tasks.
- Centralize shared model policies where useful, and design the gateway for failure and scale.
- Evaluate the complete task with representative data; model scores alone do not prove application quality.
- Treat agents as bounded workflows with validated tools and approvals for consequential actions.
- Protect prompts, outputs, embeddings, and telemetry according to the same data policy.

## Further Reading

- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- [OWASP Top 10 for LLM and Generative AI Applications](https://genai.owasp.org/llm-top-10/)
- [NIST Generative AI Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
- [Langfuse: Observability and Application Tracing](https://langfuse.com/docs/observability/overview)
- [Langfuse: Prompt Management](https://langfuse.com/docs/prompt-management/overview)
- [Langfuse: Evaluation](https://langfuse.com/docs/evaluation/overview)
- [Langfuse: Masking Sensitive Trace Data](https://langfuse.com/docs/observability/features/masking)
- [Langfuse: Self-Hosting and Deployment Choices](https://langfuse.com/self-hosting)
- [AI System Design Guide](https://www.systemdesignhandbook.com/guides/ai-system-design/)
- [Generative AI System Design Interview Guide](https://www.systemdesignhandbook.com/guides/generative-ai-system-design-interview/)
- [Google Cloud MLOps Architecture](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning)
- [Google’s Rules of ML](https://developers.google.com/machine-learning/guides/rules-of-ml)
- [Feast Point-in-Time Joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins)
- [MLflow Model Registry](https://mlflow.org/docs/latest/ml/model-registry/)
- [TensorFlow Recommenders Retrieval Example](https://www.tensorflow.org/recommenders/examples/basic_retrieval)
- [Model Context Protocol Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
