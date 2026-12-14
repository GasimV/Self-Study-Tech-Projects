# Solution Architecture Document (SAD)

> A **Solution Architecture Document (SAD)** explains how a proposed solution meets business requirements. It records what to build, buy or reuse, why those choices fit, how the systems work together and how teams will deliver and operate them.

A customer pays for the last phone in stock. The payment provider takes too long to reply. Should the store sell the phone to the next shopper? A business owner, a developer and a support agent all need the same answer. The SAD connects the business rule, the design that enforces it and the procedure for resolving an uncertain payment.

## Table of Contents

- [Purpose of the SAD](#purpose-of-the-sad)
  - [Who Uses the Document?](#who-uses-the-document)
  - [What the Document Must Accomplish](#what-the-document-must-accomplish)
- [Views of the SAD](#views-of-the-sad)
- [Structure of the SAD](#structure-of-the-sad)
  - [1. Solution Overview](#1-solution-overview)
    - [1.1 Solution Purpose](#11-solution-purpose)
    - [1.2 Solution Scope](#12-solution-scope)
      - [1.2.1 In Scope](#121-in-scope)
      - [1.2.2 Out of Scope](#122-out-of-scope)
    - [1.3 Solution Assumptions](#13-solution-assumptions)
    - [1.4 Solution Constraints](#14-solution-constraints)
    - [1.5 Solution Dependencies](#15-solution-dependencies)
    - [1.6 Key Architecture Decisions](#16-key-architecture-decisions)
  - [2. Business Context](#2-business-context)
    - [2.1 Business Capabilities](#21-business-capabilities)
    - [2.2 Key Business Requirements](#22-key-business-requirements)
      - [2.2.1 Key Business Processes](#221-key-business-processes)
      - [2.2.2 Business Stakeholders](#222-business-stakeholders)
    - [2.3 Non-Functional Requirements](#23-non-functional-requirements)
      - [2.3.1 Scalability](#231-scalability)
      - [2.3.2 Availability and Reliability](#232-availability-and-reliability)
      - [2.3.3 Performance](#233-performance)
      - [2.3.4 Portability](#234-portability)
      - [2.3.5 Security](#235-security)
      - [2.3.6 Capacity](#236-capacity)
  - [3. Conceptual Solution Overview](#3-conceptual-solution-overview)
    - [3.1 Conceptual and Logical Architecture](#31-conceptual-and-logical-architecture)
  - [4. Solution Architecture](#4-solution-architecture)
    - [4.1 Information Architecture](#41-information-architecture)
      - [4.1.1 Information Components](#411-information-components)
    - [4.2 Application Architecture](#42-application-architecture)
      - [4.2.1 Application Components](#421-application-components)
    - [4.3 Data Architecture](#43-data-architecture)
      - [4.3.1 Data Flow and Context](#431-data-flow-and-context)
    - [4.4 Integration Architecture](#44-integration-architecture)
      - [4.4.1 Interface Components](#441-interface-components)
    - [4.5 Infrastructure Architecture](#45-infrastructure-architecture)
      - [4.5.1 Infrastructure Components](#451-infrastructure-components)
    - [4.6 Security Architecture](#46-security-architecture)
      - [4.6.1 Identity and Access Management](#461-identity-and-access-management)
      - [4.6.2 Application Threat Model](#462-application-threat-model)
  - [5. Solution Implementation](#5-solution-implementation)
    - [5.1 Development](#51-development)
    - [5.2 Deployment](#52-deployment)
    - [5.3 Data Migration](#53-data-migration)
    - [5.4 Application Decommissioning](#54-application-decommissioning)
  - [6. Solution Management](#6-solution-management)
    - [6.1 Operational Management](#61-operational-management)
      - [6.1.1 Monitoring and Alerts](#611-monitoring-and-alerts)
      - [6.1.2 Support and Incident Management](#612-support-and-incident-management)
      - [6.1.3 Disaster Recovery](#613-disaster-recovery)
    - [6.2 User Onboarding](#62-user-onboarding)
      - [6.2.1 User System Requirements](#621-user-system-requirements)
  - [7. Appendix](#7-appendix)
    - [7.1 Open Items](#71-open-items)
    - [7.2 Proof-of-Concept Findings](#72-proof-of-concept-findings)
- [Life Cycle of the SAD](#life-cycle-of-the-sad)
  - [Document Control and Traceability](#document-control-and-traceability)
- [SAD Best Practices and Common Pitfalls](#sad-best-practices-and-common-pitfalls)
- [IT Procurement Documentation for a Solution Architecture](#it-procurement-documentation-for-a-solution-architecture)
  - [Choosing an RFI, RFP or RFQ](#choosing-an-rfi-rfp-or-rfq)
  - [Eight Contributions to a Proposal](#eight-contributions-to-a-proposal)
  - [Worked Procurement Example — Cloud CRM](#worked-procurement-example--cloud-crm)
- [Summary and Final Mental Model](#summary-and-final-mental-model)
- [Solution Architect’s SAD Completion Checklist](#solution-architects-sad-completion-checklist)
- [Further Reading](#further-reading)

## Purpose of the SAD

A solutions architect prepares the document with the people who will fund, use, build and support the solution. Review it before committing resources. Record the agreement, dissent, unresolved risks and evidence behind important decisions so that a new team member can understand them later.

**From a business need to a working solution**

![Business goals inform solution and system decisions. The SAD records decisions and evidence. Engineering and operational feedback lead to revisions.](assets/sad/decision-path.svg)

[Open full-size SVG](assets/sad/decision-path.svg)

| Concept | Question in the order example |
| --- | --- |
| Business requirements | How do we prevent two customers from buying the last phone? |
| Solution architecture | Which storefronts, inventory systems, payment providers and carriers must work together? |
| System architecture | Which service owns reservations and which interfaces may change them? |
| System design | How should concurrent requests, retries and timeouts behave? |
| Solution Architecture Document | Where can a reviewer find the rule, alternatives, agreed decision and acceptance test? |
| Engineering and implementation | How do we build, deploy, test and operate the reservation mechanism? |

**How the documents fit together.** A business requirements document (BRD) records the need and acceptance criteria. The SAD links those requirements to the high-level design (HLD), including system boundaries, data flows and operating responsibilities. An architecture decision record (ADR) preserves the alternatives and consequences of one important choice. A Software Architecture Document can describe the internal structure of an individual application. Low-level design (LLD) documents carry the classes, detailed algorithms, pseudocode and interface contracts. Here, **SAD** always means *Solution Architecture Document*.

C4 provides views at different levels of detail. Unified Modeling Language (UML) provides diagrams for structures and behaviors. Use a simple block diagram in a tool such as Microsoft Visio for a business discussion, then link the detailed technical view. [Architecture scope](Understanding-System-Design.md#system-design-vs-solution-architecture) · [C4 diagrams](https://c4model.com/diagrams)

### Who Uses the Document?

| Reader | What the SAD helps them decide or verify |
| --- | --- |
| Sponsor and senior management | Expected value, costs, funding, risks and whether to proceed |
| Customers, client representatives and end users | Whether shopping, order tracking and support meet their needs |
| Product Owner and business analyst | Scope, business rules, stakeholder priorities and links to detailed requirements |
| Project manager | Dependencies, effort, milestones, staffing and delivery impact |
| Solution and system architects | System selection, interfaces, cross-system trade-offs and end-to-end acceptance |
| Software, data, infrastructure and security architects | Domain decisions, shared controls and compatibility across interfaces |
| Developers, testers and database administrators | Implementation boundaries, schemas, test scenarios, migration and integrity |
| DevOps, operations and support | Release procedures, monitoring, recovery, ownership and escalation |
| Vendors and partners | Interface obligations, service levels, delivery dates and acceptance evidence |

A small team may combine roles. Name the decision owner and reviewer for each concern. [Architecture Roles and Technical Leadership](Architecture-Roles-and-Technical-Leadership.md)

### What the Document Must Accomplish

- **Communicate and agree.** Give everyone an end-to-end overview and the views they need to design, build, test and deploy the solution.
- **Trace decisions.** Connect requirements to components, constraints, assumptions, risks and tests. Link technology comparisons, market research and proof-of-concept (PoC) results to the decisions they influenced.
- **Plan delivery.** Identify work, dependencies, skills, costs and deadlines early enough to adjust scope.
- **Plan continuity.** Explain how business processes continue after launch, during maintenance and during an outage.
- **Keep a history.** Record the current state, target state, migration steps and changes to the agreement. This preserves knowledge when people leave.

For a new product, document the starting assumptions. For a modernization or cloud migration, show what already exists. For example, the **current state** has separate marketplace and store stock updates. The **target state** uses one reservation authority. During **transition**, compare reads in both systems, move writers in a controlled cutover and retire the old writer only after reconciliation.

## Views of the SAD

**Figure 16.1 · Seven views of a solution**

![Business, logical, process, deployment, implementation, data and operational perspectives surround the same solution architecture document.](assets/sad/views.svg)

[Open full-size SVG](assets/sad/views.svg)

A **view** answers a stakeholder’s question. A **section** is where the answer is recorded. A payment timeout appears in the process, data and operational views, even though each view explains a different decision.

| View | Readers and decisions | Example artifact |
| --- | --- | --- |
| **Business** or use case | Sponsors and product teams agree on value, users, business scenarios and required resources. | Capability map showing assisted and self-service ordering |
| **Logical** | Designers and business analysts identify modules, responsibilities, interactions and dependencies that affect build order. | In banking, a security module verifies access, an account module supplies details and a loan module accepts an application. A module can later become a service. |
| **Process** | Business owners and engineers check decisions, timing and alternative outcomes. | Activity diagram for loan approval, state diagram for an account, sequence diagram for a payment |
| **Deployment** | Infrastructure and DevOps teams place applications and dependencies on production nodes. | A simple physical map for sponsors and a UML deployment diagram showing firewalls, load balancers, servers and databases for operators |
| **Implementation** | Technical leads compare three-tier, N-tier and event-driven designs, languages, staffing and skills. | Record the costs and benefits of Java versus Node.js. Link the development team’s class diagrams. |
| **Data** | Data owners and engineers check flow, storage, integrity, access, reporting and analytics. | Entity-relationship diagram (ERD) and order-event flow |
| **Operational** | Support teams agree on service commitments, maintenance and continuity. | Dashboard, alerts, incident procedures, patch and bug-fix plans, backup and recovery tests |

Add separate physical, network or security-control views when the people responsible need finer detail.

## Structure of the SAD

The following seven numbered sections form a reusable template. Adapt it to the project and link to detailed specifications where they already exist. For each decision, identify who owns it, what evidence supports it and what could change it. The retailer, order IDs, targets and review records below are illustrative.

**Figure 16.2 · Document structure**

![Two-column outline of the seven sections and their subsections. The table of contents above links to each heading.](assets/sad/contents.svg)

[Open full-size SVG](assets/sad/contents.svg)

### 1. Solution Overview

A customer can order through the retailer’s website or an online marketplace and ask customer service for help. The retailer records the sales order, checks stock, processes payment and coordinates fulfillment. The customer receives a shipment notification and can see the result in their account.

**Figure 16.3 · E-commerce solution overview**

![Shopping channels and customer service feed order management. The capability map includes payment, tax, transport, fulfillment, shipment, promotions, notifications, returns and cancellation.](assets/sad/overview.svg)

[Open full-size SVG](assets/sad/overview.svg)

The **sales order** records the purchase. **Inventory data** determines which items can be reserved. The **shipment notification** tells the customer when goods leave the warehouse. Promotions apply discounts, tax depends on items and location, and payment collects the resulting total. Fulfillment covers picking and packing. Transport arranges the carrier and shipment hands over the parcel. Notifications cover status changes, including cancellation before shipment. Returns handle goods after delivery.

#### 1.1 Solution Purpose

Tell sponsors which business problem justifies the investment. The retailer wants to automate supply-chain order management, reduce manual errors and improve fulfillment speed and customer satisfaction. Compare order completion time, stock-related cancellations and support contacts with the current baseline.

#### 1.2 Solution Scope

Record the release boundary with the Product Owner so that teams can estimate the work.

##### 1.2.1 In Scope

Automate order placement through shipment notification. Include inventory reservation, payment, tax, promotions, order status, pre-shipment cancellation and carrier integration.

##### 1.2.2 Out of Scope

The wider business handles returns and post-delivery feedback. Existing teams continue those processes in this release. Record their handoff points so support knows where to send customers.

#### 1.3 Solution Assumptions

An assumption is something the team expects to be true and must verify.

| Assumption | Owner and validation |
| --- | --- |
| Sites have enough bandwidth for live stock updates. | Network team measures throughput and delay at peak hours. |
| Marketplace and carrier systems support the required integrations. | Integration lead tests sample orders, cancellations and tracking updates. |
| Customers can use supported digital payment methods. | Product team checks payment coverage for each target market. |

#### 1.4 Solution Constraints

A constraint limits the available choices. List the fixed budget, release deadline, staffing, legacy interfaces and applicable industry or government obligations. Record the risk and mitigation beside each. A nightly inventory feed risks overselling, so require a live reservation check before accepting a purchase. Have privacy and payment owners confirm the applicable controls in [Security Architecture](#46-security-architecture).

#### 1.5 Solution Dependencies

Describe what the platform needs from others and who relies on its outputs. Inventory supplies current stock. Payment gateways authorize or decline charges. Shipping partners such as UPS or FedEx accept shipments and provide tracking. Assign an owner, expected response time and outage behavior to each dependency.

#### 1.6 Key Architecture Decisions

For each significant problem, record the decision date, owner, status, options, evidence, benefits, drawbacks and conditions for review.

| ADR | Requirement | Choice and alternative | Consequence |
| --- | --- | --- | --- |
| ADR-01 | Handle variable order volumes | Use elastic cloud capacity instead of buying peak capacity up front. | Lower initial investment and flexible scaling bring recurring costs that need monitoring. |
| ADR-02 | Integrate several marketplaces and carriers | Agree on versioned APIs first. Compare custom point-to-point integrations. | Partners can reuse contracts. The team must manage versions, compatibility and support. |
| ADR-03 | Prevent overselling | Use one inventory owner with conditional reservations. A replicated read alone can be stale. | Checkout depends on that owner. Pause confirmation when a reservation is uncertain. |

### 2. Business Context

#### 2.1 Business Capabilities

Describe what the business can do and the customer benefit. Catalog discovery helps customers find items. Stock reservation makes delivery promises credible. Payment reconciliation resolves uncertain charges. Fulfillment and tracking give support staff a shared account of each order.

#### 2.2 Key Business Requirements

Give each requirement an ID, business owner, expected outcome and link to its detailed acceptance criteria in the project’s BRD. For **BR-01**, accept an order only after reserving stock. For **BR-02**, collect payment once per purchase. For **BR-03**, notify the customer of shipment or decline and retain the outcome for support.

##### 2.2.1 Key Business Processes

**Figure 16.4 · Order processing**

![Stock confirmation leads to reservation, charge and shipment. Unavailable stock triggers decline and procurement. Uncertain payments wait for reconciliation.](assets/sad/order-process.svg)

[Open full-size SVG](assets/sad/order-process.svg) · [PlantUML source](assets/sad/order-process.puml)

1. Receive order **481** for one phone and check inventory.
2. If available, process the order, apply discounts and tax, and reserve the item in one conditional stock update. A competing order may have taken the last unit since the initial read.
3. If stock is unavailable, decline the order and notify procurement. Skip the charge.
4. Use a stable payment reference. On success, pick, pack and ship. On a definitive decline, release the reservation. If the provider times out, hold the order and reconcile the reference before trying another charge.
5. Save the outcome and a pending notification together. Send the message and record its delivery status. This ordering lets support recover a failed notification without repeating payment or shipment.

Link the business process specification for variations such as a cancellation after authorization but before shipment.

##### 2.2.2 Business Stakeholders

Name the sponsor, customer representatives, business analysts, fulfillment and support teams, developers, vendors, carriers and payment partners. Record who approves the process and who is indirectly affected. For order 481, Finance owns reconciliation and Operations owns unresolved-order alerts. See [who uses the document](#who-uses-the-document).

#### 2.3 Non-Functional Requirements

Turn quality expectations into measurable acceptance criteria. The figures below are study assumptions. Confirm the workload, measurement window and target with business and technical owners. [Distributed System Attributes](Distributed-System-Attributes.md)

##### 2.3.1 Scalability

**NFR-01.** Increase the offered load from 1,000 to 10,000 transactions per second (TPS) during a sale. Define the browse and checkout mix, ramp time and sustained peak duration. Load-test replica growth and downstream limits together.

##### 2.3.2 Availability and Reliability

**NFR-02.** For a time-based 99.99% availability target over a 30-day month, the downtime budget is `30 × 24 × 60 × 0.0001 = 4.32 minutes`, about four minutes and nineteen seconds. Specify how partial outages count. Test reliability separately by interrupting an order and checking that recovery preserves the reservation and avoids a duplicate charge.

##### 2.3.3 Performance

**NFR-03.** At the agreed peak workload, at least 95% of catalog page loads should finish within three seconds. Measure from the customer’s device and include cold-cache requests.

##### 2.3.4 Portability

**NFR-04.** Support the agreed iOS and Android versions. Test the same browse, checkout and tracking scenarios on both. Record platform-specific work and dependencies.

##### 2.3.5 Security

**NFR-05.** Require an authorization check on each order read. Test that a customer cannot retrieve another account’s order, including through cached responses.

##### 2.3.6 Capacity

**NFR-06.** State maximum simultaneous users, request rate, order volume, data growth and acceptable response time for a fixed deployment. For example, 10,000 TPS sustained for ten minutes produces six million transactions. Count actual orders separately from page reads. Capacity describes what the provisioned system can handle. Scalability describes how that changes as resources change.

### 3. Conceptual Solution Overview

#### 3.1 Conceptual and Logical Architecture

Give business and technical reviewers a shared picture before choosing servers or libraries. The selected C4 containers show three customer channels and the services they use for account, stock and shipping lookups.

**Figure 16.5 · Conceptual architecture**

![Mobile, website and in-store point-of-sale clients access account, shipping and inventory services through a gateway. Each service owns its data.](assets/sad/conceptual.svg)

[Open full-size SVG](assets/sad/conceptual.svg) · [PlantUML source](assets/sad/conceptual.puml)

A **system context** view would place the retailer among customers, marketplaces and partners. This **container view** opens the platform. Storefront staff use a point-of-sale (POS) application. The example routes all three clients through the gateway for consistent access checks. Separate database symbols describe ownership. Several logical stores can share infrastructure. The checkout workflow and external partners appear in sections 4.2 and 4.4.

### 4. Solution Architecture

#### 4.1 Information Architecture

##### 4.1.1 Information Components

Show customers and UX designers how people find information. A **taxonomy** groups products under meaningful labels. A **sitemap** shows paths through the site. A **wireframe** sketches the content and controls on a page so designers can refine the interaction.

**Figure 16.6 · Store navigation**

![Root links to Home, Products, About Us, Contact Us and My Account. Products includes groceries, toys, clothing and electronics. My Account contains profile, orders and payments.](assets/sad/sitemap.svg)

[Open full-size SVG](assets/sad/sitemap.svg)

From the root, a shopper reaches phones in three selections, **Products → Electronics → Phones**. A returning shopper finds order 481 through **My Account → Orders**. Information architecture explains how customers find the order. Data architecture explains how the platform records and retrieves it.

#### 4.2 Application Architecture

##### 4.2.1 Application Components

Document the application responsibilities, interfaces and technology choices that developers will use for detailed design. This AWS example focuses on browsing and checkout. The application origin groups the gateway, load balancer and application replicas for readability.

**Figure 16.7 · AWS application architecture**

![Route 53 resolves the storefront. CloudFront uses S3 and an application origin. Services inside a VPC use ElastiCache, DynamoDB, OpenSearch and S3.](assets/sad/aws-application.svg)

[Open full-size SVG](assets/sad/aws-application.svg)

1. **Open the site.** Amazon Route 53 resolves the storefront hostname. The browser connects to Amazon CloudFront using HTTPS.
2. **Load content.** CloudFront serves cached assets and fetches missing product images from Amazon S3. It forwards dynamic requests to the application origin. [CloudFront delivery](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
3. **Build the page.** Inside the virtual private cloud (VPC), the application uses profile and shopping history to render the page. The recommendation service suggests products. Amazon ElastiCache holds scoped session and frequently accessed catalog data.
4. **Search the catalog.** Amazon OpenSearch Service, previously called Amazon Elasticsearch Service, indexes product data from DynamoDB. Refresh the index as products change. Verify current price and inventory at checkout. [AWS service history](https://aws.amazon.com/opensearch-service/faqs/) · [DynamoDB integration](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/OpenSearchIngestionForDynamoDB.html)
5. **Purchase securely.** Forward the authenticated cart request to checkout over TLS. Bypass shared caching for personalized checkout traffic. DynamoDB stores catalog, profile and transaction records with service-specific access controls.
6. **Analyze use.** Store permitted clickstream events, product interactions and application logs in a separate S3 destination for reporting. Control access and retention independently of public images.

For modernization, inventory each application module. Include a reason and owner for its disposition.

| Disposition | Retail example | Verification |
| --- | --- | --- |
| Retain | Keep the existing ERP integration. | Check contract compatibility. |
| Replatform | Move the catalog to managed infrastructure. | Compare record counts and latency. |
| Transform | Replace manual stock updates with a reservation API. | Race two orders for one item. |
| Retire | Close the obsolete stock writer after cutover. | Confirm no live callers or scheduled jobs remain. |

#### 4.3 Data Architecture

##### 4.3.1 Data Flow and Context

Give database administrators and developers an inventory of entities, fields, data types, relationships, ownership and retention rules. The following logical model focuses on the order timeline.

**Figure 16.8 · Order events and processing history**

![Each processing record references one event and one order. An order or event can occur in multiple processing records.](assets/sad/order-events.svg)

[Open full-size SVG](assets/sad/order-events.svg) · [PlantUML source](assets/sad/order-events.puml)

- **Event** describes the occurrence, including type, name and location.
- **Order** records the order number, type, quantity, date and shipping address. The example uses `Order_Date` for the date described in the chapter. A production order with several products also needs line items.
- **Order_Processing** links an event to an order at a particular time. A primary key (PK) identifies a row. A foreign key (FK) references another row. Read the crow’s foot as “many” and the circle as “optional.” Two one-to-many links permit a many-to-many relationship. One dispatch can include several orders, and order 481 can have several events.

**Read one row.** When the warehouse dispatches order 481, `Order_ID` points to the order record and `Event_ID` points to the dispatch event. The linking row has its own identifier, `Processing_EventID`, and records when the dispatch applied to this order in `Order_Event_date`. If the parcel also contains order 482, a second row links that order to the same event.

A relational implementation can enforce foreign keys. In DynamoDB, one possible access pattern groups records by `ORDER#481` with timestamped event sort keys. The application maintains logical references and guards against duplicate event IDs. [Database modeling and storage](Databases-and-Storage.md)

```mermaid
flowchart LR
    Order["Order 481"] --> Stock{"Stock reserved?"}
    Stock -->|Yes| Pay["Payment"]
    Stock -->|No| History["Order history"]
    Pay -->|Confirmed| Ship["Shipment"]
    Pay -->|Declined or pending| History
    Ship --> History
    History -->|Approved events| Report["Reporting"]
```

Inventory owns reservations, the payment provider supplies the charge outcome and Shipping owns the tracking number. Record each change against the order. Send only the fields needed for analytics, and define how to reconcile late or duplicate events. [Queues and retained logs](Distributed-Messaging-and-Event-Driven-Architecture.md)

#### 4.4 Integration Architecture

##### 4.4.1 Interface Components

An **upstream** system supplies data to the component under discussion. A **downstream** system consumes its output. A partner can play both roles. Checkout sends a charge request and receives a payment outcome.

**Figure 16.9 · Integration architecture**

![Shoppers and sales representatives work with the storefront and ERP. Vendors provide catalog updates. Payment, location and analytics services exchange data with the platform.](assets/sad/integrations.svg)

[Open full-size SVG](assets/sad/integrations.svg)

Identify each external dependency and the team that can act when it fails. These example agreements show when a caller waits for an API, when a consumer handles an event later and when a scheduled file is adequate.

| Source → destination | Data and timing | Mechanism and access | Failure response | Owner |
| --- | --- | --- | --- | --- |
| Vendor platform → catalog | Product changes, hourly | Signed batch file, restricted transfer account | Quarantine bad rows and retain prior version | Merchandising |
| Storefront → locator | Nearby stores, on demand | HTTPS API, scoped client credentials | Allow manual location selection | Store operations |
| Checkout ↔ payment provider | Charge and status, per order | Authenticated HTTPS and verified callbacks | Reconcile by payment reference | Finance |
| Warehouse ↔ carrier | Shipment and tracking, per dispatch | Partner API and status events, service identity | Retry safely and flag overdue updates | Fulfillment |
| Application → enterprise resource planning (ERP) system | Sales records, per confirmed order | Durable events, restricted consumer identity | Deduplicate and replay | Integration team |
| Sales data → analytics → reports | Aggregates, daily | Scheduled read with a reporting role | Mark stale reports and rerun | Data team |

Link each interface to its contract, version, data owner, timeout and change process. For example, a sales representative checks ERP while customer service checks the storefront. Both should see the same order reference. [API and messaging choices](API-Design-Microservices-Security-and-Observability.md)

#### 4.5 Infrastructure Architecture

##### 4.5.1 Infrastructure Components

The infrastructure team needs to see where software runs, how nodes connect and what must be provisioned. This UML view illustrates a **relational deployment alternative**. The application uses a Java Database Connectivity (JDBC) driver for the relational database. The DynamoDB design in Figure 16.7 uses the AWS service API.

**Figure 16.10 · Production deployment**

![Desktop and mobile clients reach a load balancer over HTTPS. Web and application tiers communicate privately. The application uses a JDBC driver and TLS to reach a relational database.](assets/sad/deployment.svg)

[Open full-size SVG](assets/sad/deployment.svg) · [PlantUML source](assets/sad/deployment.puml)

| Inventory | Details the infrastructure team records |
| --- | --- |
| Compute and storage | Server counts per zone, CPU, RAM, runtime versions, database configuration, disk throughput, replicas and backups |
| Connectivity | DNS, subnets, routing, switches or virtual equivalents, firewalls, load balancer health checks, permitted flows and TLS endpoints |
| Environments | Development, test, staging and production differences, access boundaries, scaling thresholds, owners and failover locations |

A deployment box can represent a replicated tier. Size each tier from measurements and test loss of one instance. [Networking fundamentals](Networking-Fundamentals-for-System-Design.md) · [Load balancers](Distributed-Systems-Building-Blocks.md#load-balancers) · [Caching](Distributed-Cache.md)

#### 4.6 Security Architecture

##### 4.6.1 Identity and Access Management

Security reviewers need to know who can access each resource, how access is granted and how it is revoked. Use a customer identity provider for shoppers and an employee directory such as Active Directory (AD) for staff. Authenticate the caller, then authorize the requested operation on the particular order. Assign scoped service identities and review permissions as roles change. [Identity and Access Management](Identity-and-Access-Management.md)

```mermaid
flowchart TD
    User["Shopper or employee"] -->|HTTPS| Edge
    subgraph Public["Public entry boundary"]
        Edge["Web application firewall and gateway"]
    end
    subgraph Private["Private application boundary"]
        Service["Checkout and ownership checks"]
        Service -->|Scoped access| Orders[("Order records")]
    end
    Edge -->|Verified identity over TLS| Service
    Service -->|Payment reference over TLS| Provider["External payment provider"]
```

##### 4.6.2 Application Threat Model

List the asset, the boundary it crosses, what can go wrong and who verifies each control.

| Asset and risk | Control and evidence | Owner |
| --- | --- | --- |
| Customer orders exposed to another account | Check ownership on every read, including cache hits. Test two accounts. | Application team |
| User-generated content causing cross-site scripting (XSS) | Encode output for its display context and sanitize allowed HTML. Review rendering tests. | Frontend team |
| Relational data exposed through SQL injection | Use parameterized queries and limited database roles. Verify in code review. | Backend team |
| Network exposure or disruption | Restrict flows with firewalls. Review intrusion detection (IDS) alerts and intrusion prevention (IPS) policy. Use web application firewall (WAF) rules and distributed denial-of-service (DDoS) protection at ingress. | Network and security teams |
| Customer data exposed in transit, storage or backups | Use HTTPS with TLS, encryption at rest, controlled key access and rotation. Test restoration and exclude secrets from logs. | Platform and data teams |

Use current TLS terminology for connections described as SSL in older diagrams. Select supported protocols and cryptographic algorithms under the organization’s current security policy. [SSL deprecation](https://www.rfc-editor.org/rfc/rfc7568.html) · [OWASP XSS prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) · [OWASP SQL injection prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

**Compliance scope.** Ask the privacy owner to assess EU General Data Protection Regulation (GDPR) applicability, including establishment, offering goods or services to people in the EU and monitoring behavior there. Document the purpose, retention and deletion path for each personal data category. Assess the Payment Card Industry Data Security Standard (PCI DSS) wherever cardholder data is stored, processed or transmitted and for systems that can affect the security of that environment. Confirm responsibilities with the payment provider even when it handles card entry. [GDPR, Articles 3 and 5](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng) · [PCI Security Standards Council](https://www.pcisecuritystandards.org/standards/pci-dss/)

### 5. Solution Implementation

#### 5.1 Development

The technical lead records languages, frameworks, tools, repository ownership, dependency versions and branching rules. For checkout, a team with existing Java and Spring Boot integrations may prioritize reuse. A Node.js implementation may fit a team sharing TypeScript skills across web and service code. Compare partner library support, runtime performance, staffing and maintenance before committing.

For example, keep code and infrastructure definitions in Git, use short-lived branches with peer review, run contract and integration tests in continuous integration (CI), and tag each approved release. Link class diagrams and pseudocode from the software team’s detailed design.

#### 5.2 Deployment

Explain **how a release reaches the infrastructure** shown in section 4.5. DevOps can use a continuous delivery (CD) pipeline to promote one versioned build between environments. A limited canary release reduces the number of customers affected by a defect but requires two compatible versions during the rollout.

- [ ] Check configuration, secrets, schema compatibility and migration readiness.
- [ ] Test browse, checkout, payment reconciliation and shipment in staging.
- [ ] Release to a small share of production traffic. Compare errors, latency and stuck orders with the previous version.
- [ ] Expand when checks pass. Otherwise stop promotion, restore compatible application and configuration versions, and reconcile in-flight orders.

#### 5.3 Data Migration

| Phase | What the migration lead records | Exit check |
| --- | --- | --- |
| Inventory | Legacy customer, product and open-order tables, CSV partner files, field mappings and retention limits | Owners approve scope and excluded data. |
| Load | Export a consistent snapshot, transform IDs and dates, import with a batch tool and record rejected rows. | Compare counts, order totals and samples by account. |
| Cut over | Capture subsequent changes, pause the old writer, apply the final changes and activate the new writer. | Confirm one writer, reconcile payments and test tracking. |
| Recover | Define the last safe reversal point and how to reconcile writes accepted after cutover. | Rehearse rollback and record elapsed time before launch. |

#### 5.4 Application Decommissioning

List each retiring component, owner, date, dependents, archival obligations and expected savings. For example, keep the legacy stock system read-only through an agreed reconciliation period. Confirm that integrations, scheduled jobs and support tools have moved. Then revoke credentials, terminate licenses and remove infrastructure with owner approval.

If the expected return on investment (ROI) fails to materialize, review actual spend and business outcomes before the next migration wave. Keep a documented export format, supplier exit terms and a tested transition route.

### 6. Solution Management

#### 6.1 Operational Management

Operations owns a maintenance calendar for development, test, staging and production. Record patch cadence, upgrade windows, infrastructure tooling, backup ownership and how security incidents are handled. Test a fix in lower environments before promotion and record the deployed version.

##### 6.1.1 Monitoring and Alerts

For checkout, the **service-level indicator (SLI)** could be the fraction of valid requests completed within the target time. The **service-level objective (SLO)** sets the internal target and measurement window. A **service-level agreement (SLA)** records commitments to customers, exclusions and consequences. Keep request-based measures distinct from the time-based availability budget in section 2.3.2.

| Dashboard signal | Trigger for action | First response |
| --- | --- | --- |
| Catalog page p95 | Sustained breach of the three-second target | Compare cache misses, origin time and the latest release. |
| Pending payments | Oldest case exceeds the agreed reconciliation window | Finance checks provider status using the payment reference. |
| Shipment notifications | Queue age threatens the promised notification time | Operations checks delivery failures and retries pending messages safely. |

##### 6.1.2 Support and Incident Management

Assign support hours, severity levels, escalation contacts and runbooks. For a payment outage, the on-call engineer limits new charges, Finance reconciles uncertain outcomes and Support sends customers a status update. Record the timeline, recovery evidence and follow-up actions. [Service levels and alerting](API-Design-Microservices-Security-and-Observability.md#slis-slos-and-slas)

##### 6.1.3 Disaster Recovery

Agree on the **recovery time objective (RTO)**, how quickly service must return, and the **recovery point objective (RPO)**, how much recent data loss the business can tolerate. Record targets per dataset and prove them with restore and failover exercises. Reconcile recovered orders with payment and carrier records before reopening checkout.

Business process continuity (BPC) covers what people do during recovery. Let customers browse cached catalog entries, suspend uncertain sales and give agents a documented route for urgent inquiries.

#### 6.2 User Onboarding

Specify who provisions accounts, sends invitations, grants roles, supplies training and handles failed activation. Shoppers verify contact details. Store staff receive a role approved by their manager, a POS walkthrough and a support contact.

##### 6.2.1 User System Requirements

Publish supported browsers and mobile versions, POS hardware and peripherals, network requirements, accessibility needs and identity prerequisites. Test a new user’s first purchase and a new agent’s first order lookup using the documented permissions.

### 7. Appendix

#### 7.1 Open Items

Keep a decision log for unresolved questions. Each item needs an owner, due point and consequence.

| Item | Owner and deadline | Impact if unresolved |
| --- | --- | --- |
| Can the carrier deduplicate shipment requests? | Integration lead before pilot | Hold uncertain retries for manual reconciliation. |
| Can the marketplace provide live inventory? | Vendor manager before cutover | Restrict that channel’s stock allocation. |

#### 7.2 Proof-of-Concept Findings

Capture the hypothesis, test setup, observations, limitations and resulting decision. Link benchmark reports, market research, tool comparisons, pricing assumptions and partner responses. The example below is a test plan awaiting evidence.

| Question | Test and acceptance criterion | Evidence and decision |
| --- | --- | --- |
| Can two channels sell the last phone? | Submit simultaneous orders against one unit. Exactly one reservation may succeed. | Pending concurrency test. Revisit ADR-03 if the invariant fails. |
| Can the catalog meet its peak target? | Replay the agreed workload with cold and warm caches. Measure p95 at the client. | Pending load report. Compare capacity and cost before approving ADR-01. |

## Life Cycle of the SAD

**Figure 16.11 · Document life cycle**

![Initiation, requirements, drafting, review, finalization, implementation and maintenance form a loop. A changed requirement starts another review.](assets/sad/lifecycle.svg)

[Open full-size SVG](assets/sad/lifecycle.svg)

| Phase | Participants and activity | Output or example |
| --- | --- | --- |
| Initiation | Sponsor and architect agree on the problem and scope. | Objectives and readers for a new enterprise application |
| Gathering requirements | Business analysts interview users, payment teams and inventory owners. | Prioritized retail needs and measurable quality goals |
| Drafting | Architects map the cloud services, schemas, interfaces and controls. | Reviewable first version with assumptions |
| Review and feedback | Users and specialists walk through real scenarios. | For healthcare, clinicians, administrators and IT review patient data flow and confidentiality. |
| Finalization | Owners resolve feedback and record approvals. | A revised network layout and an agreed baseline |
| Implementation | Developers and project managers compare delivery with the baseline. | Test evidence, deviations and decisions requiring review |
| Maintenance | Operations and architects revisit changes in technology, strategy or privacy rules. | Updated views and a new review cycle for affected decisions |

### Document Control and Traceability

Use version history to retain the reasoning behind the agreement. The entries below illustrate a change record.

| Version | Date | Author | Reviewers | Status | Change |
| --- | --- | --- | --- | --- | --- |
| 0.1 | 2026-04-01 | Solution architect | Product and Operations | Draft | Proposed retail scope |
| 0.2 | 2026-04-08 | Integration lead | Finance and Security | In review | Added payment reconciliation |
| 1.0 | 2026-04-15 | Solution architect | Sponsor and engineering leads | Approved design | Agreed pilot scope and required tests |

A **traceability matrix** lets a reviewer start with a requirement and find its implementation and proof. Design sign-off and the evidence required to launch are separate decisions.

| Requirement | Design decision | Responsible component | Verification |
| --- | --- | --- | --- |
| NFR-03 · Fast browsing | Cache popular products | ElastiCache and application | Cold and warm page-load tests |
| NFR-01 · Traffic growth | Scale horizontally | Load balancer and replicas | Peak-load test with one replica lost |
| NFR-02 · Availability | Distribute replicas across zones | Platform | Simulate a zone outage and measure downtime |
| NFR-04 · Portability | Use shared API contracts | Mobile clients | Complete checkout on supported iOS and Android versions |
| NFR-06 · Capacity | Size each tier for the agreed peak | Platform and data stores | Sustain the ten-minute peak and measure resource use |
| BR-01 · Stock integrity | Reserve conditionally | Inventory | Two channels compete for one unit |
| BR-02 · Reliable payment | Reuse one payment reference | Checkout | Simulate lost response and retry |
| BR-03 · Customer updates | Persist pending notifications | Notification worker | Restart after commit and check delivery |
| NFR-05 · Private orders | Verify ownership and encrypt records | Identity and application services | Cross-account access and security review |

## SAD Best Practices and Common Pitfalls

| Practice | Pitfall | Consequence | Prevention |
| --- | --- | --- | --- |
| Write for the reader | Excessive jargon | Stakeholders approve different interpretations. | Explain one scenario and label every arrow. |
| Involve stakeholders | Review only with developers | Hidden business rules surface late. | Invite users, support and partners early. |
| Keep the SAD current | Diagrams diverge from releases | Responders use obsolete instructions. | Update the version and owner with each material change. |
| Align with business goals | Choose a tool before defining the need | Cost without a measurable benefit | Trace each decision to an outcome. |
| Keep the design simple | Add unnecessary services | More failure paths and maintenance | Explain the failure or workload each component addresses. |
| Allow change | Freeze assumptions | A changed dependency invalidates the solution. | Record alternatives, evidence and review triggers. |

## IT Procurement Documentation for a Solution Architecture

**RFx** is a collective name for formal requests to suppliers. A solutions architect can lead technical procurement or advise a buyer or supplier on outsourcing, contract work, databases, development tools, cloud infrastructure and software as a service (SaaS). Long-term integration and support obligations make early technical review important.

### Choosing an RFI, RFP or RFQ

| Document | Buyer’s question | Supplier response and example |
| --- | --- | --- |
| **RFI — Request for Information** | What capabilities exist? | Compare learning management systems (LMSs) on training features, integrations and learner experience. Shortlist suitable suppliers. |
| **RFP — Request for Proposal** | How would you achieve this outcome? | A government agency describes current infrastructure, modernization goals and performance criteria. Suppliers propose designs, alternatives, trade-offs, timelines and costs. |
| **RFQ — Request for Quotation** | What will this defined package cost? | A startup specifies cloud instances, memory, storage and bandwidth. Compare monthly and annual prices, commitment discounts, support, security and monitoring. |

```mermaid
flowchart TD
    B["Buyer defines need and evaluation criteria"] --> Q{"What is still unknown?"}
    Q -->|Supplier capabilities| I["Buyer issues RFI"]
    I --> S["Suppliers describe capabilities"]
    S --> L["Buyer shortlists suppliers"]
    L --> P["Buyer issues RFP"]
    Q -->|Solution approach| P
    P --> A["Suppliers propose architecture, timeline and cost"]
    Q -->|Price for fixed scope| F["Buyer issues RFQ"]
    F --> C["Suppliers quote comparable prices"]
    A --> E["Buyer evaluates evidence and selects a supplier"]
    C --> E
```

A buyer may go directly to an RFP. Ask for a common response structure so the evaluation team can compare capability, architecture, risks, implementation effort and cost. Confirm procurement rules and document the award rationale.

### Eight Contributions to a Proposal

1. **Understand requirements.** Separate mandatory business outcomes, existing-system constraints and optional improvements.
2. **Design the solution.** Propose a preliminary architecture, technology choices, integration points and alternatives.
3. **Collaborate.** Review feasibility with analysts, project managers, technical leads, suppliers and business owners.
4. **Estimate resources.** Include hardware, software, cloud consumption and staff hours.
5. **Assess risks.** Assign mitigations and owners for migration, integration, compliance and service continuity.
6. **Document the response.** Supply diagrams, data flows, target environments and evidence for each requirement.
7. **Develop pricing.** Work with Finance on costs, assumptions, options and the value delivered.
8. **Present and defend the proposal.** Demonstrate the proposed workflow, explain trade-offs and answer decision-makers’ technical questions.

### Worked Procurement Example — Cloud CRM

A retailer wants a cloud customer relationship management (CRM) system that supports marketing and works with its existing ERP. The buyer inventories customer records, current infrastructure, expected growth and data protection needs. The supplier’s architect documents how the proposed CRM handles them.

| Decision | Evidence to request or provide |
| --- | --- |
| Functional and technical fit | Demonstrate a sales representative updating a customer and seeing ERP order history. Compare vendor capabilities, scale limits, security and marketing workflows. |
| Data and compliance | Agree on authoritative customer IDs, synchronization direction, access, retention and processing terms with Legal, security teams and vendors. |
| Migration and continuity | Map legacy fields, clean duplicates, pilot one team, reconcile records, plan cutover and demonstrate recovery with minimal business disruption. |
| Total cost of ownership | Compare subscriptions, customization, integrations, transfers, training, support and exit costs over the same period and user-growth assumptions. |
| Roadmap and support | Show architecture and data flows, milestones, staffing, capacity growth, post-launch support and escalation routes. |

During the proposal review, explain why the chosen integration meets the business goal, what happens during an ERP outage, and which costs change as adoption grows. Record the agreed supplier obligations as dependencies in the SAD.

## Summary and Final Mental Model

> A stakeholder should be able to start with “Can we sell the last phone twice?” and find the business rule, the service that enforces it, the test that proves it and the owner who responds when it fails.

## Solution Architect’s SAD Completion Checklist

- [ ] Can business and technical readers identify the purpose, scope, exclusions and acceptance criteria?
- [ ] Do the diagrams agree on ownership, external dependencies, trust boundaries and data flow?
- [ ] Does each significant decision record options, evidence, costs, risks and an owner?
- [ ] Can reviewers trace requirements to tests and distinguish proposed targets from measured results?
- [ ] Have teams rehearsed failure, recovery, migration, rollback and retirement?
- [ ] Are onboarding, monitoring, support and business continuity assigned?
- [ ] Are open issues, vendor commitments, approval status and the next review recorded?

## Further Reading

- **[Solution Architect's Handbook.](https://learning.oreilly.com/library/view/solutions-architects-handbook/9781835084236/)** *Solution Architecture Document*, Chapter 16. The retail figures are redrawn for this study guide. The template includes capacity alongside the security heading in the chapter outline. 
- [Understanding System Design](Understanding-System-Design.md) and [Architecture Roles and Technical Leadership](Architecture-Roles-and-Technical-Leadership.md)
- [Netflix-like video streaming](Netflix-Like-Video-Streaming-System-Design.md) for a second worked example with requirements, C4 diagrams and API contracts
- [System Design Cheat Sheet](System-Design-Cheat-Sheet.md) for a quick review of design choices
