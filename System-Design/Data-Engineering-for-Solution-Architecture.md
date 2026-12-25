# Data Engineering for Solution Architecture

## Table of Contents

- [Overview and Core Mental Model](#overview-and-core-mental-model)
  - [What Is Big Data Architecture?](#what-is-big-data-architecture)
    - [The Three Vs of Big Data](#the-three-vs-of-big-data)
    - [Sources of Big Data](#sources-of-big-data)
    - [Why Organizations Need Big Data Architecture](#why-organizations-need-big-data-architecture)
    - [Time to Insight](#time-to-insight)
  - [From Data to Useful Outputs](#from-data-to-useful-outputs)
- [Designing a Data Pipeline](#designing-a-data-pipeline)
  - [Start with Requirements](#start-with-requirements)
  - [Data Shapes](#data-shapes)
  - [Decoupling and Durable Intermediate Outputs](#decoupling-and-durable-intermediate-outputs)
    - [Worked Recovery from an Intermediate Dataset](#worked-recovery-from-an-intermediate-dataset)
  - [FLAIR Study Checklist and FAIR Principles](#flair-study-checklist-and-fair-principles)
  - [Tool Map by Pipeline Stage](#tool-map-by-pipeline-stage)
- [Data Ingestion](#data-ingestion)
  - [Ingestion Patterns](#ingestion-patterns)
  - [Snapshots, CDC, and Replay](#snapshots-cdc-and-replay)
  - [Ingestion Tools and Their Roles](#ingestion-tools-and-their-roles)
    - [Hadoop-Era Ingestion Tools and Current Alternatives](#hadoop-era-ingestion-tools-and-current-alternatives)
  - [Ingesting Data into the Cloud](#ingesting-data-into-the-cloud)
    - [Worked Estimate for a 100 TB Transfer](#worked-estimate-for-a-100-tb-transfer)
- [Storage and Serving Choices](#storage-and-serving-choices)
  - [How to Choose a Data Store](#how-to-choose-a-data-store)
  - [Choose by Access Pattern](#choose-by-access-pattern)
  - [Hot, Warm, and Cold Data](#hot-warm-and-cold-data)
  - [Storage Technology Selection Map](#storage-technology-selection-map)
  - [Data Storage in the Cloud](#data-storage-in-the-cloud)
  - [Structured Data Stores](#structured-data-stores)
    - [Layouts, Formats, and Partitioning](#layouts-formats-and-partitioning)
    - [Row-Oriented vs. Columnar Storage](#row-oriented-vs-columnar-storage)
    - [Relational Databases and ACID](#relational-databases-and-acid)
    - [OLTP vs. OLAP](#oltp-vs-olap)
    - [Data Warehousing and MPP](#data-warehousing-and-mpp)
  - [NoSQL Databases](#nosql-databases)
    - [SQL vs. NoSQL](#sql-vs-nosql)
    - [Types of NoSQL Databases](#types-of-nosql-databases)
  - [Search Data Stores](#search-data-stores)
  - [Unstructured Data Stores](#unstructured-data-stores)
    - [Hadoop and HDFS](#hadoop-and-hdfs)
    - [Object Storage](#object-storage)
      - [What Is Object Storage?](#what-is-object-storage)
      - [How Object Storage Works](#how-object-storage-works)
      - [Object Storage Technology Choices](#object-storage-technology-choices)
  - [Vector Databases](#vector-databases)
  - [Blockchain and Ledger Data Stores](#blockchain-and-ledger-data-stores)
    - [What Is a Blockchain?](#what-is-a-blockchain)
    - [How Blockchain Works](#how-blockchain-works)
    - [Types of Blockchain Networks](#types-of-blockchain-networks)
    - [Advantages and Architectural Considerations](#advantages-and-architectural-considerations)
    - [Blockchain Technology Choices](#blockchain-technology-choices)
    - [When to Choose Blockchain](#when-to-choose-blockchain)
  - [Streaming Data Stores](#streaming-data-stores)
    - [What Is Streaming Data?](#what-is-streaming-data)
    - [Bounded vs. Unbounded Streams](#bounded-vs-unbounded-streams)
    - [How Streaming Data Storage and Processing Work](#how-streaming-data-storage-and-processing-work)
    - [Streaming Data Challenges](#streaming-data-challenges)
    - [Streaming Technology Choices](#streaming-technology-choices)
    - [AWS Streaming Architecture](#aws-streaming-architecture)
  - [Worked Example: Choosing Storage for an Online Shop](#worked-example-choosing-storage-for-an-online-shop)
- [Processing, Analytics, and Visualization](#processing-analytics-and-visualization)
  - [ETL and ELT](#etl-and-elt)
    - [Can ETL and ELT Be Built Fully in SQL or Python?](#can-etl-and-elt-be-built-fully-in-sql-or-python)
    - [When to Choose ETL or ELT](#when-to-choose-etl-or-elt)
  - [Data Transformation with dbt](#data-transformation-with-dbt)
    - [What Is dbt?](#what-is-dbt)
    - [How dbt Works](#how-dbt-works)
      - [Jinja Template Syntax in dbt](#jinja-template-syntax-in-dbt)
    - [Worked Example: Sales Data Mart in PostgreSQL](#worked-example-sales-data-mart-in-postgresql)
    - [dbt SQL and Python Models](#dbt-sql-and-python-models)
      - [Worked Example: Python Feature Engineering on Databricks](#worked-example-python-feature-engineering-on-databricks)
    - [dbt Editions and Deployment Choices](#dbt-editions-and-deployment-choices)
    - [When to Choose dbt](#when-to-choose-dbt)
    - [dbt-Managed Data Marts for Agentic NL2SQL](#dbt-managed-data-marts-for-agentic-nl2sql)
      - [Model Metadata and Template Retrieval](#model-metadata-and-template-retrieval)
      - [dbt Semantic Layer, MetricFlow and MCP](#dbt-semantic-layer-metricflow-and-mcp)
  - [Batch, Streaming, and Interactive Queries](#batch-streaming-and-interactive-queries)
  - [Time, State, and Flow Control](#time-state-and-flow-control)
  - [Processing and Consumption Tools](#processing-and-consumption-tools)
    - [Workflow Orchestration](#workflow-orchestration)
    - [Distributed Processing with Hadoop and Spark](#distributed-processing-with-hadoop-and-spark)
    - [Data Processing and Analysis Technology Choices](#data-processing-and-analysis-technology-choices)
    - [Storm, Samza and Current Stream-Processing Choices](#storm-samza-and-current-stream-processing-choices)
  - [Data Processing in the Cloud](#data-processing-in-the-cloud)
  - [Visualizing Data](#visualizing-data)
    - [Open-Source and Self-Hosted BI Alternatives](#open-source-and-self-hosted-bi-alternatives)
  - [Publishing Trustworthy Outputs](#publishing-trustworthy-outputs)
- [Data Architecture Patterns](#data-architecture-patterns)
  - [Overall Data Architecture Mental Model](#overall-data-architecture-mental-model)
  - [Classification of Data Architecture Patterns](#classification-of-data-architecture-patterns)
  - [Operational Data Store (ODS)](#operational-data-store-ods)
  - [Data Warehouse, Data Mart, and Data Lake](#data-warehouse-data-mart-and-data-lake)
    - [Data Warehouse](#data-warehouse)
    - [Data Mart](#data-mart)
    - [Data Lake](#data-lake)
  - [Data Lakehouse](#data-lakehouse)
    - [What Is a Data Lakehouse?](#what-is-a-data-lakehouse)
    - [Is a Lakehouse Just a Metadata Layer?](#is-a-lakehouse-just-a-metadata-layer)
    - [Warehouse, Lake and Lakehouse Compared](#warehouse-lake-and-lakehouse-compared)
    - [How a Lakehouse Works](#how-a-lakehouse-works)
    - [Medallion Architecture](#medallion-architecture)
    - [Lakehouse Capabilities and Trade-Offs](#lakehouse-capabilities-and-trade-offs)
    - [Open-Source Lakehouse Technology Choices](#open-source-lakehouse-technology-choices)
    - [Commercial and Managed Lakehouse Platforms](#commercial-and-managed-lakehouse-platforms)
    - [Worked Example: A Self-Hosted Lakehouse](#worked-example-a-self-hosted-lakehouse)
  - [Data Mesh](#data-mesh)
  - [Data Fabric](#data-fabric)
    - [How Data Fabric Works](#how-data-fabric-works)
    - [Data Fabric Technology Choices](#data-fabric-technology-choices)
    - [Choosing Between Data Mesh, Data Fabric and Lakehouse](#choosing-between-data-mesh-data-fabric-and-lakehouse)
      - [Data Mesh vs. Data Fabric](#data-mesh-vs-data-fabric)
      - [When to Choose Each Approach](#when-to-choose-each-approach)
      - [Combining Mesh and Fabric in the Banking AI Analyst](#combining-mesh-and-fabric-in-the-banking-ai-analyst)
  - [Data Virtualization and Query Federation](#data-virtualization-and-query-federation)
  - [Hub-and-Spoke Architecture](#hub-and-spoke-architecture)
  - [Batch Architecture](#batch-architecture)
  - [Streaming Architecture](#streaming-architecture)
  - [Lambda Architecture](#lambda-architecture)
  - [Kappa Architecture](#kappa-architecture)
  - [Comparing Processing Paths](#comparing-processing-paths)
  - [Warehouse Modeling Approaches](#warehouse-modeling-approaches)
    - [Dimensional Modeling (Kimball)](#dimensional-modeling-kimball)
    - [Normalized EDW (Inmon)](#normalized-edw-inmon)
    - [Data Vault](#data-vault)
  - [Comparing and Combining the Patterns](#comparing-and-combining-the-patterns)
    - [Selection Guide for System Architects](#selection-guide-for-system-architects)
- [Technology Examples and an AWS Reference Architecture](#technology-examples-and-an-aws-reference-architecture)
  - [AWS Examples](#aws-examples)
  - [Google Cloud Examples](#google-cloud-examples)
  - [Azure Examples](#azure-examples)
  - [AWS Reference Walkthrough](#aws-reference-walkthrough)
    - [AWS Data Lake ETL and Analytics Pipeline](#aws-data-lake-etl-and-analytics-pipeline)
  - [Historical Names and Retired Examples](#historical-names-and-retired-examples)
- [Reliability, Governance, and Operations](#reliability-governance-and-operations)
  - [Data Contracts, Quality, and Lineage](#data-contracts-quality-and-lineage)
  - [Access, Privacy, and Lifecycle](#access-privacy-and-lifecycle)
  - [Recovery, Backfills, and Exactly-Once Claims](#recovery-backfills-and-exactly-once-claims)
  - [Operational Measures and Cost](#operational-measures-and-cost)
- [Choosing an Architecture](#choosing-an-architecture)
- [Summary](#summary)
- [Related Notes](#related-notes)
- [References](#references)

## Overview and Core Mental Model

**Data engineering builds the paths that turn source data into usable, dependable datasets.** Solution architecture places those paths within the wider system: applications, infrastructure, security, business processes, and operating constraints.

| Discipline | Main responsibility | Sales example |
| --- | --- | --- |
| **Data architecture** | Define data models, ownership, movement, interfaces, and policies | Decide how orders, refunds, and regions relate across systems |
| **Data engineering** | Build and operate ingestion, transformation, storage, and delivery | Maintain the pipeline producing daily regional sales |
| **Analytics / business intelligence (BI)** | Answer business questions through metrics, queries, and reports | Compare regional sales with last month |
| **Data science / ML** | Develop and evaluate statistical or learned models | Forecast demand from historical sales and other evidence |

These responsibilities overlap. A pipeline can supply a dashboard, a fraud-review application, an ML training dataset, or a search index. Visualization is one possible destination.

### What Is Big Data Architecture?

> **Big data architecture** describes how an organization collects, stores, processes and analyzes large, fast-moving or diverse datasets so people and applications can make decisions in time and within budget.

An online shop knows how many orders it received yesterday. To find out **why shoppers abandoned checkout**, it also needs page visits, checkout errors and payment outcomes. The design has to connect those records, handle traffic spikes and make the answer available while the team can still act.

![Volume, velocity and variety shape the pipeline. Collection writes source records to storage. Processing reads and writes datasets that feed BI reports and ML predictions. The decision deadline and operating cost guide the design.](assets/big-data-pipeline.svg)

[Open full-size diagram](assets/big-data-pipeline.svg)

Read the diagram from left to right. The storage layer underneath lets several steps reuse the same data. For example, a job can save checkout attempts by session. A second job can use those results to compare abandonment rates by device. A dashboard shows where customers leave, and a machine learning model can predict which sessions are likely to end without an order.

#### The Three Vs of Big Data

| Dimension | Question | What changes in the shop’s design? |
| --- | --- | --- |
| **Volume** | How much data must we keep and read? | Years of click history make full scans expensive. Partition by date and keep older data in a cheaper storage tier. |
| **Velocity** | How quickly does data arrive, especially at peak times? | A flash sale can produce clicks faster than workers process them. Buffer bursts and measure how quickly workers catch up. |
| **Variety** | Which formats and meanings must we combine? | Match order rows, JSON events and free-text reviews using agreed identifiers, timestamps and definitions. |

Any of these pressures, or the computation itself, may justify distributed processing. Start with the simplest design that meets the requirements. A daily export, a SQL transformation and a small report may be enough.

#### Sources of Big Data

| Source | Examples | What can we learn? |
| --- | --- | --- |
| **Machine-generated data** | Application and game server logs, weather and water sensors, wind turbines, smart meters, traffic camera video | Detect a failing service, forecast energy demand or measure traffic flow. |
| **Human-generated content** | Emails, natural-language queries, blogs, product reviews and uploaded photos | Identify recurring support questions or analyze sentiment about a product. |
| **Interaction data** | Website clickstreams, searches, purchases, game activity and connections between people | Trace checkout steps, recommend products or suggest jobs based on professional connections. |

The categories can overlap. A shopper writes a search query, and the server records when they submitted it and which result they clicked. The query is human-authored content, while the click record describes an interaction. See [Data Shapes](#data-shapes) for how to represent these inputs.

#### Why Organizations Need Big Data Architecture

| Business challenge | Architectural response | How to check whether it helped |
| --- | --- | --- |
| Teams see completed sales but cannot explain lost orders. | Connect permitted click, error and order data with a shared session identifier. | Measure how many checkout attempts can be linked to a known outcome. |
| Existing jobs fall behind, or a decision now needs an answer in seconds. | Measure where the delay occurs. Process only changed records or stream time-sensitive events when a scheduled job misses the deadline. | Track the delay from the original event to the visible result during peak traffic. |
| Data scientists spend weeks requesting and preparing the same data. | Publish documented, versioned datasets with self-service access for authorized users and compatible analysis tools. | Track time to the first reproducible training run and check that access policies hold. |
| Scaling and maintaining infrastructure consumes staff time and budget. | Compare self-managed and managed storage and processing, including failover, monitoring and recovery work. | Compare total cost per workload, operator hours and recovery test results. |

#### Time to Insight

**Time to insight**, also called **time to answer** here, is the elapsed time from a source event to a usable result. If a checkout fails at 10:00, processing finishes at 10:01 and the dashboard refreshes at 10:15, the delay is **15 minutes**. Speeding up the one-minute job alone may leave the dashboard delay unchanged.

| Decision | When is the answer needed? | Pipeline and cost trade-off |
| --- | --- | --- |
| Review yesterday’s paid sales and refunds by region | By 08:00 each morning | A scheduled SQL job can process many records together and release compute capacity afterward. Changes during the day wait for the next run. |
| Update a financial market dashboard as prices change | Within seconds of a market update, as an illustrative target | Continuous ingestion, stream processing and in-memory state can shorten the delay. Budget for peak traffic and continuously available capacity. |

**Throughput** measures how many records the pipeline processes per second. **Latency** measures how long an individual result takes. Larger batches can improve throughput while making the first record wait longer. Choose the deadline first, then compare the [processing modes](#batch-streaming-and-interactive-queries) and [operating costs](#operational-measures-and-cost) of designs that can meet it.

### From Data to Useful Outputs

```mermaid
flowchart TB
    SRC["Operational sources"] --> ING["Ingest"]
    ING --> STORE["Durable input data"]
    STORE --> PROC["Validate and transform"]
    PROC --> OUT["Published datasets"]
    OUT -->|"Reuse saved results for further analysis"| PROC
    OUT --> BI["Dashboards"]
    OUT --> APP["Applications / ML"]
    GOV["Governance and operations"] -.-> ING
    GOV -.-> OUT

    classDef data fill:#dbeafe,stroke:#111,color:#111
    classDef process fill:#fff3cd,stroke:#111,color:#111
    classDef output fill:#dcfce7,stroke:#111,color:#111
    class SRC,STORE,OUT data
    class ING,PROC,GOV process
    class BI,APP output
```

Solid arrows show data movement. The return arrow shows how a published dataset can become input to another analysis. For example, the shop can combine yesterday’s regional sales with previous daily totals to calculate a monthly trend. Streaming systems can also process records as they arrive. The dotted links show governance and operations responsibilities that apply across the pipeline.

> **Mental model:** Operational systems record what happens. Data pipelines prepare information for particular consumers. Governance defines who owns it, what it means, and how it may be used.

## Designing a Data Pipeline

### Start with Requirements

| Question | Why it changes the design |
| --- | --- |
| **Which decision or application needs the data?** | Defines useful outputs and success criteria |
| **Who consumes it, and how do they query it?** | Compare frequent joins across order and refund tables, a daily summary from one dataset, and occasional searches over logs or reviews. Each workload needs different storage, interfaces and access rules. |
| **Where does it originate?** | Determines connectors, ownership, permissions, and extraction load |
| **What is the maximum acceptable delay?** | Set a publication deadline for a scheduled report or a freshness limit for a live view. Include collection, queueing, processing and the final refresh. |
| **What throughput must each stage sustain?** | State normal and peak input rates, burst duration and how quickly a backlog must drain. For example, test 10,000 events/s for five minutes. If the processor sustains 8,000 events/s during that burst, the backlog grows by 600,000 events. |
| **What shape and size do the reads and writes have?** | Distinguish rows, events and large objects. Record typical and maximum object sizes. Many tiny analytical files add metadata and scheduling work. Large files can increase the amount of data read or retried at once. |
| **Which ordering matters?** | Preserve per-order change order if status transitions depend on it. When a report groups by event time, decide how to correct a total after a late refund arrives. |
| **How much history is needed?** | Determines retention, storage growth, and reprocessing requirements |
| **What correctness and security rules apply?** | Determines validation, reconciliation, isolation, and audit requirements |
| **What can the team operate and afford?** | Constrains complexity, service choices, and total cost |

**Running example:** An online shop wants yesterday's paid sales by region, including qualifying refunds, available by 08:00. Agree on the business time zone, what counts as a sale, which refund date applies, and how late corrections are published. A daily pipeline may meet this need without a continuously running stream processor.

Freshness is measured from a relevant source event to the consumer-visible result. Fast processing alone does not guarantee a fresh dashboard if extraction or dashboard refresh runs only once a day. Lower latency can require more continuously available capacity, but cost also depends on efficiency, scanned data, and operations; there is no universal cost-versus-latency law.

### Data Shapes

| Shape | Meaning | Example |
| --- | --- | --- |
| **Structured** | Fields and relationships follow an explicit model | Orders with typed IDs, amounts, and dates |
| **Semi-structured** | Records have organization but may contain variable or nested fields | JSON application events |
| **Unstructured** | Content is not naturally represented as a fixed set of business fields | Audio, images, or free-form documents |

The boundary depends on the representation and intended use. CSV often contains highly structured tabular data; a log can follow a strict schema. An image has technical structure and metadata even when its visual meaning is unstructured for an analytical task.

### Decoupling and Durable Intermediate Outputs

Separating ingestion, storage, processing, and serving can let consumers evolve and capacity scale independently. A retained input dataset also allows a failed transformation to restart without re-reading the operational database.

This requires **durable inputs, known progress, reproducible transformations, and safe output publication**. Merely separating services does not make recovery automatic. Retaining more intermediate copies introduces storage, security, deletion, and consistency responsibilities.

One platform can perform several roles. Use separate tools where their benefits justify integration and operating costs; avoid building a large platform solely to match a reference diagram.

#### Worked Recovery from an Intermediate Dataset

1. **Collect and store.** The shop writes yesterday’s order and refund exports to durable storage.
2. **Validate and save.** The first job cleans the exports, checks totals and publishes a versioned dataset of paid orders and qualifying refunds. It records the input versions and which business date it covered.
3. **Aggregate and fail.** A second worker reads that saved dataset to calculate net sales by region. It fails after writing some totals to a staging area.
4. **Restart and publish.** A replacement worker reads the same validated dataset version and recomputes only the regional aggregation. It replaces the date’s report partition after all checks pass, so partial totals stay hidden and a retry cannot double the sales.

The validated dataset is the restart point even if the second worker is lost. Keep the previous report visible with its publication time until the replacement passes validation. The source exports, intermediate dataset and report can live in different stores as long as their versions, retention and access rules let the job recover. See [Recovery, Backfills, and Exactly-Once Claims](#recovery-backfills-and-exactly-once-claims).

### FLAIR Study Checklist and FAIR Principles

Use **FLAIR** here as a study mnemonic:

| Concern | Practical question |
| --- | --- |
| **Findability** | Can a consumer find the dataset in a catalog and see its owner, classification, description and update schedule? |
| **Lineage** | Can a consumer trace the published sales total back to its source versions and transformations? |
| **Accessibility** | Can an authorized analyst request a role or credential, reach the endpoint over the approved network path and read it through a documented interface? |
| **Interoperability** | Can systems interpret its formats, identifiers, units, and conventions? |
| **Reusability** | Does the dataset have a documented schema, source attribution, quality checks and permitted uses? Where several systems describe the same product, do they agree on which ID and reference record to use? |

**Master data management (MDM)** is how teams agree on and maintain trusted reference records for core entities such as products, customers and locations. For example, the shop maps supplier SKU `SUP-542` and marketplace SKU `MKT-17` to the same internal product ID. It records who owns that mapping and how changes are approved. Order and refund reports can then join on a consistent product identifier. [IBM overview of master data management](https://www.ibm.com/think/topics/master-data-management)

The established **FAIR** principles are **Findable, Accessible, Interoperable, and Reusable**. FLAIR adds an explicit lineage reminder; it is not a replacement standard. Accessible does not mean publicly available: authentication and authorization can be required. See the [GO FAIR Foundation's principles](https://www.gofair.foundation/fair-principles).

### Tool Map by Pipeline Stage

The four columns show where to look for a tool. Start with the access patterns and deadlines above, then choose the components that handle those jobs. A warehouse can both store datasets and run SQL over them.

![Four stages of tool selection. Collect using imports, log collectors or message brokers. Store using an operational database, object storage, a warehouse or a search index. Process using SQL, batch or stream processors and ML workflows. Visualize using BI dashboards, application reports or log exploration.](assets/big-data-pipeline-tool-map.svg)

[Open full-size tool map](assets/big-data-pipeline-tool-map.svg)

For the 08:00 sales report, collect order and refund exports, retain the inputs in object storage, use scheduled SQL to produce regional totals and publish those totals to a BI dashboard. A checkout operations dashboard with a seconds-level deadline could collect app events through a broker, aggregate them continuously and publish recent results for the dashboard to query.

IoT devices and app servers are **sources**. Near-real-time updates and high throughput are **requirements**. Neither tells you which store to buy until you know the read and write patterns. Embedded dashboards and reports in a Java application are **ways to consume results**. Ad hoc analysis is an exploratory query workload with its own latency and concurrency needs.

See [Ingestion Tools](#ingestion-tools-and-their-roles), [Storage and Serving Choices](#storage-and-serving-choices) and [Processing and Consumption Tools](#processing-and-consumption-tools) for the trade-offs behind each column.

## Data Ingestion

### Ingestion Patterns

| Pattern | Typical input | Main concern |
| --- | --- | --- |
| **Batch import** | A bounded export or scheduled extract | Know the covered interval and detect incomplete deliveries |
| **API collection** | Pages of records from another application | Respect limits, pagination, changing records, and retry behavior |
| **File transfer** | CSV, JSON, images, or partner submissions | Detect completion, validate format, and identify duplicate files |
| **Logs / events** | Application activity or sensor observations | Handle bursts, partitions, duplicate delivery, and late arrival |
| **Change data capture (CDC)** | Database inserts, updates, and deletes | Preserve required change semantics and track source progress |

```mermaid
flowchart LR
    DB["Operational database"] --> CDC["Snapshot / CDC"]
    CDC --> LAND["Landing storage"]
    FILE["Files / partner feeds"] --> COPY["Transfer and validate"]
    COPY --> OBJ["Object storage"]
    EVENT["Application events"] --> LOG["Durable event log"]
    LOG --> CONSUMER["Processing consumers"]

    classDef data fill:#dbeafe,stroke:#111,color:#111
    classDef process fill:#fff3cd,stroke:#111,color:#111
    class DB,FILE,EVENT,LAND,OBJ,LOG data
    class CDC,COPY,CONSUMER process
```

These are alternative intake patterns that can coexist. Devices can publish events or upload files; transactional databases can be extracted in batches or through CDC. The source does not dictate one universal ingestion method.

### Snapshots, CDC, and Replay

A common database intake starts with an **initial snapshot**, then consumes changes from a recorded source position. Snapshot consistency and the handoff must be coordinated so concurrent updates are not silently missed. Connector and database capabilities determine the supported approach.

CDC is not just repeated full-table copying. Log-based connectors read a database's change log; other techniques poll changes. Updates and deletions must reach downstream views when required. Track source positions, schema changes, transaction boundaries, and retained-log limits. A pipeline that falls behind beyond available history may need a new snapshot.

**Replay** reads retained inputs again, for example after fixing refund logic. It does not automatically mean applying every event as a new sale. Consumers need stable identifiers or source positions and a defined update/deduplication strategy. Monitor extraction load so analytics does not exhaust the operational system's resources. [Debezium's architecture](https://debezium.io/documentation/reference/stable/architecture.html) illustrates CDC connectors and downstream delivery.

### Ingestion Tools and Their Roles

| Tool or service | Role in a pipeline | Boundary to remember |
| --- | --- | --- |
| **Apache Kafka** | Retain partitioned event records for consuming applications | Retention and replication require deliberate configuration |
| **Kafka Connect** | Run source and sink connectors between Kafka and external systems | Connector-specific semantics still matter |
| **Fluentd** | Collect, parse, and route logs through plugins | A logging collector is not an analytical database |
| **AWS DMS** | Perform supported database loads and ongoing replication | Source/target support and CDC behavior vary |
| **Amazon Data Firehose** | Buffer and deliver incoming data to supported destinations | Delivery buffering affects freshness |
| **Google Cloud Pub/Sub / Azure Event Hubs** | Managed event intake and asynchronous delivery | Ordering, retention, and acknowledgment models differ |

**Transport, durable storage, and computation are different responsibilities**, even when a product combines some of them. Flink and Spark process streams; they do not replace a retained input log simply by running continuously. See [Kafka Connect](https://kafka.apache.org/41/kafka-connect/overview/), [Fluentd](https://docs.fluentd.org/), and [Flink's architecture](https://flink.apache.org/what-is-flink/flink-architecture/).

#### Hadoop-Era Ingestion Tools and Current Alternatives

Choose by what needs to move. Copying a directory, loading a database table and collecting new server logs are three different workloads. Project status reflects the cited Apache records as of December 2026.

| Tool | Original job and project status | What to use for that job today |
| --- | --- | --- |
| **Hadoop DistCp** | Copies large sets of files within or between clusters. Hadoop lists the source files and divides the work among MapReduce tasks, with failure recovery and reporting. DistCp remains part of Hadoop. [Hadoop DistCp guide](https://hadoop.apache.org/docs/current/hadoop-distcp/DistCp.html) | Keep DistCp for Hadoop-to-Hadoop copies where it fits. For supported storage endpoints, evaluate [rclone](https://rclone.org/) for file or object copies or [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) for managed transfers to, from or between AWS storage services. |
| **Apache Sqoop** | Bulk imports data from relational databases into Hadoop and exports it back through database connectors. Apache retired Sqoop in 2021. [Apache Attic](https://attic.apache.org/projects/sqoop.html) | For scheduled reads or writes involving a relational database, evaluate [Spark JDBC](https://spark.apache.org/docs/latest/sql-data-sources-jdbc.html). For initial loads followed by ongoing row changes, evaluate [Debezium](https://debezium.io/documentation/reference/stable/architecture.html) with a suitable destination connector, or [AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) for supported source and target pairs. |
| **Apache Flume** | Collects and routes streams of log events. Its agents receive events, buffer them in a channel and deliver them through a sink such as HDFS. Flume joined Apache Logging Services in 2023, and a board report described it as dormant. [Flume user guide](https://flume.apache.org/FlumeUserGuide) · [Apache merger record](https://apache.org/foundation/board/minutes/Flume.html) · [Logging Services board history](https://apache.org/foundation/board/minutes/Logging_Services.html) | Evaluate [Fluent Bit](https://docs.fluentbit.io/manual) or [Fluentd](https://docs.fluentd.org/) for collecting and routing logs, or the [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/) when logs share a telemetry pipeline with metrics and traces. Confirm that the selected exporter can reach the intended destination. |

For the shop’s daily sales report, a scheduled read can extract yesterday’s orders. If the team also needs a dashboard updated when a refund arrives, use change data capture (CDC) to publish the committed database change. A stream processor can then recalculate the affected total. Database extraction and continuous computation can be evaluated separately. See [Processing and Consumption Tools](#processing-and-consumption-tools).

### Ingesting Data into the Cloud

Choose based on what needs to move and when it must arrive. A dedicated network connection, a managed file copy, a database migration and a live event feed solve different parts of the problem. A single pipeline can use several of them.

| Workload | Services and their roles | What to check |
| --- | --- | --- |
| **Connect a data center to the cloud** | **AWS Direct Connect** provides a dedicated network path. **AWS DataSync** can move files over it when the agents, endpoints and routing are configured for that path. [AWS routing examples](https://docs.aws.amazon.com/datasync/latest/userguide/direct-connect-architecture.html) | Measure sustained throughput from source storage to the destination. Include circuit provisioning time, redundancy and bandwidth shared with other workloads. |
| **Copy files or objects online** | **AWS DataSync** moves data between supported storage systems. **Google Cloud Storage Transfer Service** can ingest from Amazon S3, on-premises storage and publicly accessible HTTP(S) URLs into Cloud Storage. [AWS DataSync](https://docs.aws.amazon.com/datasync/latest/userguide/what-is-datasync.html) · [Google Storage Transfer Service](https://docs.cloud.google.com/storage-transfer/docs/overview) | Check source and destination support, object counts, transfer fees, incremental copy behavior and integrity verification. |
| **Ship data on physical media** | **Azure Import/Export** accepts shipped disks for imports into Blob Storage or Azure Files. Disk exports use Blob Storage. For AWS transfer options and device availability, see [Historical Names and Retired Examples](#historical-names-and-retired-examples). [Azure Import/Export](https://learn.microsoft.com/en-us/azure/import-export/storage-import-export-service) | Compare the full turnaround time, including writing and encrypting the disks, shipping or transport, cloud loading and validation. |
| **Move a live database** | On supported source and target pairs, **AWS Database Migration Service (DMS)** can perform an initial load and keep the target up to date through change data capture (CDC). Migrations can be between the same engine or different engines. [AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html) · [AWS DMS CDC](https://docs.aws.amazon.com/dms/latest/userguide/CHAP_Task.CDC.html) | Check schema compatibility and source log retention. Measure replication lag and reconcile the target before cutover. |
| **Ingest and process continuous events** | **Google Cloud Pub/Sub** and **Azure Event Hubs** accept event streams from applications, websites or devices. A separate processing stage can group or enrich events. For example, **Dataflow** can transform Pub/Sub events and write results to BigQuery. [Pub/Sub](https://docs.cloud.google.com/pubsub/docs/overview) · [Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about) · [Dataflow](https://docs.cloud.google.com/dataflow/docs/overview) | Size for peak event rate and payload size. Track end-to-end lag and decide how to replay or deduplicate events. |
| **Orchestrate scheduled ingestion** | **Azure Data Factory** coordinates copying and transforming data across cloud and on-premises sources. A pipeline in an older design might submit a job to **HDInsight** or run a custom activity on **Azure Batch**, then load the results into a warehouse. [Data Factory activities](https://learn.microsoft.com/en-us/azure/data-factory/concepts-pipelines-activities) · [Compute environments](https://learn.microsoft.com/en-us/azure/data-factory/compute-linked-services) | Choose where the copy and transformation run. Check network reachability, scheduling, validation and retry behavior. |

**Live database example.** Load the shop’s existing orders while the application stays online, then apply changes such as refunds that occur during the load. Before switching the application, stop writes at the source, let replication catch up and verify the target. Agree on what to do if validation fails.

#### Worked Estimate for a 100 TB Transfer

At a sustained **1 Gbps** of data throughput, **100 TB** takes about **9.3 days**. Using decimal units, `100 × 10¹² bytes × 8 bits/byte ÷ 10⁹ bits/s = 800,000 seconds`. This is the transfer time alone. A one-gigabit link may deliver lower usable throughput because of protocol overhead, competing traffic, retries and source disk limits.

For a **seven-day** migration window, compare a faster connection with a physical transfer. Include time to provision the connection or prepare and transport the media, then load and verify the data. If the source changes during the move, plan a final incremental transfer or CDC catch-up before cutover.

## Storage and Serving Choices

> **Storage** keeps data for as long as the business needs it. **Serving** makes that data available in a form and at a speed that consumers can use. One store can do both. Add a specialized store when a particular workload justifies the cost of another copy.

### How to Choose a Data Store

The shop needs to confirm a refund immediately, include it in tomorrow’s sales report and keep evidence for a later audit. Each use has a different deadline, query and cost.

| Design consideration | Ask before selecting a tool | What the answer changes |
| --- | --- | --- |
| **Structure** | Are these typed order rows, variable JSON events or binary receipts? | Decide which fields need validation, which to index and which files to keep as objects. |
| **Freshness** | When must a new record become queryable? | A live fraud check, a follow-up email within hours and a monthly statement need different update schedules. A fast query can still return old data. |
| **Ingestion size** | Does one write contain a few kilobytes from a REST API, a micro-batch of clicks or a partner’s entire daily export? | Choose individual writes, buffered delivery or bulk loading. Check peak throughput and retry costs. |
| **Volume and growth** | How many GB arrive daily? Will retained history reach TB, PB or EB? Do most queries need 30 days or all years? | Size the active dataset separately from retained history. Test both everyday queries and exceptional backfills. |
| **Cost and resilience** | What must survive a failure? How quickly must it be accessible again? | Budget for replicas, backups, recovery, request fees, retrieval, transfer and compute as well as storage per GB. |
| **Query pattern** | Are users drilling into fixed dashboard metrics, aggregating sales by region or searching logs for text? | Compare precomputed summaries, a columnar warehouse and an inverted index using representative queries. |

**Balance performance, resilience and cost.** For example, keep recent sales summaries ready for interactive queries and retain compressed detail for rebuilding them. Estimate how many bytes each query scans and how long a restore takes. If an audit requires immediate access, a slow archive can fail that requirement even at a low storage price.

### Choose by Access Pattern

| Role | What it supports | Sales example |
| --- | --- | --- |
| **Operational database** | Application reads/writes and required transaction guarantees | Record orders and refunds |
| **Data warehouse** | Analytical joins, history, and aggregations | Query sales by region and month |
| **Object storage** | Retain named objects and metadata through storage APIs | Keep source exports and curated analytical files |
| **Search index** | Indexed term/filter searches and supported aggregations | Find failed checkout messages |
| **Cache / in-memory store** | Fast access to selected values or computed results | Serve a frequently requested summary |
| **Vector index / database** | Similarity retrieval over embeddings, often with metadata filters | Retrieve related product descriptions |
| **Durable event log** | Retain event sequences for independent consumption and replay | Feed sales events to several processors |

These roles overlap, and each copy creates a freshness and ownership question. A search index, cache, or embedding index is often a derived view; it should not silently replace the authoritative order record.

For database families, transactions, and selection criteria, see [Databases and Storage](Databases-and-Storage.md#databases). [Greenplum](Databases-and-Storage.md#greenplum-relational-analytics-with-mpp) is a relational analytical example with distributed MPP execution. Vector search and grounded AI answers are discussed in [Knowledge Ingestion and Retrieval](AI-Systems-Design.md#knowledge-ingestion-and-retrieval).

Object storage can contain structured tables as files as well as images or documents. Its object abstraction does not describe the provider's physical disk layout or make every object operation a multi-record database transaction. See the [Amazon S3 overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html).

### Hot, Warm, and Cold Data

| Data temperature | Typical access need | Example placement and trade-off |
| --- | --- | --- |
| **Hot** | Frequent reads or writes, short response deadlines | Serve active carts from a keyed database and cache popular results in Redis. Budget enough memory for the working set. |
| **Warm** | Regular analysis with less urgent access | Keep recent orders in a warehouse or Parquet files in object storage. Index selected logs in OpenSearch for investigations. |
| **Cold** | Rare retrieval, often with a longer acceptable delay | Archive eligible historical exports in a tier such as S3 Glacier Deep Archive. Include retrieval charges, minimum storage duration and restore time. |

Temperature describes **usage**. An old tax table can be hot if every checkout reads it. A new backup may already be cold. Object storage also serves active analytics. [S3 storage classes](https://aws.amazon.com/s3/storage-classes/)

### Storage Technology Selection Map

![Illustrative storage choices from hot to cold. In-memory, NoSQL, search, warehouse, object and archival storage overlap. A separate row describes data structure.](assets/big-data-storage-selection.svg)

[Open full-size storage map](assets/big-data-storage-selection.svg)

Read each band as a range of possible uses. Moving right usually means fewer requests, more tolerance for delay and a lower target cost per stored GB. The amount retained can grow as history accumulates. Actual volume, response time and prices depend on the workload and tier. Check data structure separately. The same structured orders can appear in a live database, an analytical table and an archive.

### Data Storage in the Cloud

**Cloud data storage** allows applications and data pipelines to retain and retrieve data using infrastructure supplied by a cloud provider. Storage can often scale independently of compute, and managed services can take over much of the infrastructure maintenance. An architect still chooses the storage model, capacity, access methods, availability, recovery and security controls. Cost depends on usage, provisioned resources, network transfers and the service's pricing model.

AWS, Google Cloud Platform (GCP) and Microsoft Azure supply different storage and database services for these requirements.

| Storage type | AWS | Google Cloud | Microsoft Azure | Requirement or typical use case |
| --- | --- | --- | --- | --- |
| **Object storage** | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) | [Cloud Storage](https://docs.cloud.google.com/storage/docs/introduction) | [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction) | Data lakes, website and mobile media, IoT data, logs, backups and large analytical files accessed through APIs |
| **Block storage** | [Amazon Elastic Block Store (EBS)](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html) | [Google Persistent Disk / Hyperdisk](https://docs.cloud.google.com/compute/docs/disks/persistent-disks) | [Azure Disk Storage](https://learn.microsoft.com/en-us/azure/virtual-machines/managed-disks-overview) | Persistent VM volumes, database disks, ERP systems and workloads requiring predictable IOPS and latency |
| **File storage** | [Amazon EFS](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html), [Amazon FSx](https://aws.amazon.com/fsx/) | [Filestore](https://docs.cloud.google.com/filestore/docs/overview) | [Azure Files](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-introduction) | Shared filesystem access from applications or migration of existing on-premises file shares. Check NFS/SMB requirements. |
| **Managed relational database** | [Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html) | [Cloud SQL](https://docs.cloud.google.com/sql/docs/introduction) | [Azure SQL Database](https://learn.microsoft.com/en-us/azure/azure-sql/database/sql-database-paas-overview) | Transactional applications, relational schemas, SQL, database backup and recovery |
| **Archival object storage** | [S3 Glacier storage classes](https://aws.amazon.com/s3/storage-classes/glacier/) | [Cloud Storage Archive class](https://docs.cloud.google.com/storage/docs/storage-classes) | [Azure Blob Archive tier](https://learn.microsoft.com/en-us/azure/storage/blobs/access-tiers-overview) | Rarely accessed records, compliance retention and long-term backups. Compare restore time, minimum storage durations and retrieval fees. |
| **Wide-column NoSQL** | [Amazon Keyspaces (for Apache Cassandra)](https://docs.aws.amazon.com/keyspaces/latest/devguide/what-is-keyspaces.html) | [Google Bigtable](https://docs.cloud.google.com/bigtable/docs/overview) | [Azure Cosmos DB for Apache Cassandra](https://learn.microsoft.com/en-us/azure/cosmos-db/cassandra/introduction) | Large keyed workloads, telemetry and time-series access patterns. Compare partition design, consistency and API capabilities. |
| **Analytical data warehouse** | [Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html) | [BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction) | [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is) | SQL analysis, historical reporting, aggregations and large analytical joins |

**How to select these services.** EBS, Persistent Disk, Hyperdisk and Azure managed disks expose persistent storage volumes for compute instances. Choose SSD or HDD options and appropriate throughput based on the supported workload. For shared folders, Azure Files supports SMB and selected NFS configurations. EFS and Filestore provide NFS access, while FSx offers several filesystem options. For relational databases, RDS and Cloud SQL offer managed database engines, and Azure SQL Database offers the managed SQL Server database engine. Other Azure services cover PostgreSQL and MySQL where those engines are required.

For an online shop, place product photographs and data-lake exports in object storage, use a managed relational database for orders and refunds, and retain historical reporting datasets in a warehouse. Move eligible old backups to an archival class after checking the recovery deadline. Bigtable, Keyspaces and Cosmos DB's Cassandra API are candidates when the system needs large-scale keyed workloads. Their APIs and operational behavior differ from each other.

> **Mental model.** Choose the kind of storage and access pattern first, then select the matching cloud service and measure its behavior against the system's requirements.

### Structured Data Stores

When the shop records an order, it knows the meaning and type of each field. A transaction service often needs one complete record. A report might need only two fields from millions of records. That difference affects how the data should be laid out.

#### Layouts, Formats, and Partitioning

| Concept | Meaning and trade-off |
| --- | --- |
| **Row-oriented layout** | Keeps a record's fields together; useful for many record-oriented operations |
| **Column-oriented layout** | Groups values by column; can reduce reads and improve compression for suitable analytical scans |
| **CSV / JSON** | Widely exchanged text representations; parsing, field types, nulls, nesting, and schema conventions need agreement |
| **Parquet / ORC** | Typed columnar file formats designed for analytical storage and selective reading |
| **Partitioning** | Organizes data into subsets, such as order date, so suitable queries can skip irrelevant subsets |
| **Compression** | Trades encoding/decoding work for fewer stored and transferred bytes |

Formats are not complete database engines. A collection of Parquet files does not by itself supply coordinated commits or access governance. Conversely, relational systems can use columnar storage. Do not confuse [wide-column models with analytical columnar layout](Databases-and-Storage.md#wide-column-vs-analytical-columnar-storage).

For a daily report, partitioning curated orders by date may reduce scanning. Overly granular partitions or many tiny files can increase metadata and scheduling costs; skew can leave some workers overloaded. Choose based on queries and measurements rather than assuming more partitions always help. See [Parquet](https://parquet.apache.org/docs/overview/) and [ORC](https://orc.apache.org/docs/).

#### Row-Oriented vs. Columnar Storage

Suppose a 50-column table holds one row per paid order in a single currency. Finance wants January’s gross sales before refunds.

```sql
SELECT SUM(amount) AS january_sales
FROM paid_orders
WHERE order_date >= DATE '2026-01-01'
  AND order_date <  DATE '2026-02-01';
```

![The same three paid orders stored by row and by column. The date filter selects two January amounts, 40 and 60, for a total of 100.](assets/order-row-column-layouts.svg)

[Open full-size layout comparison](assets/order-row-column-layouts.svg)

- **Row layout.** A lookup by order ID can retrieve related fields together. A scan may bring many unused fields into memory. An index covering the date and amount can let the engine avoid much of that work.
- **Column layout.** The engine can skip 48 unused columns through **column pruning**. It needs dates to filter rows and amounts to sum. Similar values often compress well, reducing disk reads and improving CPU cache use.
- **Both layouts.** Date partitioning can eliminate entire months before scanning. In this sample, January contributes **40 + 60 = 100**. The February payment stays out. Inspect the query plan and bytes read to measure the actual saving.

#### Relational Databases and ACID

PostgreSQL, MySQL, MariaDB, Oracle Database and Microsoft SQL Server are common choices for related records and transactions. Suppose the shop records an approved refund and updates the order’s refunded amount in one local transaction.

| Property | What it means for the refund |
| --- | --- |
| **Atomicity** | Both database changes commit together or both roll back. |
| **Consistency** | The transaction preserves defined rules, such as a nonnegative amount. Constraints and application logic must express those rules. |
| **Isolation** | Concurrent requests see one another’s changes according to the isolation level. Use a conditional update or suitable locking to prevent two refunds exceeding the amount paid. |
| **Durability** | After a durable commit, the database can recover the recorded change from failures covered by its configuration. |

An external payment provider has its own transaction boundary. Use a stable refund reference and reconcile uncertain outcomes. [Transactions and ACID](Databases-and-Storage.md#transactions-and-acid) · [Distributed transactions](Databases-and-Storage.md#distributed-transactions)

#### OLTP vs. OLAP

| Question | Online transaction processing (OLTP) | Online analytical processing (OLAP) |
| --- | --- | --- |
| What does the user need? | Record one payment or check an account. | Compare monthly totals across regions or products. |
| What does the engine do? | Many short, concurrent reads and writes over small sets of rows. | Scan, join and aggregate many records, often reading a few columns. |
| What should we measure? | Commit latency, conflicts and transactions per second. | Query duration, bytes scanned, concurrency and freshness. |

A bank posts transfers in its operational database. Analysts join account, loan, branch and digital interaction history in a warehouse to compare online and in-branch activity. Offloading large reports can protect transaction latency, but analysts need to know when the copy was last refreshed.

#### Data Warehousing and MPP

A **data warehouse** brings current and historical records together for analysis. Amazon Redshift, Snowflake and Google BigQuery illustrate columnar analytics. Other warehouse platforms include Netezza, Teradata and Greenplum. Storage layout and parallel execution are separate design choices.

**Massively parallel processing (MPP)** divides work among workers. Each can sum a subset of January sales before a coordinator combines the subtotals. Uneven distribution or moving large datasets between workers for a join can dominate runtime. In Redshift, compression encodings reduce stored bytes, distribution affects where rows meet and **zone maps** record block ranges so queries can skip blocks whose dates fall outside January. [Redshift performance](https://docs.aws.amazon.com/redshift/latest/dg/c_challenges_achieving_high_performance_queries.html) · [Greenplum](Databases-and-Storage.md#greenplum-relational-analytics-with-mpp)

Warehouse engines can support semi-structured records and streaming ingestion. A lake can complement them when ML jobs need access to original images, audio or files. [Data Warehouse, Data Mart, and Data Lake](#data-warehouse-data-mart-and-data-lake)

### NoSQL Databases

**NoSQL** covers several data models. Begin with a specific query such as “load the session by ID” or “find all readings for one device in the past hour.”

#### SQL vs. NoSQL

| Decision | Relational systems | NoSQL systems |
| --- | --- | --- |
| Data model | Tables, constraints and joins connect records. | Keys, documents, wide rows or graphs organize related data. Schema enforcement varies. |
| Transactions | Multi-row ACID transactions are common. | Check the engine’s guarantees for one item, one partition and multiple partitions. Some support multi-item ACID transactions. |
| Performance | Indexes, layout, plans and contention affect cost. | Key distribution, item size, indexes and network round trips affect cost. |
| Scaling | Larger nodes, replicas, sharding or distributed SQL can help. | Many products distribute partitions across nodes. Hot keys can still overload individual nodes. |

#### Types of NoSQL Databases

| Family or capability | Examples | Typical question |
| --- | --- | --- |
| Key-value | DynamoDB, Redis | What is in this session? |
| Wide-column | Cassandra, HBase | What did sensor 42 report between noon and 13:00? |
| Document | MongoDB, Couchbase, MarkLogic, Amazon DocumentDB, DynamoDB | Which attributes describe this product? |
| Graph | Neo4j, Amazon Neptune, JanusGraph, OrientDB, GraphDB | Which products did a customer’s contacts purchase? |
| In-memory access | Redis, Memcached, SAP HANA | Which data should stay in memory for fast access? |
| Search | Elasticsearch, OpenSearch | Which checkout messages mention a timeout? |

The last two rows illustrate capabilities that overlap database families. SAP HANA is an in-memory relational platform. Memcached is a cache. Cassandra and HBase organize data around keys and column families. For an analytical column scan, evaluate the physical layout independently. Apache TinkerPop provides graph interfaces and traversal tools, while Spark GraphX supports graph computation. [Relational and NoSQL trade-offs](Databases-and-Storage.md#relational-and-nosql-trade-offs) · [Graph databases](Databases-and-Storage.md#graph-databases)

### Search Data Stores

An **inverted index** maps terms to the records containing them. For a query about “checkout timeout,” a search engine can split text into tokens, look up matching records and filter them by region or time. Index the fields people actually search. Additional indexes consume storage and write capacity.

Use **Elasticsearch with Kibana** or **OpenSearch with OpenSearch Dashboards** to explore logs and clickstreams. **Amazon OpenSearch Service** manages infrastructure tasks while the team still chooses mappings, capacity and retention. For product search, recheck price and stock in the authoritative catalog at checkout because indexing can lag.

**Amazon Kendra** is an enterprise search example for natural-language queries. AWS closed it to new customers on July 30, 2026. [AWS availability notice](https://docs.aws.amazon.com/solutions/latest/qnabot-on-aws/integrating-amazon-kendra.html)

### Unstructured Data Stores

Product photos, recordings and PDF receipts often need two access paths. Store the original bytes durably and keep searchable descriptions, ownership and file references in a catalog.

#### Hadoop and HDFS

The **Hadoop Distributed File System (HDFS)** divides files into blocks. A NameNode tracks file metadata and block locations. DataNodes store blocks, commonly with replicas on different machines. Losing one worker can leave readable copies on other workers. Plan for metadata recovery and protection against accidental deletion as well.

![A colocated Hadoop cluster grows by adding workers with disks. Independent compute pools can scale separately while keeping the same objects in storage.](assets/hdfs-and-object-storage.svg)

[Open full-size scaling comparison](assets/hdfs-and-object-storage.svg)

In a traditional colocated cluster, jobs run close to their data. Adding a machine for more disk space also adds CPU capacity. Hadoop can use other layouts too. Teams can query data through Hive, process it with Spark or encounter Apache Pig scripts in older pipelines. [HDFS architecture](https://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)

#### Object Storage

##### What Is Object Storage?

**Object storage** is a way of storing and retrieving data as individually identifiable units called **objects**, organized into logical containers called **buckets**. Each object combines its content (the data itself), a unique key within the bucket, and metadata describing the content, such as its size, content type and creation or modification information.

For example, an online shop can store product photographs, PDF invoices, application logs, CSV exports and Parquet datasets as objects. Applications access them through a storage service over a network, typically using HTTP/HTTPS APIs or a programming language SDK.

- **Bucket** — a logical container for objects, such as `shop-media`.
- **Object key** — the name used to locate an object, such as `products/42/front.jpg`.
- **Data** — the actual bytes of the JPEG image.
- **Metadata** — descriptive information, for example `Content-Type: image/jpeg` and the object size.

**Flat namespace.** A traditional object store identifies objects directly by their keys within a bucket. In an S3 general purpose bucket, `products/42/` is a key prefix that can be displayed as folders. This simple addressing model makes it easy to organize large collections without managing a filesystem directory tree. Some services, including Azure Data Lake Storage and Google Cloud Storage, also offer hierarchical namespace options. [S3 object keys](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-keys.html) · [Azure hierarchical namespace](https://learn.microsoft.com/en-us/azure/storage/blobs/data-lake-storage-introduction) · [Google Cloud hierarchical namespace](https://docs.cloud.google.com/storage/docs/hns-overview)

**Scale.** Distributed object stores can expand capacity by adding storage nodes. Amazon S3 general purpose buckets have no fixed maximum object count or total bucket size. Individual object size, API throughput, other service quotas and cost still matter when sizing the architecture. [S3 bucket limits](https://docs.aws.amazon.com/AmazonS3/latest/userguide/BucketRestrictions.html)

##### How Object Storage Works

![An application uses HTTPS PUT and GET to access a bucket. The bucket contains objects addressed by keys. A product photograph object includes its key, image bytes and metadata.](assets/object-storage-bucket-and-objects.svg)

[Open full-size object storage diagram](assets/object-storage-bucket-and-objects.svg)

1. **Create a bucket.** The shop configures `shop-media` and grants the application the permissions it needs.
2. **Write an object.** The publisher uploads `products/42/front.jpg` using an HTTP `PUT` request or an equivalent SDK operation. The storage service saves the bytes and metadata under that key and confirms the write.
3. **Locate and retrieve the object.** An application sends a `GET` request using the bucket and key. The store finds the corresponding object and returns its content. `HEAD` can retrieve metadata without downloading the body, while a list operation can discover keys matching a prefix.
4. **Manage the object lifecycle.** Applications can replace or delete objects using the relevant API operations. Versioning, retention, replication and access tiers depend on the selected service and its configuration.

The application works with whole named objects through the API. Internally, the storage system may divide the bytes into chunks, distribute them across disks and use replication or erasure coding for durability. Large objects can support multipart uploads and range reads. The physical layout is managed by the storage system. [S3 object model](https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingObjects.html) · [Swift distributed storage](https://docs.openstack.org/swift/latest/admin/objectstorage-intro.html)

**Object, file and block storage** expose different access models.

| Storage model | Unit and access | Typical use case |
| --- | --- | --- |
| **Block storage** | Read and write blocks on a volume, typically through an operating system or database engine. | Virtual machine disks, transactional database volumes |
| **File storage** | Open and modify files in directories through filesystem operations, including supported file locking. | Shared team folders, applications requiring filesystem semantics |
| **Object storage** | Retrieve or write a named object through an API, with its associated metadata. | Data lakes, media libraries, backups and analytical datasets |

Object stores are usually accessed through APIs. Mount adapters can expose a bucket as a filesystem, but network request latency and the cost of many small operations can affect performance. Ordinary object APIs also have different write and locking semantics from those expected by filesystem applications. For example, Mountpoint for Amazon S3 supports large read-heavy datasets but lacks general file locking and in-place file modification. Check these capabilities before mounting a bucket for an existing application. [Mountpoint documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mountpoint.html)

With a cloud data lake, different compute pools can read the same retained objects. Run a large job overnight and release its workers afterward. Budget for network transfers, requests and repeated scans as well as storage. [Object storage and Amazon S3](Databases-and-Storage.md#object-storage-and-amazon-s3)

> **Mental model.** A bucket groups objects. An object key identifies the data. The object storage service manages its underlying storage and provides APIs for applications and processing engines to access it. This makes object storage a natural foundation for scalable data lakes.

##### Object Storage Technology Choices

| Technology | Deployment and licensing | Requirement or typical use case |
| --- | --- | --- |
| [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html) | AWS-managed cloud service | AWS data lake, media storage, backups and analytical datasets |
| [Azure Blob Storage](https://learn.microsoft.com/en-us/azure/storage/blobs/storage-blobs-introduction) | Microsoft-managed cloud service | Azure data lake and integration with Azure analytics services |
| [Google Cloud Storage](https://docs.cloud.google.com/storage/docs/introduction) | Google-managed cloud service | GCP data pipelines, analytical datasets and ML training data |
| [Ceph Object Gateway (RGW)](https://docs.ceph.com/en/latest/radosgw/) | Open source, self-hosted | On-premises distributed storage supporting S3 and Swift interfaces, especially where Ceph also provides block and file storage |
| [OpenStack Swift](https://docs.openstack.org/swift/latest/) | Open source (Apache 2.0), self-hosted | Private cloud object service, large media collections and backups |
| [SeaweedFS](https://github.com/seaweedfs/seaweedfs) | Open source (Apache 2.0), self-hosted | Scalable storage of many small files or objects with an S3 interface |
| [Garage](https://github.com/deuxfleurs-org/garage) | Open source (AGPL v3), self-hosted | Smaller distributed object storage deployments, including nodes in different sites |
| [MinIO Community](https://github.com/minio/minio) | Open source (AGPL v3), archived | Existing S3-compatible installations and historical study. The upstream repository was archived on April 25, 2026. Evaluate maintained options for new deployments. |

**S3 compatibility** allows an application to use familiar S3-style API operations against supported self-hosted services. It enables an on-premises data lake to use many of the same client libraries and processing tools as an AWS-based lake. Verify the exact operations required by your applications, including multipart uploads, access policies, consistency and versioning. For self-hosted options, budget for disks, cluster management, monitoring, recovery and upgrades. MinIO AIStor is a separate vendor offering with its own licensing and support terms. See the [broader object storage technology comparison](Databases-and-Storage.md#object-storage-and-amazon-s3).

### Vector Databases

An **embedding** represents text, an image or another input as a list of numbers. A nearest-neighbor search compares a query vector with stored vectors using a chosen similarity measure. For example, embed a product photo, retrieve visually similar items and filter out products the shopper cannot buy. A separate clustering job can group customers with similar purchase patterns.

| Requirement | Candidate | What to check |
| --- | --- | --- |
| Join embeddings with existing PostgreSQL records | [pgvector](https://github.com/pgvector/pgvector) | Compare exact and approximate search with real filters and transactional load. |
| Operate a dedicated vector service with metadata filters | [Qdrant](https://qdrant.tech/documentation/) | Test filter selectivity, memory use and update latency. |
| Distribute a large vector collection across workers | [Milvus](https://milvus.io/docs) | Measure indexing time, query concurrency and cluster operating effort. |
| Delegate infrastructure operations to a managed service | [Pinecone](https://docs.pinecone.io/) | Check region, costs, data handling and recovery options. |

Approximate indexes can reduce search latency while missing some relevant neighbors. Compare recall against exact results. Budget for index memory, rebuilding embeddings after a model change and propagating deletions. In retrieval-augmented generation (RAG), retrieve permitted source passages before generating an answer. [Hybrid retrieval and reranking](AI-Systems-Design.md#hybrid-retrieval-and-reranking) · [LLM inference and serving](LLM-Inference-and-Serving.md)

<a name="specialized-ledgers-and-blockchains"></a>

### Blockchain and Ledger Data Stores

#### What Is a Blockchain?

A **ledger** is a record of transactions or changes over time, such as the transfers of ownership of a property. A **distributed ledger** is shared and maintained by multiple participants using agreed rules for validating and synchronizing its records. A **blockchain** is a type of distributed ledger that groups transactions into blocks and cryptographically links the blocks into a history.

Blockchain technology is widely associated with cryptocurrencies, but its data management capabilities can also support applications in land registration, logistics, healthcare and interorganizational transactions. For example, several authorized organizations can maintain a shared land-registry history and independently verify that an accepted ownership transfer is represented in the ledger.

| Concept | What it means | Land-registry example |
| --- | --- | --- |
| **Transaction** | A submitted action or record of a change | Transfer ownership of property P42 from Alice to Bob |
| **Block** | A group of transactions and related information | Record the transfer of P42 and other approved changes |
| **Cryptographic hash** | A fingerprint calculated from data that changes when the data changes | Each block commits to its contents and the previous block |
| **Node** | A computer or running process that participates in the network | A registry operator maintains and verifies its ledger history |
| **Validator** | A participant authorized by the network's rules to take part in block validation or agreement | An eligible registry participant checks a proposed block |
| **Consensus** | The protocol through which participants agree on the accepted ledger history or state | Agree which pending ownership transfers enter the ledger and in what order |
| **Smart contract** | Program code that executes defined rules as part of transaction processing | Check signatures, current owner and required approvals before permitting a transfer |

**Decentralized verification** allows participating organizations to check recorded changes according to the network's protocol. **Tamper resistance** comes from the combination of cryptographic links, signatures, replication and consensus. The degree of decentralization, finality and resistance to dishonest participants depends on the particular protocol and its trust assumptions. A traditional single-operator ledger can also preserve a cryptographically verifiable history. [Ethereum concepts](https://ethereum.org/developers/docs/intro-to-ethereum/) · [Smart contracts](https://ethereum.org/developers/docs/smart-contracts/) · [Consensus and majority quorums](Distributed-Systems-Theorems-and-Data-Structures.md#consensus-and-majority-quorums)

#### How Blockchain Works

Imagine a land-registry application where authorized institutions jointly maintain a history of ownership transfers. Property P42 is initially registered to Alice. The institutions have agreed which identities can submit and approve a change and which rules determine acceptance.

![A land-registry transaction is submitted, checked by participants, included in a candidate block, agreed through the network protocol and committed to the participating ledger nodes.](assets/blockchain-land-registry-transaction.svg)

[Open full-size transaction lifecycle](assets/blockchain-land-registry-transaction.svg)

1. **Submit the transaction.** The application submits a signed request to record the approved transfer of P42 from Alice to Bob, including a reference to supporting documentation.
2. **Validate the request.** The appropriate participants check signatures, eligibility, the current ownership state and the agreed business rules. A smart contract can automate checks that are expressible in code.
3. **Propose a block.** Eligible network participants arrange transactions into a candidate block. Its header links to the hash of the preceding block and commits to the candidate's contents.
4. **Reach agreement.** Through the consensus protocol, participants determine the accepted blocks and their order. Public Ethereum uses proof of stake (PoS). Permissioned networks can use protocols based on selected validators, such as QBFT in Besu. The exact sequence of validation, ordering and execution varies by platform. [Ethereum consensus](https://ethereum.org/developers/docs/consensus-mechanisms/) · [Besu QBFT](https://docs.besu-eth.org/private-networks/how-to/configure/consensus/qbft)
5. **Commit and verify.** The participating nodes record the accepted history under the protocol's finality rules. The updated ownership state shows Bob as the registered owner, while the prior state remains part of the history. A later correction can be recorded as a new authorized transaction.

The diagram illustrates a general blockchain flow. For example, Fabric uses endorsement, ordering, then final validation and commit at peers. [Fabric transaction architecture](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html)

**How the cryptographic chain detects changes**

![Three valid blocks link through their previous hashes. Changing the second block changes its hash while the third block still points to its original hash, exposing an inconsistent chain.](assets/blockchain-hash-link-tampering.svg)

[Open full-size hash-link illustration](assets/blockchain-hash-link-tampering.svg)

If someone edits the contents of Block 2, its calculated hash changes. Block 3 still contains the original hash of Block 2, so verification detects the broken link. Recomputing the later hashes alone would still leave the modified history subject to the network's consensus rules and comparisons against the accepted history maintained by other nodes. This is the basis of blockchain's tamper-evident, append-oriented history. [Ethereum blocks](https://ethereum.org/developers/docs/blocks/)

> **Mental model.** Blockchain is a shared, cryptographically linked transaction history whose accepted state is governed by the network's validation and consensus rules.

#### Types of Blockchain Networks

Blockchain networks differ in who can join, submit transactions, participate in validation, view data and govern the system.

![Comparison of public, private and consortium blockchains. Public networks have open participation subject to protocol rules. Private networks have one governing organization. Consortium networks are jointly governed by several organizations.](assets/blockchain-network-types.svg)

[Open full-size network comparison](assets/blockchain-network-types.svg)

| Trust arrangement | Governance and participation | Typical use case | Architectural design question |
| --- | --- | --- | --- |
| **Public (typically permissionless)** | Anyone can generally read or submit transactions subject to protocol rules and fees. Validator participation has protocol-specific conditions. | Ethereum decentralized applications (DApps), decentralized finance (DeFi), public proofs of land-registry changes | Which information may be public, who attests to the underlying facts, and what cost and confirmation delay can users tolerate? |
| **Private (permissioned)** | A single organization governs membership, validation rights and access policies. | A pharmaceutical company's drug-development records, internal healthcare record-access audit | Does the organization need distributed ledger verification, and would a centralized signed audit log satisfy the same integrity requirement? |
| **Consortium (permissioned)** | Several independent organizations jointly establish membership and governance rules. | Shipping companies tracking cargo handoffs, interbank workflows and shared supply-chain records | Who admits members, operates validators, resolves disagreements, and approves protocol changes? |

A **DApp** is an application using decentralized network components, such as Ethereum smart contracts, to provide functionality. For example, a DeFi application might use a smart contract to implement financial transactions under protocol rules. Public and permissioned blockchain deployments can have different data visibility requirements. A consortium may restrict participation to verified organizations and share certain transaction details only with the parties entitled to view them. [Ethereum DApps](https://ethereum.org/developers/docs/dapps/) · [Fabric permissioned networks](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html)

#### Advantages and Architectural Considerations

| Benefit or consideration | Architectural implication |
| --- | --- |
| **Independent verification and transparency** | Participants can verify permitted transaction history, helping detect unilateral modifications and reconcile records. Decide which data each party is allowed to see. |
| **Immutability and data integrity** | An accepted historical change is difficult to rewrite under the protocol's assumptions. Preserve the original event and append an authorized correction where appropriate. |
| **Security and privacy** | Cryptographic hashes and signatures help verify integrity and origin. Apply identity management, permissions, encryption and key management to protect confidential information. |
| **Scalability and performance** | Replication, execution and agreement impose processing and network costs. Estimate transaction rate, block/finality latency, backlog and data growth. |
| **Availability and fault tolerance** | Participants can maintain ledger data across machines and sites. Evaluate quorum requirements, network partitions, recovery and dishonest-node assumptions. |
| **Governance and operations** | Establish ownership of nodes, participant admission and removal, smart contract upgrades, dispute resolution and monitoring. |
| **Cost and storage growth** | Retaining and replicating transaction history requires capacity. Public transactions may have fees. Plan history retention, snapshots and access to historical data based on platform capabilities. |

**Healthcare example.** Keep medical records in an access-controlled healthcare data store. A restricted ledger may retain a minimal audit event or cryptographic proof of a record version. Authorized clinicians can verify the record history, while the healthcare application handles identity, access decisions, corrections and retention. A hash alone does not encrypt a record or establish confidentiality. Consider whether even a persistent hash or reference could expose identifying information or conflict with deletion obligations.

Similarly, a land registry depends on authoritative verification of legal ownership before a transfer is recorded. Consensus on a ledger entry establishes agreement according to the protocol. The accuracy of the real-world information still depends on trustworthy data sources, identity and business verification. See [Byzantine Fault Tolerance and Quorums](Distributed-Systems-Theorems-and-Data-Structures.md#byzantine-fault-tolerance-and-quorums) and the [distinction between BFT agreement and AI reliability](Distributed-Systems-Theorems-and-Data-Structures.md#bft-and-aillm-based-systems).

#### Blockchain Technology Choices

| Technology | Type, licensing and deployment | Requirement or typical use case |
| --- | --- | --- |
| [Ethereum](https://ethereum.org/developers/docs/) | Public proof-of-stake blockchain supported by open-source client implementations. Teams can run nodes or use external node providers. | DApps, smart contracts and public, independently verifiable transactions |
| [Hyperledger Fabric](https://hyperledger-fabric.readthedocs.io/en/latest/whatis.html) | Open-source (Apache 2.0) permissioned DLT framework. Deploy peers and ordering services on-premises or in the cloud. | Multiple known organizations jointly managing records, with channel and private-data capabilities to control visibility |
| [Hyperledger Besu (Besu)](https://docs.besu-eth.org/private-networks) | Open-source (Apache 2.0) Java-based Ethereum execution client. Supports public Ethereum deployments and permissioned networks. | Enterprises needing Ethereum Virtual Machine (EVM) compatibility and configurable validator membership |
| [R3 Corda](https://docs.r3.com/en/platform/corda.html) | Distributed ledger platform with open-source and commercial editions depending on version. Deploy according to the edition and network needs. | Confidential multiparty agreements where relevant participants verify shared transactions and notaries provide uniqueness consensus |
| [Amazon Quantum Ledger Database (QLDB)](https://aws.amazon.com/about-aws/whats-new/2018/11/introducing-amazon-qldb/) | Former AWS-managed centralized ledger database. End of support July 31, 2025. | Historical example of verifiable transaction history governed by one trusted authority |
| [Amazon Managed Blockchain (AMB)](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html) | AWS-managed blockchain infrastructure and data-access services. Closed to new customers October 29, 2026, with support ending September 29, 2027. | Existing managed blockchain deployments requiring migration to supported services or self-managed nodes |

**Hyperledger** refers to a family of distributed ledger projects, including Fabric. Besu is an Ethereum client that can be used as part of a blockchain network. Corda supports private, point-to-point sharing of transactions among relevant parties and uses a notary service to establish uniqueness. Its ledger design differs from a globally replicated chain of blocks. [Fabric project and license](https://github.com/hyperledger/fabric) · [Besu project and license](https://github.com/besu-eth/besu) · [Corda application networks](https://docs.r3.com/en/platform/corda/5.1/key-concepts/fundamentals/application-networks.html)

**AWS lifecycle.** QLDB support ended on July 31, 2025. Amazon Managed Blockchain closed to new customers on October 29, 2026, with end of support scheduled for September 29, 2027. AWS identifies self-managed blockchain nodes on EC2 or EKS and third-party providers among the migration paths, depending on the AMB workload. For new designs, evaluate actively maintained platforms and the operational responsibilities of self-hosting. [AWS service lifecycle reference](https://docs.aws.amazon.com/pdfs/general/latest/gr/aws-general.pdf#page=3580) · [Managed Blockchain migration guidance](https://docs.aws.amazon.com/managed-blockchain/latest/hyperledger-fabric-dev/managed-blockchain-end-of-support.html)

#### When to Choose Blockchain

Start with the business requirement and the trust relationships between participants. Then compare storage and governance arrangements.

| Requirement | Architecture to evaluate | Typical use case | Key trade-off |
| --- | --- | --- | --- |
| One trusted operator, efficient querying, transactions, updates and deletions | **Traditional database** (e.g., PostgreSQL) | E-commerce orders, patient records, accounting records | Central operational authority controls the database. Protect it with access control, backups and audit mechanisms. |
| One trusted operator, auditable change history and independent verification of recorded changes | **Centralized verifiable ledger or cryptographically protected append-only audit log** | Internal document history, regulatory audit records | Design trusted checkpoints, signing-key protection and external verification to detect history rewriting or truncation. |
| Several known organizations need independently verifiable shared transaction history | **Permissioned consortium blockchain or DLT** (e.g., Fabric, Besu, Corda) | Cross-company shipping or banking workflows | Agreement, network administration and shared governance add operational effort and can affect transaction latency. |
| Open participation and publicly verifiable state under network rules | **Public blockchain** (e.g., Ethereum) | DApps and public proofs | Public visibility, transaction fees and finality constraints affect the design. |

Blockchain and other ledger technologies serve specialized transaction integrity and trust requirements. For reporting and analytics, an architecture can extract authorized ledger events into a warehouse or lake through data ingestion pipelines. Choose the appropriate analytical store and enforce the same visibility and retention requirements on derived copies.

### Streaming Data Stores

#### What Is Streaming Data?

**Streaming data** is a continuous flow of records or events generated by applications, machines and users. New records arrive as activities happen, and the system can collect, store, process and act on them while data is still arriving. For example, every click on an e-commerce website can generate an event containing a product ID, event type and timestamp.

A **streaming data store** retains incoming event records for downstream applications to read and, where supported, **replay** (read again). A distributed event log such as Kafka allows multiple consumers to read the same history independently within the retention window. This enables real-time decisions and later reprocessing of historical events.

| Typical source or system | Streaming data | Example use case |
| --- | --- | --- |
| Stock trading platform | Market prices and trades | Update market dashboards and detect unusual trading activity |
| Autonomous vehicles and smart spaces | Position, sensor and device telemetry | Monitor fleet conditions and analyze operational events |
| Social media | Posts, reactions and interactions | Update trending topics or feed recommendations |
| E-commerce application | Clicks, searches, cart activity and purchases | Track demand, update personalized suggestions and detect checkout failures |
| Video streaming platform (e.g., a Netflix-like service) | Viewing and playback events | Update recommendation features and monitor playback quality |
| Online gaming | Player actions and gameplay telemetry | Update live analytics and detect unusual activity |
| Ride-hailing application (e.g., a Lyft-like service) | Trip requests, driver locations and availability | Update the live information used for matching riders and drivers |

#### Bounded vs. Unbounded Streams

![A bounded stream contains events between a known start and end. An unbounded stream continues from a start with no predetermined end, and its events can be processed as they arrive.](assets/bounded-and-unbounded-data-streams.svg)

[Open full-size stream comparison](assets/bounded-and-unbounded-data-streams.svg)

| Stream type | Meaning | Typical processing example |
| --- | --- | --- |
| **Bounded** | Has a defined beginning and end. The entire input can eventually be read. | Process yesterday's complete order export as a batch job. |
| **Unbounded** | Has a beginning and continues receiving records without a predetermined end. | Continuously update the number of checkouts in each five-minute window. |

Apache Flink supports both kinds of input with a distributed processing runtime and has optimizations for finite datasets. Spark Structured Streaming commonly processes incrementally arriving records in micro-batches. The stream may continue indefinitely while the system keeps only a configured portion of its history online. [Apache Flink architecture](https://flink.apache.org/what-is-flink/flink-architecture/) · [Spark Structured Streaming guide](https://spark.apache.org/docs/latest/streaming/index.html)

#### How Streaming Data Storage and Processing Work

![Online shop event producers write to a retained event log split into partitions. Independent stream processors and delivery consumers read at their own positions. Processing updates a dashboard, while a delivery consumer archives raw events.](assets/streaming-data-storage-and-processing.svg)

[Open full-size streaming architecture](assets/streaming-data-storage-and-processing.svg)

1. **Produce and ingest.** Shop applications publish checkout, product-view and purchase events to a named stream or topic, including keys and timestamps.
2. **Store.** A stream service such as Apache Kafka or Kinesis Data Streams retains the records in ordered partitions or shards. The system can expand throughput using multiple partitions or shards.
3. **Consume and process.** Independent applications read records from the stream. Apache Flink can continuously maintain a five-minute checkout count and send results to a dashboard's serving store. Consumers keep positions and processors checkpoint progress and state for recovery.
4. **Deliver and store outputs.** Another consumer or integration service can batch and deliver the original events into object storage. A processing application can also publish derived events to a new topic for further processing. Analytical systems read the retained datasets later.
5. **Replay if necessary.** After a processing failure or a logic change, a consumer can use a stored position or an earlier offset or sequence position to re-read available input. An archive can support reprocessing after the stream retention window has expired.

> **Mental model.** Kafka and Kinesis Data Streams transport and retain events. Flink, Spark Structured Streaming and Kafka Streams process them. Integration services such as Amazon Data Firehose deliver data to destinations such as object stores and data warehouses.

> **Which part can replay yesterday’s events?** Kafka or Kinesis Data Streams can supply records still within retention. A processor checkpoint records the state and processing progress needed for recovery. A delivery buffer temporarily groups outgoing writes. Plan the replay source independently of both.

See [Kafka, Kinesis and platform selection](Distributed-Messaging-and-Event-Driven-Architecture.md#kafka-kinesis-and-platform-selection) and [Streaming ETL](Distributed-Messaging-and-Event-Driven-Architecture.md#streaming-etl-for-banking-transactions).

#### Streaming Data Challenges

Streaming systems often combine high data **volume** with high **velocity**. The total amount of data generated over the lifetime of an unbounded stream is unknown, so the architect sizes the system using expected and peak ingestion rates, retention periods and processing capacity.

| Consideration | Architectural design decision |
| --- | --- |
| **Scalability and throughput** | Partition the stream using meaningful keys, scale storage and processing workers, and plan for traffic spikes and hot partitions. |
| **Storage capacity and retention** | Choose how many hours or days of replay history consumers need online. Archive older data when longer retention is required. |
| **Ordering** | Kafka provides order within a partition. Kinesis records have sequence positions within shards. Route related records consistently and use event sequence numbers or business versions to handle late or out-of-order activity. |
| **Latency and freshness** | Set time-to-insight targets and choose continuous processing or micro-batching accordingly. Include buffering, state updates and destination writes in the latency budget. |
| **Reliability and replay** | Configure replication or managed durability, checkpoints, retries and monitoring of consumer lag. Plan deduplication or idempotent output writes for repeated processing. |
| **Cost and operations** | Budget for retained copies, storage, network transfers, compute, checkpoint state and continuous monitoring. Choose managed services when the operational savings justify their cost. |

**Worked capacity estimate.** At a steady 2 MB/s of incoming event payload (decimal units), each day generates `2 MB/s × 86,400 s = 172,800 MB`, or **172.8 GB/day**. Seven days of retention requires approximately **1.21 TB** of logical event data before compression and overhead. If a self-managed Kafka cluster retains three replicas of every partition, its approximate uncompressed replicated payload is **3.63 TB** for those seven days. Size actual disks using the compressed log footprint, spare capacity, index and replication overhead, and the observed peak rate. Managed services can expose different billing and capacity models.

#### Streaming Technology Choices

| Technology | Role | Deployment and licensing | Requirement or typical use case | What the architect decides |
| --- | --- | --- | --- | --- |
| [Apache Kafka](https://kafka.apache.org/documentation/) | Durable partitioned event log | Open source (Apache 2.0), self-hosted or managed | High-throughput event ingestion, pub/sub and independent replay across services | Topic and partition design, retention, replication, consumer groups |
| [Amazon Managed Streaming for Apache Kafka (MSK)](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html) | Managed Kafka cluster | AWS-managed cloud service | Use the Kafka ecosystem on AWS with reduced broker operations | Provisioned or Serverless capacity, version compatibility, networking and access control |
| [Amazon Kinesis Data Streams (KDS)](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) | Managed retained stream | AWS-managed cloud service | AWS-native telemetry, clickstream and event ingestion with independent consumers | Partition keys, shard capacity or on-demand mode, retention and replay window |
| [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html) | Buffered data delivery | AWS-managed cloud service | Continuously load logs and events into S3, Redshift, OpenSearch or Splunk | Destination-specific buffering, transformations, delivery failures and retry policy |
| [Apache Flink](https://flink.apache.org/what-is-flink/flink-architecture/) | Distributed stateful stream and batch processing | Open source (Apache 2.0), self-hosted or managed | Low-latency stateful analytics, windowed aggregations, event enrichment and detection | Event-time rules, parallelism, checkpoints, state and recovery behavior |
| [Amazon Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html) | Managed Flink execution | AWS-managed cloud service | Run continuous Flink analytics with reduced processing infrastructure operations | Application scaling, state size, lag, checkpoints and destination access |
| [Apache Spark Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html) | Incremental distributed processing, commonly using micro-batches | Open source (Apache 2.0), self-hosted or managed | Streaming ETL, data lake ingestion and analytics on existing Spark infrastructure | Trigger interval, schema, partitioning, checkpointing and sink delivery semantics |
| [Apache Spark Streaming (DStreams)](https://spark.apache.org/docs/latest/streaming-programming-guide) | Legacy micro-batch processing API | Open source (Apache 2.0), existing Spark installations | Maintain and understand older RDD-based streaming applications | Evaluate supported migration to Structured Streaming |
| [Kafka Streams](https://kafka.apache.org/documentation/streams/) | Stream-processing library embedded in Java applications | Open source (Apache 2.0), application-managed | Transform, join and aggregate data between Kafka topics | Application instances, state stores, partitioning and processing guarantees |
| [Apache Samza](https://samza.apache.org/) | Distributed stream processing | Open source (Apache 2.0), existing self-hosted pipelines | Existing continuous Kafka-based processing workloads | Check project maintenance and alternative engines. See [Storm, Samza and current stream-processing choices](#storm-samza-and-current-stream-processing-choices). |

**Apache Kafka and Amazon MSK.** A Kafka cluster comprises brokers that store a topic's partition logs. Producers write events and consumers subscribe and read using partition offsets. MSK provides managed Kafka infrastructure while application teams still control topics, producers, consumers, security configuration and processing behavior. Older Kafka installations used ZooKeeper to coordinate cluster metadata. Kafka 4 uses KRaft, with Kafka controllers managing metadata through a Raft-based protocol. MSK introduced KRaft support in Kafka 3.7.x and retained ZooKeeper support for compatible older versions. [Kafka architecture](Distributed-Messaging-and-Event-Driven-Architecture.md#kafka-partitions-replicas-and-consumer-groups) · [MSK metadata management](https://docs.aws.amazon.com/msk/latest/developerguide/metadata-management.html)

**Apache Flink.** Flink's dataflow engine processes streams and preserves state across records, so an application can maintain a rolling fraud-detection feature or join events while they arrive. Flink also executes bounded datasets using batch-specific optimizations. [Flink architecture](https://flink.apache.org/what-is-flink/flink-architecture/)

**Spark Streaming and Structured Streaming.** In the original Spark Streaming API a **DStream** (discretized stream) is represented by a succession of **RDDs** (resilient distributed datasets), each representing the records from a particular time interval. Spark distributes and processes these micro-batches across workers. Structured Streaming uses higher-level DataFrame/Dataset and Spark SQL abstractions for incremental stream computations. It commonly uses a micro-batch engine and supports processing state, windows, checkpoints and additional execution modes. Overall delivery guarantees depend on the source, application logic and destination. Apache identifies the original DStream API as legacy. [Spark Streaming legacy guide](https://spark.apache.org/docs/3.5.6/streaming-programming-guide.html) · [Structured Streaming guide](https://spark.apache.org/docs/latest/streaming/index.html)

#### AWS Streaming Architecture

The textbook groups the ingestion, delivery and processing capabilities under the Kinesis family. In a modern AWS stream pipeline, the services can independently read the same stream and carry out different jobs.

![Shop event sources feed Kinesis Data Streams, which retains records in shards. Managed Service for Apache Flink continuously processes the stream and writes results for dashboards or publishes derived events. Amazon Data Firehose independently delivers buffered raw records to destination storage.](assets/aws-streaming-kinesis-firehose-flink.svg)

[Open full-size AWS streaming architecture](assets/aws-streaming-kinesis-firehose-flink.svg)

- **Amazon Kinesis Data Streams (KDS)** ingests and retains raw event streams for processing and replay. Records have partition keys and sequence numbers, and multiple independent consumers can retrieve them within the configured retention window. [Kinesis concepts](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)
- **Amazon Data Firehose (formerly Kinesis Data Firehose, KDF)** collects records, optionally transforms them, buffers incoming data and delivers it to supported destinations, including Amazon S3, Amazon Redshift, Amazon OpenSearch Service and Splunk. The buffering size and time are configurable hints, with delivery typically triggered when the first condition is met. Actual batching and output format depend on the destination and service behavior. [Firehose buffering settings](https://docs.aws.amazon.com/firehose/latest/dev/create-configure-backup.html)
- **Amazon Managed Service for Apache Flink (formerly Kinesis Data Analytics for Apache Flink, KDA)** runs applications that read, analyze and transform streaming records. Results can update a dashboard or database, or flow into another stream for subsequent processing. The legacy Kinesis Data Analytics for SQL applications service was discontinued in January 2026. [Managed Flink documentation](https://docs.aws.amazon.com/managed-flink/latest/apiv2/Welcome.html) · [AWS SQL discontinuation guidance](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/discontinuation.html)

**Example of Firehose buffering.** Suppose an S3 delivery stream is configured with a 5 MiB size hint and a 60-second interval. If 5 MiB arrives in 10 seconds, the size condition is satisfied first. During a quieter period, the interval can trigger delivery of a smaller buffer. This reduces the number of small writes while introducing some delivery delay. Buffer values are hints, so they should be tuned and tested against the destination and freshness requirement.

For the online shop, use Kinesis for replayable event ingestion, Managed Flink for live checkout metrics, and Firehose for retaining raw events in the data lake. Choose Kafka or MSK when Kafka-compatible APIs, clients and ecosystem tools are central to the design. See the [worked Kinesis pipeline and platform comparison](Distributed-Messaging-and-Event-Driven-Architecture.md#amazon-kinesis-and-the-aws-streaming-pipeline).

### Worked Example: Choosing Storage for an Online Shop

Start with the [daily sales report](#start-with-requirements). A relational database and a scheduled SQL query may suffice. The following expanded design assumes the shop also needs independent product search, recommendations, live click analysis and long-term file retention.

| Requirement | Illustrative choice | Ownership and recovery |
| --- | --- | --- |
| Orders and refunds | PostgreSQL | Checkout commits the transaction and a pending event together. Reconcile provider references on retries. |
| Product catalog | MongoDB | Catalog owns product attributes. DynamoDB is another candidate for predictable key-based reads. |
| Shopping sessions | Redis | Set expiry and define how customers recover an expired session. Keep durable purchases in the order store. |
| Keyword search | OpenSearch | Rebuild the index from the catalog and track indexing lag. |
| Product images | Amazon S3 | Catalog records the approved object version. |
| Clickstream and business events | Kafka | Use separate topics and retention policies. Consumers deduplicate event IDs on replay. |
| Regional sales reporting | Redshift warehouse | Reconcile daily totals against orders and refunds before publishing. |
| Similar products | Qdrant | Re-embed changed products and record the embedding model version. |
| Long-term exports | S3 archival storage class | Apply lifecycle rules to eligible files and test restore time. |

```mermaid
flowchart TB
    App["Shop application"] --> Checkout["Checkout"]
    App --> Catalog["Catalog"]
    App --> Sessions[("Redis sessions")]
    Checkout --> Orders[("PostgreSQL orders and refunds")]
    Catalog --> Products[("MongoDB product records")]
    Catalog --> Images[("S3 product images")]
    Orders -->|"Outbox relay"| Log[("Kafka topics")]
    Products -->|"Catalog changes"| Log
    App -->|"Click events"| Log
    Log -->|"Catalog events"| Indexer["Index and embed products"]
    Indexer --> Search[("OpenSearch")]
    Indexer --> Vectors[("Qdrant")]
    Log -->|"Order, refund and click events"| ETL["Validate and transform"]
    ETL --> Warehouse[("Redshift")]
    Warehouse --> BI["Regional sales dashboard"]
    ETL --> Exports[("S3 exports")]
    Exports -->|"Lifecycle policy"| Archive[("Archive tier")]
```

The arrows follow writes and data movement. On a read, the app queries OpenSearch for words or Qdrant for similar products. Checkout verifies current price and stock with Catalog before accepting a purchase. A delayed search update may affect discovery while the order record stays correct.

**Cost of adding a store.** Assign an owner to each copy, set an acceptable delay and decide how to rebuild it if the stream has already expired. Monitor lag, reconcile counts, propagate corrections and deletions, and budget for extra storage and on-call work. [Distributed Cache](Distributed-Cache.md) · [Recovery and backfills](#recovery-backfills-and-exactly-once-claims)

## Processing, Analytics, and Visualization

**Data analytics** uses collected and prepared data to answer business questions. Data engineering ingests, cleans, integrates and transforms the data, analytical engines calculate results, and visualization tools present those results to users. For example, the shop might combine orders, returns and inventory to calculate profitability by region or investigate rising checkout failures. The processing architecture should satisfy the required time to insight, from an end-of-month billing report to live operational analytics and ad hoc queries.

### ETL and ELT

Both approaches **extract** data from sources such as apps, files and APIs, **transform** it by cleaning and reshaping it, and **load** it into a target such as a database or warehouse. The difference is **when and where the transformation happens**.

- **ETL** — Extract → clean and reshape the data → load the prepared rows into the target.
- **ELT** — Extract → load raw data into the target → clean and reshape it there.

Think of putting away groceries. With **ETL**, you wash and chop the vegetables before putting them in the fridge. With **ELT**, you put them in the fridge first and prepare them when you need them.

| Approach | Sequence | Example |
| --- | --- | --- |
| **ETL — extract, transform, load** | Prepare data before loading the intended target | Validate and aggregate an export before loading warehouse tables |
| **ELT — extract, load, transform** | Load into a target, then transform there | Load staging tables and use SQL to build reporting tables |

#### Can ETL and ELT Be Built Fully in SQL or Python?

**Python** can handle either pipeline end to end. For ETL, a Python script might fetch orders from an API, validate amounts and load clean rows into a warehouse. For ELT, the script could load raw orders first, then run a Python model inside a warehouse that supports Python execution.

**SQL** can handle all three steps when the platform can read the source and write to the target directly. For ETL, a source database could filter and aggregate orders in SQL before writing the results to the target. For ELT, a warehouse could load a file into a staging table and use SQL to build a reporting table. External APIs usually require a connector, an ingestion tool or a script.

#### When to Choose ETL or ELT

- **Choose ETL** when you must mask sensitive fields before they enter the target, when cleaning requires calls to an external API, or when a small target database has limited capacity for transformations.
- **Choose ELT** when a warehouse such as BigQuery or Snowflake can process large datasets efficiently and the team prefers SQL. If you retain the raw orders, you can revise a refund rule and rerun the transformation without fetching the orders again.

Keeping raw data increases storage use and requires access controls and a retention policy. In production, a scheduler such as Airflow can coordinate extraction, loading and transformation. [dbt](#data-transformation-with-dbt) can manage and test the SQL models that turn staged data into reporting tables.

The distinction depends on **which target** is under discussion. A pipeline can land raw files in object storage, transform them, and load a warehouse. This is ETL from the warehouse's perspective, even though the raw files are stored elsewhere. Both approaches require validation and restricted access to sensitive data.

For the sales dataset, transformations might standardize timestamps, validate amounts and currencies, apply status/refund rules, join a versioned region mapping, and aggregate totals. Preserve the information needed to explain or reproduce the result under the retention policy.

### Data Transformation with dbt

#### What Is dbt?

**dbt (data build tool)** is a data transformation framework used by data engineers and **analytics engineers** to turn raw data already loaded into an analytical data platform into reusable, documented and tested datasets. Teams express business logic through SQL models (and Python models on supported platforms). dbt coordinates the required transformations and uses the connected database, warehouse or query engine to execute them.

For example, the online shop loads order and refund records into staging schemas in its data warehouse. dbt can clean the raw records, join them, apply agreed business definitions and publish a sales data mart for BI reporting. A change to the business logic can be tracked in Git, tested and deployed like other software changes. [What is dbt?](https://docs.getdbt.com/docs/introduction)

#### How dbt Works

![Source systems feed an ingestion tool that loads raw tables into PostgreSQL or a warehouse. dbt models transform those tables within the platform through a dependency graph of staging, intermediate and mart models. Tests and documentation accompany the pipeline, and BI and AI applications consume the published datasets.](assets/dbt-elt-transformation-architecture.svg)

[Open full-size dbt ELT architecture](assets/dbt-elt-transformation-architecture.svg)

1. **Extract and load.** An ingestion component such as Airbyte, DMS or a scheduled Python job transfers source records into raw tables. The ingestion process owns extraction, CDC or retry behavior.
2. **Define transformation models.** A dbt SQL model is a query that describes a resulting analytical dataset. A staging model can standardize source fields, an intermediate model can join related records, and a mart model can publish business metrics.
3. **Build the dependency graph.** `source()` refers to declared source tables and `ref()` refers to another dbt resource, establishing dependencies. dbt uses these relationships to build a **directed acyclic graph (DAG)** that determines execution order and where independent work can be parallelized.
4. **Materialize results.** A model's materialization determines how its result is represented. It may be a view, a physical table, an incremental table or another supported form. dbt generates and submits the relevant SQL using the target platform's adapter.
5. **Test, document and publish.** Data tests check assumptions such as non-null IDs, uniqueness and relationships. Documentation and lineage describe model meaning, dependencies and downstream usage. A scheduler or CI/CD pipeline can run builds, tests and publication on a defined schedule.

| dbt concept | Purpose | Example |
| --- | --- | --- |
| **Model** | Define reusable transformations in code | `stg_orders` standardizes raw order records. |
| **Source** | Declare existing data supplied by other systems | `source('shop', 'orders')` identifies the ingestion-owned table. |
| **Reference (`ref`)** | Build on an existing model and declare a dependency | `ref('stg_orders')` connects the daily sales model to staging. |
| **DAG and lineage** | Describe execution dependencies and trace data from source to derived outputs | Inspect which sales dashboards may be affected by a change to the orders model. |
| **Materialization** | Specify how model results are exposed or persisted | A staging view and a persisted reporting table |
| **Incremental processing** | Process only the chosen new or changed records during regular runs | Merge newly ingested orders using a stable key and handle late changes according to a defined rule. |
| **Data tests and contracts** | Check data assumptions and declare expected model structure where supported | Ensure order IDs are unique and required columns have the expected types. |
| **Documentation and version control** | Preserve dataset definitions, project history and reviewable changes | Document the meaning of gross sales and approve modifications through pull requests. |

Incremental models require a correctly designed change filter, key and update strategy. Plan late arrivals, corrected records, deletes and full rebuilds when deciding whether incrementality is suitable. Data tests reveal violations of their declared expectations, and the team must decide how to quarantine, correct or publish affected outputs. [SQL models](https://docs.getdbt.com/docs/build/sql-models) · [Materializations](https://docs.getdbt.com/docs/build/materializations) · [Data tests](https://docs.getdbt.com/docs/build/data-tests)

##### Jinja Template Syntax in dbt

**Jinja** is a templating language that dbt uses to generate SQL dynamically. The double curly brackets `{{ ... }}` tell dbt to evaluate an expression before submitting the compiled SQL to the database. For example, the expression may resolve the name of a model, insert a variable's value or set a configuration option. This allows the same model code to work with different target schemas and environments.

| Jinja syntax | Purpose | Example in dbt |
| --- | --- | --- |
| `{{ ... }}` | Evaluate an expression or call a function or macro | `{{ ref('stg_orders') }}` |
| `{% ... %}` | Define control flow, variables or reusable macros | `{% if is_incremental() %}` |
| `{# ... #}` | Add a template comment that is removed during rendering | `{# Explain the model logic #}` |

**Example 1 — `ref()` references another dbt model.** The SQL model contains:

```sql
SELECT order_id, amount
FROM {{ ref('stg_orders') }}
```

If the target schema is `analytics`, the resulting SQL is equivalent to:

```sql
SELECT order_id, amount
FROM analytics.stg_orders
```

dbt also records that this model depends on `stg_orders` so it can determine build order and data lineage. If the target schema changes to `analytics_dev`, dbt can resolve the reference to that schema without changing the model query.

**Example 2 — `source()` references an existing source table.** If `sources.yml` declares `shop` as the source name, `raw` as its database schema and `orders` as a table, then:

```sql
SELECT order_id, amount
FROM {{ source('shop', 'orders') }}
```

compiles to SQL equivalent to:

```sql
SELECT order_id, amount
FROM raw.orders
```

The source declaration provides dbt with metadata and establishes the dependency on the ingestion-owned table. The exact compiled relation names may include database qualifiers and identifier quoting, depending on the adapter and target configuration.

**Example 3 — `config()` defines how the model is built.** In `models/stg_orders.sql`, the expression `{{ config(materialized='view') }}` configures the model to be a view. In `models/daily_sales.sql`, `{{ config(materialized='table') }}` configures a physical table. These expressions set dbt metadata and disappear from the compiled query text. During the build, the relevant materialization logic generates the database commands that create or update the model relation.

**Connection configuration.** The example's `profiles.yml` also uses Jinja in `password: "{{ env_var('DBT_PG_PASSWORD') }}"`. dbt reads the environment variable and uses its value when establishing the database connection, so the password need not be written into the project files.

To inspect the generated SQL in the dbt v1 learning project below, run `dbt compile --select stg_orders daily_sales` and inspect the files under `target/compiled/shop_analytics/models/`. Compiling renders the SQL and can require a data-platform connection. Building the models also executes their materialization logic.

> **Mental model.** Jinja is evaluated by dbt during compilation. The database executes the resulting SQL. `ref()` and `source()` resolve object names and record dependencies, while `config()` controls how a model is materialized.

[Jinja and macros](https://docs.getdbt.com/docs/build/jinja-macros) · [ref()](https://docs.getdbt.com/reference/dbt-jinja-functions/ref) · [source()](https://docs.getdbt.com/reference/dbt-jinja-functions/source) · [dbt compile](https://docs.getdbt.com/reference/commands/compile?version=1)

#### Worked Example: Sales Data Mart in PostgreSQL

Consider an on-premises PostgreSQL analytical database named `shop_analytics`. An ingestion component has populated `raw.orders`. dbt will publish the staging view `analytics.stg_orders` and the reporting table `analytics.daily_sales` within the same database.

For this example, **gross sales** means the sum of completed order amounts, before refunds. The source owns the order records, while the analytical models implement this reporting definition. The following is a standalone learning example for a test database and uses dbt v1 with the supported PostgreSQL adapter.

**1. Prepare illustrative input.** Assume an existing PostgreSQL database and an authorized ingestion user. Create this source schema and table in the example database, then load sample records.

```sql
CREATE SCHEMA raw;

CREATE TABLE raw.orders (
    order_id bigint PRIMARY KEY,
    order_date date NOT NULL,
    region text NOT NULL,
    status text NOT NULL,
    amount numeric(12, 2) NOT NULL
);

INSERT INTO raw.orders VALUES
    (101, '2026-12-20', 'North', 'COMPLETED', 120.00),
    (102, '2026-12-20', 'North', 'COMPLETED',  80.00),
    (103, '2026-12-20', 'South', 'COMPLETED', 150.00),
    (104, '2026-12-20', 'South', 'CANCELLED',  60.00);
```

**2. Install and configure dbt.** Use a Python environment supported by the selected dbt v1 release. The PostgreSQL adapter remains a v1 installation path as documented in December 2026.

```powershell
python -m pip install "dbt-core>=1.10,<2" "dbt-postgres>=1.9,<2"
dbt --version
dbt init shop_analytics
cd shop_analytics
```

When initializing the project, select the PostgreSQL adapter. Use the models below in this learning project and omit the generated demonstration models if present. A minimal `dbt_project.yml` can specify:

```yaml
name: shop_analytics
version: '1.0.0'
config-version: 2
profile: shop_analytics
model-paths: [models]
```

Configure the connection in `~/.dbt/profiles.yml` (in the user's home directory), for example:

```yaml
shop_analytics:
  target: dev
  outputs:
    dev:
      type: postgres
      host: localhost
      port: 5432
      user: dbt_reader_writer
      password: "{{ env_var('DBT_PG_PASSWORD') }}"
      dbname: shop_analytics
      schema: analytics
      threads: 2
```

Assume `dbt_reader_writer` already exists and is permitted to connect to the database, read `raw.orders` and create or update models in the `analytics` schema. Set `DBT_PG_PASSWORD` securely in the environment before running dbt. For remote PostgreSQL connections, configure the appropriate TLS and network access. Keep the connection profile and credentials outside Git. [PostgreSQL adapter setup](https://docs.getdbt.com/docs/local/connect-data-platform/postgres-setup) · [Namespace and adapter migration](https://docs.getdbt.com/docs/dbt/dbt-namespace-migration)

**3. Declare the source and its tests.** Save `models/sources.yml`:

```yaml
version: 2
sources:
  - name: shop
    schema: raw
    tables:
      - name: orders
        columns:
          - name: order_id
            data_tests:
              - not_null
              - unique
```

**4. Standardize the source records.** Save `models/stg_orders.sql`:

```sql
{{ config(materialized='view') }}

SELECT
    order_id,
    order_date,
    trim(region) AS region,
    lower(trim(status)) AS status,
    amount
FROM {{ source('shop', 'orders') }}
```

**5. Build the data mart.** Save `models/daily_sales.sql`:

```sql
{{ config(materialized='table') }}

SELECT
    order_date AS sales_date,
    region,
    COUNT(*) AS completed_orders,
    SUM(amount) AS gross_sales
FROM {{ ref('stg_orders') }}
WHERE status = 'completed'
GROUP BY order_date, region
```

Document the models in `models/models.yml` and add a few model-level tests:

```yaml
version: 2
models:
  - name: stg_orders
    description: Standardized order records from raw ingestion.
    columns:
      - name: order_id
        data_tests:
          - unique
          - not_null
  - name: daily_sales
    description: Daily completed-order count and gross sales by region.
    columns:
      - name: sales_date
        data_tests:
          - not_null
      - name: region
        data_tests:
          - not_null
```

**6. Run and verify.** From the project directory, run the connection check, build the sales model and its upstream dependencies, then generate and serve project documentation:

```powershell
dbt debug
dbt build --select +daily_sales
dbt docs generate
dbt docs serve
```

`dbt build` executes the selected models and their applicable tests in dependency order. The leading `+` includes upstream resources. The documentation commands expose project metadata and lineage in the local documentation interface. In a real project, CI/CD and scheduling can manage these commands. [dbt build (v1)](https://docs.getdbt.com/reference/commands/build?version=1) · [dbt docs (v1)](https://docs.getdbt.com/reference/commands/cmd-docs?version=1)

Query the published mart with `SELECT * FROM analytics.daily_sales ORDER BY region;`. The expected results for the sample input are:

| sales_date | region | completed_orders | gross_sales |
| --- | --- | --- | --- |
| 2026-12-20 | North | 2 | 200.00 |
| 2026-12-20 | South | 1 | 150.00 |

BI tools such as Superset or Metabase, as well as authorized analytical applications, can now query the documented mart. A larger project could use a separate warehouse, repeated incremental builds and additional tests for refunds, currency conversion and reconciliation with source records.

#### dbt SQL and Python Models

dbt supports both **SQL models** and **Python models** within a single project on compatible data platforms. SQL models are a natural fit for relational transformations such as joins, filters, aggregations and business metrics. Python models extend this approach to feature engineering, statistical computations and transformations that benefit from Python libraries and DataFrame APIs.

| Design consideration | SQL model | Python model |
| --- | --- | --- |
| **File and logic** | A `.sql` file containing a query, usually using SQL and Jinja | A `.py` file containing a `model(dbt, session)` function that returns a single DataFrame |
| **Upstream dependencies** | `{{ ref('model_name') }}` and `{{ source('source_name', 'table_name') }}` | `dbt.ref('model_name')` and `dbt.source('source_name', 'table_name')`, returning DataFrames |
| **Execution** | dbt submits SQL to the connected data platform | dbt submits Python code for execution in the platform's supported Python runtime |
| **Materialization** | View, table, incremental and other adapter-supported options | Table or incremental, subject to adapter support |
| **Typical use case** | Business rules, joins, SQL analytics and data marts | Feature engineering, statistical algorithms, custom transformations and supported Python libraries |
| **Tests, documentation and lineage** | Managed as dbt project resources | Uses the same dbt dependencies, YAML documentation and SQL-based data tests |

The `model(dbt, session)` function receives two arguments from dbt. `dbt` provides model configuration and dependency access. `session` represents the connected platform's Python execution environment, such as a Spark session. The function returns the transformed DataFrame, and the adapter handles publishing it as a model relation. External Python packages must be available in the target runtime. Python models support table and incremental materializations. View and ephemeral materializations are available only for supported SQL models. [Official Python model guide](https://docs.getdbt.com/docs/build/python-models) · [Materializations](https://docs.getdbt.com/docs/build/materializations)

**Supported execution environments.** According to the dbt v2 documentation, native Python models are supported on **Snowflake** (Snowpark), **BigQuery** (supported BigQuery DataFrames and Spark-based execution) and **Databricks** (PySpark). Check the adapter's runtime, version, library and incremental-strategy requirements. In the PostgreSQL v1 example above, dbt runs SQL models. Python transformations for that PostgreSQL pipeline can be executed by a separate Python job or Spark application, with its results loaded into tables used by dbt. [Supported data platforms](https://docs.getdbt.com/docs/supported-data-platforms?version=2.0) · [Python model configurations](https://docs.getdbt.com/reference/resource-configs/python-model-configs)

##### Worked Example: Python Feature Engineering on Databricks

Suppose the shop uses Databricks as its analytical platform and wants to prepare features for a downstream sales forecasting model. Use the same illustrative `stg_orders` and `daily_sales` SQL model logic as in the previous example, ported to the Databricks target with its raw source table already populated. The `daily_sales` SQL model produces one completed-sales summary per date and region. A dbt Python model can calculate a log-transformed sales feature and mean completed-order value using PySpark.

```mermaid
flowchart LR
    RAW["Raw orders"] --> STG["stg_orders · SQL"]
    STG --> SALES["daily_sales · SQL"]
    SALES --> BI["BI dashboards"]
    SALES --> FEAT["daily_sales_features · Python / PySpark"]
    FEAT --> MODEL["sales_features_for_ml · SQL"]
    MODEL --> ML["ML feature consumption"]
    classDef data fill:#dbeafe,stroke:#111,color:#111
    classDef process fill:#fff3cd,stroke:#111,color:#111
    classDef output fill:#dcfce7,stroke:#111,color:#111
    class RAW,STG,SALES data
    class FEAT,MODEL process
    class BI,ML output
```

All four dbt models participate in one dependency graph. The BI dashboard can use the shared sales mart, while an ML workflow can consume the derived feature table. The example shows how SQL-based business logic and Python feature engineering can be combined. These simple numerical transformations can also be expressed in SQL. Python is especially useful when subsequent models require richer statistical methods or supported ML libraries.

**1. Create the Python model.** Save the following as `models/daily_sales_features.py` in a dbt project connected to Databricks. Configure the project to use a compatible Python-capable cluster or job compute according to the [Databricks adapter configuration](https://docs.getdbt.com/reference/resource-configs/databricks-configs?version=2).

```python
from pyspark.sql import functions as F


def model(dbt, session):
    dbt.config(materialized="table")

    daily_sales = dbt.ref("daily_sales")

    features = daily_sales.withColumn(
        "log_gross_sales",
        F.when(F.col("gross_sales") >= 0, F.log1p(F.col("gross_sales"))),
    ).withColumn(
        "mean_completed_order_value",
        F.when(
            F.col("completed_orders") > 0,
            F.col("gross_sales") / F.col("completed_orders"),
        ),
    )

    return features
```

The model references the upstream SQL model using `dbt.ref()`. `log1p(x)` calculates the natural logarithm of `1 + x`, which compresses the scale of non-negative sales values and supports zero. The mean order value divides gross sales by the completed-order count. Invalid negative gross sales or zero completed-order counts yield null for the corresponding feature in this example, allowing a later data-quality check to flag them. Returning a PySpark DataFrame allows the adapter to write the result as a table on the target platform.

Using the earlier sample order records, the calculated features are approximately:

| sales_date | region | completed_orders | gross_sales | log_gross_sales | mean_completed_order_value |
| --- | --- | ---: | ---: | ---: | ---: |
| 2026-12-20 | North | 2 | 200.00 | 5.3033 | 100.00 |
| 2026-12-20 | South | 1 | 150.00 | 5.0173 | 150.00 |

**2. Document and test the feature model.** Add the model entry to the project's `models/models.yml` under `models:` (the following is a minimal standalone YAML example for this model):

```yaml
version: 2
models:
  - name: daily_sales_features
    description: Historical completed-sales features by date and region.
    columns:
      - name: sales_date
        data_tests:
          - not_null
      - name: region
        data_tests:
          - not_null
      - name: log_gross_sales
        data_tests:
          - not_null
      - name: mean_completed_order_value
        data_tests:
          - not_null
```

**3. Publish a downstream SQL model.** Create `models/sales_features_for_ml.sql` to demonstrate that a SQL model can also read the result of a Python model.

```sql
{{ config(materialized='view') }}

SELECT
    sales_date,
    region,
    completed_orders,
    log_gross_sales,
    mean_completed_order_value
FROM {{ ref('daily_sales_features') }}
```

**4. Build and test both languages together.** In the configured Databricks dbt project, use `dbt build --select +sales_features_for_ml` to build the downstream SQL view and its upstream SQL and Python dependencies. To run just the Python model when upstream data is current, use `dbt run --select daily_sales_features`. The target needs the necessary database and compute privileges, and the Python model runs remotely on the configured platform.

For ML forecasting, join historical feature rows to a later target window using an appropriate prediction cutoff. Features calculated from the completed day's sales can help predict future sales. Using that same day's completed totals to predict its sales before the day finishes would expose future information and cause data leakage. See [Publishing Trustworthy Outputs](#publishing-trustworthy-outputs).

> **Mental model.** dbt coordinates SQL and Python transformations through the same dependency graph, documentation and testing workflow. The configured data platform executes each transformation using its supported runtime.

#### dbt Editions and Deployment Choices

| Edition or distribution | Licensing and deployment | When to consider it |
| --- | --- | --- |
| **dbt Core v1** | Apache 2.0 open-source Python-based CLI with individually installed adapters | Existing projects or data platforms that still use a supported v1 adapter, including PostgreSQL in the example above |
| **dbt OSS (formerly dbt Core v2)** | Apache 2.0 open-source v2 runtime, self-hosted | Organizations requiring a fully open-source v2 distribution and supported adapters |
| **dbt v2 (formerly Fusion)** | Free locally installable distribution with additional proprietary capabilities and optional commercial features | Teams wanting the full v2 CLI experience where adapter support and licensing fit their requirements |
| **dbt Platform (formerly dbt Cloud)** | Commercial hosted platform, with edition-dependent capabilities | Managed development, job scheduling, CI/CD, documentation hosting, monitoring and team collaboration |

dbt v2 reached general availability in September 2026. The open-source runtime is now called dbt OSS and the full distribution is called dbt. The v1 generation remains relevant for existing projects and adapters. Check supported platforms, features and versions before choosing or upgrading an engine. [Official distribution comparison](https://docs.getdbt.com/blog/comparing-dbt-and-dbt-oss) · [Supported data platforms](https://docs.getdbt.com/docs/supported-data-platforms) · [dbt setup](https://docs.getdbt.com/docs/about-setup)

#### When to Choose dbt

| Requirement | Technology to evaluate | Architectural fit |
| --- | --- | --- |
| Reusable SQL transformations, lineage, data tests and documented analytical models | **dbt** | ELT transformation inside a supported database, warehouse or query engine |
| Large-scale distributed file processing, complex code-based transformations or Spark ML workloads | **Apache Spark** | Distributed compute across workers, with Python, SQL and other supported APIs |
| Scheduling, retries and dependencies across heterogeneous pipeline stages | **Apache Airflow** | Orchestrate extraction, dbt builds, Spark jobs and publishing tasks |
| AWS-managed integration, cataloging and distributed transformation jobs | **AWS Glue** | AWS-native ETL, data catalog and managed processing infrastructure |
| Continuous stateful event processing and low-latency stream analytics | **Apache Flink** | Stream transformations as events arrive, with state and checkpoint management |

These tools can work together. For example, an Airflow workflow can trigger a scheduled source extraction, wait for warehouse loading, run `dbt build`, check quality results and publish the output for BI consumption. AWS Glue or Spark can prepare complex input files upstream, and dbt can build SQL-based analytical marts afterward. Evaluate compute costs, adapter compatibility, deployment constraints and the complexity of the transformations.

> **Mental model.** Ingestion collects and loads data. dbt transforms it inside the data platform using reusable, tested models. BI tools visualize the resulting analytical datasets.

#### dbt-Managed Data Marts for Agentic NL2SQL

**Natural language to SQL (NL2SQL)** allows users to ask analytical questions in plain language and receive answers based on database queries. A useful architecture for an enterprise AI Analyst combines **retrieval-guided, template-based NL2SQL** with fully dynamic LLM-generated SQL for authorized exploratory questions. The system retrieves relevant published data models and approved query templates, then extracts parameters for an appropriate template or generates new SQL from the retrieved schema and business definitions. Both paths execute through a common validation and authorization layer against governed analytical datasets.

Consider an on-premises banking PostgreSQL platform with domain-specific data marts for cash loans, deposits, credit cards, POS and HR. dbt models can standardize source records, document business rules, test the data and build published analytical views or tables. A separate AI application can then query the marts according to the authenticated employee's permissions.

```mermaid
flowchart TB
    SOURCE["Core banking, deposits, HR and other source systems"] --> IN["Scheduled ingestion / CDC"]
    IN --> RAW["Raw tables in the analytical database"]
    RAW --> DBT["dbt build: SQL transformations and data tests"]
    DBT --> MART[("Published PostgreSQL domain marts")]
    DBT --> META["Model descriptions, columns, lineage, quality and freshness"]
    META --> CATALOG["Versioned catalog of published relations and approved templates"]
    CATALOG --> V[("Vector / hybrid metadata index")]
    U["Bank employee question"] --> AG["LangGraph AI Analyst"]
    V --> AG
    AG --> PATH{"Suitable template?"}
    PATH -->|Yes| T["Approved template + typed parameters"]
    PATH -->|No match, clear and permitted| DYN["LLM-generated dynamic SQL + typed parameters"]
    PATH -->|Ambiguous or unauthorized| STOP["Clarify / reject request"]
    T --> Q["SQL and authorization validation"]
    DYN --> Q
    Q --> MART
    MART --> RESP["Grounded analytical answer"]
    classDef data fill:#dbeafe,stroke:#111,color:#111
    classDef process fill:#fff3cd,stroke:#111,color:#111
    classDef output fill:#dcfce7,stroke:#111,color:#111
    class SOURCE,RAW,MART,META,CATALOG,V data
    class IN,DBT,AG,PATH,T,DYN,Q process
    class U,RESP,STOP output
```

The data engineering pipeline runs on a schedule or in response to approved ingestion events. The AI Analyst reads the successfully published data marts during user requests. If a requested dataset is stale, the system can report its freshness or follow a separately authorized refresh workflow. This makes repeated analytical questions cheaper to answer and helps maintain consistent business definitions.

##### Model Metadata and Template Retrieval

dbt project artifacts contain information useful for the AI application's **data catalog**, including descriptions, source and model dependencies, compiled relations, documented columns and tests. Depending on the dbt version and configuration, the application can read `manifest.json`, `catalog.json`, semantic metadata or the v2 dbt Information Schema. The publication pipeline can export approved metadata after successful builds so a retrieval index matches the deployed data model version. [dbt artifacts](https://docs.getdbt.com/reference/artifacts/dbt-artifacts) · [Manifest](https://docs.getdbt.com/reference/artifacts/manifest-json) · [dbt Information Schema](https://docs.getdbt.com/docs/build/dbt-information-schema?version=2.0)

For example, a catalog entry for a banking mart might describe:

| Metadata | Illustrative value |
| --- | --- |
| Domain | Cash loans |
| Model | `disbursement_daily` |
| Published relation | `cash_loan.disbursement_daily` |
| Business description | Daily disbursed cash-loan amounts in AZN by branch |
| Grain | One row per business date and branch |
| Columns | `business_date`, `branch_id`, `amount_azn` |
| Business rule | Include posted cash-loan disbursements under the bank's approved metric definition |
| Approved query template | `loan_disbursement_by_branch` |
| Parameters | `start_date` inclusive, `end_date` exclusive |
| Governance | Domain owner, access policy, model and template versions, freshness and test status |

Embed the descriptions of approved models and templates and store those embeddings with stable IDs and catalog metadata. At request time, compare the user's question embedding with descriptions using cosine similarity, optionally combine the results with keyword search and rerank the candidates. Filter retrieval by the caller's permitted domains and datasets. A high similarity score indicates semantic relevance; validate columns, grain, freshness, permissions and the requested metric before choosing a template. The deployed model, not the retrieved description, supplies the actual data.

The agent can retrieve descriptions for dbt SQL models and the published outputs of compatible dbt Python models. For NL2SQL, the query operates against the resulting approved relational datasets. On PostgreSQL, separate Python jobs can supply analytical input tables for dbt SQL models when native Python execution is unavailable through the adapter.

> **Mental model.** dbt prepares the documented data foundation. The searchable catalog helps an AI agent identify a suitable dataset and approved query. LangGraph coordinates the user-request workflow, and the database executes the query.

See [Worked Design: Retrieval-Guided NL2SQL for a Banking AI Analyst](Agentic-Systems-Design.md#worked-design-retrieval-guided-nl2sql-for-a-banking-ai-analyst) for the LangGraph sequence, parameter contract, Jinja template and SQL execution controls.

##### dbt Semantic Layer, MetricFlow and MCP

A **semantic layer** defines the business meaning of data, including standard metrics, dimensions used for filtering and grouping, and entities that connect datasets. For example, the cash-loan team can define `total_cash_loan_disbursement` as the sum of approved disbursement amounts, and expose `branch` and `business_date` as dimensions. A consumer can request the metric with a branch grouping and a date range without reproducing the underlying aggregation rules in every query.

| Component | Responsibility and deployment consideration |
| --- | --- |
| **MetricFlow** | Apache 2.0 open-source component that interprets semantic model and metric definitions and constructs SQL for supported metric requests. It can be installed and used locally with compatible dbt projects. |
| **dbt Semantic Layer** | Provides interfaces for querying governed metrics and dimensions over published models. The managed service layer, gateway and APIs are commercial dbt platform capabilities on supported plans. |
| **dbt MCP Server** | Model Context Protocol integration for AI applications to discover dbt metadata, lineage, metrics and supported query capabilities. It offers self-hosted and dbt-hosted remote configurations. Available tools depend on authentication, configuration and platform access. |

For an on-premises system, evaluate a local dbt project with exported metadata, approved SQL templates and read-only PostgreSQL query tools. Local MetricFlow is another option for standardized metric requests when the project and adapter support it. Where the commercial dbt platform is permitted, the Semantic Layer APIs can provide governed dynamic metric queries, and the MCP integration can expose selected discovery and analytical query tools to the agent. Use separate, explicitly authorized tooling for dbt administration, builds and other state-changing actions.

These capabilities can complement template retrieval. A semantic layer is suited to flexible requests using governed metrics and dimensions, while controlled templates suit recurring, precisely defined reports. Fully dynamic LLM-generated SQL is an explicit fallback for novel analytical questions when the intent is clear, the necessary data is authorized and the query passes the constrained read-only validation path. [Semantic Layer architecture and licensing](https://docs.getdbt.com/docs/use-dbt-semantic-layer/sl-architecture) · [Local MetricFlow](https://docs.getdbt.com/docs/build/metricflow-commands) · [dbt MCP Server](https://docs.getdbt.com/docs/dbt-ai/about-mcp)

### Batch, Streaming, and Interactive Queries

| Mode | What triggers the work | Example |
| --- | --- | --- |
| **Batch** | A bounded dataset or covered interval is ready | Compute yesterday's regional sales |
| **Streaming** | Records arrive in a potentially unbounded input | Incrementally update a recent-sales view |
| **Micro-batch** | Small batches run repeatedly | Update an aggregate from newly arrived records every interval |
| **Interactive query** | A consumer submits a question | Investigate a regional drop through SQL |

Batch does not necessarily mean hours or cold data; streaming does not necessarily mean immediate final answers. Scheduled and interactive queries can read the same prepared dataset. A warehouse can ingest streams: [Redshift streaming ingestion](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-streaming-ingestion.html) is one example.

### Time, State, and Flow Control

| Concept | Simple explanation |
| --- | --- |
| **Event time** | When the source says something happened |
| **Processing time** | When a processor handles the record |
| **Window** | A defined grouping interval, such as sales per five minutes |
| **Late event** | A record arriving after the processing system has advanced past its expected interval |
| **Watermark** | A progress estimate used to decide when event-time results can advance; it is not proof that no earlier event will arrive |
| **State** | Retained information such as current totals or previously seen event IDs |
| **Checkpoint** | Recoverable progress/state used by the processing framework |
| **Backpressure** | A slower downstream stage limits upstream progress or causes buffered work to grow |

Define whether late events update earlier results, go to a correction path, or are rejected under an explicit policy. Buffers are finite: a durable log buys recovery time, not infinite capacity. See [Flink's time and state terminology](https://nightlies.apache.org/flink/flink-docs-master/docs/concepts/glossary/); the linked master documentation can evolve.

### Processing and Consumption Tools

| Category | Illustrative technology | Responsibility |
| --- | --- | --- |
| **Distributed processing** | Apache Spark, Apache Flink | Execute transformations and stateful computations across workers |
| **SQL query engine** | Amazon Athena or a warehouse's query engine | Execute analytical queries over supported datasets |
| **SQL data transformation** | [dbt](#data-transformation-with-dbt) | Build reusable, tested and documented analytical models inside a supported data platform |
| **Workflow orchestration** | Apache Airflow | Schedule tasks, dependencies, and workflow recovery |
| **Interactive exploration** | Notebooks and SQL clients | Investigate data and develop analyses |
| **BI / reporting** | Power BI, Tableau, or another integrated BI tool | Present governed metrics, reports, and dashboards |

Spark supports batch and streaming computation; [Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html) commonly executes incrementally through micro-batches. Flink supports bounded and unbounded inputs. [Airflow](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html) coordinates workflows; it is not the durable event log or the engine performing every distributed transformation.

#### Workflow Orchestration

**Workflow orchestration** coordinates when pipeline tasks start, in what dependency order they run, how failures are retried and when completed datasets are published. For example, Airflow can schedule source ingestion, wait for the raw data to arrive, run Spark or dbt transformations, check data quality, and update the reporting mart. The processing engines execute the data transformations. A continuously running streaming application processes its incoming records independently of the batch workflow schedule.

Common orchestration options include Apache Airflow, Dagster, Prefect, Argo Workflows, Azure Data Factory and Fabric Data Factory, AWS Step Functions and Amazon MWAA, and Google Cloud Managed Service for Apache Airflow (formerly Cloud Composer). Choose according to deployment environment, dependencies, backfills, recovery, monitoring and integration with processing tools. [Airflow](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html) · [Dagster](https://docs.dagster.io/) · [Prefect](https://docs.prefect.io/) · [AWS workflow choices](https://docs.aws.amazon.com/datapipeline/latest/DeveloperGuide/migration.html) · [Managed Airflow](https://docs.cloud.google.com/composer/docs)

#### Distributed Processing with Hadoop and Spark

**Apache Hadoop** provides distributed storage and processing components. In a conventional Hadoop cluster, **HDFS** retains files in distributed blocks and **YARN** manages the compute resources on cluster nodes. **MapReduce** breaks a large computation into parallel tasks. For example, when counting orders per region, map tasks read input partitions and emit `(region, count)` pairs. The framework groups these intermediate records by key through a shuffle, and reduce tasks calculate the totals. Failed tasks can be retried on available workers, while cluster components track resource and task progress. Hadoop can use inexpensive commodity servers, with data-local execution when supported by the storage layout. [Hadoop MapReduce tutorial](https://hadoop.apache.org/docs/current/hadoop-mapreduce-client/hadoop-mapreduce-client-core/MapReduceTutorial.html) · [Hadoop and HDFS](#hadoop-and-hdfs)

**Apache Spark** is a distributed processing engine for batch transformations, interactive analysis, SQL, streaming data and other large-scale computation. It can reuse cached intermediate data in memory and also reads and writes durable storage. Executors can spill data to disk when memory is insufficient. Spark can run in standalone clusters, on YARN or on Kubernetes, and managed cloud services can provision these resources.

![A Spark driver constructs a directed acyclic graph of transformations, groups work into stages and schedules parallel tasks on executors. Workers read partitioned input and exchange grouped data at a shuffle boundary, then write output to shared storage.](assets/spark-distributed-processing-dag.svg)

[Open full-size Spark architecture](assets/spark-distributed-processing-dag.svg)

1. **Driver.** The application's main process defines the computation. As transformations are specified, Spark constructs a dependency graph of operations. An action such as writing the results triggers a job.
2. **DAG (Directed Acyclic Graph).** Nodes represent operations or dependencies in the computation, and directed edges describe the flow of data or prerequisites. The graph has no directed cycles. For example, read orders → filter valid orders → group by region → calculate totals. Spark organizes the execution into stages, commonly separated by a shuffle.
3. **Cluster manager and executors.** The cluster manager allocates resources to the Spark application. The driver schedules tasks on executors, processes that carry out partitions of the computation in parallel on worker nodes. Each stage can have many tasks.
4. **Shuffle and output.** Grouping or joining by a key may require redistribution of records between executors. Spark can cache reused datasets, exploit partitioning and optimize queries to reduce unnecessary work. Persist the final results into a data lake, warehouse or another supported store.

Spark tracks dependencies so lost intermediate partitions can often be recomputed. Parallelism can improve throughput, but partition skew, network shuffles, memory pressure and storage bandwidth can limit performance. [Spark cluster overview](https://spark.apache.org/docs/latest/cluster-overview.html) · [Spark RDD programming guide](https://spark.apache.org/docs/latest/rdd-programming-guide.html)

#### Data Processing and Analysis Technology Choices

| Technology | What it does | Licensing and deployment | Typical use case or design consideration |
| --- | --- | --- | --- |
| [Apache Hadoop / MapReduce](https://hadoop.apache.org/) | Parallel processing of files and large bounded datasets across distributed workers | Open source (Apache 2.0), self-managed or managed clusters | Large batch jobs, existing HDFS/YARN estates, recovery through task retries |
| [Apache Spark](https://spark.apache.org/) | Distributed SQL, batch, streaming and in-memory computation with optional caching | Open source (Apache 2.0), self-managed or managed | Large ETL jobs, analytical joins, shared batch and streaming workloads, ML data preparation |
| [Apache Hive](https://hive.apache.org/) | SQL and metadata layer for warehouse-style querying of distributed data. HiveQL (HQL) lets analysts express filters, projections, joins and aggregates using SQL-style syntax. | Open source (Apache 2.0), self-hosted or managed | SQL analysis over Hadoop or lake datasets. Define table schemas, formats and partition metadata. |
| [Apache Pig](https://pig.apache.org/) | Dataflow scripting with Pig Latin. Scripts express loading, filtering, grouping, nested-data operations, joins and output steps that the runtime turns into execution jobs. | Open source (Apache 2.0), self-hosted or selected managed Hadoop releases | Transform raw and semi-structured logs or combine inputs before publishing structured tables. Consider Spark for new pipelines. |
| [Presto](https://prestodb.io/) / [Trino](https://trino.io/) | Distributed SQL query engines with coordinators, workers and connectors. Execute joins, aggregates and ad hoc queries across supported sources. | Open source (Apache 2.0), self-hosted or managed | Interactive SQL analytics and federated queries over lake, warehouse or operational sources. Size memory for joins and aggregation, and configure spill and retry behavior. |
| [Apache HBase](https://hbase.apache.org/) | Distributed wide-column NoSQL store, conventionally backed by HDFS. Supports keyed reads, large sparse tables, compression and block caching. | Open source (Apache 2.0), self-hosted or supported managed clusters | High-volume row-key and range-based access. See [Apache HBase](Databases-and-Storage.md#apache-hbase). |
| [Hue (Hadoop User Experience)](https://gethue.com/) | Browser-based SQL assistant for querying supported engines, browsing data, inspecting query status/logs and managing accessible metadata | Open source (Apache 2.0), self-hosted or bundled in supported platforms | Give analysts a common web interface for Hadoop/Hive or other SQL engines instead of installing command-line clients on every workstation. |
| [Apache Zeppelin](https://zeppelin.apache.org/) | Browser notebooks with interpreters for processing backends such as Spark, Python, Scala, Hive and JDBC, plus charts over supported results | Open source (Apache 2.0), self-hosted or managed | Exploratory SQL and Spark analysis with code and visualization in a single document |
| [Jupyter Notebook / JupyterHub](https://jupyterhub.readthedocs.io/en/stable/) | Interactive notebooks with executable code, text and charts. JupyterHub authenticates users and starts and manages separate notebook environments. | Open source (BSD 3-Clause), self-hosted on servers or Kubernetes, or supplied by a managed platform | Multi-user exploratory analysis, data engineering experimentation and data science/ML development |
| [Ganglia](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-ganglia.html) | Distributed cluster monitoring, including host resource usage and historical charts (legacy EMR integration) | Open source, existing self-managed or older EMR clusters | Monitor Hadoop cluster health and individual workers. Older EMR primary-node dashboards can be reached through a secured SSH tunnel. |

Hue provides pluggable authentication backends, including local accounts, LDAP, PAM, Kerberos SPNEGO, SAML 2.0 and OAuth-based integration. Older material also mentions OpenID. Confirm the backend and identity-provider support for the installed version, prefer supported SSO configurations, and enforce data access policies at the underlying query engine. Hue's metadata browser can help inspect Hive tables and their schemas. [Hue authentication configuration](https://docs.gethue.com/administrator/configuration/server/)

Hive provides table definitions and schema-on-read over stored data, while Pig scripts express procedural dataflows. Presto and Trino are related but separate projects. They emphasize distributed interactive SQL and can spill intermediate data to disk in supported configurations, which may slow a query. If memory limits cannot be satisfied, a query may fail or require a retry depending on the engine and execution configuration. [Presto spill to disk](https://prestodb.io/docs/current/admin/spill.html)

**Maintenance and version considerations.** Apache Pig released version 0.18.0 in September 2025, so it should be evaluated on compatibility and ecosystem fit instead of being described as formally retired. Amazon EMR removed Ganglia beginning with release 7.0.0 and added the CloudWatch agent. For newer monitored clusters, evaluate CloudWatch or Prometheus/Grafana according to the environment. Check each platform's supported components before deploying. [Pig releases](https://pig.apache.org/releases.html) · [EMR 7.0.0 release notes](https://docs.aws.amazon.com/emr/latest/ReleaseGuide/emr-700-release.html)

#### Storm, Samza and Current Stream-Processing Choices

| Tool | Where it fits | What to evaluate for a new pipeline |
| --- | --- | --- |
| **Apache Storm** | Runs a topology of computations over continuous event streams, such as counting checkout failures as they happen. Apache continues to publish releases. [Apache Storm](https://storm.apache.org/) | Keep Storm in consideration when the team already operates it. Compare [Flink](https://flink.apache.org/what-is-flink/flink-architecture/) when the workload needs event-time windows, state and recovery. |
| **Apache Samza** | Processes continuous event streams, often in Kafka-based pipelines. Apache’s September 2026 board report lists it as dormant. [Apache Samza board history](https://apache.org/foundation/board/minutes/Samza.html) | Evaluate [Kafka Streams](https://kafka.apache.org/documentation/streams/) for transformations in a Java service with Kafka topics as inputs and outputs. Consider [Spark Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html) when the team shares Spark infrastructure and SQL transformations with batch workloads. |

These processors take incoming records and compute new results. A collector such as Fluent Bit gets logs into the pipeline. A broker such as Kafka can retain events for later use. Check latency, state recovery, connector support and the work the team can operate before choosing a processor.

Distributed execution introduces network transfers, skew, and resource management. Adding workers does not guarantee proportional speedup. Hadoop/HDFS remains useful background for understanding storage and compute coupling, but Hadoop is not a necessary component of every data platform.

### Data Processing in the Cloud

Cloud processing services provide managed compute, SQL query execution, ETL and analytics environments. They can reduce provisioning and infrastructure maintenance and help teams scale compute independently of storage. Choose a service according to processing models, supported tools, latency, orchestration, deployment constraints and operating cost.

| Provider and technology | What it does | Requirement or typical use case |
| --- | --- | --- |
| AWS — [Amazon EMR (Elastic MapReduce)](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html) | Managed big-data processing using supported engines, including Hadoop, Spark, Hive, Presto/Trino and selected HBase workloads. Supports multiple deployment options. | Distributed ETL, existing open-source big-data tools and scaling processing resources separately from S3 storage |
| AWS — [AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html) | Managed data integration, ETL jobs, Data Catalog and orchestration capabilities | Discover schemas, transform data and coordinate recurring integration jobs with minimal server management |
| AWS — [Amazon Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) | Serverless interactive SQL access to supported data sources, including datasets in S3 | Ad hoc querying and BI exploration without copying every dataset into a warehouse. Optimize file format, partitioning and scan volume. |
| GCP — [BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction) | Managed analytical warehouse and distributed SQL engine supporting batch and streaming ingestion | Large SQL analytics, governed reporting, and data transformation inside the warehouse |
| GCP — [Dataflow](https://docs.cloud.google.com/dataflow/docs/overview) | Managed processing based on the Apache Beam model for bounded and unbounded inputs | Unified batch and streaming ETL, e.g., transforming Pub/Sub events for BigQuery |
| GCP — [Dataprep by Trifacta](https://help.alteryx.com/dataprep/en/getting-started-with-dataprep-by-trifacta.html) | Visual data exploration, cleaning and transformation integrated with GCP, operated by partner Alteryx | Existing low-code data-preparation workflows. Check Marketplace edition and support. For new BigQuery workflows, evaluate BigQuery's native data preparation capabilities. |
| Azure — [HDInsight](https://learn.microsoft.com/en-us/azure/hdinsight/hdinsight-overview) | Managed clusters for supported versions of open-source frameworks such as Hadoop, Spark, HBase and Kafka | Existing Hadoop-style managed workloads. Check cluster types, component versions and retirement dates. |
| Azure — [Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/introduction/) | Managed analytics platform using Apache Spark and lakehouse capabilities | Collaborative notebooks, distributed ETL, streaming pipelines, analytics and ML engineering |
| Azure — [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is) | Integrated analytics, SQL pools, Spark pools and data integration | SQL warehouse and lake queries, enterprise BI and managed analytical pipelines |

The services in this table are vendor-managed or commercial cloud offerings, which may incorporate open-source engines. BigQuery also provides [native data preparation](https://docs.cloud.google.com/bigquery/docs/data-prep-introduction) with visual transformation assistance and scheduling through Dataform. Dataprep by Trifacta is a partner product with its own editions and licensing. HDInsight support is version- and component-specific, so consult the [Azure retirement notices](https://learn.microsoft.com/en-us/azure/hdinsight/hdinsight-component-retirements-and-action-required) before selecting a cluster.

### Visualizing Data

**Data visualization** transforms prepared analytical results into charts, tables, dashboards and reports so people can recognize patterns, compare metrics and make decisions. **Business intelligence (BI)** combines these capabilities with analytical queries, business metrics, and reporting workflows. In the online shop example, a sales dashboard can show revenue per customer, regional inventory, profitability and the sources of advertising referrals. Operational dashboards can surface unusual account activity or rising failure rates.

| Technology | Capabilities | Licensing and deployment | Requirement or typical use case |
| --- | --- | --- | --- |
| [AWS Quick Sight (formerly Amazon QuickSight)](https://docs.aws.amazon.com/quick/latest/userguide/) | Managed BI with interactive charts, calculated fields, dataset preparation, embedded dashboards and SPICE caching | Proprietary AWS-managed cloud service | AWS-based analytics with Athena, Redshift and other supported data sources, low infrastructure operations |
| [Kibana](https://www.elastic.co/kibana) | Elasticsearch-backed search, log exploration, time-series dashboards and geospatial visualization | Core free-source features offer AGPLv3 licensing, while Elastic's default distribution is under Elastic License 2.0. Self-managed or Elastic Cloud. | Observability, log and event analytics, search and investigations over indexed data |
| [Tableau](https://www.tableau.com/products) | Drag-and-drop visual exploration, advanced charting, interactive dashboards and data connections | Proprietary, Tableau Cloud or self-managed Tableau Server | Analyst-led exploration, combining multiple sources and rich business dashboards |
| [Spotfire](https://www.spotfire.com/products/spotfire-analytics) | Interactive in-memory and connected analytical workflows, time-series and geospatial analysis | Proprietary, vendor-supported server/cloud deployment options | Complex industrial, scientific or operational data investigations and continuous discovery |
| [Jaspersoft](https://community.jaspersoft.com/download-jaspersoft/community-edition/) | Report designer, Java report generation, highly formatted reports and embedded analytics | Community JasperReports Library and Studio offerings, commercial JasperReports Server and advanced features | Invoices, financial statements, scheduled reports and embedding formatted reports in applications |
| [Microsoft Power BI](https://learn.microsoft.com/en-us/power-bi/fundamentals/power-bi-overview) | Interactive reports, semantic models, data preparation, DAX calculations and visualization | Proprietary, Desktop and cloud service, with Power BI Report Server for supported on-premises deployments | Self-service BI, enterprise reporting and Microsoft ecosystem integration |

**AWS Quick Sight and SPICE.** AWS's BI component, previously called Amazon QuickSight, is now called AWS Quick Sight within the AWS Quick platform. **SPICE** (Super-fast, Parallel, In-memory Calculation Engine) imports supported datasets into an in-memory analytical engine to accelerate dashboard interactions and reduce repeated source queries. Alternatively, supported sources can be queried directly. Plan dataset refresh frequency, permission propagation and the cost of imported capacity. Quick Sight includes visualizations such as line charts, pie charts, treemaps, heat maps and histograms, calculated fields, data-preparation operations and supported ML-assisted forecasting capabilities. [AWS Quick history](https://docs.aws.amazon.com/quick/latest/userguide/doc-history.html) · [SPICE capacity](https://docs.aws.amazon.com/quick/latest/userguide/managing-spice-capacity.html)

**BI architecture considerations.** Select the tool by users' skills, data sources, visualization needs, deployment constraints (cloud or on-premises), permissions, data freshness, connectivity, licensing and cost of delivery. Measure how long it takes to build and maintain dashboards as well as query response times and concurrency. In-memory caches and direct querying have different freshness and resource trade-offs. Check [Elastic's licensing FAQ](https://www.elastic.co/pricing/faq/licensing) for Kibana editions, and [Jaspersoft's current Community Edition](https://community.jaspersoft.com/download-jaspersoft/community-edition/) for its library and Studio offerings. The vendor no longer offers the JasperReports Server Community Edition.

#### Open-Source and Self-Hosted BI Alternatives

For organizations with on-premises data, a limited software licensing budget or a need to customize analytics, open-source and self-hosted BI tools provide alternatives to Tableau, Power BI and managed cloud BI services. They can connect to existing databases and warehouses so users can explore and visualize data. The application and data access layers still need to be operated securely.

| Technology | Capabilities | Licensing and deployment | Requirement or typical use case | What to consider |
| --- | --- | --- | --- | --- |
| [Apache Superset](https://superset.apache.org/docs/) | Visual chart builder, extensive chart library, SQL Lab, lightweight semantic layer, role-based access control and dashboard embedding | Open source (Apache 2.0), self-hosted on-premises or in the cloud | SQL-oriented analytics teams building interactive enterprise dashboards over existing databases or warehouses | Plan metadata database, caching, workers, security and upgrades. Complex data modeling and transformation may need a separate tool. [Architecture](https://superset.apache.org/docs/installation/architecture/) |
| [Metabase](https://www.metabase.com/docs/latest/questions/query-builder/editor) | Visual query builder, SQL editor, saved questions, dashboards and embedding | Open Source Edition under AGPL, self-hosted. Commercial editions and managed cloud hosting also available. | Self-service BI for business users without SQL skills and analysts who need more advanced queries | Check which permissions, SSO and embedding capabilities are included in the selected edition and license. [Licensing](https://www.metabase.com/license) |
| [Redash](https://github.com/getredash/redash) | SQL and other supported query editors, visualizations, dashboards, scheduled refreshes, cached query results, alerts and API access | Open source (BSD 2-Clause), self-hosted | Developer-oriented internal analytics, recurring SQL reports and monitoring business metrics | Users generally need query skills. Evaluate connector availability, query refresh frequency, maintenance and access management. [Query scheduling](https://redash.io/help/user-guide/querying/scheduling-a-query/) · [API](https://redash.io/help/user-guide/integrations-and-api/api/) |
| [Graphic Walker](https://github.com/Kanaries/graphic-walker) | Drag-and-drop exploratory visualization, pivot-style analysis and an embeddable React component | Open source (Apache 2.0), integrated into an application or run as an exploratory interface | Lightweight interactive data exploration embedded in a custom web application, including an AI analyst interface | The host application must provide suitable authentication, authorized data access, compute and any required report governance. |
| [Helical Insight](https://www.helicalinsight.com/community-edition/) | Configurable dashboards, paginated reports, embedded and conversational analytics | Self-hosted Community Edition under AGPL-3.0 plus the Helical Insight Community License, with a commercial Enterprise option | Organizations building customizable BI workflows, reporting and embedded analytics on their own infrastructure | Check the additional community terms covering branding and hosted-service usage, support needs and the edition's release compatibility. [Licensing and pricing](https://www.helicalinsight.com/pricing/) |

**Example of choosing a BI tool.** In the online shop, an analyst proficient in SQL can explore warehouse tables and build regional sales dashboards with Superset. A business user can use Metabase's visual query builder to investigate sales by product category. A developer can use Redash to schedule an operational query for failed payments. A custom React analytics application can integrate Graphic Walker for interactive exploration, while Helical Insight can be evaluated for more configurable embedded reporting on the organization's own infrastructure.

> **Architectural considerations.** Self-hosting can reduce license fees and give the organization control over deployment. Include the ongoing costs of infrastructure, monitoring, backups, upgrades, security, access control, query performance and support. Check embedding terms, data governance and edition-specific capabilities when choosing a BI platform.

### Publishing Trustworthy Outputs

Publish a dataset with its **owner, definition, covered time range, update time, schema version, and quality status**. Consumers need to know whether a total is provisional, corrected, or final under a defined policy.

A successful dashboard query may still display stale or incomplete data. A shared definition of “net sales” prevents different teams from silently subtracting refunds differently. Apply row/column restrictions where required, and consider exports and dashboard caches as further copies with their own access and deletion responsibilities.

ML consumers also need reproducible source versions and appropriate train/test separation; future information leaking into historical training examples can invalidate an evaluation. A reliable pipeline supplies evidence and provenance, not a guarantee that a prediction or generated answer is correct. See [AI evaluation](AI-Systems-Design.md#evaluating-quality).

## Data Architecture Patterns

### Overall Data Architecture Mental Model

**Hands-on practice** — follow the [banking data architecture implementation plan](Overall-Data-Architecture-Implementation-Plan.md) to trace the same transactions through batch and streaming pipelines, compare ETL with ELT and build a cross-domain report.

Data engineering connects operational databases, APIs, files and events to analytical systems. The following concepts describe different parts of that architecture, including storage infrastructure, data preparation, ownership and consumption.

![Batch and streaming pipelines feed lakes, warehouses or lakehouses. Object storage supports lake datasets. Data mesh assigns domain ownership and data fabric connects and governs access to published datasets.](assets/overall-data-architecture-mental-model-plantuml.svg)

[Open full-size PlantUML diagram](assets/overall-data-architecture-mental-model-plantuml.svg) · [Editable PlantUML source](assets/overall-data-architecture-mental-model.puml)

Read this overview **from top to bottom**. Follow the solid arrows from sources to the datasets and people that use them. Dotted arrows show supporting infrastructure, coordination and governance. Teams can publish marts or give authorized consumers direct access to curated datasets. Mesh and fabric can apply across all these paths.

| Concept | Architectural role | Essential and widely used technologies |
| --- | --- | --- |
| [**Object Storage**](#object-storage) | Storage infrastructure for named files and metadata | **Self-hosted:** Ceph Object Gateway, SeaweedFS, Apache Ozone, OpenStack Swift, Garage, MinIO AIStor (legacy MinIO Community is archived). **Managed:** Amazon S3, Azure Blob Storage/ADLS Gen2, Google Cloud Storage. |
| [**ETL / ELT**](#etl-and-elt) | Ingest, transform, integrate and load data | **Languages and processing:** SQL, Python, PySpark, Apache Spark, Flink, dbt. **Ingestion and CDC:** Airbyte, Debezium, Kafka Connect, Apache NiFi, Fivetran, AWS DMS. **Managed integration:** AWS Glue/EMR, Google Cloud Dataflow, Azure Data Factory, Azure Databricks. |
| [**Workflow Orchestration**](#workflow-orchestration) | Schedule and coordinate pipeline tasks, dependencies, retries and monitoring | **Self-hosted or open-source frameworks:** Apache Airflow, Dagster, Prefect, Argo Workflows. **Managed:** Amazon MWAA, AWS Step Functions, Azure/Fabric Data Factory, Google Cloud Managed Service for Apache Airflow (formerly Cloud Composer), Databricks Lakeflow Jobs. |
| [**Data Lake**](#data-lake) | Retain raw and curated structured, semi-structured and unstructured datasets | **Storage:** SeaweedFS, Ceph, HDFS, S3, ADLS Gen2, Google Cloud Storage. **File formats:** Parquet, ORC, Avro, CSV, JSON and media formats. **Processing/querying:** Spark, Hive, Trino, DuckDB, Athena. |
| [**Data Warehouse (DWH)**](#data-warehouse) | Central analytical store for integrated historical data, SQL and reporting | PostgreSQL for suitable smaller analytical workloads, Greenplum, ClickHouse, Apache Doris, StarRocks, Oracle Database/Exadata, SQL Server, Teradata, IBM Netezza, Snowflake, BigQuery, Amazon Redshift, Databricks SQL, Microsoft Fabric Warehouse, Azure Synapse Analytics. |
| [**Data Mart**](#data-mart) | Subject-oriented analytical datasets for a domain or consumer group | PostgreSQL schemas, tables, views and materialized views; warehouse or lakehouse tables/views on Greenplum, Snowflake, BigQuery, Redshift, Databricks, Fabric or ClickHouse; dbt and SQL transformation models. |
| [**Data Lakehouse**](#data-lakehouse) | Lake storage with managed analytical tables and reusable compute/query access | **Table formats:** Iceberg, Delta Lake, Hudi. **Storage:** SeaweedFS, Ceph, Ozone, S3, ADLS, GCS. **Catalogs:** Apache Polaris, Unity Catalog OSS, Hive Metastore. **Engines:** Spark, Flink, Trino, DuckDB. **Integrated platforms:** Databricks, Microsoft Fabric Lakehouse, Amazon SageMaker Lakehouse, Google Cloud Lakehouse (formerly BigLake), Snowflake Iceberg tables. |
| [**Data Mesh**](#data-mesh) | Domain ownership, self-service platform and federated governance for data products | **Data platform:** domain-published warehouse/lakehouse marts, dbt, Airflow. **Discovery/catalogs:** DataHub, OpenMetadata, Apache Atlas, Unity Catalog, AWS Glue Data Catalog. **Governance and access:** Apache Ranger, IAM, Lake Formation and platform access policies. |
| [**Data Fabric**](#data-fabric) | Use metadata to discover, connect and govern data across systems | DataHub, OpenMetadata, Apache Atlas, Trino, Denodo, Microsoft Purview, IBM Cloud Pak for Data, Databricks Unity Catalog and Lakehouse Federation |
| [**Streaming Data Architecture**](#streaming-architecture) | Continuously ingest, retain, process and distribute new records | **Transport and retention:** Kafka, Amazon MSK, Kinesis Data Streams, Apache Pulsar, Google Pub/Sub, Azure Event Hubs. **CDC:** Debezium, AWS DMS. **Processing:** Flink, Spark Structured Streaming, Kafka Streams, Google Dataflow. **Delivery:** Kafka Connect, Amazon Data Firehose. |

The technologies listed are representative choices that cover the principal architectural roles. Products can serve several roles, and vendor-managed offerings have deployment and licensing differences. A table format such as Iceberg requires compatible storage, a catalog and compute engines. A data mesh is an organizational and governance approach implemented with a shared platform and domain-owned data products.

**How to read the flow**

- Sources can supply any suitable target through batch, CDC or streaming pipelines. A data lake may store raw data first, while an ELT workflow can load a warehouse or lakehouse and transform data inside it.
- A warehouse or lakehouse can publish domain-focused data marts. Curated lake datasets can also feed marts through processing and query engines. BI, analytics applications and ML may use authorized datasets directly from several of these stores.
- Object storage provides shared storage infrastructure for the lake and lakehouse. A lakehouse adds managed table formats, catalogs and compatible compute. It can adopt selected lake datasets through a supported table creation or conversion process.
- Airflow or another orchestrator coordinates scheduled jobs and pipeline dependencies. Kafka or another messaging service transports and retains events, and Flink or another streaming processor continuously processes incoming records.
- Data mesh assigns ownership and governance across the published domain data products, using the underlying storage and processing architecture the organization selects.

- Data fabric uses metadata to help consumers find related data products across systems, check their quality and access them under shared policies.

> **Mental model.** Pipelines move and prepare data. Orchestration coordinates the work. A lakehouse manages analytical tables over lake storage. Data mesh defines who owns the products. Data fabric helps people and applications find and use them together.

### Classification of Data Architecture Patterns

The overall diagram follows data through a system. Use this map to decide **which design question you are answering**. These 17 patterns form a practical study guide. Categories overlap, and a single design can draw from all four.

![Four design questions group 17 patterns by storage, processing, integration and ownership, and modeling.](assets/data-patterns-map.svg)

[Full-size diagram](assets/data-patterns-map.svg) · [PlantUML source](assets/data-patterns-map.puml)

| Design question | Patterns to explore |
| --- | --- |
| **Storage and analytics** — What should we keep, and how should we organize it? | [Data lake](#data-lake) · [Data warehouse](#data-warehouse) · [Data mart](#data-mart) · [Lakehouse](#data-lakehouse) · [Operational data store](#operational-data-store-ods) · [Medallion](#medallion-architecture) |
| **Processing** — When should we compute results and how can we rebuild them? | [Batch](#batch-architecture) · [Streaming](#streaming-architecture) · [Lambda](#lambda-architecture) · [Kappa](#kappa-architecture) |
| **Integration and ownership** — Who maintains the data and how do teams use it together? | [Data mesh](#data-mesh) · [Data fabric](#data-fabric) · [Virtualization and federation](#data-virtualization-and-query-federation) · [Hub-and-spoke](#hub-and-spoke-architecture) |
| **Modeling** — How do we represent business events, relationships and changes over time? | [Kimball](#dimensional-modeling-kimball) · [Inmon](#normalized-edw-inmon) · [Data Vault](#data-vault) |

For example, a bank can store Iceberg tables in a lakehouse, refresh them in batches, share responsibility through a data mesh and publish a dimensional lending mart. Each choice solves a different part of the problem. [Selection guide](#selection-guide-for-system-architects) · [Banking lab exercises](Overall-Data-Architecture-Implementation-Plan.md#optional-architecture-pattern-exercises)

### Operational Data Store (ODS)

An **operational data store** combines recent records from several systems so staff can see the latest known state in one place. For example, a service desk can look up a customer's current loan status and last reported deposit balance together. A warehouse preserves the dated records needed to compare balances across months. [IBM data warehouse overview](https://www.ibm.com/think/topics/data-warehouse)

![Changes from Loans and Deposits feed a current ODS and a historical warehouse.](assets/data-patterns-ods.svg)

[Full-size diagram](assets/data-patterns-ods.svg) · [Editable PlantUML source](assets/data-patterns-ods.puml)

1. Match each update to a customer.
2. Apply the latest source version in the ODS and preserve dated changes in the warehouse.
3. Show the latest balance to support staff and the closing balance to Finance.

Use a stable customer identifier to match records. Keep a source timestamp and version for each balance or status so an older update cannot overwrite a newer one. Show when each source last refreshed. If a balance is too old for a decision, consult the authoritative account system. A short history may help troubleshooting. The required freshness and recovery window determine how much to retain.

**When to use it** — For service-desk lookups, a PostgreSQL projection fed by CDC can work well. Measure how far it trails each source.

> **Recall.** The ODS answers “What do we know now?” The warehouse can answer “What did we know last month?”

<a name="warehouse-and-data-lake"></a>

### Data Warehouse, Data Mart, and Data Lake

#### Data Warehouse

A **data warehouse** (DWH) organizes analytical data for queries, reporting, and historical analysis. For example, the shop's warehouse can combine orders, refunds, inventory and customer data across multiple business departments. Modern warehouse products can support semi-structured data and several ingestion modes.

![ERP, CRM, orders and files feed a Redshift warehouse through Spark ETL or dbt ELT for analysis, reporting and data mining.](assets/data-warehouse-architecture.svg)

[Full-size diagram](assets/data-warehouse-architecture.svg) · [Editable PlantUML source](assets/data-warehouse-architecture.puml)

1. **Extract** stock movements from ERP, customer profiles from CRM, purchases from the order system and refunds from files.
2. **Choose where to transform** each dataset. Both [ETL and ELT](#etl-and-elt) can build the same warehouse.
   - **ETL** — Use Python or Spark to match identifiers and clean records before loading them into Redshift. Choose this path when sensitive fields must be removed before data enters the warehouse.
   - **ELT** — Load records into restricted staging tables in Redshift first. Use dbt to run SQL there to match identifiers and build analytical tables. Choose this path when the warehouse has enough compute and analysts want to rerun transformations from staged data.
3. **Publish** facts, shared dimensions and summaries for OLAP, reporting and data mining. Document what each measure means.

The warehouse provides shared definitions for cross-domain questions, such as monthly revenue by region. Teams can organize data into facts and dimensions, and optimize SQL queries over historical data. Examples include [Amazon Redshift](https://docs.aws.amazon.com/redshift/latest/mgmt/welcome.html), [BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction), Snowflake and [Greenplum](Databases-and-Storage.md#greenplum-relational-analytics-with-mpp).

**When to use it** — For cross-department reporting, weigh refresh time against query performance in the warehouse.

> **Recall.** A warehouse integrates history so departments can use the same definitions.

#### Data Mart

A **data mart** is a focused analytical dataset for a particular business domain, department or group of users. For example, the shop's Sales data mart contains the sales, refunds and regional summaries that the sales team needs, while a Finance data mart contains the information needed for financial reporting. A data mart often draws from a shared data warehouse, but it can also be built from curated lake datasets or other sources. It can consist of dedicated tables, views or a separate database. This makes it easier for each team to access the data relevant to its work while using agreed business definitions.

![A common warehouse feeds separate Sales, Finance and Inventory marts through dbt.](assets/data-mart-architecture.svg)

[Full-size diagram](assets/data-mart-architecture.svg) · [Editable PlantUML source](assets/data-mart-architecture.puml)

1. Integrate operational records and file exports.
2. Use dbt to publish the tables or views each team needs.
3. Let analysts query the relevant mart with their own permissions.

For example, the `sales.daily_sales` mart may contain regional totals, while `finance.monthly_revenue` applies agreed accounting definitions. These marts can be built using a transformation tool such as [dbt](#data-transformation-with-dbt) and exposed through PostgreSQL schemas, warehouse tables or governed views.

**When to use it** — Use a view for easy updates or a stored summary for frequent, expensive reports. Budget for refreshes.

> **Recall.** A mart gives one audience a focused view of the data.

#### Data Lake

A **data lake** retains datasets, often in object storage, for multiple processing and consumption needs. It can include both original inputs and validated, transformed datasets. Schema-on-read means a reader interprets the stored data using a schema; it does not mean field meaning and compatibility can be ignored.

![Database extracts, events and files enter a data lake. Processing jobs read and write raw, cleaned and curated datasets for BI, ML and warehouse loads. Orchestration and governance support the pipeline.](assets/data-lake-architecture.svg)

[Full-size diagram](assets/data-lake-architecture.svg) · [Editable PlantUML source](assets/data-lake-architecture.puml)

**Follow a shop’s daily sales report through the five stages.** The tools shown are examples. Choose the ones that fit each source and how quickly its data must arrive.

1. **Sources.** Orders come from an operational database and refunds arrive as CSV files. The same lake can also hold ERP and CRM extracts, IoT readings, web logs, product photos and PDFs.
2. **Ingestion.** Airbyte can copy tables on a schedule. For faster updates, Debezium can capture database changes and publish them to Kafka. A **sink connector** writes events from Kafka to the lake. A Python job can upload refund files.
3. **Data lake.** Land incoming data in the **raw** zone of [object storage](#object-storage) such as Amazon S3, Ceph or SeaweedFS. Keep the originals for reprocessing. The **cleaned** zone holds validated records and the **curated** zone holds datasets prepared for a specific use. These zones can be separate paths in the same store.
4. **Processing.** Follow the two-way arrow. Spark or Flink reads raw records, removes duplicates and writes cleaned records back. A SQL or Python job totals refunds per order before joining them to orders, so multiple refunds never cause an order’s value to be counted twice. It writes daily net sales as curated Parquet files.
5. **Consumption.** Superset can display daily sales by querying the curated files through Trino. An ML team can reuse the history to forecast demand, and a warehouse can load it for reporting. Each consumer can read the published data without rerunning the preparation jobs.

**Two capabilities support the pipeline.**

- **Orchestration.** Airflow, Dagster or Prefect can schedule imports and wait for both orders and refunds to pass validation before publishing the report.
- **Metadata and governance.** DataHub or OpenMetadata can document owners, schemas, lineage and access policies. For example, an analyst can trace a sales total back to its source files. Enforce permissions in the storage and query systems.

The catalog helps describe and discover datasets; it does not automatically validate their contents or capture every transformation. A lake is not automatically a single trustworthy truth for every business question. Specify authoritative sources, owners, metric definitions, and correction processes. For another architectural view, see [Microsoft's data-lake explanation](https://learn.microsoft.com/en-us/azure/architecture/data-guide/scenarios/data-lake).

**When to use it** — For diverse inputs and future reprocessing, use S3 or SeaweedFS and plan catalog upkeep and scan costs.

> **Recall.** A lake keeps original inputs and reusable outputs available to multiple engines.

<a name="lakehouse"></a>

### Data Lakehouse

#### What Is a Data Lakehouse?

> A **data lakehouse** is a data architecture that *combines* the scalability and format flexibility of a *data lake* with *warehouse*-style table management and analytical query capabilities.

It gives data engineering, BI and AI/ML workloads a common foundation of well-managed analytical data while allowing compatible compute engines to scale separately from storage. It lets teams keep original files in a data lake and work with selected datasets as versioned analytical tables. A dashboard and a machine learning job can read the same published version of a sales table while engineers prepare the next update. Storage and compute can scale independently.

For example, the online shop retains orders, refunds, clickstream logs and product images in object storage. Analysts need consistent SQL tables for sales reporting, and data scientists need historical datasets for demand forecasting. A lakehouse provides transactional analytical tables over selected lake files so these workloads can reuse managed data through compatible engines.

> **Mental model.** A data lakehouse adds a table-management layer, catalogs and analytical processing over lake storage. This lets teams treat collections of files as well-defined, versioned analytical tables.

![Business records, events, images, audio and video enter object storage. A table format and catalog help compute engines read and write managed tables for BI, data science and ML.](assets/data-patterns-lakehouse-reference.svg)

[Full-size reference architecture](assets/data-patterns-lakehouse-reference.svg) · [Editable PlantUML source](assets/data-patterns-lakehouse-reference.puml)

**Follow two kinds of data into the shop’s lakehouse.**

- **Business records.** Airbyte can extract order tables. Debezium can capture database changes and send them through Kafka to a storage connector. Spark can combine orders and refunds into a daily sales table.
- **Images, audio and video.** The shop uploads product photos, audio reviews and demonstration videos to [object storage](#object-storage). A row in `catalog.media` can hold a product ID, media type and object key such as `products/42/demo.mp4`. An analyst can count products with videos using SQL. An authorized ML job can use the keys to fetch the actual videos.

**Read the shaded area as a set of cooperating parts.** Airflow schedules jobs. DataHub can record where the data came from. Storage and query systems enforce access policies. Teams can optionally organize datasets into [Bronze, Silver and Gold](#medallion-architecture).

> **Mental model.** Object storage holds the bytes. Parquet organizes columns inside a file. Iceberg describes which files form a table at a particular version. A catalog such as Polaris helps an engine find that version. Trino or Spark reads the files.

#### Is a Lakehouse Just a Metadata Layer?

> **Question.** Is a data lakehouse just a metadata layer above the raw original files (images, audio, video, JSON files, etc.), with tables describing them?

**Short answer.** That describes one way to handle media. A lakehouse also manages tables containing the actual business data. The key is to distinguish **metadata about an object** from **metadata about a table**.

**Structured vs. Unstructured Files**

- **Structured and semi-structured data (JSON, CSV, logs).** For analytics, lakehouse pipelines typically convert raw JSON or CSV records into an optimized, columnar file format like **Apache Parquet**. The metadata layer then tracks which Parquet files belong to each version of a table.
- **Unstructured data (images, audio, video).** Raw media files typically stay in object storage. The lakehouse manages **metadata tables** that store file paths, tags, timestamps and, when useful, AI vector embeddings describing those files.

> **Mental model.** For structured data, tables contain the actual business data. For unstructured media, tables typically contain information describing and locating the original files.

| What does the shop store? | What would you find inside? |
| --- | --- |
| Original files | A JSON order and a product video, `products/42/demo.mp4`. |
| Business data in a table | A pipeline parses JSON or CSV and writes rows to Parquet. A row in `sales.orders` contains the actual order ID, product ID and amount. |
| Media metadata in a table | A row in `catalog.media` describes the video with its object key, duration and tags. It may also contain an embedding for similarity search. The video usually stays in object storage. |
| Iceberg table metadata | Each table has a schema and snapshots. Each snapshot references manifests that identify the data files belonging to that version. |

**Try following one query.** To find the duration of the video for product 42, Trino looks up `catalog.media` in the table catalog, follows the Iceberg metadata and reads the relevant Parquet columns. It can answer without downloading the MP4. To play the video, an authorized application uses the object key to fetch it.

**What the Metadata Layer Actually Does**

The metadata layer works with compatible processing engines and catalogs to bring warehouse-style capabilities to tables stored as files in a data lake.

- **ACID transactions.** If a pipeline crashes halfway through writing new files, readers still see the previous committed table version. This all-or-nothing behavior is called **atomicity**.
- **Time travel.** You can query a table as it looked yesterday or last month, provided its metadata and data files are still available. Rewinding a table of media links does not restore a deleted video.
- **Schema enforcement.** A compatible writer can reject text that cannot be stored in a numeric column. The pipeline still needs to check business rules, such as whether a video’s duration is positive.
- **Performance indexing (data skipping).** When file metadata includes minimum and maximum values, engines such as Spark and Trino can skip irrelevant files. For example, a query for November orders can skip a file whose latest order date is in October.

**Summary Comparison**

| Layer | What lives here? | Role |
| --- | --- | --- |
| **Compute Engine** | Spark, Trino, DuckDB, Databricks compute | Reads table metadata, retrieves relevant files and runs analytical queries or ML workloads. |
| **Metadata and Table Management** | Table formats such as Apache Iceberg, Delta Lake and Apache Hudi, plus a compatible catalog | The table format defines how to track schemas, committed versions and file references. The catalog helps engines locate the table. |
| **Storage Layer** | Parquet, JSON, MP4, JPG and other files on Amazon S3, Ceph or SeaweedFS | Holds the actual bytes of data files, media and table metadata. |

> **Mental model.** Storage holds the data. Metadata defines and manages the tables. Compute processes the data.

#### Warehouse, Lake and Lakehouse Compared

![Three parallel designs for the same shop. A warehouse integrates sales records, a lake retains diverse files and a lakehouse adds versioned tables over lake storage.](assets/data-patterns-lakehouse-comparison.svg)

[Full-size comparison](assets/data-patterns-lakehouse-comparison.svg) · [Editable PlantUML source](assets/data-patterns-lakehouse-comparison.puml)

Read each column independently. Choose a [warehouse](#data-warehouse) for integrated reporting, a [lake](#data-lake) to retain diverse inputs for reuse, or a lakehouse when several engines need a consistent view of tables over those files. These workloads overlap. A shop can keep its existing warehouse and use a lakehouse for datasets shared by BI and ML.

#### How a Lakehouse Works

Suppose the shop recorded **100 AZN** in sales yesterday. A **20 AZN** refund arrives late. How can the dashboard move from **100 AZN** to **80 AZN** without showing a partially updated table?

![Spark combines PostgreSQL orders and Kafka refunds, writes files to S3 and commits through Polaris. Trino resolves the snapshot and reads its files for Superset and ML.](assets/data-lakehouse-architecture.svg)

[Full-size diagram](assets/data-lakehouse-architecture.svg) · [Editable PlantUML source](assets/data-lakehouse-architecture.puml)

1. **Collect the inputs.** Airflow schedules a Spark job that reads the Airbyte extract of PostgreSQL orders and the refund events from Kafka. Spark counts each refund ID once and applies the refund to the original sale date.
2. **Prepare the update.** Spark writes new Parquet data and Iceberg metadata to Amazon S3. The metadata includes a new **snapshot**, a consistent version of the table. Its manifests identify the files to read. The current table still shows 100 AZN.
3. **Publish the snapshot.** Spark asks Apache Polaris to switch the metadata pointer for `sales.daily_net` in one atomic commit. If the commit fails, the new files alone cannot change what readers see.
4. **Look up the table.** A new Trino query asks Polaris for the current metadata location. Trino follows the metadata to the selected snapshot.
5. **Read the files.** Trino reads the relevant Parquet files from S3. A query already reading the earlier snapshot can finish with 100 AZN. A query using the new snapshot sees 80 AZN.
6. **Use the result.** Superset displays the updated total. A training job can fetch rows through Trino and record the snapshot ID to reproduce its input while that snapshot and its files are retained.

| Architectural layer | What it does | Illustrative online-shop example |
| --- | --- | --- |
| **Ingestion** | Collects batch exports, changes and continuously arriving events | Load order data from PostgreSQL and click events from Kafka. |
| **Storage** | Retains the bytes of data files and supporting metadata independently of query compute | Object storage holds original files, table data and metadata. |
| **File format** | Defines how the contents of an individual file are encoded | Parquet stores analytical columns in a compressed, columnar layout. Avro or ORC may be used where appropriate. |
| **Table format** | Defines how a collection of files forms a logical table, including metadata and committed versions | Apache Iceberg, Delta Lake or Apache Hudi provides versioned analytical tables. |
| **Table catalog** | Resolves names and manages or locates table metadata and current table state | A compatible catalog maps `sales.orders` to its Iceberg table metadata and coordinates supported commits. |
| **Processing and query engines** | Read, transform, write and query managed tables, using the supported file and table protocols | Spark or Flink prepares datasets. Trino executes SQL queries. |
| **Governance and consumption** | Applies access policies, documents datasets and serves users and applications | BI dashboards query the sales mart, while ML workflows consume authorized historical data. |

**Apache Iceberg** is a concrete table-format example. Its metadata tracks schema, partition specifications, snapshots and the data files included in each table version. A writer prepares new files and metadata, then publishes a successful table update by changing the current metadata reference atomically. A reader using an existing snapshot can continue to see a consistent table version. [Iceberg reliability](https://iceberg.apache.org/docs/latest/reliability/) · [Iceberg specification](https://iceberg.apache.org/spec/)

An Iceberg snapshot identifies a consistent table version. Catalogs, engines, and table operations determine the supported guarantees; do not infer a transaction across arbitrary tables and external systems. A file format such as Parquet represents file contents; Iceberg manages tables composed of files and metadata. A discovery catalog may be integrated with the table catalog, but the responsibilities differ.

A lakehouse can reduce some duplicate pipelines and support multiple consumers. It still needs governance, performance tuning, maintenance, and integration testing; it does not guarantee lower cost or eliminate every warehouse.

**When to use it** — When readers need consistent versions during updates, test the catalog and engine combination together.

> **Recall.** The table metadata identifies which files belong to a committed version.

#### Medallion Architecture

A **medallion architecture** is a common organization pattern for a lakehouse that progressively improves data quality and prepares datasets for consumption. The names Bronze, Silver and Gold describe logical data layers. The same pattern can also be used in other data architectures.

![ERP records and refund events move through Bronze, Silver and Gold to BI and ML.](assets/data-patterns-medallion.svg)

[Full-size diagram](assets/data-patterns-medallion.svg) · [Editable PlantUML source](assets/data-patterns-medallion.puml)

1. Retain the received record and ingestion time.
2. Validate the order and match its refund.
3. Aggregate by region for BI or derive features for ML.

| Layer | Purpose | Example dataset and processing |
| --- | --- | --- |
| **Bronze — raw** | Retain source records with enough ingestion information to support replay and traceability | Order CDC records, raw refund events and clickstream logs |
| **Silver — cleaned and integrated** | Validate schema, standardize values, deduplicate records, handle late changes and join required data | Validated orders and refunds using shared product and customer identifiers |
| **Gold — business-ready** | Publish datasets containing agreed business logic, reusable metrics or ML-ready features | Daily sales per region, Finance data mart and demand-forecasting features |

Spark or another compatible engine can write Silver tables after validating Bronze data. dbt or the selected processing engine can build Gold analytical models. Data quality checks and documented ownership apply throughout the pipeline. A failed Silver or Gold transformation can be recovered from its durable upstream datasets. [Databricks medallion architecture](https://docs.databricks.com/gcp/en/lakehouse/medallion)

**When to use it** — Use Spark or dbt for repeatable quality checks. Persist layers where replay or reuse justifies the extra storage.

> **Recall.** Each layer tells readers how much preparation the data has received.

#### Lakehouse Capabilities and Trade-Offs

| Capability | Why it matters | What the architect evaluates |
| --- | --- | --- |
| **ACID table transactions** | Make supported table updates visible consistently even during concurrent reads and writes | Commit protocol, concurrency, isolation, catalog availability and transaction scope |
| **Schema and partition evolution** | Adapt table definitions and storage layout as datasets and workloads change | Supported evolution operations, schema compatibility and reader/writer versions |
| **Snapshots and time travel** | Query a retained historical version, reproduce analysis or investigate a bad change | Retention policy, expiry, rollback support and deletion requirements |
| **Incremental and streaming processing** | Update relevant records or consume new changes without rebuilding every dataset | CDC ordering, merge semantics, checkpoints, late data and supported engine capabilities |
| **Analytical performance** | Use partition pruning, file statistics, columnar reads and supported indexing or caching capabilities | File sizes, query patterns, engine tuning, data skew, compaction and concurrency |
| **Interoperability** | Let supported engines read or write common table formats | Which protocol versions and features every engine supports, and how catalog and storage authorization are enforced |
| **Operations and cost** | Share storage and scale processing capacity according to each workload | Storage, compute, network transfer, metadata overhead, small-file compaction, snapshot expiry and recovery |
| **Access governance** | Give users and services access to approved data products | Catalog and storage permissions, row/column policies, audit, lineage, quality and consumer isolation |

For example, an order-processing job may write new Iceberg data and commit a snapshot while a reporting query reads the previous accepted snapshot. Time travel depends on retained metadata and files. Compaction and snapshot expiration are recurring maintenance activities. Test transaction behavior and feature support across the actual combinations of writer, query engine, catalog and table format. [Iceberg schema and partition evolution](https://iceberg.apache.org/docs/latest/evolution/) · [Delta Lake documentation](https://docs.delta.io/index.html) · [Apache Hudi specification](https://hudi.apache.org/learn/tech-specs/)

#### Open-Source Lakehouse Technology Choices

A self-hosted lakehouse combines components for storage, table management, computation and consumption. Choose compatible products for each role. The following examples are open-source projects, with commercial editions or managed services available for some of them.

| Architectural layer | Open-source examples | Requirement or typical use case |
| --- | --- | --- |
| **Storage** | [Ceph Object Gateway](https://docs.ceph.com/en/latest/radosgw/), [SeaweedFS](https://github.com/seaweedfs/seaweedfs), [Apache Ozone](https://ozone.apache.org/) | Self-hosted scalable object or distributed storage with interfaces supported by the compute engines |
| **File formats** | [Apache Parquet](https://parquet.apache.org/), [Apache ORC](https://orc.apache.org/), [Apache Avro](https://avro.apache.org/) | Efficient columnar analytical files (Parquet/ORC) or record-oriented exchange and serialization (Avro) |
| **Table formats** | [Apache Iceberg](https://iceberg.apache.org/), [Delta Lake](https://delta.io/), [Apache Hudi](https://hudi.apache.org/) | Managed analytical tables, snapshots/versions and supported updates across lake files |
| **Table catalogs** | [Apache Polaris](https://polaris.apache.org/), [Unity Catalog OSS](https://github.com/unitycatalog/unitycatalog), [Apache Hive Metastore](https://hive.apache.org/) | Register and resolve tables; choose catalog and access-control integration compatible with the table format and engines |
| **Processing** | [Apache Spark](https://spark.apache.org/), [Apache Flink](https://flink.apache.org/) | Distributed batch/SQL processing, streaming ETL and stateful event processing |
| **SQL query engines** | [Trino](https://trino.io/), [DuckDB](https://duckdb.org/) | Distributed interactive SQL and federated analytics (Trino), or embedded/single-node analytical workloads (DuckDB) |
| **Transformation and orchestration** | [dbt OSS](https://docs.getdbt.com/blog/comparing-dbt-and-dbt-oss), [Apache Airflow](https://airflow.apache.org/) | Reusable tested SQL models and scheduled multi-stage pipeline workflows |
| **BI and exploration** | [Apache Superset](https://superset.apache.org/), [Metabase Open Source Edition](https://www.metabase.com/license) | Query curated datasets and deliver dashboards on the organization's own infrastructure |

The Apache projects, SeaweedFS, Delta Lake, Unity Catalog OSS, Trino and dbt OSS use Apache 2.0 licensing. DuckDB uses MIT and Metabase OSS uses AGPL. Ceph includes components under multiple open-source licenses. Check the selected version, connectors and commercial extensions when choosing a deployment.

**Choosing an open table format**

| Format | Key architecture | Evaluate when | Important consideration |
| --- | --- | --- | --- |
| **Apache Iceberg** | Snapshot metadata, manifests, schema and partition evolution | Multi-engine analytical datasets and open catalog interoperability | Catalog support, format version, deletes and compatible reader/writer operations |
| **Delta Lake** | Transaction log and versioned tables over data files | Spark-centric batch/streaming pipelines, or platforms with strong Delta integration | Supported Delta protocol features and compatibility across engines |
| **Apache Hudi** | Transaction timeline, table indexes and incremental update/read capabilities | CDC, frequent upserts and incremental processing | Choose Copy-on-Write or Merge-on-Read according to write latency, read performance and compaction needs |

Each format has different feature and engine support. Its table metadata controls how readers interpret the files and how writers publish changes. [Iceberg reliability](https://iceberg.apache.org/docs/latest/reliability/) · [Delta Lake FAQ](https://docs.delta.io/delta-faq/) · [Hudi stack](https://hudi.apache.org/docs/hudi_stack/)

#### Commercial and Managed Lakehouse Platforms

| Platform | Key technologies and capabilities | Requirement or typical use case |
| --- | --- | --- |
| [Databricks](https://docs.databricks.com/aws/en/lakehouse-architecture/reference) | Commercial Data Intelligence Platform with Delta Lake/Iceberg, managed Unity Catalog, Spark, Databricks SQL and ML tooling | Integrated large-scale data engineering, BI, ML and governance across teams |
| [Microsoft Fabric Lakehouse](https://learn.microsoft.com/en-us/fabric/data-engineering/lakehouse-overview) | Managed OneLake storage, Delta tables, Spark notebooks, SQL analytics endpoint and Power BI integration | Microsoft-oriented analytics estate and unified BI and data engineering. The Lakehouse SQL analytics endpoint exposes read-oriented Delta table access. |
| [Amazon SageMaker Lakehouse](https://docs.aws.amazon.com/sagemaker-lakehouse-architecture/latest/userguide/what-is-smlh.html) | Managed AWS architecture unifying S3 and Redshift data through Iceberg-compatible access, Glue Data Catalog, Lake Formation, Athena, EMR and supported engines | AWS-native analytical and ML workloads across existing data lakes and warehouses |
| [Google Cloud Lakehouse for Apache Iceberg (formerly BigLake)](https://cloud.google.com/products/lakehouse) | Managed Iceberg table and REST catalog capabilities, Cloud Storage, BigQuery and Managed Service for Apache Spark | Google Cloud data engineering, SQL analytics and AI workloads requiring multi-engine access to shared Iceberg tables |
| [Snowflake](https://docs.snowflake.com/en/user-guide/tables-iceberg) | Commercial data platform with Iceberg tables, managed analytical compute and support for external storage/catalog configurations | Organizations using Snowflake SQL analytics who need open-format lake integration and managed query infrastructure |

These platforms are proprietary commercial or managed offerings. They use open-source technologies or open formats in portions of their architecture. For example, Databricks uses open Delta Lake and Iceberg formats while its managed Unity Catalog service and platform capabilities differ from the standalone [Unity Catalog OSS](https://github.com/unitycatalog/unitycatalog) implementation. For each commercial platform, compare supported regions, data residency, licensing, compute and storage pricing, interoperability and operational responsibility. Snowflake and AWS support different catalog and storage arrangements. [AWS S3 Tables integration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables-integration-overview.html) · [Google Lakehouse catalog](https://docs.cloud.google.com/lakehouse/docs/reference/rest)

#### Worked Example: A Self-Hosted Lakehouse

Consider an on-premises online shop that needs to retain several years of orders and refunds, process new data daily, and provide SQL access to business analysts and historical features for ML.

1. **Collect and retain.** Ingestion writes raw records to an Apache Ozone S3-compatible storage endpoint. This is the Bronze layer.
2. **Build managed tables.** Spark cleans the source records and writes Iceberg tables to the same storage. Apache Polaris provides a compatible Iceberg REST catalog for table metadata and access management. These integrated tables form the Silver layer.
3. **Publish data products.** Spark or dbt through a supported adapter builds Gold datasets, including regional sales and refund summaries.
4. **Consume.** Trino queries the curated Iceberg tables through the same catalog. Superset connects to Trino for dashboard queries. Authorized ML jobs can read historical data using compatible engines.
5. **Operate.** Schedule the processing and maintenance with Airflow, monitor freshness and query latency, configure identity and data permissions, and test commit recovery, compaction and snapshot expiry.

Apache Polaris documents an illustrative local open lakehouse using Apache Ozone, Polaris and Trino. Use that architecture as a reference and verify Spark connectivity, table commits and authorization with the selected versions before extending it to production. [Polaris local lakehouse walkthrough](https://polaris.apache.org/blog/2026/04/04/build-a-local-open-data-lakehouse-with-k3d-apache-ozone-apache-polaris-and-trino/)

### Data Mesh

**Data mesh distributes responsibility for analytical data products across business domains.** Its four principles are domain ownership, data as a product, a self-service platform, and federated computational governance. See [Zhamak Dehghani's original principles](https://martinfowler.com/articles/data-mesh-principles.html).

![Orders, Refunds and Inventory teams publish products using common platform services and governance rules.](assets/data-mesh-architecture.svg)

[Full-size diagram](assets/data-mesh-architecture.svg) · [Editable PlantUML source](assets/data-mesh-architecture.puml)

1. **Read the sources.** The Orders team uses purchases, Refunds uses payment records and Inventory uses ERP stock movements.
2. **Publish domain products.** Each team uses shared infrastructure to run its dbt models and publish PostgreSQL tables. The team owns the definitions, quality checks, documentation and lifecycle of its product.
3. **Discover and query.** Analysts find products in DataHub and query them through Trino. For example, an analyst with access to Sales and Refunds can calculate net sales by product using a common product ID.

**Who owns what?** The platform team provides reusable tools for ingestion, storage, discovery and access. Domain teams and platform representatives agree on shared identifiers and access rules. This example hosts the products on one platform. Domains can also keep data in separate stores and share a catalog and query layer.

Each product needs an accountable owner, usable interfaces, quality expectations, and controlled access. Domain autonomy requires common interoperability and security rules. A mesh can use lakes, lakehouses, or warehouses; it is not simply several buckets or a new storage engine. Its organizational overhead may be unjustified for a small team.

**When to use it** — When ownership spans teams, a shared catalog such as DataHub can help. Budget time for agreeing on contracts.

> **Recall.** The domain team owns the quality and lifecycle of its published product.

### Data Fabric

A **data fabric** is an architectural approach that uses metadata to connect data across databases, warehouses, lakes and applications. It helps users answer three questions. **Where is the right dataset? What does it mean? How can I access it under my permissions?** [IBM overview of data fabric](https://www.ibm.com/think/topics/data-fabric)

Imagine a bank whose loan team publishes PostgreSQL tables and whose deposits team publishes lakehouse tables. An analyst needs figures from both. A fabric brings together a searchable catalog, shared business definitions, integration tools and access controls so the analyst can request one report.

**Active metadata** means the system uses information about the data to take action. A catalog might display the time of the last successful deposit load. A freshness rule can use that timestamp and the covered business date to pause a month-end report and notify the owner if the closing balance is missing. AI can suggest classifications or related datasets for owners to review.

#### How Data Fabric Works

An employee asks the [banking AI Analyst](Agentic-Systems-Design.md#worked-design-retrieval-guided-nl2sql-for-a-banking-ai-analyst), **“For each branch I can access, show November’s cash-loan disbursements alongside its month-end deposit balance in AZN.”**

![The AI Analyst uses catalog definitions and a governed query service to combine PostgreSQL loan totals with Iceberg closing balances. Branch policies restrict the result. The employee receives the November report.](assets/data-fabric-banking.svg)

[Open full-size diagram](assets/data-fabric-banking.svg) · [Editable PlantUML source](assets/data-fabric-banking.puml)

**Why are HR and POS outside the flow?** The bank may catalog Human Resources (HR) and point-of-sale (POS) datasets, but neither is needed for this report. **Relevance** determines which data answers the question. **Authorization** determines which data the employee may read. Even a relevant loan record is excluded if it belongs to a branch outside the employee’s permissions.

1. **Discover the data.** Connectors collect table names, columns and update information. The catalog links them to owners, approved definitions and **lineage**, the path from each source through its transformations to the report.
2. **Check meaning and readiness.** The loan mart contains daily amounts disbursed. The deposit table contains end-of-day balances. Check the currency, branch identifiers and coverage of the reporting period. If the closing snapshot is missing, flag the gap before reporting.
3. **Apply permissions.** The application limits discovery to permitted assets. The query service and underlying access controls enforce the employee’s branch and column permissions for both sources. The model can propose a query. Application code validates it before execution.
4. **Combine the results.** A federated query engine such as Trino can read both sources through configured connectors. Sum loans for the month by branch, select the closing deposit balance per branch, then join the two summaries by branch ID. Joining the balance to every daily loan row first could count the same balance many times.
5. **Return the report.** Show both measures with their dates, units and freshness. For example, if one branch issued loans of 100 and 200 AZN and its closing deposit balance was 900 AZN, report **300 AZN disbursed** and **900 AZN on deposit**. A missing balance should appear as unavailable.

**Data virtualization** exposes a common view over separate sources. **Query federation** lets one query read across those sources. This can avoid maintaining a permanent copy of every input, though query results still travel over the network. For a frequently refreshed dashboard, a scheduled [ETL or ELT pipeline](#etl-and-elt) can instead publish a tested [data mart](#data-mart). Compare source load, response time, freshness and the cost of maintaining that copy. [Data virtualization](https://www.denodo.com/en/data-management/data-virtualization) · [Query federation](https://docs.databricks.com/gcp/en/query-federation)

#### Data Fabric Technology Choices

Choose tools by the capability the system needs. A catalog can describe an access policy. The database or query service must enforce it on every permitted access path.

| Requirement | Open-source components | Commercial or managed options | What to verify |
| --- | --- | --- | --- |
| Discover datasets, owners and lineage | [DataHub](https://github.com/datahub-project/datahub), [OpenMetadata](https://github.com/open-metadata/OpenMetadata), [Apache Atlas](https://atlas.apache.org/) | [Microsoft Purview Unified Catalog](https://learn.microsoft.com/en-us/purview/unified-catalog), managed Databricks Unity Catalog | Coverage of the actual sources, column lineage and how quickly changes appear |
| Query multiple stores through one interface | [Trino](https://trino.io/docs/current/connector.html) with PostgreSQL and Iceberg connectors | [Denodo](https://www.denodo.com/en/data-management/data-virtualization), [Databricks Lakehouse Federation with Unity Catalog](https://docs.databricks.com/gcp/en/query-federation) | Which filters execute at the source, network transfer, source availability and query latency |
| Apply shared controls across systems | [Trino access control](https://trino.io/docs/current/security/overview.html), Apache Ranger with supported integrations | [IBM Cloud Pak for Data](https://www.ibm.com/docs/en/cloud-paks/cp-data/5.4.x?topic=overview-cloud-pak-data), managed Unity Catalog | Identity mapping, row and column policies, audit trails and direct access to source files |
| Respond to quality failures and publish reusable results | dbt tests, Airflow workflows and catalog events | Managed dbt platform jobs, Azure Data Factory pipelines | Trigger a stale-data scenario, verify publication pauses and check who receives the alert |

For an **on-premises starting point**, use OpenMetadata for discovery, Trino for approved cross-source queries, and dbt with Airflow for scheduled marts and quality checks. Connect the components through explicit metadata updates and policy checks. Test the same report with two employees who have different branch permissions.

#### Choosing Between Data Mesh, Data Fabric and Lakehouse

Start with the problem slowing the team down. A bank can have well-managed tables and still struggle to identify who fixes a missing balance or how to combine two systems safely.

| Main requirement | Pattern to prioritize | Decision in the bank |
| --- | --- | --- |
| Teams disagree about who owns a metric or fixes a broken dataset. | [**Data mesh**](#data-mesh) | Loans and Deposits each own their definitions, quality checks and delivery commitments. |
| Analysts struggle to find and combine authorized data across systems. | [**Data fabric**](#data-fabric) | Connect the catalogs and query paths, align branch identifiers and enforce access consistently. |
| BI and ML teams need shared, versioned analytical tables on object storage. | [**Data lakehouse**](#data-lakehouse) | Keep deposit snapshots in Iceberg tables and expose them through compatible engines. |

##### Data Mesh vs. Data Fabric

| Dimension | Data mesh | Data fabric |
| --- | --- | --- |
| **Core question** | Who owns each data product and keeps it trustworthy? | How can people discover and use data across different systems? |
| **How it works** | Domain teams publish and maintain products using a shared self-service platform. | Catalogs, connectors and query services use metadata to automate discovery, checks and access. |
| **Ownership** | Domain teams own the meaning, quality and delivery of their products. | Existing owners can stay in place. A platform team may run the integration services. |
| **Governance** | Domain and platform representatives agree on common rules and automate checks across domains. | Technical controls can enforce rules agreed centrally or across domains. |
| **Main trade-off** | Teams need time and skills to operate products and coordinate changes. | Connectors need maintenance. Stale metadata can lead to incorrect automated decisions. |

**How each works in practice**

- **Mesh addresses an ownership bottleneck.** Every change to the definition of a posted loan waits in a central team's queue. With a mesh, the Loans team publishes the definition, tests the calculation and handles corrections. It agrees with other domains on common identifiers such as branch ID.
- **Fabric addresses a technical bottleneck.** The owners are known, but analysts manually combine PostgreSQL exports with Iceberg balances. A fabric uses catalog definitions to find both datasets, checks that the closing date is available and runs an authorized query across them.

See [Zhamak Dehghani’s data mesh principles](https://martinfowler.com/articles/data-mesh-principles.html) and [IBM’s explanation of how fabric and mesh coexist](https://www.ibm.com/think/topics/data-fabric).

##### When to Choose Each Approach

- **Prioritize mesh** when the central team cannot keep up, domain boundaries are clear and teams can support their own pipelines. Pilot one product with a named owner, a freshness target and a process for handling failures.
- **Prioritize fabric** when data spans legacy, on-premises or cloud systems and teams need consistent discovery and access. Start with one report and verify that the connectors enforce the same permissions across sources.
- **Combine both** when domain accountability and cross-system access are both problems. Agree on product definitions and freshness commitments first, then automate the checks that depend on them.

##### Combining Mesh and Fabric in the Banking AI Analyst

![The Loans and Deposits teams own separate products. A governed Trino query uses catalog metadata and access rules to return only branch B01 totals to the AI Analyst.](assets/data-patterns-mesh-fabric-banking.svg)

[Full-size diagram](assets/data-patterns-mesh-fabric-banking.svg) · [Editable PlantUML source](assets/data-patterns-mesh-fabric-banking.puml)

1. **Mesh assigns responsibility.** Loans publishes daily disbursements in PostgreSQL. Deposits publishes closing balances in an Iceberg lakehouse table. Each team maintains its own product and registers its definitions, owner and latest business date in OpenMetadata.
2. **Fabric connects the products.** The query service checks the reporting dates and applies the employee’s branch permissions through configured access controls. Trino sums November disbursements and joins them to the November 30 balance by branch.
3. **The employee sees the authorized result.** For branch B01 the AI Analyst reports **300 AZN disbursed** and **900 AZN on deposit**. If the closing balance is missing, the service pauses the report and alerts the Deposits team. The fabric detects the gap. The mesh makes clear who fixes it.

> **Recall.** A lakehouse answers *how do we store and query these tables?* A mesh answers *who is accountable for them?* A fabric answers *how do we discover and use them together?* The same bank can apply all three.

### Data Virtualization and Query Federation

**Data virtualization** gives analysts a common interface such as a SQL view over data held in separate systems. **Federation** is one way to execute that view. A query engine divides the request into work for each source and combines the results. [Virtualization](https://www.denodo.com/en/data-management/data-virtualization) · [Federation](https://docs.databricks.com/gcp/en/query-federation)

![Trino combines PostgreSQL loan flows and Iceberg balances behind one virtual view.](assets/data-patterns-federation.svg)

[Full-size diagram](assets/data-patterns-federation.svg) · [Editable PlantUML source](assets/data-patterns-federation.puml)

1. Calculate the monthly loan total and select the closing deposit balance.
2. Join the summaries by permitted branch ID.
3. Expose the combined result through a single SQL view.

In the [banking example](#how-data-fabric-works), the analyst queries one view. Trino can push filters and aggregations to supported sources. Verify the query plan to see which records travel across the network. Match the reporting cutoff and enforce permissions on each input. For frequent reports, compare live query latency and source load with the cost of publishing a scheduled mart.

**When to use it** — For occasional cross-source questions, compare Trino or Denodo with the cost of maintaining a reporting copy.

> **Recall.** Virtualization defines the interface. Federation coordinates the source queries.

### Hub-and-Spoke Architecture

A **hub** integrates data once and distributes consistent results to several downstream **spokes**. In a bank, Loans and Deposits may use different branch codes. The hub maps them to the same branch identifier before publishing to Lending, Treasury and Finance. [Oracle warehouse architectures](https://www.oracle.com/uk/database/what-is-a-data-warehouse/)

![A shared hub resolves branch codes for Lending, Treasury and Finance.](assets/data-patterns-hub.svg)

[Full-size diagram](assets/data-patterns-hub.svg) · [Editable PlantUML source](assets/data-patterns-hub.puml)

1. Read the two systems and the branch directory.
2. Resolve codes once in the integration hub.
3. Publish the same identifiers to all three reporting marts.

This reduces repeated mapping work. A failed hub refresh can delay every spoke, so retain the last approved version and show its publication time. Hub-and-spoke describes the integration layout. Domain teams can still own individual spokes.

**When to use it** — A warehouse with dbt models suits shared mappings. Monitor hub freshness because several reports depend on it.

> **Recall.** The hub integrates common data once for several spokes.

### Batch Architecture

**Batch processing** computes results for a finite set of records. A corrected posting can trigger a rerun for just the affected month.

![A scheduled November job filters postings and replaces monthly results before publication.](assets/data-patterns-batch.svg)

[Full-size diagram](assets/data-patterns-batch.svg) · [Editable PlantUML source](assets/data-patterns-batch.puml)

1. Wait for the closing extract and select posted November loans.
2. Sum 300 AZN for B01 and 150 AZN for B02.
3. Replace the monthly result and verify the bank total of 450 AZN.

**When to use it** — Use scheduled SQL or Spark with Airflow when a closed interval meets the deadline. Allow time for corrections.

> **Recall.** A batch has a defined input boundary and a completion point.

### Streaming Architecture

**Streaming** updates a result as events arrive. A bank can update a branch total after each loan posting, track how far the consumer lags and revise totals for late events. The example below uses the same approach for sensors.

![Turbine sensors feed Kafka. Flink updates live measurements while a separate consumer archives events.](assets/data-patterns-streaming.svg)

[Full-size diagram](assets/data-patterns-streaming.svg) · [Editable PlantUML source](assets/data-patterns-streaming.puml)

1. Retain incoming sensor readings in Kafka.
2. Compute windowed summaries in Flink and save checkpoints while another consumer archives readings.
3. Update the live view and alert on sustained anomalies.

An alert can be provisional if measurements arrive late or disappear. A remote analytics pipeline is not a substitute for local, time-critical equipment protection. “Near real time” requires a measured latency target and an explicit policy for stale or unavailable data.

**When to use it** — Use continuous processing when detection must happen before the next batch. Monitor lag and recovery time.

> **Recall.** Events keep arriving while results are being updated.

### Lambda Architecture

**Lambda architecture** uses a batch path to recompute historical results and a speed path to process recent changes. A serving layer combines the two.

![Batch and speed paths contribute 100 and 200 AZN respectively to one 300 AZN branch total.](assets/data-patterns-lambda.svg)

[Full-size diagram](assets/data-patterns-lambda.svg) · [Editable PlantUML source](assets/data-patterns-lambda.puml)

1. Send the same posting history to the batch and speed paths.
2. Rebuild history through a recorded cutoff and count only later events in the recent view.
3. Combine the two views and advance the cutoff when the next rebuild succeeds.

For B01, the batch initially contains 100 AZN and the recent view contributes 200 AZN. When a new batch includes both postings, publish the new total and advance the cutoff together. Exclude the 200 AZN event from the speed contribution. Otherwise the dashboard would show 500 AZN. Track a cutoff per partition where necessary and reconcile late corrections. The main cost is keeping two implementations of the same business rule consistent.

**When to use it** — Spark batch jobs and a Flink speed layer can serve immediate and reconciled totals. Test both paths against the same metric definition.

> **Recall.** Count each event on exactly one side of the cutoff.

### Kappa Architecture

**Kappa architecture** uses one stream-processing approach for live work and historical replay.

![Kafka supplies the active stream processor and a temporary replay using revised logic. Readers switch after validation.](assets/data-patterns-kappa.svg)

[Full-size diagram](assets/data-patterns-kappa.svg) · [Editable PlantUML source](assets/data-patterns-kappa.puml)

1. Continue serving the active view while a new consumer replays retained events.
2. Run the revised logic through the latest offsets and compare results.
3. Switch the reporting view after validation and retire the old consumer.

For B01, replaying the 100 and 200 AZN events should rebuild 300 AZN. Deduplicate by event ID within each output version. Check that the retained log or a replayable archive covers the rebuild period and that replay can catch up with new traffic. [Lambda and Kappa architectures](https://learn.microsoft.com/azure/architecture/data-guide/big-data/)

**When to use it** — Consider Kafka Streams or Flink when the event history covers the rebuild period. Reserve capacity for replay.

> **Recall.** Live work and historical rebuilds use the same stream-processing approach.

### Comparing Processing Paths

Follow each row from left to right. Compare how quickly a new posting appears and how the total can be rebuilt.

![Batch computes a closed interval. Streaming updates a running total. Lambda combines history and recent changes. Kappa reuses stream logic for replay.](assets/data-patterns-processing.svg)

[Full-size diagram](assets/data-patterns-processing.svg) · [PlantUML source](assets/data-patterns-processing.puml)

[Batch, streaming and interactive queries](#batch-streaming-and-interactive-queries) · [Microsoft big data architectures](https://learn.microsoft.com/azure/architecture/data-guide/big-data/)

### Warehouse Modeling Approaches

Consider one loan issued to a customer, followed by several disbursements and a change of status. The three designs below emphasize different questions about that history. [AWS warehouse modeling overview](https://aws.amazon.com/what-is/data-warehouse-diagram/)

![Kimball organizes postings around shared dimensions. Inmon integrates normalized entities. Data Vault records keys, relationships and attribute history.](assets/data-patterns-modeling.svg)

[Full-size diagram](assets/data-patterns-modeling.svg) · [PlantUML source](assets/data-patterns-modeling.puml)

#### Dimensional Modeling (Kimball)

**Dimensional modeling** places a measurable business event at the center of a star schema. Its **grain** defines what one row represents. Shared dimensions with consistent codes and meanings across marts are called **conformed dimensions**.

![Loan postings become facts linked to Date, Branch and Customer dimensions for BI.](assets/data-patterns-kimball.svg)

[Full-size diagram](assets/data-patterns-kimball.svg) · [Editable PlantUML source](assets/data-patterns-kimball.puml)

1. Choose one row per posted event.
2. Resolve dimension keys and load the amount into the fact table.
3. Group the facts by branch and date for the report.

Aggregate each fact at the requested grain before combining the results. A monthly loan flow and a closing deposit balance need different aggregation rules.

**When to use it** — For frequent BI queries, use SQL or dbt to build a star schema. Agree on shared dimensions across marts.

> **Recall.** Facts measure events. Dimensions describe them.

#### Normalized EDW (Inmon)

An **enterprise data warehouse (EDW)** in the Inmon approach integrates business entities in a normalized core, typically in third normal form (3NF). Store customer details once, link a loan to its customer and reference that loan from each disbursement. Preserve dated changes where historical reporting requires them.

![CRM, banking records and the branch directory feed a normalized core and two dependent marts.](assets/data-patterns-inmon.svg)

[Full-size diagram](assets/data-patterns-inmon.svg) · [Editable PlantUML source](assets/data-patterns-inmon.puml)

1. Match identifiers across sources.
2. Load linked customer, branch, loan and posting records with their history.
3. Derive Lending and Finance marts from that common core.

Downstream marts can present the integrated records as dimensional tables for analysts. Agreeing on shared identifiers and definitions early simplifies reuse across departments but requires coordination before the first reports ship.

**When to use it** — Use SQL and a relational warehouse when multiple teams need one enterprise model. Plan for integration and downstream joins.

> **Recall.** Shared entities provide the foundation for specialized reporting views.

#### Data Vault

**Data Vault** organizes historical integration around stable business identifiers, their relationships and their changing descriptions.

![Customer and loan keys feed a borrower link and a loan status satellite for historical reporting.](assets/data-patterns-vault.svg)

[Full-size diagram](assets/data-patterns-vault.svg) · [Editable PlantUML source](assets/data-patterns-vault.puml)

1. Identify customer C17 and loan L42 by stable business keys.
2. Record the borrower relationship and append each new loan status with its source and timestamps.
3. Reconstruct a dated view and publish a reporting mart.

| Building block | What it records | Banking example |
| --- | --- | --- |
| **Hub** | A distinct business key and its origin | Customer C17 and loan L42 each have their own hub entry. |
| **Link** | An association between business keys | C17 is a borrower on L42. |
| **Satellite** | Descriptive attributes and their history for a hub or link | L42 was approved and later became active. Each change has a load time and source. |

Keep the business effective time as well as the load time when a correction can arrive late. This lets the team explain both when a status applied and when the warehouse learned about it. Derive reporting marts from the history to simplify the joins for analysts.

**When to use it** — For evolving sources and audit history, use SQL or dbt to automate repeatable loads. Allow for more tables and joins.

> **Recall.** Hubs identify entities, links connect them and satellites preserve descriptive history.

### Comparing and Combining the Patterns

| Pattern | Main purpose | Typical use case | Architectural design responsibility | Example technologies |
| --- | --- | --- | --- | --- |
| **Data warehouse** | Curated enterprise analytical tables and reporting | Cross-department financial and sales reporting | Model consistent datasets and manage query performance and freshness | Redshift, BigQuery, Snowflake, Greenplum |
| **Data mart** | Focused analytical datasets for a business domain or consumer group | Sales team dashboard or Finance reporting schema | Define domain metrics, dataset ownership, access and update rules | dbt models, PostgreSQL schemas, warehouse tables or lakehouse views |
| **Data lake** | Retain diverse datasets in scalable storage for multiple uses | Raw events, historical files, documents and ML training inputs | Maintain discoverability, quality, ownership, retention and access | S3, Cloud Storage, Azure Blob Storage, Ceph, SeaweedFS |
| **Data lakehouse** | Combine lake storage with managed analytical table behavior and query capabilities | Shared BI, streaming ETL and ML data platform | Validate table format, engine/catalog compatibility, transaction scope and maintenance | Iceberg, Delta Lake, Hudi, Spark, Polaris, Trino, Databricks, Fabric |
| **Data mesh** | Scale ownership and consumption across business domains | Orders, Refunds and Inventory teams independently publish governed data products | Establish accountable domain teams, a self-service platform and federated policies | Shared lakehouse or warehouse, dbt, catalogs, orchestration and governance tools |
| [**Data fabric**](#data-fabric) | Connect distributed data through metadata and governed access | Combine branch loan flows and deposit balances across platforms | Align definitions, track lineage and freshness, enforce access and choose federation or materialization | OpenMetadata, Trino, Purview, Denodo, IBM Cloud Pak for Data |
| **Streaming architecture** | Continuously update results from arriving events | Live order or operational analytics | Manage time, state, retention, recovery and output semantics | Kafka, Flink, Kinesis, Spark Structured Streaming |

The patterns can coexist. A data mesh may use a shared lakehouse as its platform, domain teams may publish Gold data marts, and authorized BI users may also query a warehouse. Streaming pipelines can populate any suitable data store. Design each capability according to its specific requirements and responsibilities.

#### Selection Guide for System Architects

Start with the requirement that most affects the design. Each row suggests a pattern and a check that can justify the choice.

| Requirement | Evaluate | Verify before choosing |
| --- | --- | --- |
| Current customer information across systems | [ODS](#operational-data-store-ods) | Maximum acceptable delay per source |
| Historical reporting across departments | [DWH](#data-warehouse) | Reporting grain, query latency and history |
| Focused reporting for one team | [Data mart](#data-mart) | Metric ownership and access rules |
| Diverse source files for future analysis | [Data lake](#data-lake) | Discovery and retention costs |
| Shared versioned tables for BI and ML | [Lakehouse](#data-lakehouse) | Engine compatibility and snapshot recovery |
| Rebuild clean data from retained inputs | [Medallion](#medallion-architecture) | Quality gates between Bronze, Silver and Gold |
| Scheduled statements for a closed period | [Batch](#batch-architecture) | Completion deadline and rerun cost |
| Live operational totals | [Streaming](#streaming-architecture) | Lag and late-event handling |
| Live results with separate historical recomputation | [Lambda](#lambda-architecture) | Cutoff and consistency between paths |
| Rebuild using the same event-processing logic | [Kappa](#kappa-architecture) | Retention and replay throughput |
| Accountable teams across domains | [Data mesh](#data-mesh) | Product owners and shared standards |
| Automated discovery and controls across systems | [Data fabric](#data-fabric) | Metadata freshness and policy enforcement |
| One query over distributed datasets | [Virtualization and federation](#data-virtualization-and-query-federation) | Source load, data movement and availability |
| Reuse a common mapping across many marts | [Hub-and-spoke](#hub-and-spoke-architecture) | Hub capacity and failure recovery |
| Simple reporting by time, customer and branch | [Kimball](#dimensional-modeling-kimball) | Fact grain and conformed dimensions |
| Shared enterprise entities before domain marts | [Inmon](#normalized-edw-inmon) | Stable definitions and integration effort |
| Trace historical changes across evolving sources | [Data Vault](#data-vault) | Business keys, source history and reporting complexity |

## Technology Examples and an AWS Reference Architecture

The examples below illustrate **roles, not equivalent feature sets or product recommendations**. Availability, capabilities, limits, and names change. Check current documentation for a real deployment; managed infrastructure still requires data modeling, permissions, capacity decisions, and recovery design.

### AWS Examples

| Role | Examples and responsibility |
| --- | --- |
| **Database intake** | [AWS DMS](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html): supported initial loads and ongoing changes |
| **Event intake / delivery** | [Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html): retained stream records; [Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/): buffered destination delivery |
| **Lake storage** | [Amazon S3](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html): objects and stored datasets |
| **Integration / processing** | [AWS Glue](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html): integration and transformation jobs; [Amazon EMR](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html): managed processing frameworks |
| **SQL consumption** | [Athena](https://docs.aws.amazon.com/athena/latest/ug/what-is.html): query supported lake datasets; Redshift: warehouse analytics and supported external queries |
| **Metadata / access** | Glue Data Catalog: metadata; [Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html): data-lake permissions integrated with supported services |

### Google Cloud Examples

| Role | Examples and responsibility |
| --- | --- |
| **Messaging** | [Pub/Sub](https://docs.cloud.google.com/pubsub/docs/overview): decouple event producers and consumers |
| **Object storage** | [Cloud Storage](https://docs.cloud.google.com/storage/docs/introduction): store objects and analytical files |
| **Processing** | [Dataflow](https://docs.cloud.google.com/dataflow/docs/overview): managed batch/stream processing using the Apache Beam model |
| **Analytical queries** | [BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction): analytical storage and queries with supported batch/streaming intake |

The Dataflow documentation illustrates a Pub/Sub → Dataflow → BigQuery → BI path. It is one composition, not a requirement that all Google Cloud analytics use those services.

### Azure Examples

| Role | Examples and responsibility |
| --- | --- |
| **Integration / orchestration** | [Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction): data movement and ETL/ELT workflow coordination |
| **Event intake** | [Azure Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about): retained event streams |
| **Lake storage** | [Blob Storage / Data Lake Storage Gen2](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/data-storage): object storage and associated lake capabilities |
| **Analytics** | [Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is): SQL, Spark, and integration capabilities |

These are illustrative Azure services, not an exhaustive catalogue. Microsoft's Data Factory documentation also points to Data Factory in Microsoft Fabric; that does not make every Azure or Fabric component interchangeable.

### AWS Reference Walkthrough

```mermaid
flowchart TB
    DB["Database changes"] --> DMS["AWS DMS"]
    FILE["Files"] --> UP["Upload / transfer"]
    EVENT["Events"] --> FIRE["Amazon Data Firehose"]
    DMS --> RAW["S3: raw data"]
    UP --> RAW
    FIRE --> RAW
    RAW --> JOB["Glue or EMR processing"]
    JOB --> CUR["S3: curated data"]
    CUR --> SQL["Athena / Redshift"]
    SQL --> USE["BI / ML consumers"]
    CATALOG["Glue Data Catalog"] -.-> CUR
    POLICY["IAM / Lake Formation"] -.-> SQL
    OPS["Monitoring / audit"] -.-> JOB

    classDef data fill:#dbeafe,stroke:#111,color:#111
    classDef process fill:#fff3cd,stroke:#111,color:#111
    class DB,FILE,EVENT,RAW,CUR data
    class DMS,UP,FIRE,JOB,SQL,CATALOG,POLICY,OPS process
    classDef output fill:#dcfce7,stroke:#111,color:#111
    class USE output
```

1. **Collect:** A supported DMS task captures source database data; files use a transfer path; events use Firehose's buffered delivery. These are separate input paths. A retained event stream can precede Firehose if independent consumers and replay are required.
2. **Retain:** Raw S3 datasets preserve authorized inputs for the chosen retention period. Keep source identity and progress metadata.
3. **Prepare:** Glue or EMR jobs apply validation, business rules, and aggregation before publishing curated datasets. They are alternatives here, not two mandatory sequential steps.
4. **Consume:** Athena can query supported S3 datasets. Redshift can load selected data or query external S3 data using Spectrum; the arrow does not prescribe both. BI/ML consumers use approved query results or prepared datasets.
5. **Govern and operate:** The dotted arrows show representative metadata, permissions, and monitoring relationships. These controls apply across the architecture; they are not data-copying stages or a complete security deployment.

**Redshift Spectrum queries external files without requiring a copy into Redshift tables.** That capability alone does not guarantee atomic updates to arbitrary lake files or every lakehouse property. See [Spectrum's documented role](https://docs.aws.amazon.com/redshift/latest/dg/c-using-spectrum.html).

Lake Formation augments IAM through its permissions model and supported integrations; access must also be controlled on any alternative route to the underlying data. Audit logs and operational metrics must be configured and reviewed. A catalog entry is not evidence that every consumer is authorized or every dataset is correct.

#### AWS Data Lake ETL and Analytics Pipeline

The following worked architecture illustrates a specific batch ETL and reporting path using the services discussed in the textbook. The pipeline retains raw input and transformed output separately so that authorized analysts can query either stage without modifying the processing workflow.

![Application sources deliver raw files to Amazon S3. Amazon EMR transforms them and writes processed datasets to S3. Redshift loads selected processed data and serves BI queries. Athena independently queries both raw and processed S3 datasets, with Athena and Redshift feeding AWS Quick Sight.](assets/aws-data-lake-etl-analytics.svg)

[Open full-size AWS data lake ETL and analytics architecture](assets/aws-data-lake-etl-analytics.svg)

1. **Collect and retain raw data.** The online shop's applications and web servers generate logs, orders and clickstream events. Ingestion services transfer the data to a raw S3 location for validation, reprocessing and authorized ad hoc analysis.
2. **Process and transform using Amazon EMR.** A job reads the raw files, cleans invalid records, converts data types, joins relevant data and calculates aggregates using a supported engine such as Spark, Hive or Hadoop MapReduce. The processed datasets are published to a separate S3 location, for example as partitioned Parquet files. This separates compute from persistent storage.
3. **Load selected data into Amazon Redshift.** A warehouse loading job uses the Redshift `COPY` command to load appropriate processed files from S3 into warehouse tables for analytical queries and reports.
4. **Query both stages using Amazon Athena.** Athena can query raw or curated S3 datasets through their corresponding table definitions, supported formats and permissions. Raw data helps investigate an ingestion issue, while curated data provides prepared business metrics. AWS Glue Data Catalog can supply the location and schema metadata for these tables.
5. **Visualize in AWS Quick Sight.** Connect BI datasets to Athena or Redshift. An analyst can create a regional sales dashboard from warehouse totals and use Athena to explore clickstream data in S3. Choose SPICE dataset refresh or supported direct-query modes according to the freshness, performance and cost requirements.

**Illustrative Redshift load.** Assume a precreated staging table matching the curated Parquet schema, a same-region S3 dataset, and a Redshift IAM role with the necessary read permissions. The placeholder bucket and role identify the application-owned resources.

```sql
COPY staging_daily_sales
FROM 's3://shop-data-example/curated/daily_sales/run_2026_12_21/'
IAM_ROLE 'arn:aws:iam::123456789012:role/RedshiftLoadRole'
FORMAT AS PARQUET;
```

`COPY` can read multiple files in parallel. Validate the staged results, use a manifest or uniquely identified input batches where appropriate, and make the subsequent warehouse publication retry-safe to avoid counting data twice. A different architecture can query S3 through Redshift Spectrum or Athena without loading all datasets into warehouse-managed tables. [Redshift COPY examples](https://docs.aws.amazon.com/redshift/latest/dg/r_COPY_command_examples.html) · [Athena overview](https://docs.aws.amazon.com/athena/latest/ug/what-is.html) · [AWS Quick data source access](https://docs.aws.amazon.com/quick/latest/userguide/configuring-access-to-data-sources.html)

> **Mental model.** S3 retains data. EMR supplies transformation compute. Athena runs SQL over lake data. Redshift supplies warehouse analytics. Quick Sight turns query results into usable visualizations.

### Historical Names and Retired Examples

Older diagrams are useful for learning roles but should not be treated as a current deployment recipe:

- **Apache Sqoop** retired in 2021. See [Hadoop-Era Ingestion Tools and Current Alternatives](#hadoop-era-ingestion-tools-and-current-alternatives) for newer approaches to scheduled database extraction and CDC. [Apache Attic](https://attic.apache.org/projects/sqoop.html)
- **AWS Snowmobile** was a physical transfer service designed for very large migrations. AWS retired it in March 2024. [AWS data migration guide](https://docs.aws.amazon.com/whitepapers/latest/amazon-emr-migration-guide/data-migration.html)
- **AWS Snowball Edge** stopped accepting new customers on November 7, 2025. Existing customers can continue using it. AWS points new customers to **DataSync** for online transfers, **AWS Data Transfer Terminal** for secure transfers at a physical facility, and partner options. [Snowball Edge availability](https://docs.aws.amazon.com/snowball/latest/developer-guide/snowball-edge-availability-change.html) · [AWS document history](https://docs.aws.amazon.com/snowball/latest/developer-guide/doc-history.html)
- **Azure SQL Data Warehouse (SQL DW)** is the older name for the **dedicated SQL pool (formerly SQL DW)**. Microsoft distinguishes these standalone pools from dedicated pools provisioned in a Synapse Analytics workspace. [Microsoft naming guide](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/overview-difference-between-formerly-sql-dw-workspace)
- **Amazon Kinesis Data Firehose** was [renamed Amazon Data Firehose](https://aws.amazon.com/about-aws/whats-new/2024/02/amazon-data-firehose-formerly-kinesis-data-firehose/).
- **Kinesis Data Analytics for SQL applications** was [discontinued, with application deletion starting 27 January 2026](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/). Do not reproduce it as a current streaming component; AWS documents migration to Amazon Managed Service for Apache Flink.

## Reliability, Governance, and Operations

### Data Contracts, Quality, and Lineage

A **data contract** records expectations between producers and consumers: field meaning and types, identifiers, units, nullability, compatibility, delivery behavior, ownership, and quality targets. It is useful only when changes and violations are managed.

| Concern | Sales-pipeline check |
| --- | --- |
| **Schema evolution** | Detect a changed amount representation before old consumers misinterpret it |
| **Completeness** | Compare expected source coverage and delivered records for the reporting interval |
| **Validity** | Check supported currencies, statuses, and timestamp formats |
| **Uniqueness** | Detect repeated event IDs or repeated delivery of the same file |
| **Reconciliation** | Compare source and output totals after applying the same documented rules |
| **Lineage** | Record source versions/positions, transformation version, and published dataset version |

Quarantine invalid records with a defined correction path rather than silently dropping them. A schema-compatible record can still be wrong—for example, a valid decimal amount assigned to the wrong currency. Catalog discovery and automatic schema inference do not replace semantic validation or explicit lineage capture.

### Access, Privacy, and Lifecycle

Assign owners and scoped workload identities. Enforce permissions on source reads, raw storage, derived tables, query engines, notebooks, exports, and dashboards. Apply tenant, row, and column boundaries where required. Administrators do not automatically need unrestricted routine access to all business data. See [IAM authorization](Identity-and-Access-Management.md#authorization-in-practice).

Protect data in transit with TLS and at rest with appropriate encryption/key management. Classify sensitive information, minimize collection, redact logs, and define allowed uses and storage locations. Encryption alone does not enforce business authorization.

Retention and deletion must account for raw and curated copies, indexes, caches, exports, historical snapshots, and backups. Define how recovery avoids reintroducing data that should remain deleted. Keep only the history justified by operational and applicable requirements; a raw area is not a reason to retain everything forever.

### Recovery, Backfills, and Exactly-Once Claims

| Situation | Required design response |
| --- | --- |
| **A job stops halfway** | Resume or restart from known inputs/progress and publish outputs safely |
| **A retry repeats a write** | Use idempotent replacement/upsert, deduplication, or a supported transactional strategy |
| **A business rule is fixed** | Backfill the defined historical range with versioned logic and reconcile results |
| **Source history expires** | Detect the recovery gap; restore/re-snapshot rather than pretend it was consumed |
| **A bad dataset is published** | Withdraw or replace it, notify affected consumers, and retain permitted diagnostic evidence |

**Example:** If a daily sales job retries after publishing totals, appending the same totals again would double the report. Replacing that day's output as a controlled publication, or using an appropriate transactional write, makes the retry safe. A backfill must also handle conflicts with live updates and late corrections.

**Exactly-once is a scoped claim.** A processor can recover its state consistently while a destination still receives repeated writes. End-to-end effects depend on replayable inputs, checkpoints, source/sink integrations, and destination behavior. External API calls need their own safe retry semantics. Framework guarantees must be checked for the actual execution mode and connectors.

> **A green job status means the program completed. It does not prove that the data is complete, fresh, correctly interpreted, or safe to use.**

### Operational Measures and Cost

| Measure | What it reveals |
| --- | --- |
| **Consumer-visible freshness** | How far the published answer lags relevant source activity |
| **Ingestion / processing lag** | Whether extraction or computation is falling behind |
| **Throughput and backlog** | Whether capacity handles normal, peak, and recovery workloads |
| **Completeness and quality failures** | Missing intervals, rejected records, and failed reconciliation |
| **Failures and recovery time** | Whether retries and restores meet operating targets |
| **Query / scan cost** | Cost of repeated scans, inefficient layouts, or excessive concurrency |
| **Total operating cost** | Storage copies, compute, transfer, orchestration, support, and staff time |

Define alerts and ownership for missed freshness deadlines or quality failures. Test recovery and backfills, not just normal execution. Version pipeline logic and infrastructure definitions, review changes, and deploy compatible updates.

Optimize by measuring: useful partitioning and compression, sensible file sizes, selective queries, bounded retention, and right-sized compute can help. Independent storage/compute scaling and managed services can reduce some work, but may add request, transfer, idle-capacity, or coordination costs.

## Choosing an Architecture

1. Define the business output, consumers, metric meanings, and acceptable freshness.
2. Identify authoritative sources, permissions, extraction options, and expected data growth.
3. Choose batch or streaming from the actual deadline and event semantics.
4. Select storage and serving paths for the queries, recovery needs, and retention policy.
5. Define ownership, contracts, quality checks, and a traceable publication process.
6. Plan retries, duplicate handling, late corrections, backfills, and recovery gaps.
7. Add shared catalogs, lakehouse capabilities, or domain platforms when they solve identified problems.
8. Measure correctness, freshness, cost, and operating effort before expanding the architecture.

For the daily sales report, a relational database plus scheduled extraction and SQL reporting may suffice. An independently replayable stream can become useful when several consumers need prompt event updates. A mesh becomes relevant when ownership across many domains is itself a bottleneck—not merely because the dataset grows.

## Summary

Data engineering connects operational sources to prepared datasets and useful outputs. Ingestion captures data; storage retains it; processing applies transformations and business rules; serving makes results usable by people and software.

Warehouses, lakes, lakehouses, mesh, and streaming address different concerns and can coexist. Choose them from access patterns, freshness, ownership, correctness, recovery, and operating constraints. Technology labels and successful job execution do not establish trustworthy information.

> **Recall:** Collect deliberately, retain appropriately, transform reproducibly, publish with clear meaning, and verify the result. Scale the pipeline when the requirements justify it.

## Related Notes

- [System design at different scales](Understanding-System-Design.md#system-design-at-different-scales)
- [Distributed Messaging and Event-Driven Architecture](Distributed-Messaging-and-Event-Driven-Architecture.md)
- [Databases and Storage](Databases-and-Storage.md)
- [Greenplum and relational analytics](Databases-and-Storage.md#greenplum-relational-analytics-with-mpp)
- [Distributed consistency](Distributed-System-Attributes.md#consistency) and [durability](Distributed-System-Attributes.md#durability)
- [Identity and Access Management](Identity-and-Access-Management.md#authorization-in-practice)
- [AI knowledge ingestion and retrieval](AI-Systems-Design.md#knowledge-ingestion-and-retrieval)
- [AI evaluation and observability](AI-Systems-Design.md#evaluation-and-observability)

## References

- [GO FAIR Foundation: FAIR Principles](https://www.gofair.foundation/fair-principles)
- [Zhamak Dehghani: Data Mesh Principles and Logical Architecture](https://martinfowler.com/articles/data-mesh-principles.html)
- [Apache Kafka: Kafka Connect Overview](https://kafka.apache.org/41/kafka-connect/overview/)
- [Debezium: CDC Architecture](https://debezium.io/documentation/reference/stable/architecture.html)
- [Fluentd: Introduction](https://docs.fluentd.org/)
- [Apache Parquet: Overview](https://parquet.apache.org/docs/overview/)
- [Apache ORC: Format Background](https://orc.apache.org/docs/)
- [Apache Iceberg: Reliability and Atomic Table Commits](https://iceberg.apache.org/docs/latest/reliability/)
- [Apache Flink: Architecture](https://flink.apache.org/what-is-flink/flink-architecture/)
- [Apache Flink: Concepts Glossary — Evolving Master Documentation](https://nightlies.apache.org/flink/flink-docs-master/docs/concepts/glossary/)
- [Apache Spark: Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html)
- [Apache Airflow: Architecture Overview](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html)
- [Microsoft: Data Lake Architecture](https://learn.microsoft.com/en-us/azure/architecture/data-guide/scenarios/data-lake)
- [AWS: Amazon S3 Overview](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [AWS: Database Migration Service](https://docs.aws.amazon.com/dms/latest/userguide/Welcome.html)
- [AWS: Kinesis Data Streams](https://docs.aws.amazon.com/streams/latest/dev/introduction.html)
- [AWS: Amazon Data Firehose](https://docs.aws.amazon.com/firehose/latest/dev/)
- [AWS: Glue Overview](https://docs.aws.amazon.com/glue/latest/dg/what-is-glue.html)
- [AWS: Amazon EMR Overview](https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-what-is-emr.html)
- [AWS: Amazon Athena Overview](https://docs.aws.amazon.com/athena/latest/ug/what-is.html)
- [AWS: Redshift Spectrum](https://docs.aws.amazon.com/redshift/latest/dg/c-using-spectrum.html)
- [AWS: Redshift Streaming Ingestion](https://docs.aws.amazon.com/redshift/latest/dg/materialized-view-streaming-ingestion.html)
- [AWS: Lake Formation](https://docs.aws.amazon.com/lake-formation/latest/dg/what-is-lake-formation.html)
- [Google Cloud: Pub/Sub](https://docs.cloud.google.com/pubsub/docs/overview)
- [Google Cloud: Cloud Storage](https://docs.cloud.google.com/storage/docs/introduction)
- [Google Cloud: Dataflow](https://docs.cloud.google.com/dataflow/docs/overview)
- [Google Cloud: BigQuery](https://docs.cloud.google.com/bigquery/docs/introduction)
- [Microsoft: Azure Data Factory](https://learn.microsoft.com/en-us/azure/data-factory/introduction)
- [Microsoft: Azure Event Hubs](https://learn.microsoft.com/en-us/azure/event-hubs/event-hubs-about)
- [Microsoft: Analytical Storage Choices](https://learn.microsoft.com/en-us/azure/architecture/data-guide/technology-choices/data-storage)
- [Microsoft: Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/synapse-analytics/overview-what-is)
- [Apache Attic: Sqoop Retirement](https://attic.apache.org/projects/sqoop.html)
- [AWS: Data Firehose Rename](https://aws.amazon.com/about-aws/whats-new/2024/02/amazon-data-firehose-formerly-kinesis-data-firehose/)
- [AWS: Kinesis Data Analytics for SQL Discontinuation](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/)
