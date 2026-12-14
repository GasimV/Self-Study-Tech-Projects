# Architecture Roles and Technical Leadership

> **Architecture scopes describe the decisions. Organizational roles describe who takes responsibility for them.** One person can cover several roles, and several people can contribute to one decision.

Start with the bank’s [AI-Powered Banking Assistant](Understanding-System-Design.md#worked-example-ai-powered-banking-assistant). A customer asks, “What’s my balance, and why was I charged this fee?” The team must decide what to deliver, how the systems work together, and how to build and operate the result. A second example applies the same thinking to a distributed disaster-response robot fleet.

## Table of Contents

- [Work, Responsibility, and Roles](#work-responsibility-and-roles)
- [Who Owns Which Decisions?](#who-owns-which-decisions)
- [Architectural Scope, Expertise, and Specialization](#architectural-scope-expertise-and-specialization)
  - [Generalist vs. Specialist Solutions Architects](#generalist-vs-specialist-solutions-architects)
  - [Architectural Roles and Their Responsibilities](#architectural-roles-and-their-responsibilities)
  - [Industry and Technology Specializations](#industry-and-technology-specializations)
  - [Worked Example: Generalists and Specialists in Banking](#worked-example-generalists-and-specialists-in-banking)
- [Who Integrates the Subsystems?](#who-integrates-the-subsystems)
- [Architect vs. Tech Lead](#architect-vs-tech-lead)
- [Product, Technical, and People Responsibilities](#product-technical-and-people-responsibilities)
- [Worked Example: Distributed AI Robotics for Disaster Response](#worked-example-distributed-ai-robotics-for-disaster-response)
  - [The Work the Fleet Needs](#the-work-the-fleet-needs)
    - [How a Large Program Organizes the Work](#how-a-large-program-organizes-the-work)
  - [One Robot Loses Communication](#one-robot-loses-communication)
  - [How Three Organizations Divide the Same Work](#how-three-organizations-divide-the-same-work)

## Work, Responsibility, and Roles

> **The work exists because the system needs it. Division of work decides who does it, who owns each decision, and who checks the result. Job titles describe how an organization assigns those responsibilities.**

| Term | Meaning | Banking assistant example |
| --- | --- | --- |
| **Work** | A task or decision needed to design, build, test, or run the system. | Decide how the assistant behaves when a balance lookup times out. |
| **Scope of work** | The parts of the system and outcomes covered by that work. | The backend returns a status, the frontend displays it, and the AI service handles the fee explanation. |
| **Architectural decision** | A choice about how the system is structured or how its parts work together. | Keep approved fee-policy explanations available when the live balance lookup fails. |
| **Responsibility** | Who owns the decision, carries out the work, or checks the evidence. | A system lead owns the response contract, engineers implement it, and the team runs an end-to-end test. |
| **Role** | A bundle of responsibilities assigned to a person or team. | One startup Tech Lead may coordinate the contract and help implement and test it. A larger organization may assign those responsibilities across several teams. |

Start by listing the work and the evidence that it is done. Then assign decision owners, implementers, and reviewers. A small team may combine several roles in one person or bring in a specialist. A larger organization can often fund narrower specialties and run more work in parallel, which creates more interfaces to coordinate. The split also depends on workload, risk, qualifications, and any required independent review.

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

## Architectural Scope, Expertise, and Specialization

Can someone be a Solution Architect, a banking specialist and an AI Architect at the same time? **Yes.** One person might coordinate the bank’s whole solution, understand its fee rules and have the expertise to design the assistant’s retrieval system.

| Dimension | Question | Examples |
| --- | --- | --- |
| Architectural scope | What does the decision affect? | The enterprise, a business solution or one system |
| Technical specialization | Which discipline does the work require? | Software, AI, data, infrastructure, networking or security |
| Breadth of expertise | How widely or deeply does this person advise? | Generalist across the solution, specialist in model serving |
| Industry specialization | Which business rules and practices do they know? | Banking, retail, manufacturing or healthcare |
| Technology specialization | Which product or ecosystem do they know in depth? | Azure, SAP or Databricks |
| Organizational role | Who owns, implements or reviews the decision? | Architect, Tech Lead or engineer |

### Generalist vs. Specialist Solutions Architects

> A **Generalist Solutions Architect** connects decisions across several domains and checks that the whole solution meets the business goal. A **Specialist Solutions Architect (SSA)** brings deeper expertise in a technical discipline, industry, workload or product.
>
> One person can do both. The team divides the work according to complexity, risk, available expertise and resources.

![A generalist coordinates the solution with technical, industry and technology specialists. Each contributes evidence and revisits decisions as the design changes.](assets/architect-generalists-and-specialists.svg)

**When should the generalist involve a specialist?** Ask what uncertainty could change the design. For example, a cloud service might meet the response-time target but lack private connectivity to the bank’s existing systems. A network specialist can test that path before the team commits to a provider. The generalist then weighs the result alongside cost, security and delivery time.

### Architectural Roles and Their Responsibilities

Use the table to assign work. Titles vary across organizations. An enterprise, application or cloud architect may work broadly on one project and advise on a narrow problem in another.

| Role | Work and decisions | Typical deliverable | Banking assistant example |
| --- | --- | --- | --- |
| **Enterprise Architect** | Align the technology portfolio, standards and investment roadmap with business strategy. | Enterprise roadmap and standards | Set a bank-wide policy for reusing identity services. |
| **Business Architect** | Translate strategy into business capabilities, processes and operating responsibilities. | Capability map and customer journey | Decide where self-service ends and a support agent takes over. |
| **Solution Architect** | Select systems to build, buy, reuse or integrate and justify the trade-offs. | Solution architecture document (SAD) | Combine a custom assistant, existing Core Banking and IAM, and purchased CRM. |
| **System Architect / Lead Architect** | Coordinate subsystem boundaries, interfaces, performance and failure behavior. | C4 container and dynamic diagrams | Keep fee explanations available during a balance lookup timeout. |
| **Application / Software Architect** | Design modules, APIs and integration patterns. Mentor engineers on implementation choices. | Component diagrams and API contracts | Specify how the backend signals a missing balance to the chat UI. |
| **Cloud Architect** | Plan cloud adoption, migration, hybrid placement and managed-service costs. | Workload placement and migration plan | Compare hosting inference on premises with using a private cloud endpoint. |
| **Infrastructure Architect** | Size compute, storage and virtualization for peaks and recovery. Include power and cooling for owned equipment. | Capacity and recovery plan | Estimate GPU capacity on payday and test loss of one host. |
| **Network Architect** | Design site and service connectivity, routing, segmentation and failover across LANs, WANs and VPNs. | Network topology and traffic rules | Define the private path from the backend to Core Banking. |
| **Data Architect** | Decide data ownership, models, stores, pipelines, governance and business intelligence (BI) access. | Data model and lineage map | Track which fee schedule was effective on a transaction date. |
| **AI Architect** | Decide which tasks need AI and how to integrate, evaluate and operate them. | AI subsystem design and evaluation plan | Use an account API for the balance and a model to explain policy. |
| **ML Architect** | Design features, training, inference, monitoring and retraining for learned models. | Training and serving pipeline | For a future spending feature, evaluate a transaction classifier before release. |
| **GenAI Architect** | Design language model inference, embeddings, retrieval, tool use and safety checks. | RAG workflow and test cases | Require a source for a generated fee explanation and handle missing evidence. |
| **Security Architect** | Define trust boundaries, IAM, encryption, controls and compliance evidence. | Threat model and access policy | Require an account ownership check before a balance lookup. |
| **Platform Architect** | Provide shared capabilities that teams can use independently. | Self-service deployment and observability templates | Offer a standard service template with traces and model release checks. |
| **DevOps Architect** | Design CI/CD, infrastructure automation, alerts, rollback and recovery exercises. | Release pipeline and recovery runbook | Stop a rollout when fee-answer quality falls and restore the approved release. |
| **Architect Evangelist** | Advise customers and partners, demonstrate a platform and relay adoption feedback. | Reference design, workshop, article or tutorial | Demonstrate a banking integration with synthetic accounts and collect developer feedback. |

**Where responsibilities overlap**

- **Enterprise and business.** The Business Architect maps the capabilities needed to execute strategy. The Enterprise Architect uses that map to coordinate investments and standards across systems.
- **Solution and system.** The Solution Architect decides how the bank’s systems fit together. The System Architect designs how the custom assistant works internally.
- **Cloud and infrastructure.** A Cloud Architect selects hosting and migration options. An Infrastructure Architect checks whether the selected environment has enough capacity and a viable recovery plan. A Cloud Infrastructure Architect may cover both.
- **Infrastructure and network.** One team sizes and places the servers. The other checks how traffic reaches them, including what happens when a link fails. [Networking fundamentals](Networking-Fundamentals-for-System-Design.md)
- **AI, ML and GenAI.** AI architecture covers the whole AI capability. ML work includes training and serving predictive models. Generative AI uses learned models to produce content and adds decisions about context, generated answers and tool use. [AI systems](AI-Systems-Design.md) · [ML systems](ML-Systems-Design.md) · [LLM serving](LLM-Inference-and-Serving.md) · [Agentic systems](Agentic-Systems-Design.md)
- **Platform and DevOps.** Platform work gives teams reusable tools. DevOps work defines how changes reach production safely. A shared pipeline can use Terraform to provision infrastructure and Ansible, Chef or Puppet to configure hosts.

### Industry and Technology Specializations

An **Industry Architect** understands the rules, operating practices and constraints of a sector. A technical specialist can use that knowledge to decide which design options are feasible.

| Industry | Typical decisions |
| --- | --- |
| Banking and finance | Integrate core banking and payments, handle fraud signals and preserve evidence for risk and compliance reviews. |
| Manufacturing | Connect industrial sensors and robotics to production planning and supply-chain systems. |
| Retail | Keep inventory, orders and customer records consistent across point-of-sale terminals, online stores and CRM. |
| Healthcare | Integrate electronic health records, patient management and telemedicine while enforcing privacy and access rules. |

A **technology specialist** checks a particular product against those requirements. One engagement might cover several of these areas.

| Specialization | Examples | Question to resolve |
| --- | --- | --- |
| Cloud platforms | AWS, Microsoft Azure, Google Cloud | Which services meet the placement, connectivity and cost constraints? |
| Data and AI platforms | Databricks, Snowflake | Can existing pipelines preserve access rules and data lineage during migration? |
| Enterprise applications | SAP, Oracle, Microsoft | Which interfaces and upgrade paths does the installed version support? |
| SaaS platforms | Salesforce, ServiceNow | Can the support workflow fit the available APIs, quotas and permissions? |
| Virtualization and infrastructure | VMware | How much spare capacity is available during a host failure or migration? |

### Worked Example: Generalists and Specialists in Banking

Alex asks, “Why was I charged this fee?” The bank changed its fee schedule yesterday. **Which version should the assistant use?** The generalist brings the people who know the fee rules together with those who can prove that the system applies them correctly.

![Business requirements lead to solution and system decisions. Banking and technology specialists advise the design teams in parallel. Their agreed decisions and evidence feed the solution architecture document.](assets/banking-assistant-architecture-decisions.svg)

The arrows show collaboration. The bank can assign several contributions to one person. In this example, the applicable rule depends on the posting date.

| Contributor | Decision for Alex’s question | Deliverable or evidence |
| --- | --- | --- |
| Business Architect and banking specialist | Use the posting date and route disputed fees to support. | Customer journey and worked fee examples approved by the business |
| Solution Architect | Reuse Core Banking for the posted charge, IAM for identity and CRM for escalation. | Solution overview and integration inventory |
| System and Software Architects | Return the verified posting date or an explicit unavailable status. | C4 interaction diagram and API response contract |
| Data Architect | Keep superseded policies with their effective dates and approval history. | [Ingestion and data lineage design](Data-Engineering-for-Solution-Architecture.md) |
| AI and GenAI Architects | Retrieve the applicable approved version and cite it. If the posting date is unknown, explain only the general policy. | Retrieval workflow and evidence checks |
| ML Architect | If a classifier routes fee questions, measure how often it misroutes disputes. | Labeled test cases and a monitoring threshold |
| Security Architect | Verify access to the specific account before retrieving its charge. | [Authorization policy](Identity-and-Access-Management.md) and cross-account denial test |
| Cloud, infrastructure and network specialists | Verify that the selected hosting environment can reach the bank’s private APIs within the latency budget. | Deployment view, network path and peak-load results |
| Platform and DevOps Architects | Test the policy change before release and recover if retrieval returns the wrong version. | Automated release checks and rollback instructions |

**Acceptance test.** Ask about two otherwise identical charges posted on opposite sides of the policy change. Each answer must cite the correct version. Repeat with an unavailable posting date and check that the assistant avoids attributing an unverified reason to Alex’s charge. Record the rule, decision owner and test results in the [SAD traceability matrix](Solution-Architecture-Document.md#document-control-and-traceability).

> **Architectural scope defines what must be designed. Specialization defines the expertise required. Organizational roles define how the work is divided.**
>
> System Design provides the shared technical foundation that enables architects, Tech Leads and engineers to make compatible decisions and build a coherent solution.

## Who Integrates the Subsystems?

In this example the **System Architect leads integration design**. Specialists and Tech Leads agree on interfaces and failure behavior. Engineers integrate the services and bring test results back to the design discussions. The Solution Architect helps resolve changes that affect external systems or the build, buy, or reuse decision. NASA’s systems engineering guidance describes design and integration as iterative work. The banking roles here are an illustrative team model. [NASA System Design Processes](https://www.nasa.gov/reference/4-0-system-design-processes/) · [NASA Product Realization](https://www.nasa.gov/reference/5-0-product-realization/)

![Banking assistant collaboration. The solution builds the AI Assistant, reuses Core Banking, buys CRM, and integrates existing IAM. Six specialist architects connect the System Architect to their corresponding engineering teams. Each green card shows the Tech Lead, developers or engineers, and example tools.](assets/banking-assistant-role-collaboration.svg)

**Platform and infrastructure support the whole assistant.** Platform and MLOps engineers work with AI and data engineers on model releases, evaluation checks, and monitoring. Infrastructure and network engineers work with service teams on connectivity, capacity, and recovery. Security specialists contribute across teams. The System Architect coordinates decisions that affect the whole assistant. The tools are illustrative, and the arrows show how the roles collaborate.

**One decision from product goal to integration test**

1. **Set the goal.** Stakeholders want safer self-service. The Product Owner puts balance lookup and approved fee explanations first. Personalized spending insights are a possible later increment.
2. **Choose the systems.** The Solution Architect proposes building the AI Assistant, reusing Core Banking for account data, buying CRM for support cases, and integrating the bank’s existing IAM for sign-in.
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

<a name="worked-example-a-distributed-inspection-robot-fleet"></a>

## Worked Example: Distributed AI Robotics for Disaster Response

After severe flooding, a military engineering unit operates an **unarmed robot fleet** to help emergency responders assess damage, map hazards, and inspect infrastructure across three geographically separated sites. Operators in a protected command center housed in a **bunker** authorize missions, monitor progress, and review reports. The fleet software schedules work and tracks results. Each robot controls its own movement and applies local safety limits. AI helps flag possible damage for human review. [Human-Supervised Reference Architecture](Distributed-Intelligence-and-Robotics-System-Design.md#human-supervised-reference-architecture)

In this example, an existing **stationary civilian nuclear plant** supplies electricity through ordinary electrical distribution to the command center and its nearby charging hub. The robots carry batteries and charge at their own sites. The plant operating organization owns reactor operations and retains primary responsibility for nuclear safety. The fleet team coordinates its electricity needs at the supply interface. [IAEA Leadership and Management for Safety](https://www.iaea.org/publications/11070/leadership-and-management-for-safety) · [IAEA safety responsibilities](https://nucleus-apps.iaea.org/nss-oui/chunks/overarchingrequirements)

![Disaster-response fleet across three sites. The protected command center exchanges missions and reports with battery-electric robots. The stationary civilian plant supplies the command center and nearby charging hub. Both remote sites use local power.](assets/inspection-robot-fleet-boundaries.svg)

### The Work the Fleet Needs

| Work area | Deliverable or decision | Roles that may own the work |
| --- | --- | --- |
| **Nuclear engineering and plant operations** | Agree on the electricity supply interface with the operator. A program commissioning a new plant also needs qualified teams for reactor design, safety assessment, commissioning, and operation. | Nuclear design organization, nuclear engineers, plant operators, nuclear safety specialists |
| **Mechanical and electronics engineering** | Design the chassis, sensor mounts, power electronics, motor drivers, and onboard computers. **Mechatronics** brings the mechanism, electronics, control, and embedded software together. | Mechanical engineers, electrical and electronics engineers, mechatronics engineers |
| **Control and embedded software** | Define how the robot controls motion, meet timing deadlines, and implement and test the approved response to loss of communication. | Controls engineers, embedded software engineers, robotics safety specialists |
| **AI and data engineering** | Develop and evaluate models that flag possible damage or hazards for review. Manage training data, versioned model releases, and monitoring in the field. | AI and ML engineers, data engineers |
| **Distributed software and infrastructure** | Build the mission scheduler, operator console, telemetry, and service APIs. Manage connectivity, identity, deployment, and monitoring. | Software engineers, Tech Leads, network, platform, and security specialists |
| **Integration, verification, and field operations** | Agree on interfaces and acceptance criteria, record test evidence, train operators, and maintain the robots. | Systems engineers, integration and test teams, independent reviewers, fleet operators, field technicians |

The fleet reuses an existing plant supply. The power integration team agrees on the electrical interface and plans for interruptions.

#### How a Large Program Organizes the Work

Strategic Management sets goals and funds the program. The Enterprise Architect connects those goals to the organization’s longer-term plans. The Fleet Product Lead prioritizes disaster-response missions, the Solution Architect decides which systems to build, buy, reuse, or integrate, and the System Architect coordinates how the parts work together. The team assignments show one way a large program can divide that work.

![Vertical disaster-response program diagram. Strategic Management and Enterprise Architecture lead into product and solution decisions. The System Architect coordinates six specialist teams. The R&D Center collaborates with engineering and lists onboard compact reactors for civilian research vessels as a separate research topic. The civilian plant operator owns plant operations. The fleet’s mission is to survey three damaged sites and verify each report.](assets/inspection-robot-fleet-program-roles.svg)

The **R&D Center** helps teams investigate open questions. For example, researchers can test how poor lighting affects damage detection and share their findings with the AI and robotics teams. Engineers use those findings to refine the fleet and verify the changes in field tests. A separate civilian research topic could examine the feasibility of onboard compact reactors for research vessels.

### One Robot Loses Communication

The fleet’s mission is to **survey three damaged sites and verify each report before responders act on it**. Suppose the robot at Site B loses communication during its survey.

1. **Fleet software and operators.** The console marks Site B’s last update as stale and its survey outcome as unconfirmed. Teams at Sites A and C continue reviewing their own reports.
2. **Controls and embedded software.** The robot executes its validated local response for that task and operating area.
3. **Integration and field operations.** When communication returns, the team checks the robot’s records against available site evidence. Responders receive the report once the findings are verified. If evidence is missing, the operator requests a follow-up survey.

The system integration lead brings the teams together to define and test this scenario. It spans the network, the operator interface, and a physical device. [Warehouse robot communication-loss example](Distributed-Intelligence-and-Robotics-System-Design.md#failure-example-a-warehouse-robot-loses-communication) · [NIST Standard Test Methods for Response Robots](https://www.nist.gov/el/intelligent-systems-division-73500/standard-test-methods-response-robots)

### How Three Organizations Divide the Same Work

These are three ways to deliver the fleet. The work rows stay the same so you can see which responsibilities move as teams specialize.

| Work | Startup or pilot team | Midsize integrator | Large enterprise program |
| --- | --- | --- | --- |
| **Nuclear power and plant operations** | Site operator supplies power and owns plant work. Pilot lead coordinates the supply interface. | Site operator owns plant work. An integration lead and electrical specialist coordinate supply and charging. | A utility or licensed operating organization owns plant operations. A dedicated power integration team manages the fleet’s electrical interfaces. |
| **Mechanical and electronics** | A mechatronics generalist integrates a purchased robot base and sensors, with supplier support. | A hardware team divides mechanical and electronics work. | Dedicated mechanical, electronics, and manufacturing teams work with qualified suppliers. |
| **Control and embedded software** | A robotics Tech Lead or embedded generalist integrates controls with specialist review as needed. | Controls and firmware engineers work as a team. | Separate control and embedded teams work with robotics safety specialists. |
| **AI and data** | A generalist prepares and evaluates a model for the pilot. | AI and data engineers maintain damage assessment models and data pipelines. | Dedicated perception, data engineering, evaluation, and model operations teams share the work. |
| **Fleet software and infrastructure** | A software generalist builds the console and fleet service. The Tech Lead coordinates deployment and access. | A fleet software team owns the console and backend, supported by platform and security specialists. | Dedicated application, fleet platform, network, and security teams coordinate shared interfaces. |
| **Integration, verification, and operations** | The Tech Lead coordinates pilot tests. Site operators and partners handle field work and specialist or independent reviews as applicable. | A systems lead coordinates integration. Test and field teams verify and operate the fleet with the customer. | Systems engineering, integration and test, safety assurance, and field operations have dedicated teams, with independent review where required. |

![Division of work for the same robot fleet. A startup groups work with generalists and partners, a midsize integrator forms specialist teams, and an enterprise uses dedicated teams. Plant operations and required reviews remain explicit in every arrangement.](assets/inspection-robot-fleet-division-of-work.svg)

> **Start with the work the system needs. Then assign who decides, who builds, who verifies, and who operates it.** A larger organization can divide the work more finely and must still bring the parts together into one working system.
