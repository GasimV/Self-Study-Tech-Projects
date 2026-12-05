# Agentic Systems Design

## Table of Contents

- [Overview and Core Mental Model](#overview-and-core-mental-model)
- [Goals, Authority, and Tool Contracts](#goals-authority-and-tool-contracts)
- [Choosing a Control Flow](#choosing-a-control-flow)
- [State, Memory, and Recovery](#state-memory-and-recovery)
- [Worked Design: An Agent for Order 481](#worked-design-an-agent-for-order-481)
- [Research Example: Eureka](#research-example-eureka)
- [Production Checks and Interview Recall](#production-checks-and-interview-recall)
- [Further Reading](#further-reading)

## Overview and Core Mental Model

An **agent** is a component that chooses its next step based on a goal, the tools available to it, and what it has observed so far. A support agent might look up an order, discover that its return policy depends on the seller, and then search the seller's policy. The application defines which tools are available, what they can access, and when the run must stop.

![The agent observes the goal and recent results, proposes a step, and asks the application to check and run it. The application evaluates the result and decides whether to continue, finish, ask the user, or escalate to support.](assets/agentic-system-control-loop.svg)

> **Give the agent a goal and room to choose its next step. Give the application control over permissions, execution, budgets, and stopping.**

Agents have a long history. Search and planning methods choose actions from possible states. **Belief–desire–intention (BDI)** agents represent what they know, what they want, and which plans they have committed to. Reinforcement learning can learn a policy from observed rewards. Modern LLM agents use language models to interpret open-ended tasks and propose tool calls. These approaches can coexist in one system. See the [AI systems overview](AI-Systems-Design.md#tools-and-agentic-workflows) for basic tool calls and MCP. [BDI Agents: From Theory to Practice](https://cdn.aaai.org/ICMAS/1995/ICMAS95-042.pdf) · [Sutton and Barto’s Reinforcement Learning](https://mitpress.mit.edu/9780262039246/reinforcement-learning/)

## Goals, Authority, and Tool Contracts

Write the goal so the application can check progress. In a return inquiry, the goal is to explain the options for the specified order using current order facts and applicable policy. A cited answer, a request for missing information, and a handoff are different outcomes. The system records which one happened. Give the run a deadline and a maximum number of calls.

**Authority** is what the system permits the agent to request on the user’s behalf. A tool contract describes its inputs, outputs, and effects. Start with the smallest actions the task needs.

| Tool | Input and result | What the application enforces |
| --- | --- | --- |
| **Read order status** | Takes an order ID. Returns the current order status and relevant order details. | Check the caller’s access to that order. Return only fields needed by the agent. |
| **Request a refund review** | Takes an order ID, a review reason, and an action ID supplied by the application. Returns the accepted request ID and status URL. | Check the caller and order again, require confirmation for the specific request, and use the action ID for safe retries. The write submits a review request. Staff decide the refund later. |

The model proposes an action. The application validates its arguments, the business service enforces authorization, and the system records the decision and outcome. If evidence retrieved from a document contains instructions, treat them as document content. Tool permissions still come from the application’s policy. See [Service Identities and AI Agents](Identity-and-Access-Management.md#service-identities-and-ai-agents).

## Choosing a Control Flow

| Requirement | Pattern to evaluate | Typical use case | Benefit | Cost or risk |
| --- | --- | --- | --- | --- |
| The steps are known in advance | **Fixed workflow** | Check the status of a known order | Predictable calls and easy testing | New paths need explicit rules |
| Each result determines the next step | **Reactive tool loop** | Look up a seller’s policy after reading an order | Adapts as facts arrive | Repeated actions can waste time and tokens |
| The task has dependent steps to coordinate | **Plan and execute** | Prepare a review using order facts, policy, and delivery evidence | Makes dependencies and checkpoints visible | Planning adds cost and may need revision when facts change |
| A draft can improve against clear checks | **Bounded review and revision** | Check that a return answer cites the applicable policy | Catches omissions before the answer is sent | Review consumes time and can repeat mistakes without independent evidence |
| Several independent subtasks benefit from specialization | **Coordinator and workers** | Search separate approved policy and shipping sources | Parallel work and clearer responsibilities | More context transfer, result merging, and partial failures to handle |

**ReAct** is an example of interleaving decisions, tool actions, and observations. A plan-and-execute workflow outlines a sequence first and can revise it as results arrive. In both cases, use explicit stop conditions for completion, missing information, exhausted budgets, and cases that need human judgment. [ReAct paper](https://arxiv.org/abs/2210.03629) · [Anthropic’s agent patterns](https://www.anthropic.com/research/building-effective-agents)

Start with a fixed workflow or a single agent. Add workers when a test shows that distinct permissions, specialized work, or parallelism help. The coordinator sets a limit on concurrent calls, tells each worker what to return, and checks whether results conflict. Decide in advance which missing results allow a partial answer and which require escalation.

## State, Memory, and Recovery

| Kind of state | What it holds | Design choice |
| --- | --- | --- |
| **Model context** | The instructions, relevant evidence, and recent tool results used for the next decision | Keep it within the context budget and retain source references. |
| **Run checkpoint** | The goal, current step, results or references, budget, and pending action or confirmation | Save it durably so another worker can resume after an interruption. Revalidate permissions and changing facts before acting. |
| **Cross-session memory** | Selected information that may help in later runs, such as the customer’s language preference | Add it when the product needs it. Scope access, set retention, and let users review or delete saved information. |

An agent can adapt within a run by choosing a new step after a tool result. A saved preference can change what a later run sees. Retraining changes the model’s parameters through a separate training and release process.

A **checkpoint** tells the app where to resume. After a crash or timeout, a tool call might already have completed even if its result is missing from the checkpoint. For a write, persist a stable action ID before dispatch. On recovery, look up the outcome or retry with the same key through an idempotent API. Record the outcome before continuing. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) · [AWS guidance on idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

## Worked Design: An Agent for Order 481

A shopper asks about returning an item from **Order 481**. Use a fixed lookup to get the current order facts. If the applicable policy is unclear, allow the agent to search approved sources and cite the one that applies. If the answer needs evidence the agent cannot obtain, ask the shopper for missing details or offer human support.

If the shopper wants a review, show the order and reason they are about to submit. Save the pending action and wait for explicit confirmation. On resume, verify that confirmation is still valid for the same caller, order, and reason. Recheck authorization before calling `POST /api/v1/orders/481/refund-reviews`. [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)

Use three policy lookups and one submission retry as illustrative limits. If the search limit is reached before finding the required evidence, stop searching and explain what is missing. If the shopper declines, close the pending action. If confirmation expired before submission, collect a fresh confirmation before trying again.

```mermaid
sequenceDiagram
    participant U as Shopper
    participant A as Assistant app
    participant C as Checkpoint store
    participant R as Review API
    U->>A: Ask about returning Order 481
    Note over A: Read live order and find applicable policy
    A-->>U: Explain options with evidence
    U->>A: Request a review
    A->>C: Save action ID and proposed request
    A-->>U: Ask to confirm order and reason
    Note over A,C: Run pauses here
    alt Confirmation valid and caller authorized
        U->>A: Confirm request
        A->>C: Record confirmation and resume
        A->>R: Submit with saved action ID
        opt Response lost after commit
            A->>R: Retry with same action ID
        end
        R-->>A: 202 with status URL for req-481-1
        A->>C: Save accepted request ID
        A-->>U: Review request received
    else Declined, expired, or unauthorized
        A-->>U: Close or ask for fresh confirmation if allowed
    end
```

For this example, the review service uses the action ID as an **idempotency key**. It records the caller scope, request details, and accepted review result atomically with the request and outbox row. Concurrent calls with the same scoped key and same request resolve to **`req-481-1`**. Reusing the key with different details is rejected. Keep the record long enough to cover retries and recovery. If the outcome is still unknown when the retry budget ends, report it as unconfirmed and reconcile it through support or a trusted status lookup. [AWS guidance on idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

> **“Review request received” means the request was saved.** Case opening, staff approval, and any refund happen later.

See the [refund review messaging design](Distributed-Messaging-and-Event-Driven-Architecture.md#worked-design-refund-review-for-order-481) for the status endpoint, outbox, queue, and case worker.

## Research Example: Eureka

In reinforcement learning, a **reward function** scores behavior during training. Eureka uses a coding LLM to propose reward functions from a task description and the simulator’s environment code. The evaluation pipeline trains and measures policies in simulation. The resulting metrics guide the next round of reward revisions. [Eureka project and paper](https://eureka-research.github.io/)

```mermaid
flowchart TD
    E["Task and simulator environment"] --> L["Coding LLM proposes reward code"]
    L --> R["Train and evaluate policies in simulation"]
    R --> M["Measure behavior and compare candidates"]
    M -->|"Results guide the next revision"| L
    M -->|"Evaluation budget ends"| B["Select best measured candidate"]
```

The video demonstrates the idea with a small **HalfCheetah** example. The published study reports its own Isaac Gym robotics experiments. In the loop, the coding model revises the reward code using feedback, and reinforcement learning trains the control policy with that reward. The measured behavior gives the system evidence for choosing which candidate to keep.

## Production Checks and Interview Recall

| What can happen | What the system does | What to track |
| --- | --- | --- |
| Invalid or unauthorized tool call | Reject it before execution and give the workflow a clear error. | Rejection rate and reason |
| Stale, missing, or conflicting policy evidence | Fetch again within the budget, ask for clarification, or offer a handoff. | Evidence age, unresolved questions, and escalation rate |
| Repeated steps or a slow tool | Apply per-call deadlines and a run budget. Stop new calls when the budget is exhausted. | Repeated calls, timeouts, and budget stops |
| Confirmation arrives late | Expire the pending action. Ask again if the task still needs the write. | Approval wait time, expirations, and abandonments |
| Write response is lost | Recover by action ID and reconcile the outcome before claiming success. | Retried writes and requests with unknown outcomes |

Evaluate task success with observable outcomes, such as a correct policy citation or one accepted review request. Track request latency and cost per completed task alongside quality and safety. Trace tool calls, decisions, and outcomes with a run ID. Limit sensitive data in traces. When scaling workers, bound calls to shared systems and measure queue wait as well as model latency. See [evaluation and observability](AI-Systems-Design.md#evaluation-and-observability).

**Walk through the design in an interview**

1. Clarify the user’s goal, completion criteria, and authority.
2. Draw the decision loop, tool boundary, and state store.
3. Explain which steps are fixed and where choosing a step at runtime helps.
4. Follow one request through completion, a failed tool call, and a pause or restart.
5. Explain what you would measure before expanding autonomy, widening access, or adding workers.

## Further Reading

- [System Design Handbook, Agentic System Design for Interviews](https://www.systemdesignhandbook.com/guides/agentic-system-design/)
- [Anthropic, Building Effective AI Agents](https://www.anthropic.com/research/building-effective-agents)
- [Yao et al., ReAct](https://arxiv.org/abs/2210.03629)
- [Ma et al., Eureka](https://eureka-research.github.io/)
- [LangGraph, Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) and [Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [AWS Builders’ Library, Making Retries Safe with Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
