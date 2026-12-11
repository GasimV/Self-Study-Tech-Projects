# Architecture Roles and Technical Leadership

> **Architecture scopes describe the decisions. Organizational roles describe who takes responsibility for them.** One person can cover several roles, and several people can contribute to one decision.

Use the bank’s [AI-Powered Banking Assistant](Understanding-System-Design.md#worked-example-ai-powered-banking-assistant) throughout this note. A customer asks, “What’s my balance, and why was I charged this fee?” The team must decide what to deliver, how the systems work together, and how to build and operate the result.

## Table of Contents

- [Who Owns Which Decisions?](#who-owns-which-decisions)
- [Who Integrates the Subsystems?](#who-integrates-the-subsystems)
- [Architect vs. Tech Lead](#architect-vs-tech-lead)
- [Product, Technical, and People Responsibilities](#product-technical-and-people-responsibilities)

## Who Owns Which Decisions?

| Role | Main responsibility | Question it answers |
| --- | --- | --- |
| **Business stakeholders** | Bring customer and business needs, operational constraints, and policy requirements. | What outcome does the business need, and under what constraints? |
| **Product Owner** | Set the product goal, clarify what users need, and order the backlog by value. | What should we build next, and why? |
| **Solution Architect** | Choose which systems to build, buy, or reuse and design how they fit into the business solution. | Which systems together solve the problem? |
| **System Architect / Lead Architect** | Coordinate the custom system’s structure, subsystem boundaries, interfaces, and system-wide trade-offs. | How will this system work as a whole? |
| **Specialized Architect** | Design a technical area and agree on its interfaces and constraints with other teams. | How should this part work within the larger system? |
| **Tech Lead** | Guide a team’s implementation, make technical decisions, review code, and resolve engineering blockers. | How do we build and validate this design? |
| **Engineer** | Design components, write and review code, integrate, test, deploy, and operate the system with the team. | What needs to work in code and in production? |
| **Engineering Manager** | Develop people, plan staffing and capacity, and support team delivery. | How do we organize and support the team to deliver? |

The role names are illustrative. A **System Architect** is the title used here for the person leading the custom system’s overall architecture. A **Lead Architect** may fill that responsibility. In Scrum, the Product Owner is accountable for maximizing product value and managing the backlog effectively, including ordering its items. [The Scrum Guide](https://scrumguides.org/scrum-guide.html)

![Architectural responsibilities. The Solution Architect and System Architect coordinate with six specialist areas and engineering teams. Two-way links show feedback among the roles.](assets/architectural-roles-and-responsibilities.svg)

Specialists look at the same assistant through different technical concerns. Their decisions meet at interfaces, shared data, and operating requirements. [Architecture Scope and Overlap](Understanding-System-Design.md#architecture-scope-and-overlap)

| Specialization | Typical decisions | Banking assistant example |
| --- | --- | --- |
| **Software** | Frontend and backend structure, APIs, service boundaries, design patterns. | Agree on the response fields and the chat state for an unavailable balance. |
| **AI** | Agents, retrieval-augmented generation (RAG), predictive models, model serving, and evaluation. | Retrieve approved fee policies, generate an explanation with a source, and define when to ask for clarification. |
| **Data** | Data models, stores, warehouses, ownership, and ingestion or transformation pipelines. | Define how approved policy versions and effective dates enter the search index. |
| **Infrastructure** | Cloud or on-premises hosting, networking, deployment placement, capacity, and recovery. | Place the backend and AI workloads on private networks and scale them independently. |
| **Security** | Identity and access management (IAM), authorization, encryption, and trust boundaries. | Require the backend to check the signed-in customer’s access to the requested account. |
| **Platform** | Shared build and release pipelines (CI/CD), observability, and machine learning operations (MLOps). | Provide shared deployment pipelines, telemetry, and model release checks. |

## Who Integrates the Subsystems?

In this example the **System Architect leads integration design**. Specialists and Tech Leads agree on interfaces and failure behavior. Engineers integrate the services and bring test results back to the design discussions. The Solution Architect helps resolve changes that affect external systems or the build, buy, or reuse decision. NASA’s systems engineering guidance describes design and integration as iterative work. The banking roles here are an illustrative team model. [NASA System Design Processes](https://www.nasa.gov/reference/4-0-system-design-processes/) · [NASA Product Realization](https://www.nasa.gov/reference/5-0-product-realization/)

![Banking assistant collaboration. Stakeholders and the Product Owner shape priorities. Solution and System Architects coordinate decisions with frontend, backend, AI, and data teams. Engineering Management supports those teams with staffing and capacity.](assets/banking-assistant-role-collaboration.svg)

**One decision from product goal to integration test**

1. **Set the goal.** Stakeholders want safer self-service. The Product Owner puts balance lookup and approved fee explanations first. Personalized spending insights are a possible later increment.
2. **Choose the systems.** The Solution Architect proposes building the AI Assistant, reusing Core Banking for account data and IAM for sign-in, and integrating the purchased CRM for support cases.
3. **Agree on the boundaries.** The System Architect coordinates the timeout budget, account-access checks, and response contract across frontend, backend, AI, and data. The backend owns live balance lookup. The AI service uses approved policy for a general fee explanation.
4. **Try it and revise together.** In a test, Core Banking times out. The backend returns a clear “balance unavailable” status, and the frontend displays it. If the customer identifies the fee, the AI service can explain the general policy from approved sources. The team checks that the answer states what it could verify about the specific charge. Tech Leads and specialists revise the contract and tests together if the result is unclear.
5. **Validate and operate.** Engineers exercise the integrated flow, deploy it, and inspect timeout and answer-quality signals. Engineering Management helps arrange team capacity and ownership for release and operations. Results inform the next backlog and design decisions.

> **The system is integrated when the parts work together under real conditions.** A shared contract and an end-to-end test make that visible.

## Architect vs. Tech Lead

| Aspect | Architect | Tech Lead |
| --- | --- | --- |
| **Focus** | Coherence of the system or technical area and the trade-offs that shape it. | Technical execution, code quality, and progress within an engineering team. |
| **Typical decisions** | Boundaries, interfaces, technology choices, and shared quality goals. | Implementation approach, technical task breakdown, integration tests, and code review. |
| **Hands-on work** | May prototype, review designs and code, or help diagnose difficult issues. | Usually works closely with the code and the team’s day-to-day technical decisions. |
| **When the design needs to change** | Works with the affected teams to update system-wide or domain decisions. | Brings evidence from implementation and can lead architecture decisions within the team’s scope. |

![AI team working on the fee-policy feature. The AI Architect and AI Tech Lead agree on design and tests. AI engineers implement the retrieval and answer flow, while an ML engineer builds the evaluation checks.](assets/banking-assistant-ai-technical-leadership.svg)

The **AI Architect** defines how the AI service retrieves approved policy, generates an explanation, and checks citations. The **AI Tech Lead** helps turn that design into tasks, guides the team’s implementation, and reviews its tests. **AI engineers** implement retrieval and answer generation, and an **ML engineer** builds a test set for outdated policies, missing evidence, and unsupported answers. If those cases expose a weakness, the team revisits the design with the architect. The Engineering Manager helps the team get the people and time to address it.

## Product, Technical, and People Responsibilities

![Three parallel responsibilities. Product ownership orders the backlog, technical ownership designs and validates the system, and engineering management staffs and supports the delivery team.](assets/product-technical-and-people-responsibilities.svg)

The diagrams show **who collaborates and on what**. Job titles, authority, and reporting lines vary by organization. A Tech Lead can lead technical decisions as an individual contributor. Some organizations combine technical leadership and people management.

| Setting | Illustrative allocation |
| --- | --- |
| **Startup** | One technical lead may cover system architecture, technical leadership, and implementation. A founder or product lead may own priorities. |
| **Growing company** | A lead architect can coordinate shared interfaces and system-wide decisions while team Tech Leads guide delivery. Specialists join where their expertise matters. |
| **Large enterprise** | Solution, system, and specialized architects may work across several teams with dedicated product and engineering management. |
| **Complex aerospace or robotics program** | Systems engineers, subsystem architects, and integration teams may share responsibility for interfaces, system behavior, and verification. |

Everyone making architecture decisions needs a system design foundation appropriate to their scope. An AI Architect needs to reason about API timeouts, data freshness, caching, and failure recovery as well as retrieval, inference, and evaluation. An AI service is software that also has model and data requirements. [AI Systems Design](AI-Systems-Design.md) · [System Architecture](Understanding-System-Design.md#system-architecture)

> **Product ownership sets direction. Architecture shapes the system. Tech Leads and engineers turn those decisions into working software. Engineering Management supports the people and delivery.** System design is a shared discipline behind the decisions, and system architecture is one outcome of that collaboration.
