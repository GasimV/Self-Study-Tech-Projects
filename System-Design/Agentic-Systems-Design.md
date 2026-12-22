# Agentic Systems Design

## Table of Contents

- [Overview and Core Mental Model](#overview-and-core-mental-model)
- [Goals, Authority, and Tool Contracts](#goals-authority-and-tool-contracts)
- [Choosing a Control Flow](#choosing-a-control-flow)
- [State, Memory, and Recovery](#state-memory-and-recovery)
- [Worked Design: An Agent for Order 481](#worked-design-an-agent-for-order-481)
- [Worked Design: Retrieval-Guided NL2SQL for a Banking AI Analyst](#worked-design-retrieval-guided-nl2sql-for-a-banking-ai-analyst)
  - [LangGraph Workflow](#langgraph-workflow)
  - [Worked Example: Cash-Loan Disbursements](#worked-example-cash-loan-disbursements)
  - [Tool Selection and Architectural Responsibilities](#tool-selection-and-architectural-responsibilities)
  - [Reliability, Authorization and Evaluation](#reliability-authorization-and-evaluation)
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

## Worked Design: Retrieval-Guided NL2SQL for a Banking AI Analyst

An employee of a bank wants to ask natural-language questions about cash loans, deposits, credit cards, POS or HR data. Each domain exposes approved PostgreSQL data marts prepared through ingestion and transformation pipelines. dbt helps build, test and document the marts, while an agentic application identifies the relevant analytical dataset and obtains authorized answers.

**Retrieval-guided, template-based NL2SQL** combines retrieval-augmented generation (RAG) with prepared query templates. The application searches metadata descriptions of dbt models or approved SQL templates. An LLM identifies the user's analytical intent and provides typed inputs for a matching template. Deterministic application code renders and validates that template, binds its values and executes it through a constrained database query tool. When there is no suitable template and the question can be answered using permitted data, **fully dynamic LLM-generated SQL** provides an exploratory fallback using the retrieved schema and business definitions.

### LangGraph Workflow

```mermaid
flowchart TD
    U["Employee question"] --> AUTH["Establish caller identity and eligible data domains"]
    AUTH --> A["Domain and intent agent"]
    A --> B["Retrieve and rerank relevant models / templates"]
    CAT["Versioned catalog of published dbt models and approved queries"] --> V[("Vector / hybrid metadata index")]
    V --> B
    B --> MATCH{"Suitable approved template?"}
    MATCH -->|Yes| C["Parameter extraction agent: typed structured output"]
    MATCH -->|No match, intent clear and permitted| DYN["Dynamic SQL generation agent: LLM writes new SQL using authorized schema"]
    MATCH -->|Ambiguous| ASK["Ask for clarification"]
    MATCH -->|Unsupported or unauthorized| STOP["Clarify / reject request"]
    C --> D["Deterministic template selection and rendering"]
    D --> E{"SQL, parameters and authorization valid?"}
    DYN --> E
    E -->|No| STOP
    E -->|Yes| F["Execute permitted read-only query"]
    F --> DB[("Published PostgreSQL data marts")]
    DB --> G["Validate and explain retrieved results"]
    G --> OUT["Answer with metric definition and freshness"]
    classDef data fill:#dbeafe,stroke:#111,color:#111
    classDef model fill:#fff3cd,stroke:#111,color:#111
    classDef control fill:#eee8fa,stroke:#111,color:#111
    classDef output fill:#dcfce7,stroke:#111,color:#111
    class CAT,V,DB data
    class A,C,DYN,G model
    class AUTH,B,MATCH,D,E,F control
    class U,ASK,STOP,OUT output
```

1. **Establish identity and scope.** The application obtains the authenticated user and their permitted domains, relations, rows and columns. This scope constrains subsequent discovery and queries.
2. **Identify domain and intent.** A domain agent interprets the question and identifies candidate domains, metrics, time ranges and requested groupings. The application can ask for clarification if the requested meaning is ambiguous.
3. **Retrieve metadata.** Embed the question and run similarity search using cosine similarity over descriptions of published models and approved templates, filtered by the access scope. Keyword search, exact metric names and reranking can improve selection. The retrieved metadata includes schema, columns, grain, business definitions, parameter types and freshness. A retrieved document or template description is data for the application to inspect.
4. **Choose query generation path.** When a template fits, a parameter extraction agent selects its ID and supplies typed values conforming to a structured schema (for example, a Pydantic model). When no template fits, the intent is clear and exploratory querying is authorized, a dynamic SQL generation agent writes a new query from the retrieved, permitted schema, business rules and relevant relationships. The application asks a clarifying question when the intent is ambiguous and rejects unsupported or unauthorized requests.
5. **Compile and validate.** For the template path, a deterministic node looks up the approved version in the registry, checks the parameters and renders allowed identifiers. The dynamic path submits newly generated SQL and typed values to the same validation stage. Independently parse the statement (including subqueries and common table expressions) and check read-only operations, permitted relations, columns and functions, access scope and resource limits. Bind values through the database driver and execute only after validation succeeds. [PostgreSQL privileges](https://www.postgresql.org/docs/current/ddl-priv.html) · [Read-only transactions](https://www.postgresql.org/docs/current/sql-set-transaction.html)
6. **Read and explain.** The query tool executes using a restricted database identity and returns authorized results, status and freshness metadata. The response agent explains the results with the metric definition and reporting period.

LangGraph supports model-driven nodes, deterministic functions and conditional routing in the same graph. Domain routing, retrieval, parameter extraction and dynamic SQL generation can be separate specialized agents or stages of one agent. The fixed query renderer and the authorization checks are application logic. Store the query-generation path, selected template version or generated query, validated parameters, permitted dataset identity and execution outcome to support debugging and traceability. [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) · [LangGraph Graph API](https://docs.langchain.com/oss/python/langgraph/use-graph-api)

### Worked Example: Cash-Loan Disbursements

Assume the user asks in December 2026, **“What was the total cash-loan disbursement by branch last month?”** The bank has a published data mart named `cash_loan.disbursement_daily` with one row per business date and branch, following the approved definition of posted disbursements in AZN. dbt supplies the documented and tested data foundation. See [dbt-managed data marts for Agentic NL2SQL](Data-Engineering-for-Solution-Architecture.md#dbt-managed-data-marts-for-agentic-nl2sql).

The retrieval stage finds the approved `loan_disbursement_by_branch` template based on its description and model metadata. The parameter extraction agent returns the following structured output:

```json
{
  "template_id": "loan_disbursement_by_branch",
  "start_date": "2026-11-01",
  "end_date": "2026-12-01"
}
```

The application interprets dates using the bank's reporting calendar and checks that the interval and metric are allowed. The end date is exclusive, so the query includes all of November and excludes December 1.

**Approved Jinja SQL template**

```sql
SELECT branch_id, SUM(amount_azn) AS total
FROM {{ approved_relation }}
WHERE business_date >= %(start_date)s
  AND business_date < %(end_date)s
GROUP BY branch_id
```

The server-owned registry maps the selected template ID to its exact approved SQL and relation name. In this example, the trusted mapping supplies `cash_loan.disbursement_daily`. The resulting statement uses a fixed relation and driver placeholders:

```sql
SELECT branch_id, SUM(amount_azn) AS total
FROM cash_loan.disbursement_daily
WHERE business_date >= %(start_date)s
  AND business_date < %(end_date)s
GROUP BY branch_id
```

**Why does the rendered SQL still contain date placeholders?** There are two distinct steps in preparing the query for execution.

1. **Jinja template rendering** resolves `{{ approved_relation }}` to `cash_loan.disbursement_daily`, selected by application code from an authorization-checked mapping.
2. **PostgreSQL parameter binding** supplies the actual dates to the database driver separately. The `%(start_date)s` and `%(end_date)s` placeholders are Psycopg's named parameter syntax and remain in the rendered SQL until the driver prepares the query for execution.

After validating the agent's structured output and the query, execute the rendered statement with typed date values:

```python
from datetime import date

validated_params = {
    "start_date": date(2026, 11, 1),
    "end_date": date(2026, 12, 1),
}

cursor.execute(rendered_sql, validated_params)
```

The query executed against PostgreSQL is logically equivalent to the following SQL with literal dates, shown here for understanding:

```sql
SELECT branch_id, SUM(amount_azn) AS total
FROM cash_loan.disbursement_daily
WHERE business_date >= DATE '2026-11-01'
  AND business_date < DATE '2026-12-01'
GROUP BY branch_id
```

> **Mental model.** Jinja resolves the trusted SQL structure. Parameter binding supplies the actual values separately, helping prevent SQL injection from those values. The application also validates structural inputs, permissions and the complete query.

When generalizing to dynamic identifiers, use a SQL identifier composition API with an approved identifier allowlist. [Psycopg parameter binding](https://www.psycopg.org/psycopg3/docs/basic/params.html) · [SQL identifier composition](https://www.psycopg.org/psycopg3/docs/api/sql.html)

The database returns the approved total per allowed branch. The response agent can format a table or chart, explain the reporting period and cite the dataset's freshness and business definition. No underlying customer records are needed for this aggregate request.

**Fully dynamic SQL example.** Suppose the employee instead asks, “Which three branches had the highest cash-loan disbursements last month, and what percentage of the total did each contribute?” If no approved template expresses this calculation, an authorized exploratory path can retrieve the same mart's schema and business rules and let the LLM generate a new SQL query such as:

```sql
WITH branch_totals AS (
    SELECT branch_id, SUM(amount_azn) AS total
    FROM cash_loan.disbursement_daily
    WHERE business_date >= %(start_date)s
      AND business_date < %(end_date)s
    GROUP BY branch_id
)
SELECT branch_id,
       total,
       100.0 * total / NULLIF(SUM(total) OVER (), 0) AS share_pct
FROM branch_totals
ORDER BY total DESC, branch_id
LIMIT 3
```

The query is generated from the user's intent and retrieved metadata, including the new aggregation, ordering and limit. The denominator includes all branches visible under the caller's enforced data-access scope for that month. The common validation and read-only execution stages still apply to the generated statement and its bound dates.

**Jinja and dbt's relationship.** dbt uses Jinja functions such as `ref()`, `source()` and `config()` when building analytical datasets. The AI application can use ordinary Jinja with its own trusted template registry to render a read-query skeleton. Database-driver binding handles the input values. The dbt-managed marts normally exist before the user request and are refreshed according to their data pipeline schedule. If a request requires generating or refreshing a model, submit it to an explicitly authorized job workflow with appropriate review and validation. [Jinja template syntax in dbt](Data-Engineering-for-Solution-Architecture.md#jinja-template-syntax-in-dbt)

### Tool Selection and Architectural Responsibilities

| Component | Responsibility in the banking AI Analyst |
| --- | --- |
| **dbt** | Transform source data, test and document models, and publish domain data marts. |
| **Data catalog / vector database** | Maintain the approved model and template descriptions, schema information and embeddings used for retrieval. |
| **LangChain / LangGraph** | Connect models and tools, extract structured parameters and coordinate the agentic and deterministic workflow stages. |
| **Jinja** | Render approved query templates using application-controlled structural inputs. |
| **PostgreSQL and its client driver** | Enforce database access and execute parameterized queries against the published marts. |
| **dbt Semantic Layer / MetricFlow** | Provide common definitions of governed metrics and dimensions, and construct SQL for supported requests. |
| **dbt MCP Server** | Expose supported discovery, lineage, metric query and SQL capabilities as MCP tools, according to the deployment and permissions. |

For an on-premises architecture, a local dbt project, versioned metadata export, vector database and constrained PostgreSQL tool can support the full template-based workflow. MetricFlow also supports local metric definitions and queries for compatible platforms. The commercially managed dbt Semantic Layer offers additional interfaces to query metrics, and the dbt MCP Server can connect authorized AI tools to this metadata and those query services. Select the tool capabilities according to the organization's deployment policy and license, and expose only actions allowed for the AI Analyst. [MetricFlow and Semantic Layer architecture](https://docs.getdbt.com/docs/use-dbt-semantic-layer/sl-architecture) · [dbt MCP Server](https://docs.getdbt.com/docs/dbt-ai/about-mcp)

| User requirement | Approach to evaluate |
| --- | --- |
| Recurring reports with stable, reviewed business logic | **Retrieved approved SQL template** with structured parameters |
| Flexible analysis using standardized business metrics and permitted dimensions | **Semantic Layer or MetricFlow** metric request |
| Novel analytical questions outside the template library with clear, authorized intent | **Fully dynamic LLM-generated SQL** grounded in retrieved schema and business definitions, subject to common validation and read-only execution |
| Ambiguous, unsupported or unauthorized requests | **Clarification or rejection** according to the user's intent and access scope |
| Changes to business rules, new models or data refreshes | **Separate dbt development/build workflow** with appropriate authorization, testing and review |

### Reliability, Authorization and Evaluation

| Architectural consideration | How it applies to the workflow |
| --- | --- |
| **Retrieval quality** | Measure whether the correct domain, metric, model and approved template appear among top-k retrieval results. Similarity does not establish correctness. |
| **Structured output** | Validate template IDs, data types, required fields, accepted date ranges and enumerated dimensions before execution. |
| **SQL safety and access** | Use a server-maintained template registry, bound values and allowed relations and columns. Apply the user's data-access policies in the application and database, with least-privilege read-only roles, row/column restrictions, query timeouts and result limits. Independently inspect dynamically generated SQL for prohibited operations, relations, columns and functions. |
| **Data quality and freshness** | Check the published model version, dbt test outcomes and last successful load. Explain the freshness or alert the user when the requested trusted data is unavailable. |
| **Answer correctness** | Compare results to approved reference queries, including tricky business dates, ambiguity, invalid inputs, no rows and prohibited domains. Check that explanations match the actual returned values. |
| **Observability** | Trace the request through domain routing, retrieval scores, query-generation path, selected template and version or generated SQL, parameter validation, query outcome and latency, while redacting sensitive data. |

> **Mental model.** dbt prepares and documents trustworthy analytical datasets. RAG locates relevant models and queries. LangGraph coordinates reasoning and controlled execution. PostgreSQL returns the authorized data on which the AI Analyst grounds its answer.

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
