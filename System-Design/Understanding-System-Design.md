# Understanding System Design

> **System Design primarily focuses on designing a system, its subsystems, and components.** It covers both High-Level Design (HLD) and Low-Level Design (LLD), including software, AI, data, infrastructure, networking, and security.
>
> Its principles also apply at solution and enterprise levels, but those have broader, specialized disciplines.
>
> <u>**Mental model:**</u> System Design is the ***discipline***; System Architecture is one of its ***principal outcomes***. System architecture defines the overall structure, interactions, and behavior of a system. System design is the *discipline* used to design that system, its subsystems, and components through HLD and LLD.

[See the mental model in practice](#worked-example-ai-powered-banking-assistant)

## Table of Contents

- [Overview](#overview)
  - [Worked Example: AI-Powered Banking Assistant](#worked-example-ai-powered-banking-assistant)
    - [C4 Views of the AI Banking Assistant](#c4-views-of-the-ai-banking-assistant)
- [System Design at Different Scales](#system-design-at-different-scales)
  - [General vs. Distributed System Design](#general-vs-distributed-system-design)
  - [Small Applications vs. Large Systems](#small-applications-vs-large-systems)
  - [Single-Server Application Design Checklist](#single-server-application-design-checklist)
  - [What a Small Single-Server App Usually Does Not Need](#what-a-small-single-server-app-usually-does-not-need)
  - [What the Broader System Design Study Adds](#what-the-broader-system-design-study-adds)
- [System Design in Cloud and On-Premises Environments](#system-design-in-cloud-and-on-premises-environments)
  - [Does the Cloud Solve Distributed-System Design?](#does-the-cloud-solve-distributed-system-design)
  - [Who Manages What?](#who-manages-what)
  - [Are Rented Servers Already Connected?](#are-rented-servers-already-connected)
  - [Who Chooses Capacity and Server Counts?](#who-chooses-capacity-and-server-counts)
  - [Worked Example: An Online Store on AWS](#worked-example-an-online-store-on-aws)
  - [Comparable Building Blocks Across Providers](#comparable-building-blocks-across-providers)
  - [Can the Whole Architecture Be Deployed Together?](#can-the-whole-architecture-be-deployed-together)
  - [Terraform, Vault, and Consul in One System](#terraform-vault-and-consul-in-one-system)
- [Core Terminology](#core-terminology)
- [Functional and Non-Functional Requirements](#functional-and-non-functional-requirements)
- [Design Process](#design-process)
- [High-Level System Design](#high-level-system-design)
  - [Data Flow](#data-flow)
  - [Scalability](#scalability)
  - [Fault Tolerance](#fault-tolerance)
- [Low-Level System Design](#low-level-system-design)
  - [Algorithms](#algorithms)
  - [Data Structures](#data-structures)
  - [API Design](#api-design)
  - [Code Optimization](#code-optimization)
- [Design Challenges and Trade-Offs](#design-challenges-and-trade-offs)
  - [Common Challenges](#common-challenges)
  - [Evaluating Trade-Offs](#evaluating-trade-offs)
- [Key Takeaway](#key-takeaway)
- [System Design vs. Software Architecture](#system-design-vs-software-architecture)
- [System Design and Related Engineering Disciplines](#system-design-and-related-engineering-disciplines)
  - [Responsibilities and Overlap](#responsibilities-and-overlap)
  - [System Design vs. Network Engineering](#system-design-vs-network-engineering)
  - [Example: Scaling an E-Commerce Platform](#example-scaling-an-e-commerce-platform)
- [System Design vs. Solution Architecture](#system-design-vs-solution-architecture)
  - [Example: E-commerce platform](#example-e-commerce-platform)
  - [Key takeaway](#key-takeaway-1)
- [Architecture Scope and Overlap](#architecture-scope-and-overlap)
  - [1. Abstraction levels of architecture](#1-abstraction-levels-of-architecture)
  - [Where the Course Topics Fit](#where-the-course-topics-fit)
  - [System Architecture](#system-architecture)
  - [Software Architecture](#software-architecture)
  - [AI Architecture](#ai-architecture)
  - [Worked Example: An Online Store's Support Assistant](#worked-example-an-online-stores-support-assistant)
    - [C4 Views of the Order 481 Example](#c4-views-of-the-order-481-example)
    - [Course Concepts in the Same Request](#course-concepts-in-the-same-request)
  - [2. Recommended learning progression](#2-recommended-learning-progression)
- [AI Architect Knowledge Map](#ai-architect-knowledge-map)
  - [Complete Knowledge Map](#complete-knowledge-map)
  - [Required Depth of Knowledge](#required-depth-of-knowledge)
  - [Recommended Learning Order](#recommended-learning-order)
  - [AI Architect's Defining Capability](#ai-architects-defining-capability)
- [From Design to Production](#from-design-to-production)
  - [Production Readiness](#production-readiness)
  - [Safe Releases and GitOps](#safe-releases-and-gitops)
  - [Error Budgets and Incident Learning](#error-budgets-and-incident-learning)
  - [Cost per Successful Order](#cost-per-successful-order)
  - [Evolving the Design](#evolving-the-design)
  - [Lessons from Production Case Studies](#lessons-from-production-case-studies)
- [References](#references)

## Overview

**System design** turns requirements into a practical blueprint for building and operating software. It defines the system's structure, components, responsibilities, interfaces, data flow, and interactions.

Design connects user needs with technical decisions. For an online store, this includes how customers search, how orders are saved, what happens when payment is unavailable, and how the service handles a traffic spike.

The goal is to meet today's requirements while making future changes manageable. Good design anticipates bottlenecks and failures, supports expected growth, and balances infrastructure cost with the team's ability to build and operate the system.

> Start with the required behavior and operating conditions. These determine which architecture and mechanisms are useful.

### Worked Example: AI-Powered Banking Assistant

A customer asks, **“What’s my balance, and why was I charged this fee?”** Follow that request from the bank’s strategy through the business solution to the custom assistant and its design decisions.

**1. Enterprise Architecture**

The bank prioritizes digital self-service and sets shared rules for customer identity and account-data access across all channels. Those decisions guide the assistant and other projects. The bank can use **TOGAF** to organize this work and plan how to move from its current architecture to its target. [The Open Group’s TOGAF guidance](https://help.opengroup.org/hc/en-us/articles/32115987894930-How-the-ArchiMate-Language-and-the-TOGAF-Standard-Complement-Each-Other)

![Enterprise architecture for the bank. The bank-wide goal of secure digital self-service guides four TOGAF domains: Business, Data, Application, and Technology. The Architecture Development Method helps the bank assess its current architecture, define its target, and plan and govern the transition.](assets/banking-assistant-enterprise-architecture.svg)

**2. Solution Architecture**

The bank builds the **AI Assistant System** and connects it to three other systems. The existing **Core Banking System** owns balances and transactions. The purchased **Customer Relationship Management (CRM) System** manages support cases. The existing **Identity Management System** signs customers in.

![AI-powered banking solution with four systems. The custom-developed AI Assistant is highlighted alongside the existing Core Banking System, purchased CRM System, and existing Identity Management System.](assets/banking-assistant-solution-architecture.svg)

High-level design (HLD) defines which systems are involved, what each is responsible for, and how they connect.

> A C4 **System Landscape** is a good fit for solution architecture when several systems work together. It maps the people and systems across a chosen scope, such as a business area, department, or enterprise. A C4 **System Context** diagram focuses on one system and shows the people and systems it directly interacts with. Both views can support HLD. [C4 System Landscape](https://c4model.com/diagrams/system-landscape) · [C4 System Context](https://c4model.com/diagrams/system-context)

**C4 System Landscape for digital banking.** In this example, customers can use the new AI Assistant or the existing Internet Banking channel. Both use the bank’s Core Banking and Identity Management systems. The assistant opens support cases in CRM, where support staff manage them.

![C4 System Landscape for the bank’s digital banking area. Customers use the AI Banking Assistant and Internet Banking. Both channels use Core Banking and Identity Management. The assistant opens cases in CRM, and support staff manage those cases.](assets/banking-assistant-c4-landscape.svg)

Follow the assistant from [System Context to containers and components](#c4-views-of-the-ai-banking-assistant).

**C4 System Landscape reference.** In Simon Brown’s fictional Big Bank, customers use ATMs and Internet Banking. Both connect to Core Banking, and Internet Banking also relies on an email service outside the bank’s boundary.

[![C4 System Landscape for Big Bank showing customers, bank staff, ATMs, Internet Banking, Core Banking, and an external email service connected by labeled arrows. Select the image to see it at full size.](assets/c4-big-bank-system-landscape.png)](assets/c4-big-bank-system-landscape.png)

*C4 System Landscape for the fictional Big Bank. Simon Brown.* [Original diagram](https://c4model.com/images/examples/SystemLandscape.png) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

**3. System Architecture — Custom-developed AI Assistant**

The signed-in customer asks the question in the frontend. The gateway routes it to the backend, which checks account access and fetches the live balance and fee details from core banking. The backend passes the fee details to the AI subsystem, which retrieves approved policy and uses it to explain the fee. That approach is called **retrieval-augmented generation (RAG)**. If the customer needs a specialist, the backend opens a support case in the CRM.

![Custom AI assistant with a React frontend and gateway, replicated backend and AI subsystems, and a data subsystem. Infrastructure and networking support these parts, alongside shared security, observability, DevOps, and MLOps practices.](assets/banking-assistant-system-architecture.svg)

The arrows show how the layers interact. Infrastructure and networking support several subsystems, and cross-cutting work such as security applies across them.

#### C4 Views of the AI Banking Assistant

Follow the same balance-and-fee question as each view zooms in. Blue boxes mark the system or its parts in focus. Gray boxes show supporting software outside the view’s boundary, and teal marks the customer.

**System Context.** Start with one box for the assistant. The customer signs in through Identity Management. The assistant reads live account data from Core Banking and sends support cases to CRM. [C4 System Context](https://c4model.com/diagrams/system-context)

![C4 System Context showing the banking customer asking the AI Banking Assistant about a balance and fee. The customer signs in through Identity Management. The assistant reads from Core Banking and sends support cases to CRM.](assets/banking-assistant-c4-context.svg)

**Container.** Open the assistant box to see its applications and data store. The web app sends the question to the Backend API. The API reads the live balance and fee details and asks the AI Service to explain the fee using policy from the index. [C4 Container](https://c4model.com/diagrams/container)

![C4 Container view showing a React web app, Backend API, AI Service, and approved-policy index inside the AI Banking Assistant. The web app uses Identity Management, the Backend API connects to Core Banking and CRM, and the AI Service retrieves policy from the index.](assets/banking-assistant-c4-container.svg)

**Component — Backend API.** The request handler checks the customer’s identity and access to the requested account before calling the Core Banking adapter. It sends the fee details to the AI Service through a client, and uses the CRM adapter if the customer needs a support handoff. [C4 Component](https://c4model.com/diagrams/component)

![C4 Component view of the Backend API showing the request handler, identity and account-access check, Core Banking adapter, AI Service client, and CRM adapter. Account access is checked before the balance and fee lookup.](assets/banking-assistant-c4-component.svg)

**Component — AI Service.** The handler receives the question and fee details from the Backend API. The retriever looks up approved policy by fee type and the date the fee was charged. The generator gives those passages and fee details to a large language model (LLM). The citation check matches the draft’s references against the retrieved passages. If supporting policy is missing or the check fails, the service tells the Backend API it cannot verify an explanation.

![C4 Component view of the AI Service. The Backend API requests a fee explanation. Inside the AI Service, a handler calls a policy retriever, an explanation generator, and a citation check. The retriever reads the approved-policy index, and the generator invokes an LLM endpoint.](assets/banking-assistant-c4-ai-service-component.svg)

> **C4 recall.** Landscape shows the systems across a chosen area. Context shows one system and its surroundings. A container is an application or data store inside that system. A component is a part inside one container.

**4. System Design Considerations**

| Area | High-Level Design (HLD) | Low-Level Design (LLD) |
| --- | --- | --- |
| **Overall system** | Keep policy questions available when core banking is down. | Return a clear “balance unavailable” result if the lookup times out. |
| **Frontend** | Use one chat interface for questions and support handoff. | Define the loading, answer, and error states of a chat message. |
| **Backend** | Make the backend responsible for the balance lookup. | Specify the balance API request, response, and timeout behavior. |
| **AI** | Use RAG to answer fee questions from approved policy. | Retrieve policy passages filtered by fee type and effective date. |
| **Data** | Use a separate search index for approved policy documents. | Store the fee type and effective date with each indexed passage. |
| **Networking** | Route application traffic through a public gateway to private services. | Define which gateway routes reach the backend and which ports they use. |
| **Infrastructure** | Scale backend and AI replicas independently. | Configure a separate autoscaling rule for each deployment. |
| **Security** | Require a signed-in customer and enforce account access in the backend. | Check that the authenticated customer can access the requested account before the lookup. |

**Final mental model:**

- **Enterprise architecture** sets the direction and shared rules for the whole bank. [Architecture Scope and Overlap](#architecture-scope-and-overlap)
- **Solution architecture** chooses the systems that solve the business problem together.
- **System architecture** describes the custom assistant as a whole and how its parts work together.
- **System design** is the discipline used to make those decisions at high and low levels of detail.
- **Engineering** implements, tests, deploys, and operates the system.

> **System design knowledge is the technical foundation that connects all these architectural and engineering disciplines.**

See [who makes these decisions and integrates the banking assistant](Architecture-Roles-and-Technical-Leadership.md#who-integrates-the-subsystems) for the roles behind this example.

## System Design at Different Scales

### General vs. Distributed System Design

**System design applies to applications of any size.** It defines components, interfaces, data storage, security, performance, and failure handling.

**Distributed system design** adds concerns that arise when components communicate across machines: replication, distributed coordination, network partitions, sharding, and distributed messaging.

> **System design includes distributed system design—not the other way around.** These notes emphasize distributed systems, but many foundations also apply to single-server applications.

### Small Applications vs. Large Systems

| Aspect | Small, single-server application | Larger or distributed system |
| --- | --- | --- |
| **Architecture** | A simple monolith may be sufficient. | May need multiple instances and distributed infrastructure; microservices are not mandatory. |
| **Main considerations** | Correctness, maintainability, security, data integrity, performance, and recovery. | The same concerns, plus greater capacity, coordination, and failure-management demands. |
| **Design approach** | Use the simplest structure that satisfies requirements. | Add mechanisms where workload, reliability targets, or other constraints justify them. |

> **Complexity follows requirements, not merely application size.** A small application can have strict security or recovery requirements; a monolith can also scale substantially.

### Single-Server Application Design Checklist

| Consideration | What to decide |
| --- | --- |
| **Requirements** | Features, workload, performance, security, and recovery expectations. |
| **Architecture and modules** | Responsibilities, boundaries, and data flow. |
| **Interfaces and APIs** | Inputs, outputs, validation, and errors—where interfaces are needed. |
| **Data storage** | Models, schemas, indexes, transactions, and persistence—if data is stored. |
| **Algorithms and data structures** | Suitable processing and storage approaches. |
| **Concurrency** | Safe handling of simultaneous operations and shared state. |
| **Security** | Access controls where needed, input validation, secrets, and data protection. |
| **Failures and recovery** | Error handling, crash recovery, and protection against corrupted or lost data. |
| **Performance** | CPU, memory, I/O, and response-time requirements. |
| **Deployment** | Runtime, dependencies, configuration, and updates. |
| **Observability** | Useful logs, error reporting, and health monitoring. |
| **Backups** | Backup and restore procedures for persistent data. |
| **Testing and maintainability** | Automated checks and manageable future changes. |

> A single server still needs **concurrency control, data consistency, durability, and crash recovery**. Network failures also matter when it communicates with clients or external services. It does not automatically need distributed consensus, sharding, or a message broker.
>
> **These are design considerations—not a requirement to introduce a separate technology for every concern.**

### What a Small Single-Server App Usually Does Not Need

> **“Usually unnecessary” does not mean “never useful.”** Add these mechanisms only when a concrete requirement justifies them.

| Mechanism | Why it is usually unnecessary initially |
| --- | --- |
| **Distributed consensus: Paxos, Raft, BFT** | No replicated decision-making group needs agreement. Local transactions and concurrency control still matter. |
| **Database sharding** | One database can handle the expected data and workload. Internal table partitioning is a separate option. |
| **Multi-server replication and automatic failover** | Not necessary if downtime during server recovery is acceptable. Backups remain important. |
| **Load balancing across application replicas** | There is only one application instance to select. A reverse proxy can still help with HTTPS and routing. |
| **Distributed caching** | No shared cache across servers is required; ordinary caching may still help. |
| **Microservices and service meshes** | Modules within one application can provide sufficient separation without inter-service networking. |
| **Kafka/RabbitMQ infrastructure** | Not required merely because the application exists. Durable asynchronous work or integrations may justify a broker even at small scale. |
| **Multi-region routing and replication** | Not required unless geographic performance, recovery, or other requirements demand them. |

**Example:** A small inventory app might use one application and one database, with authentication, transactions, logging, and tested backups. It need not introduce service discovery, distributed consensus, or sharding.

### What the Broader System Design Study Adds

The existing checklist provides the foundations. Broader study teaches additional techniques and **when their benefits justify their costs**:

| Area | Topics studied |
| --- | --- |
| **Connectivity and request routing** | DNS, reverse proxies, load balancers, gateways, CDNs |
| **Scaling and capacity** | Vertical/horizontal scaling, autoscaling, bottlenecks, backpressure |
| **Distributed data** | Replication, partitioning, sharding, consistency, distributed caches |
| **Coordination and limitations** | CAP, PACELC, FLP, Paxos, Raft, Zab, Byzantine agreement |
| **Asynchronous communication** | Queues, pub/sub, event-driven workflows, ordering, delivery guarantees |
| **Efficient distribution and summaries** | Consistent hashing, Bloom filters, Count-Min Sketch, HyperLogLog |
| **Production operation** | Security, metrics, observability, fault tolerance, recovery, deployment |
| **Architectural choices** | Monoliths, microservices, integration patterns, cost and complexity trade-offs |

> **A course teaches a toolbox—not a deployment checklist.** Learn the techniques so you can choose appropriately, not so every application uses all of them.
>
> **Monolith describes application structure; single-server describes deployment.** A monolith can run across multiple servers and require distributed-system techniques.

## System Design in Cloud and On-Premises Environments

### Does the Cloud Solve Distributed-System Design?

> **Cloud services can implement and operate mechanisms for you. You, as the system architect, design the system and decide which mechanisms you need and how your application uses them.**

AWS, Azure, and Google Cloud offer building blocks, service tiers, and deployment templates. You can combine them into one application, but there is no universal package that automatically satisfies every workload, security rule, and failure requirement.

| Approach | Provider or platform responsibility | Your team's responsibility |
| --- | --- | --- |
| **On-premises** | Depends on purchased hardware, software, and support | Usually more infrastructure operation, plus architecture and application correctness |
| **IaaS—Infrastructure as a Service** | Physical infrastructure, virtualization, and cloud networking capabilities | Virtual machines (VMs), guest operating systems, applications, and selected networking/data components |
| **PaaS—Platform as a Service / managed services** | More of the selected runtime, database, cache, or other service | Service choices, supported configuration, integration, data, permissions, and application behavior |

**Serverless** is a managed approach that hides more server provisioning and often automates scaling. Servers still exist, and limits, configuration, failures, and cost still matter. These labels overlap; one application can mix VMs, managed databases, and serverless components.

On-premises teams can also buy supported platforms or managed operations. They need not write a database, load balancer, or consensus algorithm from scratch. The important distinction is **which responsibilities the selected service actually takes on**. [AWS shared responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/), [Azure shared responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility)

### Who Manages What?

For selected **managed services**, the boundary commonly looks like this:

| Concern | What a provider may operate | What your team still decides |
| --- | --- | --- |
| **Load balancing / reverse proxying** | The managed request-distribution service | Listeners, targets, routing rules, health checks, and application timeouts |
| **Autoscaling** | Instance creation/removal or service-capacity adjustment | Signals, minimum/maximum capacity, startup readiness, and safe scale-in |
| **Replication and failover** | Supported copy, detection, and promotion mechanisms | Availability configuration, reconnects, retries, and acceptable loss/downtime |
| **Sharding** | Physical distribution in services that provide it | Access patterns, partition keys, hot-key behavior, and service limits |
| **Consensus** | Agreement protocols inside some managed services | Choose suitable guarantees; handle operations spanning separate services |
| **Consistency** | The selected service's documented read/write behavior | Required freshness and correctness across the whole application |
| **Caching** | Cache infrastructure and supported replication/scaling | Keys, TTL, invalidation, acceptable staleness, and safe fallback |
| **Monitoring** | Metric collection and monitoring infrastructure | Useful signals, alerts, investigation, and incident response |
| **Security** | Protection of provider-operated layers | Identities, access rules, data handling, and application authorization |
| **Recovery** | Supported backup/restore capabilities | Retention, recovery objectives, restoration tests, and application recovery |

**Managed does not mean every feature is enabled or supported in every tier.** Replication does not replace backups. Infrastructure availability does not prove correct application results. For example, a managed queue can deliver a message again; a consumer may need idempotent processing so a retry does not create a second order.

### Are Rented Servers Already Connected?

The provider supplies the physical network and virtual-network capabilities. Your team defines the permitted communication paths, directly or through a platform/template:

1. Select a virtual network and appropriate subnets.
2. Place resources and configure routes and endpoints.
3. Allow required traffic through security/firewall rules.
4. Configure service addresses, listeners, credentials, and application connections.

**VPC = Virtual Private Cloud**; Azure uses **VNet—Virtual Network**. A VPC is not a VPN—Virtual Private Network. Being in one virtual network does not automatically permit every connection or configure applications to use each other. [Amazon VPC overview](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html)

You normally do not connect cables or configure physical switches. Some platforms create default networking, but those defaults still need review. Reachability also does not establish TLS, authentication, or permission to read a customer's order.

Continue with [networking fundamentals](Networking-Fundamentals-for-System-Design.md#overview-and-networking-mental-model), [firewalls](Networking-Fundamentals-for-System-Design.md#firewalls), and [application authorization](Identity-and-Access-Management.md#authorization-in-practice).

### Who Chooses Capacity and Server Counts?

**For VMs, you can choose a fixed instance count or configure an autoscaling group.** For example:

| Setting | Illustrative value | Meaning |
| --- | --- | --- |
| **Minimum** | 3 | Lower bound for normal scaling-policy decisions |
| **Desired** | 3 initially | Target instance count the group attempts to maintain |
| **Maximum** | 10 | Upper bound for normal scaling-policy decisions |

A configured policy can change desired capacity within these bounds. Launching instances, starting the application, and passing health checks take time. Quotas or unavailable capacity can prevent the target from being reached. Three to ten is an example, not a sizing recommendation. [EC2 Auto Scaling limits](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-capacity-limits.html)

For managed databases/caches, you may choose node sizes, replicas, throughput, memory, or a service tier. Serverless options may hide node counts. **Application instances, database/cache nodes, and the provider's physical servers are different counts.**

Adding application instances does not automatically scale the database, remove a hot key, or make local session state shared. Size each dependency and keep enough capacity for the failures you intend to tolerate.

### Worked Example: An Online Store on AWS

This logical snapshot shows three application instances. It is not a complete network configuration or a count of every underlying server.

```mermaid
flowchart TB
    U["Internet users"]
    subgraph VPC["AWS VPC - Virtual Private Cloud"]
        subgraph PUBLIC["Public subnets across two Availability Zones"]
            LB["Application Load Balancer<br/>AWS operates the service"]
        end
        subgraph ASG["Private app subnets - Auto Scaling group<br/>Minimum 3, initially desired 3, maximum 10"]
            A1["EC2 app 1"]
            A2["EC2 app 2"]
            A3["EC2 app 3"]
        end
        subgraph DATA["Private data resources"]
            CACHE["ElastiCache<br/>Selected managed cache"]
            DB["RDS for PostgreSQL<br/>Selected Multi-AZ deployment"]
        end
        LB --> A1
        LB --> A2
        LB --> A3
        ASG -->|Cache reads and fills| CACHE
        ASG -->|Source reads and writes| DB
    end
    U -->|HTTPS| LB
```

The application instances are placed across at least two **Availability Zones (AZs)**. An AZ is a provider-defined failure-isolation location, not necessarily exactly one data centre. Subnet, gateway, security, and replication details are summarized rather than drawn individually.

Follow one request:

1. The load balancer selects an eligible application instance; it does not broadcast the request to all three.
2. The application checks the cache for reusable catalog data.
3. On a miss, **the application reads PostgreSQL**, then fills the cache. ElastiCache does not automatically fetch the database record.
4. Business writes use the database and the required invalidation/correctness rules.

AWS operates the selected managed services. Your team configures their integration and handles timeouts, retries, access checks, and partial failures. The application VMs still require guest-OS and application management.

**RDS Multi-AZ behavior depends on deployment type.** A Multi-AZ DB instance's single standby supports failover but does not serve reads; Multi-AZ DB clusters have different read-serving capabilities. Application reconnect/retry behavior remains necessary. [RDS Multi-AZ documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

The three application VMs are not the total system server count: managed services have their own infrastructure. Adding app instances does not resize those services automatically.

See [load balancing and autoscaling](Distributed-Systems-Building-Blocks.md#autoscaling-with-load-balancing), [cache-aside](Distributed-Cache.md#cache-aside-read-flow), and [managed cloud caches](Distributed-Cache.md#managed-cloud-caches).

### Comparable Building Blocks Across Providers

These are examples of **similar roles**, not identical features or interchangeable configurations.

| Role | AWS | Microsoft Azure | Google Cloud |
| --- | --- | --- | --- |
| **Virtual machines** | Amazon EC2 | Azure Virtual Machines | Compute Engine |
| **Virtual networking** | Amazon VPC | [Azure Virtual Network](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) | [VPC](https://docs.cloud.google.com/vpc/docs/vpc) |
| **Autoscaling VM groups** | EC2 Auto Scaling | Virtual Machine Scale Sets | Managed Instance Groups with autoscaling |
| **Load balancing** | Elastic Load Balancing, including Application Load Balancer | [Load Balancer](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-overview) (L4); [Application Gateway](https://learn.microsoft.com/en-us/azure/application-gateway/overview) (L7) | [Cloud Load Balancing](https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview) |
| **Managed PostgreSQL** | Amazon RDS for PostgreSQL | Azure Database for PostgreSQL | Cloud SQL for PostgreSQL |
| **Managed caching** | Amazon ElastiCache | Azure Managed Redis | Memorystore |

Layer 4 (L4) and Layer 7 (L7) capabilities differ; see the [existing comparison](Distributed-Systems-Building-Blocks.md#layer-4-vs-layer-7). Scaling, availability, networking, and engine support depend on the selected product and configuration. Cloud product names are a map to investigate, not a substitute for requirements.

### Can the Whole Architecture Be Deployed Together?

**Infrastructure as Code (IaC)** describes resources and their configuration in versioned files. Tools such as [Terraform](https://developer.hashicorp.com/terraform/intro), [AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html), and [Azure Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) can provision related resources from one coordinated definition.

Your team can use its own definitions or a reviewed template. Automation creates the declared resources and handles supported dependencies; it does not decide the right architecture or prove the application's correctness. Separately configured services continue handling scaling, routing, and other ongoing mechanisms.

> **The provider operates the services you select. Your team designs their configuration, integration, and application behavior.**

### Terraform, Vault, and Consul in One System

In the food-delivery app, Order Service calls Payment Service, which records payment data in PostgreSQL. Three tools can help with different parts of that design.

| Tool | Question it answers | Order → Payment example |
| --- | --- | --- |
| **Terraform** | What infrastructure should exist? | Define network, compute, and database resources in code. Review what Terraform proposes to create, change, or delete before applying the plan. [Terraform plan](https://developer.hashicorp.com/terraform/cli/commands/plan) |
| **Vault** | How does a workload obtain credentials? | Payment authenticates to Vault and receives leased database credentials through a configured integration. It uses those credentials to connect directly to PostgreSQL. [Vault database secrets engine](https://developer.hashicorp.com/vault/docs/secrets/databases) |
| **Consul** | How do services find each other and control connections? | Order discovers Payment. In the configured mesh, the proxies use mutual TLS (mTLS), and a Consul intention controls whether Order may connect to Payment. [Consul intentions](https://developer.hashicorp.com/consul/docs/secure-mesh/intention) |

```mermaid
flowchart LR
    subgraph SETUP["Provisioning"]
        direction TB
        TF["Terraform"] -.->|Provisions| INFRA["Network, compute,<br/>and database resources"]
    end
    subgraph RUN["Runtime"]
        direction TB
        ORDER["Order Service"] --> OP["Order proxy"]
        OP -->|mTLS| PP["Payment proxy"]
        PP --> PAY["Payment Service"]
        PAY -->|Uses credentials| DB["PostgreSQL"]
        CONSUL["Consul"] -.->|Discovery| OP
        CONSUL -.->|Intentions| PP
        VAULT["Vault"] -.->|Issues leased credentials| PAY
    end
    SETUP ~~~ RUN
```

Solid arrows carry application traffic. Dotted arrows show provisioning, mesh configuration, or credential issuance. For more detail, see the [Vault credential walkthrough](Identity-and-Access-Management.md#example-vault-supplies-database-credentials) and the [Consul Order → Payment walkthrough](Distributed-Systems-Building-Blocks.md#example-order-service-calls-payment-service).

> **Terraform provisions resources. Vault issues credentials. Consul helps services find and connect to each other.**

**Other HashiCorp tools**

| Tool | Role to remember |
| --- | --- |
| **Nomad** | Schedules and runs workloads, including containers and supported non-container jobs. [Nomad](https://developer.hashicorp.com/nomad/docs/what-is-nomad) |
| **Boundary** | Gives authorized users access to private targets such as servers and databases. [Boundary](https://developer.hashicorp.com/boundary/docs/what-is-boundary) |
| **Packer** | Builds repeatable machine images for platforms such as AWS or VMware. [Packer](https://developer.hashicorp.com/packer/docs/intro) |
| **HCP Waypoint** | Gives developers self-service templates and workflows defined by the platform team. [HCP Waypoint](https://developer.hashicorp.com/hcp/docs/waypoint) |
| **Sentinel** | Expresses and evaluates policies as code in supported workflows. [Sentinel](https://developer.hashicorp.com/sentinel/docs) |
| **Vagrant** | Creates reproducible local development environments. [Vagrant](https://developer.hashicorp.com/vagrant/intro) |

## Core Terminology

| Term | Plain meaning | Example |
| --- | --- | --- |
| **Latency** | How long one operation takes | Time from submitting a search to receiving results |
| **Throughput** | How much work completes per unit of time | Orders processed per second |
| **Availability** | Whether users can access a usable service when needed | The proportion of checkout requests served successfully within an agreed deadline |
| **Scalability** | Ability to handle more work while meeting performance targets | Adding instances as traffic grows |
| **Consistency** | How and when copies of data agree, and what users can read after updates | Whether a profile read can still show the old name after an update |
| **Reliability** | Ability to perform the intended function correctly over time | Orders are recorded correctly despite component failures |
| **Resilience** | Ability to withstand disruption and recover | Restoring service after a region becomes unavailable |
| **Fault tolerance** | Ability to keep providing service when components fail | Remaining instances serve requests after one crashes |
| **Reverse proxy** | Receives client requests and forwards them to a backend service, often using routing rules | Sending `/api` requests to the API service |
| **Load balancing** | Distributes requests among eligible instances of a backend service | Sending requests to healthy application instances |
| **Caching** | Reusing a stored result to avoid repeating expensive work | Serving a product description from memory |
| **Partitioning** | Splitting a table into smaller parts, commonly **within one database** | Separating orders into monthly partitions |
| **Sharding** | Splitting a dataset into row-based partitions (shards), typically distributed **across storage nodes (database instances or machines)** using a partition key | Assigning customer records to shards by customer ID |
| **Microservices** | Organizing an application into independently deployable services | Separate order, inventory, and notification services |

Latency and throughput measure different things: a system can process many requests per second while individual requests still take a long time. Likewise, a reachable service can return incorrect results, so availability alone does not establish reliability.

See [Distributed System Attributes](Distributed-System-Attributes.md) for deeper explanations, and [Load Balancing and Traffic Distribution](Distributed-Systems-Building-Blocks.md#load-balancers) for routing and backend selection.

## Functional and Non-Functional Requirements

**Functional requirements** describe what the system must do. **Non-functional requirements (NFRs)** describe the quality and operating conditions it must satisfy.

| Aspect | Functional requirements | Non-functional requirements |
| --- | --- | --- |
| Main question | What behavior must the system support? | Under what conditions, and how well must it work? |
| E-commerce examples | Register users, search products, manage a cart, accept payment, track orders | Search latency, peak capacity, availability, access restrictions, recovery targets |
| Verification | Exercise workflows and check their results | Measure behavior under specified load, failures, and security conditions |

Some requirements combine both. Supporting login is a feature; specifying who can access each account's data adds a security constraint. An order workflow also needs explicit correctness rules, such as preventing duplicate charges when a request is retried.

Replace vague statements such as “the system should be fast” with measurable targets. The following are **illustrative requirements**, not universal defaults:

- **Performance:** At 1,000 search requests per second with an agreed dataset and request mix, 95% of responses complete within 200 ms.
- **Availability:** At least 99.9% of valid search requests succeed within the agreed deadline over a calendar month.
- **Security:** A customer can access only their own private order records.
- **Recovery:** After losing an application instance, new requests are routed to healthy instances within 30 seconds.

> Record the target, workload, measurement method, and acceptable failure behavior. Also record constraints such as budget, delivery date, existing integrations, and permitted data locations.

## Design Process

A typical design process includes:

1. **Clarify requirements and constraints** — Define workflows, correctness rules, quality targets, budget, and dependencies.
2. **Estimate the workload** — Estimate normal and peak traffic, concurrent users, data growth, payload sizes, and read/write patterns. Record assumptions.
3. **Sketch the high-level architecture** — Identify components, service boundaries, communication paths, and external integrations.
4. **Design data storage** — Choose data models and access patterns; decide where replication, caching, or partitioning is needed.
5. **Define APIs and user interactions** — Specify contracts, authentication, errors, retries, and how clients receive results.
6. **Work through component details** — Choose algorithms, data structures, concurrency controls, and failure handling.
7. **Evaluate bottlenecks and trade-offs** — Examine slow dependencies, shared resources, single points of failure, cost, and operating complexity.
8. **Validate and revise** — Use prototypes, load tests, failure tests, and production measurements to check the assumptions and targets.

The result includes architecture diagrams, API contracts, data models, and decision records explaining the choices and alternatives considered.

> Design is iterative. A failed load test or a changed requirement can send you back to an earlier decision; revisit assumptions as evidence improves.

See [From Design to Production](#from-design-to-production) for how the online store tests its capacity, releases safely, and improves after an incident.

## High-Level System Design

High-level design describes the system as a whole. It focuses on major building blocks, how they communicate, how data moves, and how the system handles growth and failures.

Common architecture styles include:

- **Monolithic architecture:** All major functionality is packaged in one application.
- **Client-server architecture:** Clients request data or services from one or more centralized servers.
- **Microservices architecture:** The system is divided into independently deployable (modular) services.
- **Event-driven architecture:** Components communicate through events or asynchronous messages.

Choosing an architecture requires balancing several concerns:

- **Scalability:** Can the system support more users, traffic, data, and features?
- **Maintainability:** Can teams easily understand, test, debug, modify, improve, and operate it safely?
- **Reliability:** Does it keep performing its intended functions correctly, including during specified failures?
- **Performance:** Can it meet latency and throughput expectations?
- **Complexity:** Are the operational and development costs justified?

### Data Flow

Data flow describes how information moves through a system:

- **Ingestion:** Identify the sources of data and the mechanisms of how the data enters into the system - through APIs, events, files, streams, or batch jobs.
- **Processing:** Define how data is validated, transformed, aggregated, or analyzed.
- **Storage:** Data is saved in a storage system suited to its structure, query performance and access patterns.
- **Retrieval:** Clients and services access data through suitable queries, indexes, caches, and routing strategies.

Good data-flow design reduces bottlenecks and supports the required performance, consistency, and user experience.

### Scalability

Scalability is the ability to handle increasing demand without unacceptable performance loss.

- **Vertical scaling** adds CPU/GPU, memory, or storage to an existing machine.
- **Horizontal scaling** spreads work across additional machines or service instances.

> Horizontal scaling usually offers greater long-term capacity and fault isolation, but it also introduces distributed-system complexity. Load balancing, stateless services, caching, replication, and data partitioning are common scaling techniques.

Measure which resource limits capacity before adding instances. A shared database, hot shard, or external API can remain the bottleneck. See [Scalability](Distributed-System-Attributes.md#scalability) and [Autoscaling with Load Balancing](Distributed-Systems-Building-Blocks.md#autoscaling-with-load-balancing).

### Fault Tolerance

Fault tolerance allows a system to continue providing useful service when components fail. Common techniques include:

- Replication and redundancy
- Graceful degradation
- Health checks and monitoring
- Automatic failover and recovery
- Isolation of failing components

Failures are normal in production systems, so recovery behavior should be part of the design rather than an afterthought.

Specify what happens to in-flight work, whether retries are safe, and how recovery is tested. See [Fault Tolerance](Distributed-System-Attributes.md#fault-tolerance) for the detection, containment, and recovery process.

## Low-Level System Design

Low-level design focuses on how individual components are implemented. It covers classes, modules, algorithms, data structures, APIs, and internal control flow.

### Algorithms

> Algorithms are the step-by-step procedures for performing calculations, data processing, and problem-solving.

Algorithm choice affects execution time, memory use, and scalability. Important considerations include:

- **Time complexity**: The relationship between the input size and the number of operations the algorithm performs - `O(1), O(log n), O(n), O(n log n), O(n²), O(n³), O(2ⁿ), O(n!)`.
- **Space complexity**: The relationship between the input size and the amount of memory the algorithm consumes - `O(1), O(log n), O(n), O(n log n), O(n²), O(n³), O(2ⁿ), O(n!)`.
- **Trade-offs**: The balance between time and space complexity, depending on the system’s requirements and constraints *(between speed, memory, and implementation complexity)*.

> Efficient algorithms can often improve performance more effectively than simply adding hardware. 

Examples of common algorithms are *binary search, sorting, shortest path, hashing, caching algorithms*.

### Data Structures

Data structures determine how efficiently data can be stored and accessed. The right choice depends on:

- Read, write, and update patterns
- Search, insertion, and deletion costs (time complexity)
- Ordering requirements
- Memory usage

Common options include arrays, linked lists, hash tables, trees, graphs, queues, and heaps.

### API Design

APIs define how components communicate and help keep modularity by separating responsibilities. A well-designed API should be:

- **Consistent:** Similar operations follow predictable conventions.
- **Clear:** Inputs, outputs, errors, and behavior are easy to understand.
- **Flexible:** The interface can evolve without unnecessarily breaking existing functionality.
- **Secure:** Authentication, authorization, and input validation are built in.
- **Efficient:** Requests use resources carefully and meet performance needs (e.g., optimized for low latency).

Stable API contracts make systems easier to integrate and evolve while preserving backward compatibility. Define how clients handle timeouts and retries, especially for operations that change data.

For a worked example of API styles, gateway routing, access controls, and production telemetry, see [API Design, Microservices, Security, and Observability](API-Design-Microservices-Security-and-Observability.md).

### Code Optimization

Optimization should target measured bottlenecks while preserving correctness and readability. Useful techniques include:

- **Refactoring** unclear or inefficient code by restructuring it to improve its readability and maintainability without changing its functionality
- **Memoization:** Reuse stored results of repeated computations when their inputs and relevant state have not changed
- **Parallelizing** independent work where appropriate by breaking down tasks into smaller, independent subtasks that can be executed concurrently, reducing overall processing time
- **Loop unrolling** by replacing repetitive loop structures with a series of statements, reducing loop overhead and improving performance
- Reducing unnecessary allocations, queries, and network calls
- Selecting better algorithms and data structures

Optimization can add complexity or memory use, so changes should be guided by profiling and real system requirements.

## Design Challenges and Trade-Offs

### Common Challenges

- **Partial failures:** One service may fail while others remain healthy. A timeout does not tell the caller whether a remote write completed.
- **Data synchronization:** Replicas can lag and concurrent writes can conflict. Define which operations require fresh data and which can tolerate stale reads.
- **Bottlenecks:** Slow queries, overloaded queues, hot keys, and network calls can limit the whole request path.
- **Security and data handling:** Enforce identity, authorization, encryption, retention, and applicable data-location requirements across services.
- **Operating cost and complexity:** Extra services, replicas, and regions require money, monitoring, deployment work, and recovery procedures.

Use the consistency model that matches each operation. With **strong consistency**, a read started after a successful write sees that write or a newer one. With **eventual consistency**, replicas may temporarily differ and converge when updates stop and replication completes.

**Partition tolerance** concerns behavior when groups of nodes cannot communicate; it is not another consistency model. See [Partition Tolerance](Distributed-System-Attributes.md#partition-tolerance) for the consistency and availability choices during a partition.

### Trade-offs in System Design

| Trade-off pair | Illustrative example |
| --- | --- |
| **Scalability vs. strong consistency** | A stock trading system may require **strong consistency** so users see the latest recorded stock prices. However, enforcing this across multiple servers *introduces latency*. A design that *prioritizes scalability* may instead allow **eventual consistency** for price displays, where users might see slightly outdated prices in exchange for faster access. |
| **Performance vs. reliability** | In a ride-hailing service, a fast system might return driver availability in milliseconds, but the information could be outdated due to network delays. Checking for more up-to-date information may take longer but reduces inaccurate availability results. The right balance depends on business priorities. |
| **Latency vs. fault tolerance** | Video services such as Netflix and YouTube use CDNs to cache content closer to users, reducing buffering. Redundant CDN servers help handle server failures (**fault tolerance**) while nearby copies support **low latency** and smooth playback. |
| **Latency vs. fault tolerance** | A video service uses nearby CDN servers to reduce buffering. If one server fails, another can serve the video, keeping playback possible. However, switching to a more distant server may increase loading time or buffering. |
| **Cost vs. high availability** | A small e-commerce startup may choose a single-region cloud setup to minimize costs, accepting downtime if that region fails. A larger platform may invest in servers across multiple regions to continue serving users during such failures, but at a much higher cost. This improves availability but increases infrastructure and operating costs. |

> These are possible trade-offs, not unavoidable conflicts. Some designs improve both sides—for example, caching can reduce latency while reducing backend load.

### Evaluating Trade-Offs

| Decision | Benefit | Cost or risk | Example |
| --- | --- | --- | --- |
| Serve reads from a cache | Lower latency and less database work | Stale data and invalidation complexity | Cache product descriptions; recheck price and stock at checkout |
| Wait for replica acknowledgements before confirming a write | More copies have the update when success is returned | More coordination and write latency; unreachable replicas may block progress | Confirm a reservation only after the required persistence and coordination steps |
| Add redundant instances or regions | Survive more component failures | Infrastructure cost, replication, and operational work | Keep spare capacity to absorb an instance failure |
| Shard a growing dataset | Distribute storage and processing | Rebalancing, hot shards, and cross-shard operations | Partition customer records by a suitable key |
| Move work to a queue | Absorb bursts and shorten the initial response | Delayed completion and retry/deduplication logic | Send confirmation emails after an order commits |
| Run close to full capacity | Reduce idle-resource cost | Less room for bursts or failures | Choose a utilization target with recovery headroom |

These outcomes depend on the implementation and workload. Replication or caching can sometimes improve both speed and resilience; scalability does not automatically require weaker consistency.

> For each major decision, record the requirement it satisfies, the alternatives considered, the cost it introduces, and the evidence that would justify revisiting it.

## Key Takeaway

- **Requirements define success:** Specify features, correctness rules, and measurable operating targets.
- **HLD organizes the system:** Choose components, data flow, communication, and deployment boundaries.
- **LLD makes components concrete:** Define APIs, schemas, algorithms, and behavior under concurrency and failure.
- **Trade-offs need a reason:** Relate each choice to the workload, cost, risk, and team constraints.
- **Validation closes the loop:** Measure the design against its targets and revise it when assumptions change.

## System Design vs. Software Architecture

**System design** is the activity of making and refining decisions about how a system works. **Software architecture** describes the major structures of its software, the responsibilities of its parts, and how those parts interact.

In a store, high-level design might show a web app calling order, payment, and inventory services through an API gateway. Low-level design might specify the order API fields, database schema, and retry behavior. A decision about preventing duplicate charges can affect both the placement of responsibilities and the implementation of a retry.

[High-level design](#high-level-system-design) and [low-level design](#low-level-system-design) describe the level of detail. High-level design can cover software, data, network, and deployment decisions. See [Architecture Scope and Overlap](#architecture-scope-and-overlap).

## System Design and Related Engineering Disciplines

**System design** defines how the complete system and its components should work. It includes **high-level architecture (HLD)** and **low-level component design (LLD)**, not just connecting services in a diagram.

Deployment infrastructure, networking, data storage, reliability, security, and observability are part of these decisions. Specialized engineering disciplines contribute the detailed expertise to design, build, optimize, and operate each part.

### Responsibilities and Overlap

| Discipline | Main focus | E-commerce example |
| --- | --- | --- |
| **System design** | How the whole system and its components work together, including HLD and LLD | Define services, APIs, storage, scaling, consistency, and failure handling. |
| **Software engineering** | Building and testing software, including detailed component design | Implement order processing, payment workflows, algorithms, and APIs; prevent duplicate payments. |
| **Network engineering** | Designing and operating connectivity and network infrastructure | Configure subnets, routing, firewalls, and connectivity between services. |
| **DevOps / SRE** | Delivery automation and operational reliability | Automate deployments, manage Kubernetes and autoscaling, monitor failures, and test recovery. |
| **Database engineering** | Data modeling, storage, integrity, and database performance | Design schemas and indexes, tune queries, and configure replication and recovery. |

> These are **overlapping responsibilities**, not separate stages where one discipline decides everything and others merely implement it. Software, network, database, and operations specialists also help shape the system design.

### System Design vs. Network Engineering

Networking is essential to distributed systems, but these disciplines usually focus on different questions.

**System design — communication behavior:**

- **Application-level protocols and APIs:** HTTP, gRPC, and WebSockets; how requests, responses, and errors are represented.
- **Transport choices:** TCP or UDP where relevant. These operate below application-level protocols, not at the same layer.
- **Communication patterns:** Synchronous requests versus asynchronous queues and events.
- **Failure handling:** Timeouts, retries, delayed messages, lost connections, and unavailable dependencies.
- **Discovery and distribution:** Service discovery, load balancing, and failover.
- **Correctness guarantees:** Message ordering, delivery guarantees, duplicate handling, and consistency.

**Network engineering — infrastructure and connectivity:**

- **Addressing and segmentation:** IP addresses, subnets, and VLANs.
- **Network components:** Routers, switches, and firewalls.
- **Topology and routing:** Physical or virtual connectivity and routing protocols.
- **Secure connectivity:** VPNs, network segmentation, and permitted communication paths.
- **Network performance and diagnosis:** Bandwidth, latency, congestion, packet loss, and packet-level troubleshooting.

**Example: Two services communicate.**

> **System design asks:** Should they use an HTTP API, gRPC, or a message queue? What happens when a request is lost or delayed, and is retrying safe?
>
> **Network engineering asks:** How are their servers physically or virtually connected? How are packets routed, and which connections do firewalls allow?

System design **does not assume that networking always works**. It designs communication around network limitations and failures. Network engineering goes deeper into the infrastructure that makes that communication possible; both disciplines address performance, reliability, and security at their respective levels.

For addresses, subnets, OSI/TCP/IP layers, transport protocols, and firewalls, see [Networking Fundamentals for System Design](Networking-Fundamentals-for-System-Design.md).

### Example: Scaling an E-Commerce Platform

Consider an online store with an illustrative target of **one million concurrent users**. A simplified architecture could be:

```mermaid
flowchart TB
    USERS["Customers"] --> LB["Load balancer"]
    LB --> GATEWAY["API gateway instances"]
    GATEWAY --> PRODUCTS["Product service<br/>Multiple replicas"]
    GATEWAY --> ORDERS["Order service<br/>Multiple replicas"]
    ORDERS --> PAYMENTS["Payment service<br/>Multiple replicas"]
    PRODUCTS --> CACHE["Product cache"]
    PRODUCTS --> PRODUCTDB[("Product database")]
    ORDERS --> ORDERDB[("Order database")]
    PAYMENTS --> PAYMENTDB[("Payment database")]
    ORDERS -->|Order events| BROKER["Message broker"]
    BROKER --> NOTIFY["Notification workers"]
```

**Diagram:** The load balancer distributes incoming traffic across gateway instances; the gateway routes requests to services. Internal service-instance selection is omitted for clarity. Payment processing is shown as a synchronous service call; notifications use asynchronous events. Each database represents its logical storage layer, not necessarily one physical server.

**System design decisions include:**

- **Service replication:** Run multiple instances so work can be distributed and individual failures can be tolerated.
- **Load balancing:** Route traffic to eligible, healthy instances without overloading a small subset.
- **Caching:** Reuse frequently accessed product information instead of querying storage every time.
- **Asynchronous processing:** Queue non-critical work, such as notifications, rather than delaying checkout.
- **Storage and consistency:** Choose database schemas, partitioning and replication strategies, and the required freshness and correctness of reads and writes.
- **Safe retries and recovery:** Define timeouts, idempotency, and recovery behavior—for example, retrying a payment request must not charge the customer twice.

Software engineers implement the workflows and APIs; network engineers establish connectivity and access controls; database engineers optimize storage and queries; DevOps/SRE engineers automate deployment, monitoring, scaling, and recovery. **All contribute expertise to the design itself.**

> **A user count is not a capacity proof.** One million connected users and one million simultaneous checkout operations are very different workloads. Define request rates, user behavior, payloads, data size, and latency targets, then validate the design through load and failure testing.

> **Recall:** System design defines how the complete system should work. Specialized engineering disciplines help **design, build, optimize, and operate** its parts.

## System Design vs. Solution Architecture

System design and solution architecture overlap significantly, but they are not exactly the same. The main difference is their scope and level of abstraction.

| Aspect | System Design | Solution Architecture |
| --- | --- | --- |
| Focus | How a system is designed and implemented | How multiple systems and technologies work together to solve a business problem |
| Scope | Individual systems and their internal components | End-to-end solution across systems and services |
| Key decisions | APIs, databases, algorithms, caching, scalability, and reliability | Technology selection, integrations, security, infrastructure, and architectural trade-offs |
| Output | System architecture, component designs, API specifications | Solution architecture diagrams, technology choices, integration strategies |

### Example: E-commerce platform

Solution architecture defines how the entire solution works together: the storefront, payment gateway, inventory system, CRM, cloud infrastructure, and external integrations.

System design defines how individual systems work internally: order processing, database schemas, APIs, caching strategies, and communication between services.

> By "individual systems," here I mean the subsystems or components that make up the overall e-commerce solution, such as the storefront, order management, inventory management, and payment processing systems.

The distinction depends on their scope and implementation:

* **Solution architecture**: Defines how these subsystems fit together, their responsibilities, integrations, and technology choices.

* **System design**: Defines how each subsystem is designed internally, including its components, APIs, data models, algorithms, and internal workflows.

> **Important distinction**: If a subsystem is developed internally, its internal architecture and implementation must be designed. If it is a third-party product (e.g., an external payment gateway or CRM), the focus is typically on selecting, configuring, and integrating it rather than designing its internals.

Therefore, system design can be performed at the subsystem level, while solution architecture addresses the end-to-end solution. However, both disciplines can operate at multiple levels of abstraction.


### Key takeaway

* **Solution architecture**: What systems and technologies are needed, how they integrate, and why.

* **System design**: How those systems and their components should be designed and implemented.

> In practice, the responsibilities often overlap. A solution architect may perform system design, and a system designer may make solution-level architectural decisions.


<a name="levels-of-architecture-system-design-vs-solution-architecture-vs-enterprise-architecture"></a>

## Architecture Scope and Overlap

Use this study map to place an architecture decision. **System design** is the work of deciding how a system will behave, testing those decisions, and revising them as evidence changes. **System architecture** describes the resulting structure, relationships, and governing decisions.

See [Architecture Roles and Technical Leadership](Architecture-Roles-and-Technical-Leadership.md) for how teams share responsibility for those decisions.

![Architecture study map. Scope narrows from enterprise to solution to system, which can contain subsystems and components. Six technical disciplines contribute across scopes. Separate bands show design detail, C4 views, and the work of building and operating the solution.](assets/architecture-study-map.svg)

| Dimension | Question to ask | How to use it |
| --- | --- | --- |
| **Architectural scope** | What are we designing? | Choose the organization, a business solution, a system, or a particular subsystem or component as the focus. |
| **Technical specialization** | Which expertise contributes? | Bring in software, AI, data, infrastructure, network, and security architecture as the decision requires. |
| **Design detail** | How much detail does the decision need? | Use high-level design (HLD) for major boundaries and interactions. Use low-level design (LLD) for details such as API fields, timeouts, and error handling. |
| **Visualization** | Which view will make the decision clear? | Use the C4 model to show progressively more detail in software architecture. Choose a deployment, dynamic, or landscape view when the question calls for it. |
| **Realization** | How will we build and operate it? | Turn decisions into software and infrastructure, then test, deploy, monitor, and improve the result. |

Engineering practices and tools support that last step. For example, teams can use Python, Java, or C++ for implementation, React and FastAPI for application interfaces, PyTorch and LangGraph for model and agent work, Redis and Kafka for caching and messaging, and Terraform and Docker for deployment. Design patterns, algorithms, and controlled experiments guide how those tools are used.

### 1. Abstraction levels of architecture

| Scope | Question it answers | Online store example |
| --- | --- | --- |
| **Enterprise architecture** | What capabilities, standards, and technology direction should guide the organization? | Set shared identity, privacy, and retention rules across the company's products. |
| **Solution architecture** | How will people, processes, and systems come together to solve a business problem? | Connect the storefront, order platform, assistant, and support team so shoppers can resolve delivery problems. |
| **System architecture** | How is a particular system organized, how does it connect to its environment, and how will it behave? | Define the assistant application's boundaries, dependencies, deployment, and failure behavior. |

The selected boundary depends on the problem. An order platform can be one system in the store solution and contain checkout and fulfillment subsystems. Each subsystem can be decomposed again into components with defined responsibilities and interfaces. Software, AI, data, infrastructure, networking, and security can contribute at enterprise, solution, and system scope. Treat the map as a way to organize study and design decisions. [ISO/IEC/IEEE 42010](https://www.iso.org/standard/74393.html) · [NASA system design processes](https://www.nasa.gov/reference/4-0-system-design-processes/) · [The Open Group's TOGAF overview](https://help.opengroup.org/hc/en-us/articles/32726995273362-Understanding-the-TOGAF-Standard)

### Where the Course Topics Fit

| Course topics | Where to study them |
| --- | --- |
| **Scalability, replication, sharding, consensus, distributed caching** | Distributed system design. [Sharding and partitioning](Databases-and-Storage.md#partitioning-and-sharding) · [Consensus and replication](Distributed-Systems-Theorems-and-Data-Structures.md#consensus-and-replication-protocols) · [Distributed cache](Distributed-Cache.md) |
| **Frontend, backend, API contracts, design patterns** | Software architecture and engineering. [Software Architecture](#software-architecture) · [API Design](#api-design) |
| **Machine learning, training, fine-tuning, agents, retrieval, inference** | AI architecture and engineering. [AI Architecture](#ai-architecture) · [AI Systems Design](AI-Systems-Design.md) |
| **Data models, storage, data pipelines, ETL/ELT** | Data architecture and engineering. [Database selection](Databases-and-Storage.md#database-selection-by-requirements) · [ETL and ELT](Data-Engineering-for-Solution-Architecture.md#etl-and-elt) |
| **Cloud, deployment, automation, CI/CD, monitoring** | Infrastructure architecture, DevOps, and site reliability engineering (SRE). [Cloud and on-premises design](#system-design-in-cloud-and-on-premises-environments) · [Cloud-native implementations](Distributed-Systems-Building-Blocks.md#cloud-native-implementations) |
| **Model deployment, evaluation, monitoring** | Machine-learning operations (MLOps) and large language model operations (LLMOps). [AI evaluation and observability](AI-Systems-Design.md#evaluation-and-observability) · [AI and ML architecture guidance](https://docs.cloud.google.com/architecture/framework/perspectives/ai-ml) |
| **DNS, routing, load balancing, protocols** | Network and system architecture. [Networking fundamentals](Networking-Fundamentals-for-System-Design.md) · [Load balancers](Distributed-Systems-Building-Blocks.md#load-balancers) |
| **Authentication, authorization, encryption** | Security architecture. [Identity and access management](Identity-and-Access-Management.md#authorization-in-practice) · [AI security and privacy](AI-Systems-Design.md#security-privacy-and-data-residency) |

Security, reliability, performance, scalability, cost, and operations are concerns across disciplines. For order 481, the order API, policy index, and model can all affect the same response-time target. [Google Cloud Well-Architected Framework](https://docs.cloud.google.com/architecture/framework)

### System Architecture

| Design area | What to decide |
| --- | --- |
| **Context and requirements** | Identify users, operators, external systems, and the boundary. Set targets for latency, availability, capacity, and cost. |
| **Decomposition and behavior** | Assign responsibilities to subsystems and define their interfaces. Trace data flow and the user journey across APIs, queues, and events, including normal, degraded, and recovery paths. |
| **Traffic, deployment, and reliability** | Choose how DNS, load balancers, reverse proxies, and content delivery networks route requests where applicable. Decide where components run, how they scale, and how failures are isolated and recovered from. |
| **Data and state** | Select databases, object storage, and caches based on access patterns. Consider indexes, transactions, partitioning, sharding, and replication. Define freshness, consistency, and durability for each kind of data. |
| **Security and operation** | Identify trust boundaries, authentication, and authorization. Decide what to monitor, who responds to incidents, and how changes reach production. |
| **Verification and trade-offs** | Check critical flows against requirements with representative load tests, dependency failures, and recovery exercises. Record the assumptions behind the design. |

Use the course notes to explain your choices for [networking](Networking-Fundamentals-for-System-Design.md), [traffic routing and service architecture](Distributed-Systems-Building-Blocks.md), [storage](Databases-and-Storage.md#database-selection-by-requirements), [caching](Distributed-Cache.md#choosing-a-cache-architecture), and [authorization](Identity-and-Access-Management.md#authorization-in-practice). For distributed deployments, connect the design to [latency, availability, and consistency](Distributed-System-Attributes.md) and use [CAP, PACELC, and consensus](Distributed-Systems-Theorems-and-Data-Structures.md) where they explain a trade-off. That note also lists [replication protocols for later study](Distributed-Systems-Theorems-and-Data-Structures.md#other-protocols-to-study-later).

### Software Architecture

| Design area | What to decide |
| --- | --- |
| **Structure and dependencies** | Organize frontend and backend responsibilities into modules or services. Decide which dependencies are allowed and where patterns such as a modular monolith or microservices help. |
| **Runtime and contracts** | Define how components interact through APIs and events. Choose synchronous or asynchronous flows, version contracts, and handle retries and errors. |
| **Domain and data ownership** | Define who owns orders, payments, and refunds. Put business rules, access checks, and transaction boundaries with the components that enforce them. |
| **Quality and delivery** | Use boundaries that support testing and maintenance. Validate interfaces with contract tests and plan migrations, compatible releases, and rollback. |

For example, the support UI presents refund eligibility while the refund service enforces it. React, Java, and Python are possible implementation choices for those responsibilities. [SEI software architecture practices](https://sei.cmu.edu/training/examination-software-architecture-principles-practices/)

### AI Architecture

Start with the task, the cost of mistakes, and a baseline. A rule-based workflow, a conventional machine-learning model, and a generative model solve different kinds of problems. A production design can combine them.

| Design area | What to decide |
| --- | --- |
| **Data and knowledge architecture** | Select authorized sources. Design data pipelines using ETL (extract, transform, load) or ELT (extract, load, transform) as appropriate. Define data quality, ownership, privacy, retention, and versioning. For model development, plan labeling and separate training, validation, and test data. For retrieval, plan ingestion, indexing, access filters, and how updates reach the index. [ETL and ELT](Data-Engineering-for-Solution-Architecture.md#etl-and-elt) |
| **Models, algorithms, and training** | Choose a model family and learning approach for the task. A decision-tree model can classify support tickets, while a transformer-based language model can draft replies. Compare using an existing model, fine-tuning it with task examples, and training from untrained weights. Fine-tuning can update the full model or a smaller set of parameters. Compare quality, data needs, and compute against the baseline. |
| **Retrieval and agentic workflows** | With retrieval-augmented generation (RAG), use keyword or vector search to find authorized evidence, optionally rerank it, and supply it as context for a cited answer. Use a fixed workflow for predictable steps or an agent when it needs to choose which tool to call next. Define tools, permissions, step budgets, checkpoints, and when to ask a person for approval. |
| **Inference and serving** | Choose hosted or self-managed serving, online or batch inference, model routing, and streaming where useful. Size capacity, measure latency and cost, and define fallbacks. |
| **Evaluation and governance** | Test retrieval quality, answer accuracy, grounding, task completion, and safe tool use. Use representative offline tests and monitor production behavior. Define privacy and safety checks, escalation criteria, and who reviews failures. |
| **MLOps and LLMOps** | Machine-learning operations (MLOps) and large language model operations (LLMOps) connect development and production. Version datasets, models, prompts, and indexes as applicable. Design pipelines for training or fine-tuning, evaluation gates, staged releases, monitoring, and rollback. Watch for changes in inputs and quality. Use feedback to decide whether to update the model, revise the prompt, or refresh the index. |

For example, a pipeline can load approved policy documents into a staging store, then clean and version them before publishing them to the retrieval index. The assistant retrieves the indexed policy at request time. If evaluation instead reveals a recurring behavior problem such as inconsistent tool selection, consider fine-tuning against that specific problem. See [AI Systems Design](AI-Systems-Design.md#reference-architecture), [Data Engineering for Solution Architecture](Data-Engineering-for-Solution-Architecture.md#overview-and-core-mental-model), [MLOps architecture guidance](https://docs.cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning), and the [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/).

### Worked Example: An Online Store's Support Assistant

A shopper asks, **“Where is order 481, and can I get a refund?”** The order service reports **Delayed**. The store's policy sends delay-related refund requests to support for review. Follow that one request through the five architecture perspectives.

![Enterprise architecture sets refund approval rules. Solution architecture connects the storefront and support. System architecture defines the assistant's dependencies and fallback. Software architecture enforces order access, and AI architecture uses order status and policy to explain the next step.](assets/architecture-scope-and-disciplines.svg)

| Architecture | Question | What gets decided here |
| --- | --- | --- |
| **Enterprise** | What rules should apply across the company? | Use the same customer-data access rules for the website, mobile app, and support desk. Require an authorized employee to approve delay-related refunds. |
| **Solution** | How will the business handle this request from start to finish? | The shopper starts in the storefront. The assistant checks the order and explains the policy. Support reviews the case, and the refund service issues any approved refund. |
| **System** | What parts does the assistant system need, and what happens when they fail? | Connect the assistant to the live order API, the approved-policy index, and the support system. If the order API times out, tell the shopper that live status is unavailable and offer a handoff. |
| **Software** | How does the code enforce the rules? | The order API checks that order 481 belongs to the signed-in shopper before returning its status. The refund service checks staff approval and recognizes a retried request by its idempotency key so it cannot issue a second refund for that request. |
| **AI** | How does the assistant choose what to look up and what to say? | Call the order API for live status and retrieve the approved delay policy to explain what happens next. Evaluate whether the assistant reports the right status, cites the policy, and hands the case to support when appropriate. |

In this example the shopper sees, **“Order 481 is delayed. Our policy sends delay-related refund requests to support for review. I can connect you with a specialist.”**

**System design is the work of turning those decisions into a working system.** For the same order lookup:

- **High-level design (HLD).** Draw the storefront → assistant → order service path, and the separate path to human support.
- **Low-level design (LLD).** Specify how the order ID and caller identity reach the API, what status it returns, and what message the storefront shows on timeout.
- **Validate and revise.** Check that the response cites the right policy, another shopper cannot read order 481, and an unavailable order API triggers the handoff.

> **Scope tells you what you're designing. Disciplines tell you which concerns to address. HLD and LLD tell you how much detail you need.**

#### C4 Views of the Order 481 Example

C4 zooms into software architecture through **System Context, Container, Component, and Code** diagrams. Here the system of interest is the **store's support assistant**. Choose the view based on what the reader needs to understand. [C4 diagram types](https://c4model.com/diagrams)

| C4 view | What it would show for the support assistant | Typical design use |
| --- | --- | --- |
| **System Context** | The shopper and support staff interact with the assistant. The order API and support system are external dependencies. | HLD of the system boundary and its environment. |
| **Container** | Inside the boundary, show the support web interface, the assistant API, and the policy index. The web interface calls the assistant API, which reads the index and calls the external systems. | HLD of the main applications, data stores, and communication paths. |
| **Component** | Zoom into the assistant API. Show the orchestrator, authorization checks, retriever, and order API adapter, including which parts they call. | HLD or LLD, depending on how much detail the view shows. |
| **Code** | Zoom into the order API adapter. Show its lookup interface, the call timeout, and the error it returns for the orchestrator to handle. | Optional LLD for a component whose implementation needs explanation. |

A **C4 container** is an application or data store. For instance, the assistant API can be one C4 container, and Docker can be a way to deploy it. The HLD/LLD mapping above is approximate. A **system landscape** view could show the rest of the retailer's systems, a **deployment** view where the assistant runs, and a **dynamic** view the sequence of calls for order 481. [C4 containers](https://c4model.com/abstractions/container) · [C4 component diagrams](https://c4model.com/diagrams/component) · [C4 code diagrams](https://c4model.com/diagrams/code)

#### Course Concepts in the Same Request

Start with the system that answers the shopper and opens a support case. Use the course topics to explain a choice, a trade-off, or a test in that design.

| Course topic | How it applies to order 481 |
| --- | --- |
| **Requirements and capacity** | Define what the shopper must receive, how quickly live status should appear, and how much traffic to expect during a delivery disruption. Use those targets to size the order API, its database, and the assistant. [Requirements](#functional-and-non-functional-requirements) · [Capacity and server counts](#who-chooses-capacity-and-server-counts) |
| **Networking and traffic** | DNS resolves the storefront address. HTTPS protects the connection. A reverse proxy or load balancer routes requests to healthy app instances. A CDN can serve static storefront assets. Add app instances when traffic grows, and check whether the order database or model becomes the bottleneck. [Networking](Networking-Fundamentals-for-System-Design.md) · [Load balancing and autoscaling](Distributed-Systems-Building-Blocks.md#autoscaling-with-load-balancing) |
| **Storage and caching** | Keep order and refund records in a transactional database, and index the order lookup. Store approved policy files in object storage and index their content for retrieval. Cache reusable policy text with a freshness rule. For the shopper's current order status, read through the order API using its required consistency guarantees. [Database selection](Databases-and-Storage.md#database-selection-by-requirements) · [Caching](Distributed-Cache.md#choosing-a-cache-architecture) |
| **Services, queues, and transactions** | The order lookup is synchronous because the shopper is waiting. The app can enqueue the support case for later processing and report it as accepted once the handoff is durably recorded. A retried message should refer to the same case. The refund service checks approval and records a pending refund in a local transaction before sending a payment request with the same idempotency key on retries. [Service architecture](Distributed-Systems-Building-Blocks.md#microservices-architectures) · [Messaging and the order 481 walkthrough](Distributed-Messaging-and-Event-Driven-Architecture.md#worked-design-refund-review-for-order-481) · [Distributed transactions](Databases-and-Storage.md#distributed-transactions) |
| **Replication, sharding, and agreement** | Evaluate replicas for failover and check how the database coordinates writes and elects leaders. During a network split, the refund service may have to pause writes to preserve consistency. During normal operation, waiting for extra replica acknowledgments can add latency. If the order database outgrows one server, compare shard keys and their effect on lookups. [Sharding](Databases-and-Storage.md#partitioning-and-sharding) · [CAP](Distributed-Systems-Theorems-and-Data-Structures.md#cap-theorem) · [PACELC](Distributed-Systems-Theorems-and-Data-Structures.md#pacelc-theorem) · [Consensus](Distributed-Systems-Theorems-and-Data-Structures.md#consensus-and-replication-protocols) |
| **Security, failure handling, and operations** | Test access to someone else's order, an order API timeout, and a retried refund request. Track request latency, order lookup failures, and support queue age. Trace order and case IDs through the workflow so an operator can investigate failures. [Authorization](Identity-and-Access-Management.md#authorization-in-practice) · [Distributed system attributes](Distributed-System-Attributes.md) |
| **Data pipelines and AI** | Use ETL or ELT to prepare approved policies for indexing. Evaluate whether the assistant retrieved the right policy, called the live API, cited the evidence, and handed off appropriately. Version the policy index with the model and prompt revisions used in evaluation. [ETL and ELT](Data-Engineering-for-Solution-Architecture.md#etl-and-elt) · [AI evaluation](AI-Systems-Design.md#evaluation-and-observability) |
| **Algorithms and data structures** | If a shared cache grows across nodes, evaluate key placement. Consistent hashing can limit key movement when cache nodes change. If operations needs distinct shopper counts for a dashboard, HyperLogLog can estimate them with bounded memory for a fixed configuration. Treat that count as an estimate. [System design uses for these algorithms](Distributed-Systems-Theorems-and-Data-Structures.md#where-these-algorithms-fit-in-system-design) |

> **Start from the request and its guarantees. Each component you add should have a clear reason to be there.**

### 2. Recommended learning progression

1. **System design.** Practice HLD and LLD on one system, including its software structure, dependencies, and failure behavior. For an AI application, add data, model, and evaluation decisions to the exercise.
2. **Solution architecture.** Work outward from the business goal. Decide which systems to build, buy, or integrate and how the complete solution will be operated.
3. **Enterprise architecture.** Study how shared capabilities, standards, and technology roadmaps support multiple solutions.

## AI Architect Knowledge Map

An **AI Architect** needs deep system design and solution architecture skills, combined with AI expertise and working knowledge of the engineering disciplines that support production AI systems.

> The objective is not to become an expert in every discipline. It is to understand how the disciplines fit together, identify the important trade-offs, and make sound architectural decisions.

### Complete Knowledge Map

<div style="border: 1px solid #e5e7eb; border-radius: 10px; overflow: hidden; margin: 1rem 0;">
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/1-core-foundation.png" alt="1. Core foundation"><br>
    <strong>Software Engineering &amp; System Design</strong><br><br>
    Algorithms, data structures, APIs, databases, networking, LLD, HLD, distributed systems, scalability, reliability, security, and software design patterns.
  </div><br>
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/2-core-architecture.png" alt="2. Core architecture"><br>
    <strong>Solution Architecture</strong><br><br>
    Requirements analysis, architectural patterns, technology selection, system integration, cloud architecture, cost optimization, and architectural trade-offs.
  </div><br>
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/3-ai-expertise.png" alt="3. AI expertise"><br>
    <strong>AI &amp; Machine Learning</strong><br><br>
    Machine learning, deep learning, model architectures and internals, transformers, LLMs, training, fine-tuning, RAG, agentic AI, multimodal AI, and model evaluation.
  </div><br>
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/4-data-foundation.png" alt="4. Data foundation"><br>
    <strong>Data Architecture &amp; Data Engineering</strong><br><br>
    Data modeling, data pipelines, ETL/ELT, data warehouses, data lakes, lakehouses, streaming, vector databases, data quality, governance, and data lifecycle management.
  </div><br>
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/5-infrastructure-and-operations.png" alt="5. Infrastructure and operations"><br>
    <strong>Cloud, DevOps, MLOps &amp; LLMOps</strong><br><br>
    Cloud infrastructure, containers, Kubernetes, CI/CD, infrastructure as code, model deployment, model registries, monitoring, observability, experiment tracking, and automated evaluation.
  </div><br>
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/6-ai-production-systems.png" alt="6. AI production systems"><br>
    <strong>Inference Engineering</strong><br><br>
    Model serving, inference optimization, batching, quantization, caching, GPU resource management, throughput, latency, and inference cost optimization.
  </div><br>
  <div style="padding: 14px 12px; border-bottom: 1px solid #e5e7eb;">
    <img src="assets/ai-architect-knowledge-map/7-cross-cutting-responsibilities.png" alt="7. Cross-cutting responsibilities"><br>
    <strong>Security, Governance &amp; Responsible AI</strong><br><br>
    Data privacy, access control, threat modeling, prompt-injection defense, model and data security, AI safety, regulatory requirements, and AI governance.
  </div><br>
  <div style="padding: 14px 12px;">
    <img src="assets/ai-architect-knowledge-map/8-business-and-leadership.png" alt="8. Business and leadership"><br>
    <strong>Business &amp; Architectural Decision-Making</strong><br><br>
    Business requirements, stakeholder communication, feasibility assessment, build-versus-buy decisions, cost-benefit analysis, technical leadership, documentation, and architectural decision records.
  </div>
</div>

### Required Depth of Knowledge

Not every subject requires the same level of expertise.

| Discipline | Expected proficiency |
| --- | --- |
| **System Design & Solution Architecture** | **Deep** |
| **AI/ML, LLMs, RAG & Agents** | **Deep** |
| Data Architecture & Engineering | Strong working knowledge |
| Cloud, DevOps, MLOps & LLMOps | Strong working knowledge |
| Inference Engineering | Strong working knowledge; deeper for model-serving roles |
| Security, Governance & Responsible AI | Strong working knowledge |
| **Business & Architectural Decision-Making** | **Deep** |

For example:

- An AI Architect should understand how to design a scalable data pipeline without necessarily implementing every data-engineering component.
- Understanding model training and fine-tuning trade-offs is essential, but most AI Architect roles do not require building foundation models from scratch.

### Recommended Learning Order

For someone who already has an AI or data-science background:

1. **System Design — LLD and HLD**
   - Build foundations in software architecture, distributed systems, scalability, reliability, and security.
2. **Data Architecture and Cloud Engineering**
   - Understand data platforms, pipelines, cloud services, infrastructure, and system integration.
3. **DevOps, MLOps, and LLMOps**
   - Learn how AI systems are deployed, monitored, evaluated, and maintained in production.
4. **Inference Engineering and AI System Architecture**
   - Design end-to-end AI systems involving model serving, orchestration, retrieval, evaluation, and performance optimization.
5. **Solution Architecture**
   - Expand from individual AI systems to complete business solutions involving requirements, integrations, technology selection, cost, and architectural trade-offs.

> Solution architecture can be studied alongside system design; these disciplines are complementary rather than strictly sequential.

### AI Architect's Defining Capability

The knowledge areas above form a comprehensive technical foundation. The additional competencies that must remain explicit are **security**, **AI governance**, **business requirements**, **architectural decision-making**, and **stakeholder communication**.

> **Bottom line:** An AI Architect is defined not by knowing every technology in depth, but by the ability to translate business requirements into secure, reliable, scalable, and cost-effective AI solutions—and to justify the architectural decisions behind them.

## From Design to Production

> **Production turns design assumptions into evidence. Test the design, release it in stages, and use what you learn to change it.**

Return to the [online-store flash sale](Distributed-Systems-Building-Blocks.md#worked-example-flash-sale). Browsing and recommendations may degrade during a surge. Checkout must still preserve accepted orders and prevent double charges. That distinction guides what to test, what to monitor, and which changes to stop.

![Production feedback loop. Design sets the assumptions. Test checks expected load and failures. Release puts the change in front of users in stages. Observe measures user outcomes. Learn reviews the evidence. Revise changes the design or its controls and starts the loop again.](assets/production-feedback-loop.svg)

### Production Readiness

Turn a capacity estimate into a testable claim. For the sale, record the peak request rate, the expected mix of browsing and checkout, the data volume, and latency and success targets. Test with realistic concurrency, payloads, and dependency behavior. Include a warm cache, a cold cache, and a failure scenario. The result says what the system handled **under those conditions**.

| Readiness question | Flash-sale example |
| --- | --- |
| **What must keep working?** | Preserve order and payment correctness. Recommendations can be temporarily unavailable. |
| **What will saturate first?** | Watch database connections, queue backlog, and checkout latency as traffic rises. Keep capacity available for checkout. |
| **How will we recover?** | Name the owner of each critical dependency. Rehearse the failover or restore and verify that the restored system can serve the required workload. |

**Fault-testing example.** In staging with synthetic orders, simulate a slow Recommendations dependency during representative checkout traffic. Expect Recommendations to time out within its budget and the page to continue without suggestions. Check checkout success, latency, and order correctness. Stop the exercise if it affects components outside its agreed scope, breaches the test's checkout limit, or produces a duplicate order. Remove the fault and verify recovery. If a cache failure is tested separately, cap fallback traffic to what the database can handle. [Fault tolerance patterns](Distributed-System-Attributes.md#fault-tolerance) · [Cache failure and recovery](Distributed-Cache.md#failures-security-and-operations) · [Chaos Mesh experiment scope](https://chaos-mesh.org/docs/define-chaos-experiment-scope/)

### Safe Releases and GitOps

| Practice | Job in the release |
| --- | --- |
| **CI/CD** | Run tests, validate configuration, build the artifact, and automate approved release steps. |
| **Infrastructure as code** | Define and provision infrastructure through tools such as Terraform or CloudFormation. |
| **GitOps** | Declare the desired deployment state in version control. A controller such as Argo CD or Flux pulls the desired state and reconciles the running environment toward it. |
| **Progressive delivery** | Control how traffic reaches the new version. Argo Rollouts can stage a Kubernetes release and evaluate configured promotion or rollback signals. |

[OpenGitOps principles](https://opengitops.dev/) · [Argo CD](https://argo-cd.readthedocs.io/en/stable/) · [Flux](https://fluxcd.io/flux/) · [Argo Rollouts](https://argoproj.github.io/argo-rollouts/)

- **Canary.** Send an illustrative 5% of recommendation traffic to the new version. Compare its errors, latency, and recommendation quality with the stable version using enough observations to make a decision. Promote in stages if the checks pass. Stop and route traffic back when the release exceeds its limits.
- **Blue-green.** Keep two deployable environments. Verify the new one and switch traffic to it. Keep the previous environment available for a switch back, with the capacity and data compatibility that requires.

Traffic rollback changes which application version serves requests. Handle persisted writes and database schema changes separately. For example, add a compatible field first so both versions can read and write during the rollout. Delay removing the old field until the rollback window is closed. A controller can replace an unhealthy pod, while recovery of incorrect data needs its own plan. [Weighted traffic and canaries](Distributed-Systems-Building-Blocks.md#worked-example-flash-sale)

### Error Budgets and Incident Learning

An **error budget** tells you how much user-visible failure the SLO allows over its measurement window. For a checkout target of **99.9% successful requests over 30 days**, suppose there were **100,000 eligible requests**. The allowed failure rate is **0.1%**, so the budget is **100 failures**. With **40 failures**, **40%** of the budget is used and **60 failures** remain at that request volume. Define eligible requests and failure classifications before interpreting the number.

A team can agree in advance to slow risky releases when the budget burns quickly and prioritize reliability work if it is exhausted. An incident page can use short-window signals to catch an active failure. The longer-window budget helps decide what to do next about releases and reliability. [SLIs, SLOs, and SLAs](API-Design-Microservices-Security-and-Observability.md#metrics-in-a-distributed-system) · [Google SRE error-budget policy](https://sre.google/workbook/error-budget-policy/)

**Worked incident.** Checkout latency rises while recommendations wait on a slow dependency. The on-call team pauses recommendations, checks checkout recovery in the user-facing metrics, and records the timeline. A **blameless postmortem** explains the customer impact and the conditions that let the problem spread. For example, the page waited for an optional response and the release tests covered only healthy dependencies. The Storefront team assigns an owner and due date to add a timeout and a degradation test. The owner reruns the same staging scenario to confirm checkout stays within its target. [Worked telemetry investigation](API-Design-Microservices-Security-and-Observability.md#worked-incident-and-recall) · [Google SRE postmortem practices](https://sre.google/workbook/postmortem-culture/)

### Cost per Successful Order

**FinOps** connects spending with the work the system delivers. Divide the cost attributable to the order workload by its successfully completed orders over the same interval. Compare like-for-like cost categories, such as compute, database, cache, telemetry, and network costs.

| Sales period | Attributable spend | Successful orders | Cost per successful order |
| --- | --- | --- | --- |
| Before | $120 | 10,000 | $0.012, or 1.2¢ |
| After | $180 | 20,000 | $0.009, or 0.9¢ |

Total spending rose while each completed order cost less. Review both measures alongside the checkout SLO. Right-size services from measured load and keep enough minimum capacity for startup time and failure recovery. Consider interruptible capacity for workers that can retry safely. Shared resources can lower per-tenant costs when isolation, quotas, and capacity accounting protect tenants from one another. [FinOps Foundation unit economics](https://www.finops.org/framework/capabilities/unit-economics/) · [Designing for scale](Distributed-System-Attributes.md#designing-for-scale)

### Evolving the Design

- **Change the architecture when evidence warrants it.** Keep module boundaries clear early. Consider extracting Recommendations when it repeatedly needs independent scaling or releases and the team can operate the new service. If cache misses drive database load, compare cache policies under a representative workload and check whether database traffic and latency actually improve. [Monoliths, microservices, and serverless](API-Design-Microservices-Security-and-Observability.md#monoliths-microservices-and-serverless) · [CDNs and origin traffic](Distributed-Systems-Building-Blocks.md#cdns-and-origin-traffic)
- **Match scaling to the demand pattern.** Reactive scaling responds to observed metrics, scheduled scaling adds capacity before a known sale, and predictive scaling uses historical patterns to forecast demand. Compare startup time, forecast errors, headroom, and fallback behavior. Anomaly detectors and AI-assisted diagnosis can surface unusual patterns or likely causes. Engineers check those suggestions against telemetry and release history before making changes. [AWS predictive scaling](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-predictive-scaling.html)
- **Pilot changes with a clear outcome.** Start with a lower-risk workload, such as a serverless report job or an [event-driven](Distributed-Messaging-and-Event-Driven-Architecture.md#work-queues-pubsub-and-retained-logs) notification path. State what should improve, who will operate it, and what would trigger a rollback or a decision to stop the pilot.

### Lessons from Production Case Studies

| Case | What the source documents | Design lesson |
| --- | --- | --- |
| **Netflix** | Chaos Monkey exercises resilience by terminating instances. [Netflix Chaos Monkey](https://netflix.github.io/chaosmonkey/) | Verify that the service continues to work when an instance disappears. |
| **Uber** | Uber moved selected data-lake ingestion from batch jobs to Flink-based streaming and reported fresher data. [Uber Engineering](https://www.uber.com/us/en/blog/from-batch-to-streaming-accelerating-data-freshness-in-ubers-data-lake/) | Measure data freshness where people use the data. Downstream processing can still add delay. |
| **Twitter** | Twitter described front-end servers at interconnection points close to customers as part of its infrastructure at scale. [Twitter Engineering](https://blog.x.com/en/engineering/the-infrastructure-behind-twitter-scale) | Use measurements of geography, traffic paths, and latency to decide where to place capacity. |
| **Equifax** | The GAO account identifies problems in finding and patching vulnerable assets, detecting activity, segmenting access, and governing data. [U.S. GAO report](https://www.gao.gov/products/gao-18-559) | Keep an asset inventory, verify that patches landed, and test the controls that limit the impact of a missed patch. |

**Production review checklist**

- Is the capacity claim tied to a representative workload, a user-facing SLO, and a reproducible test?
- Have we tested dependency failures, safe fallbacks, and recovery, with an owner for each critical system?
- Can we stop a rollout and recover application traffic and stored data as needed?
- Can we see user impact and unit cost, and will someone check that incident follow-ups worked?

> **Use measured workload, failure, and cost evidence to decide what to change next.**

## References

- Responsibility boundaries: [AWS shared responsibility](https://aws.amazon.com/compliance/shared-responsibility-model/), [Azure shared responsibility](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility).
- AWS networking and request routing: [Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.html), [Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html).
- VM groups and scaling: [EC2 Auto Scaling capacity limits](https://docs.aws.amazon.com/autoscaling/ec2/userguide/asg-capacity-limits.html), [Azure Virtual Machine Scale Sets](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview), [Google Cloud instance groups](https://docs.cloud.google.com/compute/docs/instance-groups).
- Managed PostgreSQL: [RDS Multi-AZ deployments](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html), [Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/overview), [Cloud SQL for PostgreSQL](https://docs.cloud.google.com/sql/docs/postgres/introduction).
- Managed caches: [Amazon ElastiCache](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/WhatIs.html), [Azure Managed Redis](https://learn.microsoft.com/en-us/azure/redis/overview), [Memorystore for Redis](https://docs.cloud.google.com/memorystore/docs/redis/memorystore-for-redis-overview).
- Infrastructure automation: [Terraform](https://developer.hashicorp.com/terraform/intro), [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html), [Bicep](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview).
