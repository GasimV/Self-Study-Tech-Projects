# Distributed Messaging and Event-Driven Architecture

## Table of Contents

- [Messaging Mental Model](#messaging-mental-model)
- [Synchronous Calls, Messages, and Events](#synchronous-calls-messages-and-events)
  - [What Can a Message Carry?](#what-can-a-message-carry)
- [Work Queues, Pub/Sub, and Retained Logs](#work-queues-pubsub-and-retained-logs)
  - [Queues, Pub/Sub, Streams, and Where Kafka Fits](#queues-pubsub-streams-and-where-kafka-fits)
  - [Work Queue: One Job, Competing Workers](#work-queue-one-job-competing-workers)
  - [Pub/Sub: One Event, Independent Subscribers](#pubsub-one-event-independent-subscribers)
    - [Designing a Pub/Sub System](#designing-a-pubsub-system)
- [Designing a Distributed Messaging System](#designing-a-distributed-messaging-system)
  - [What a Queue Gives You and What You Must Design](#what-a-queue-gives-you-and-what-you-must-design)
  - [Design Questions](#design-questions)
  - [Conceptual Messaging API](#conceptual-messaging-api)
- [Delivery, Ordering, and Recovery](#delivery-ordering-and-recovery)
- [Worked Design: Refund Review for Order 481](#worked-design-refund-review-for-order-481)
- [Kafka, Kinesis, and Platform Selection](#kafka-kinesis-and-platform-selection)
  - [Kafka on Kubernetes: One Order, Three Messaging Concepts](#kafka-on-kubernetes-one-order-three-messaging-concepts)
  - [Kafka: Partitions, Replicas, and Consumer Groups](#kafka-partitions-replicas-and-consumer-groups)
    - [Kafka Record Anatomy and Partition Routing](#kafka-record-anatomy-and-partition-routing)
    - [How Kafka Stores and Fetches Records](#how-kafka-stores-and-fetches-records)
    - [Kafka Acknowledgments and Consumer Lag](#kafka-acknowledgments-and-consumer-lag)
    - [Designing and Operating a Kafka Deployment](#designing-and-operating-a-kafka-deployment)
  - [Kafka vs. RabbitMQ for Order 481](#kafka-vs-rabbitmq-for-order-481)
  - [Choose a Platform by Requirement](#choose-a-platform-by-requirement)
  - [Amazon Kinesis and the AWS Streaming Pipeline](#amazon-kinesis-and-the-aws-streaming-pipeline)
  - [Kafka and RabbitMQ Command Walkthroughs](#kafka-and-rabbitmq-command-walkthroughs)
    - [Kafka: Publish and Read a Retained Event](#kafka-publish-and-read-a-retained-event)
    - [Kafka with Python: Create, Produce, and Consume](#kafka-with-python-create-produce-and-consume)
    - [RabbitMQ: Route and Acknowledge a Review Command](#rabbitmq-route-and-acknowledge-a-review-command)
- [Stream Processing, CQRS, and Event Sourcing](#stream-processing-cqrs-and-event-sourcing)
  - [Kafka Streams](#kafka-streams)
    - [Streaming ETL for Banking Transactions](#streaming-etl-for-banking-transactions)
  - [CQRS and Event Sourcing](#cqrs-and-event-sourcing)
- [Operations and Design Checklist](#operations-and-design-checklist)
- [Related Notes](#related-notes)
- [References](#references)

## Messaging Mental Model

In a distributed system, independently running services communicate by sending messages. Asynchronous messaging lets a sender hand off work and continue while the receiver handles it at its own pace.

Two common messaging patterns answer **who should receive the message?**

- **Work queue — share jobs.** Workers share a backlog. One worker handles each delivery attempt. For order 481, the job is to open a refund-review case.
- **Publish/subscribe (Pub/Sub) — share events.** Each matching subscription can receive the same event independently. When the case opens, notifications tell the shopper and reporting updates its dashboard.

A **retained log** answers **what history can readers go back to?** It keeps events according to a retention policy so readers can catch up or replay them. Reporting can use that history to rebuild its dashboard.

When modules become independently deployed services, calls that once stayed inside one process can cross the network. A queue lets the sender hand off work so a worker can process it later. For order 481, the store can accept a review request while the support workers are busy, and the command can wait in a queue for a worker. A modular monolith can also queue background work. Microservices can combine queues with direct calls, such as the live order lookup. [Microservices architecture](Distributed-Systems-Building-Blocks.md#microservices-architectures)

A **distributed queue** gives applications one logical place to send work. Behind it, multiple servers can hold copies for failover, divide the workload for capacity, or do both, depending on the design. If jobs must finish in a particular order, choose and test the ordering behavior explicitly. [RabbitMQ quorum queues](https://www.rabbitmq.com/docs/quorum-queues) · [Delivery, ordering, and recovery](#delivery-ordering-and-recovery)

```mermaid
flowchart TB
    subgraph WQ["Work queue · share jobs"]
        direction LR
        Q["Order 481 review queue"]
        Q -->|Picks up the review| WA["Worker A"]
        Q -.->|Available for other jobs| WB["Worker B"]
    end

    subgraph PS["Pub/Sub · share events"]
        direction LR
        T["Topic: RefundReviewOpened"]
        T --> N["Notifications"]
        T --> R["Reporting"]
    end

    subgraph RL["Retained log · replay history"]
        direction LR
        L["Retained review events"]
        L -->|At the end| NC["Notifications caught up"]
        L -->|From earlier| RR["Reporting rebuilds dashboard"]
    end

    WQ ~~~ PS
    PS ~~~ RL
```

## Synchronous Calls, Messages, and Events

A shopper asks, **“Where is order 481, and can I get a refund?”** The assistant checks the live status. The order is delayed, and the store's policy sends delay-related refund requests to support. When the shopper asks for help, the system accepts a review request. Support can open the case later, then notify the shopper and report on workload.

| What needs to happen | What to send | Interaction |
| --- | --- | --- |
| Read the current status of order 481 | **Query:** `GetOrderStatus` | The assistant waits for a response with the live status or an error. |
| Ask support to open a refund review | **Command:** `CreateRefundReview` | The request can wait in a work queue until a worker is ready. |
| Inform other systems that the review exists | **Event:** `RefundReviewOpened` | Notification and reporting services can react independently. |

A **message** is the unit sent between components. It can carry a command, an event, or a request or response. A **producer** sends it, a **consumer** handles it, and a **broker** can store and route it. In publish/subscribe (**Pub/Sub**), the producer is a **publisher**, the named destination is a **topic**, and a **subscription** defines a subscriber's delivery interest and, where supported, its progress.

### What Can a Message Carry?

In distributed messaging, a **message is a unit of data exchanged between distributed components**. <u>Kafka *does not inherently care* what that data represents.</u>

| Message type | Meaning | Example |
| --- | --- | --- |
| **Command** | Request to perform an action | `ProcessPayment` |
| **Event** | Notification that something happened | `PaymentCompleted` |
| **Log** | Record of system activity | `Authentication failed` |
| **Telemetry** | Measurement or sensor data | `CPU usage: 85%` |
| **Business data** | Information exchanged between services | Customer profile update |
| **AI task** | Request for AI processing | `GenerateDocumentSummary` |

Kafka transports and stores these messages as **records within topics**.

**Mental model:**

- **Message:** What is communicated.
- **Kafka:** Infrastructure for transporting, storing, and distributing messages.
- **Producer:** Component sending messages.
- **Consumer:** Component receiving and processing messages.

***The meaning and processing logic of each message are defined by your application, not Kafka.***

An application log entry is something a message can carry. Kafka’s retained log is where Kafka stores records.

**Event-driven architecture (EDA)** organizes parts of a system around events that other components can react to. It lets those components run and recover at their own pace. They still share expectations about what each event means, how it is formatted, and how promptly it becomes available. The same design can use EDA for follow-up work and synchronous calls for answers the shopper needs immediately.

> **A request was accepted, a message was stored, and a business action completed are three different milestones.**

## Work Queues, Pub/Sub, and Retained Logs

### Queues, Pub/Sub, Streams, and Where Kafka Fits

| Pattern | Question it answers | Order 481 example |
| --- | --- | --- |
| **Work queue** | Which worker should do this job? | Review workers compete for `CreateRefundReview`. One worker handles a delivery attempt and acknowledges after saving the case. A failure can lead to another attempt. |
| **Pub/Sub** | Which subscribers need to react independently? | Notifications and Reporting can each receive `RefundReviewOpened` through their own matching subscription. Putting Reporting on the review queue would make it compete for review jobs. |
| **Retained event stream** | Which history can readers revisit? | Reporting rebuilds its dashboard by replaying review events that are still retained. Readers track their positions independently. |

**Work sharing and fan-out describe who receives a message. Retention describes what stays available later.** These choices can work together. An Amazon SNS topic can fan out to separate SQS queues, each with its own competing workers. Delivery, ordering, and replay depend on the platform and its configuration. [SNS fan-out to SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) · [Google Cloud Pub/Sub replay](https://docs.cloud.google.com/pubsub/docs/replay-overview)

Kafka is a **distributed event-streaming platform built on partitioned, retained logs**. Suppose `support-events` has partitions P0 and P1, and Kafka appends the Order 481 `RefundReviewOpened` event at offset `42` in P0.

- **Across groups, share the event.** Notifications and Reporting use different group IDs. Both can read the same stored record at P0 offset `42`, each at its own pace.
- **Within a group, share the work.** In the Notifications group, Worker A reads P0 and Worker B reads P1. An ordinary Kafka consumer group assigns each partition to one member at a time. If A processes the event and restarts before committing its progress, the group can process the record again.
- **Keep history for replay.** After A finishes offset `42` and all earlier required work, Notifications can commit `43` as its next P0 offset. Reporting keeps its own position and can still read `42` while it is retained. Kafka orders records within each partition. Retention or compaction governs which records remain available. [Kafka introduction](https://kafka.apache.org/43/getting-started/introduction/) · [Kafka consumer groups and offsets](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

Kafka 4.2 made **share groups** production-ready. They support queue-style processing with per-record acknowledgment and let several members consume from the same partition. The example above uses ordinary consumer groups with partition assignments. [Kafka 4.2 upgrade notes](https://kafka.apache.org/43/getting-started/upgrade/)

> **Queues share jobs. Pub/Sub shares events. Retained streams preserve replayable history. Kafka uses retained logs to support both independent subscribers and shared work.**

See how those patterns fit together in the [Kafka on Kubernetes example](#kafka-on-kubernetes-one-order-three-messaging-concepts).

### Work Queue: One Job, Competing Workers

The producer submits a job to the **queue broker**, also called a **queue manager**. The broker stores the job and delivers each attempt to one **consumer**, a worker that processes the job.

```mermaid
flowchart LR
    P["Producer"] -->|Publish job| Q["Queue broker<br/>(queue manager)"]
    Q -->|Store pending work| S[("Message storage")]
    Q -->|Deliver job| W["Worker A or B<br/>(consumer)"]
    W -.->|Acknowledge after success| Q
```

| Teaching point | What to remember |
| --- | --- |
| **Queue broker (queue manager)** | Delivers jobs and applies the queue's ordering and retry rules. |
| **Message storage** | Holds pending jobs according to the configured durability and retention policies. |
| **Load balancing** | Workers (consumers) share the jobs. Limit how many jobs each consumer can have in flight. |
| **Fault tolerance and recovery** | Replication can help the queue survive broker failures. If a consumer fails before acknowledging, the job can be redelivered. Make processing safe to repeat. |
| **Scalability** | Add consumers when processing is the bottleneck and downstream systems can handle the extra load. |

A **workflow orchestrator** decides which step of a multi-step process runs next. It can submit a job to the broker, which handles delivery to a consumer. [AWS workflow orchestration example](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/saga-orchestration.html)

The sequence below shows two confirmations. The broker confirms publication to the producer, and the consumer acknowledges the job after saving the result.

```mermaid
sequenceDiagram
    participant P as Producer
    participant Q as Queue broker (queue manager)
    participant W as Worker (consumer)
    P->>Q: Send review command
    Note over Q: Store under configured durability policy
    Q-->>P: Confirm publication
    W->>Q: Request work
    Q-->>W: Deliver command
    Note over W: Commit the case
    W->>Q: Acknowledge completion
```

Workers can **pull** at a rate they control, or a broker can **push** deliveries to active consumers with limits on outstanding work. In either model, arrange for a durable result before final acknowledgment. RabbitMQ, for example, treats publisher confirms and consumer acknowledgments as independent signals. Amazon SQS temporarily hides a received message with a **visibility timeout**, and the consumer deletes it after success. Expiry can make unfinished work visible again. [RabbitMQ confirms and acknowledgments](https://www.rabbitmq.com/docs/confirms) · [Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html)

### Pub/Sub: One Event, Independent Subscribers

```mermaid
flowchart LR
    P["Support service"] -->|RefundReviewOpened| T["Support events topic"]
    T --> N["Notification subscription"]
    T --> R["Reporting subscription"]
    N --> NS["Notification workers"]
    R --> RS["Reporting workers"]
```

Both subscriptions can receive the event. Workers within the notification subscription can share notification work. A slow reporting consumer has its own backlog and can catch up within the configured retention window. It can still contribute to costs or load on shared broker resources. One implementation is an Amazon SNS topic with two Amazon SQS queues. [SNS fan-out to SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) · [Google Cloud Pub/Sub subscriptions](https://docs.cloud.google.com/pubsub/docs/subscription-overview)

#### Designing a Pub/Sub System

Use the Order 481 refund review to make five decisions:

1. **Choose the topic and event contract.** The Support Service publishes `RefundReviewOpened` to `support-events` after the case is saved. Give the topic an owner and define the event schema, publish permissions, and retention.
2. **Create a subscription for each independent job.** Give Notification and Reporting separate subscriptions with their own read permissions and progress. If the topic later carries `RefundReviewApproved` too, a filter can deliver just `RefundReviewOpened` to the Notification subscription while Reporting receives both. Check where a new subscription starts and whether it can replay earlier events. [Amazon SNS subscription filters](https://docs.aws.amazon.com/sns/latest/dg/sns-message-filtering.html) · [Google Cloud Pub/Sub subscriptions](https://docs.cloud.google.com/pubsub/docs/subscription-overview)
3. **Define Quality of Service (QoS).** With at-least-once delivery, make redelivery safe. Notification can use the review request ID to avoid sending a second case-opened update. If Reporting needs review events in order for each order ID, choose a platform and routing key or message group that support that scope. [Delivery, Ordering, and Recovery](#delivery-ordering-and-recovery)
4. **Size and test each subscription.** Estimate deliveries using publish rate and matching subscriptions. Pause Reporting and publish a test event. Verify that Notification can finish, then restart Reporting within the retention window and check that its backlog drains. Monitor backlog age and completion rates. [Operations and Design Checklist](#operations-and-design-checklist)
5. **Plan how to retire topics and subscriptions.** Confirm owners have migrated and required backlog has drained before removing a subscription. Before retiring a topic, check that its publishers and subscriptions have moved and preserve any history still needed for replay.

## Designing a Distributed Messaging System

### What a Queue Gives You and What You Must Design

| Advantage | Design decision |
| --- | --- |
| **Absorb bursts** | Decide how much work can wait and how quickly workers must catch up. During a spike in delayed orders, review requests pile up until workers process them. |
| **Decouple services** | The store can accept order 481's review request while support workers are busy. Define the message contract and size the store and worker capacity separately. |
| **Recover unfinished work** | Set acknowledgment and retry rules. If a worker crashes after saving the case, the next worker can use the request ID in the redelivered message to find the existing case and acknowledge the delivery. |

> **Redelivery gives the work another chance. Idempotency lets repeated attempts produce one business result.**

Define ordering and any exactly-once guarantee for the specific operation that needs it. [Delivery, Ordering, and Recovery](#delivery-ordering-and-recovery)

### Design Questions

| Design question | Decision to make |
| --- | --- |
| **Ordering and delivery.** What must arrive, and in what order? | Identify the business effect, acceptable loss or duplication, and ordering scope. For example, order status changes may need to stay in order for each order ID. [Delivery, Ordering, and Recovery](#delivery-ordering-and-recovery) |
| **Persistence and retention.** What must survive, and for how long? | Decide which failures a confirmed message must survive, how long an unprocessed message can wait, and whether to keep completed messages for replay. Balance recovery needs with storage cost. [Work Queues, Pub/Sub, and Retained Logs](#work-queues-pubsub-and-retained-logs) |
| **Security and access.** Who can do what? | Grant each producer and consumer only the permissions it needs. Control who can administer or replay messages, protect data in transit and at rest, and keep sensitive fields out of messages when IDs suffice. [Operations and Design Checklist](#operations-and-design-checklist) |
| **Technology choice.** Which platform fits the work? | Start with the required routing, delivery, or replay behavior. Check client-library support for your languages, compatibility with your infrastructure, and performance under realistic load. [Choose a Platform by Requirement](#choose-a-platform-by-requirement) |
| **Message format.** What do the producer and consumer agree on? | Choose a serialization format, a payload size limit, and a schema. Include enough metadata to identify and trace the work across services. [Order 481 example](#worked-design-refund-review-for-order-481) |
| **Fault tolerance.** What happens when a broker or worker fails? | Choose replication and failure domains that meet the recovery goal. Tie producer confirmation to the storage policy and test failover and recovery of consumer progress. Set retry limits and decide when to move a message to a dead-letter queue. [Delivery, Ordering, and Recovery](#delivery-ordering-and-recovery) |
| **How much work arrives?** | Estimate sustained and peak messages per second, payload size, and fan-out. Use these estimates to size the broker and consumers. |
| **How do consumers keep up?** | Bound in-flight work, use batches where the delay is acceptable, and scale consumers within partition and downstream capacity. Apply backpressure by slowing intake or limiting delivery when consumers fall behind. |
| **How is work spread across machines?** | Choose a routing or partition key. A key such as tenant ID preserves locality but can concentrate load from a busy tenant. More partitions can add parallelism at the cost of more coordination. |

**Backlog example.** If arrivals are 1,000 messages/s and workers complete 800/s for 60 seconds, the backlog grows by `(1,000 − 800) × 60 = 12,000` messages. If arrivals then drop to 500/s, the same workers clear it at `800 − 500 = 300` messages/s. Draining those 12,000 messages takes 40 seconds. These numbers assume an initially empty queue, stable rates within each interval, and no retries. A queue absorbs a burst as storage and delay. Sustained arrivals above completion capacity require more capacity, less intake, or reduced work per message.

### Conceptual Messaging API

These operation names describe the responsibilities of a messaging interface. Each platform exposes them through its own client protocol or API. The producer sends the [order 481 message envelope](#worked-design-refund-review-for-order-481) as the payload.

| Operation | Example inputs | What the result means |
| --- | --- | --- |
| **CreateTopic** | Name `support-events`, partition count, replication factor, retention | The topic is ready for publication once creation succeeds. Invalid settings or a conflicting name need error handling. |
| **DeclareQueue / Bind** | Queue `refund-review`, exchange `support.commands`, routing key `refund.review.create` | The binding gives matching commands a route to the queue. Queue settings and routing rules are separate choices. |
| **Publish** | Topic or exchange, partition or routing key, message envelope | The result confirms what the platform and chosen settings promise, such as a successful append or route. The worker reports its outcome separately. |
| **Receive** | Queue or subscription, maximum message count, wait time where supported | A pull-style interface returns deliveries with handles for acknowledgment, or an empty batch. In a push-style interface, the worker subscribes and receives deliveries as capacity permits. |
| **Acknowledge** | Delivery handle for `CreateRefundReview` | Finish this delivery after durably creating or finding the case. Rejection, retry, and requeue behavior depend on the broker. |
| **Fetch** | Kafka topic, partition, starting offset, size or wait limits | Read a batch of retained records. A consumer group assigns partitions and uses committed progress on restart. |
| **CommitOffset** | Kafka group, topic, partition, next offset | Save the group's restart position. After finishing offset `42` and the preceding required work, commit `43`. Other groups keep their own positions. |

For a publish timeout, the sender may be unsure whether the broker accepted the message. Retry with the same review request ID so the worker can recognize the same business operation. On the read side, RabbitMQ acknowledgments track individual deliveries, while Kafka offsets track where a group will resume in a partition. [RabbitMQ confirms and acknowledgments](https://www.rabbitmq.com/docs/confirms) · [Kafka consumer positions](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

## Delivery, Ordering, and Recovery

| Guarantee | What the consumer may observe | Design response |
| --- | --- | --- |
| **At-most-once** | No delivery or one delivery within the stated scope. | Use when missing an update is acceptable or another path can reconcile it. |
| **At-least-once** | One or more deliveries under the configured retention and recovery assumptions. | Make the business action safe to repeat and acknowledge after committing it. |
| **Exactly-once within a defined scope** | The system records one committed result within a specified processing boundary. An attempt can still run again. | Name the source, processing state, and destination covered by the guarantee. Protect side effects outside that boundary separately. |

**QoS trade-off.** A live progress display can use at-most-once delivery when the next update can replace a missed one. The refund-review request for order 481 needs at-least-once delivery and a stable request ID so retries can finish the work without opening a second case. Waiting for durable confirmation can add publish latency, and retries can add time before the work completes.

For order 481, a worker can save a case and crash before acknowledging the command. A second worker sees the same `reviewRequestId` and finds the existing case. A unique constraint on that ID, checked as part of the case write, also protects against concurrent workers. If the destination is external, use its idempotency mechanism where available and reconcile uncertain outcomes. Database uniqueness alone protects the local case write.

**Ordering belongs to a scope.** Choose a partition key or message group when related events must stay in order, such as the status changes of one order. Delivery order and completion order can differ when workers run in parallel or retry. If the application needs to detect an older update, include an entity version or sequence and validate it at the destination. For a concrete distinction, SQS standard queues allow duplicates and occasional reordering, while FIFO ordering applies within a message group. [Amazon SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html) · [Amazon SQS FIFO queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html)

- **Transient failure.** Retry with a bounded attempt limit and increasing delays with jitter so workers avoid hammering a recovering dependency.
- **Poison message.** A message that repeatedly fails, for example because its schema is unusable, can be moved to a **dead-letter queue (DLQ)** under the configured policy. Keep the original ID, failure reason, and enough context to investigate.
- **Redrive.** Once the cause is fixed, reintroduce selected failed work at a controlled rate. Preserve operation identity so already-completed work remains safe to reprocess.
- **Replay.** Reread retained history to rebuild state or test a new consumer. Replaying a dashboard projection and replaying an email sender have different consequences. Bound retention, choose replay positions deliberately, and suppress or deduplicate side effects.

## Worked Design: Refund Review for Order 481

![Order 481 messaging architecture. The assistant checks live status, the app accepts a refund-review request and queues it through an outbox, and a worker opens the case. A topic shares the case-opened event with notification and reporting subscribers. Authorized staff decide whether to approve the refund separately.](assets/refund-review-messaging-architecture.svg)

After the live status check, the shopper asks the assistant to hand the issue to support. The app saves the review request and a **transactional outbox** record in one local database transaction. The outbox is a table of messages to publish. The app can now say **“Review request received”** and return a tracking ID, even if the broker is temporarily unavailable. [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

**Accept and track the review.** In this illustrative API, the caller sends `POST /api/v1/orders/481/refund-reviews`. After the request and outbox transaction commits, the store returns `202 Accepted` with `Location: /api/v1/orders/481/refund-reviews/req-481-1`. The caller can later `GET` that URL to check the status. It can show `pending` while the review is waiting to open, then show that the case has opened once that outcome is available. Refund approval is a later business step. The status endpoint checks the caller's access to the review. [HTTP 202](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted) · [Asynchronous request–reply](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply)

```mermaid
sequenceDiagram
    participant C as Caller
    participant A as Store app
    participant D as App database
    participant R as Outbox relay
    participant Q as Review queue
    participant W as Review worker
    C->>A: Request refund review
    A->>D: Commit request and outbox row
    D-->>A: Commit succeeds
    A-->>C: 202 Accepted with status URL
    R->>D: Read unpublished row
    R->>Q: Publish command
    Q-->>R: Confirm publication
    opt Relay restarts before marking row sent
        R->>Q: Republish with same request ID
    end
    Q->>W: Deliver command
    Note over W: Create or find the case by request ID
    W->>Q: Acknowledge after commit
```

The relay records publication progress after confirmation. If it crashes between those steps, the command can be published again. The worker creates or finds the same case for `req-481-1`. When creating it, the support service can record `RefundReviewOpened` in its own outbox in the same transaction. That event goes to the notification and reporting subscriptions. A case being opened means **review can start**. Staff approval and refund execution are later business steps.

An illustrative command envelope:

```json
{
  "messageId": "msg-701",
  "type": "CreateRefundReview",
  "schemaVersion": 1,
  "timestamp": "2026-11-06T10:00:00Z",
  "correlationId": "flow-481-1",
  "payload": {
    "orderId": "481",
    "reviewRequestId": "req-481-1"
  }
}
```

**Serialization** turns the producer’s in-memory command into bytes it can send. Here the relay encodes the `CreateRefundReview` envelope as UTF-8 JSON. **Deserialization** turns those bytes back into a command the worker can use. The worker parses the JSON, verifies that it supports schema version 1, and checks that the command has all required fields before opening the case.

**Choose a format and a compatibility policy.** JSON is readable text and can be validated against an agreed schema. Protobuf uses numbered fields in its binary encoding, so preserve field numbers and reserve those you remove. An Avro decoder uses the writer's schema for the encoded data and applies schema resolution when the reader expects a different schema. For any format, test that the producer and consumer versions that can overlap during a rollout can exchange messages successfully. [Protobuf schema evolution](https://protobuf.dev/programming-guides/proto3/#updating) · [Avro schema resolution](https://avro.apache.org/docs/1.12.0/specification/#schema-resolution)

The `messageId` identifies the envelope, the `correlationId` follows the work across services, and the `reviewRequestId` identifies the business operation across retries. A new event such as `RefundReviewOpened` has its own message ID and can carry the same correlation and review-request IDs. Validate schemas and keep only the information each consumer needs.

In a broker-based request–reply design, the requester can provide a reply destination and match the worker's reply using a correlation ID. The HTTP status lookup above uses the review request ID to find the work. [RabbitMQ request–reply](https://www.rabbitmq.com/tutorials/tutorial-six-ruby) · [Interaction choice guide](API-Design-Microservices-Security-and-Observability.md#choose-an-interaction-style)

| Failure | What happens in this design |
| --- | --- |
| **Relay publishes twice** | The review request retains the same identity. Repeated deliveries lead to one case. |
| **Worker commits and then crashes** | The queue can redeliver. The next worker finds the existing case and acknowledges after checking durable state. |
| **Message cannot be read or processed** | It is inspected in the DLQ after the retry policy is exhausted. The review stays unresolved until repaired or handled through support. |
| **Reporting falls behind** | The case can still be opened and the notification path can continue. Reporting tracks its own lag and catches up within retention or rebuilds from an appropriate source. |

> **The outbox protects the transition from a database commit to publication. Idempotent processing protects the business result when a message returns.**

## Kafka, Kinesis, and Platform Selection

### Kafka on Kubernetes: One Order, Three Messaging Concepts

When a shopper places order **#101**, the **Order Service** publishes `OrderCreated` to Kafka’s `orders` topic. **Payment** starts its payment workflow, **Inventory** handles stock, and **Notification** sends an order-received update. Each service runs in its own pod in this example. A pod runs one or more containers. [Kubernetes Pods](https://kubernetes.io/docs/concepts/workloads/pods/)

In the diagram, the **Kubernetes cluster** runs both the app pods and the Kafka broker pods. The **Kafka cluster** is the group of brokers working together to serve Kafka topics. The app pods can also connect to a Kafka cluster hosted outside their Kubernetes cluster. [Kafka introduction](https://kafka.apache.org/43/getting-started/introduction/)

![A Kubernetes cluster containing an Order Service producer pod, a Kafka cluster with three broker pods, and Payment, Inventory, and Notification consumer pods. The Order Service publishes OrderCreated for order 101 to the orders topic.](assets/kafka-kubernetes-order-flow.svg)

The arrows show the direction the event travels. The **consumer pods** are app pods running the Payment, Inventory, and Notification services. Their application code uses a Kafka consumer client to fetch and process records. For example, the Payment code reads `OrderCreated` and starts the payment workflow.

> **Pod** describes where the code runs. **Consumer** describes its role in Kafka.

![Three views of the same Kafka orders topic. Payment, Inventory, and Notification use separate consumer groups. Within Payment, three pods share partitions P0, P1, and P2. P0 retains orders 101, 104, 107, and 110 at offsets 0 through 3.](assets/kafka-order-topic-three-views.svg)

- **Pub/Sub across groups.** Payment, Inventory, and Notification each use a distinct group ID. Each group can read the same `OrderCreated` record for #101 and track its own progress.
- **Queue-like work sharing within a group.** Kubernetes scales Payment to three pods. In this ordinary consumer group, Kafka assigns P0 to Pod 1, P1 to Pod 2, and P2 to Pod 3. Each partition has one assigned consumer at a time in that group, and assignments can change as pods come and go.
- **Retained log per partition.** After Payment Pod 1 processes order #101 at offset 0 in P0, it can commit offset 1 as the Payment group’s next position in P0. Any group can replay the record at offset 0 while Kafka still retains it. [Kafka consumer groups and offsets](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

| Part | Responsibility |
| --- | --- |
| **Container image** | Packages the service and its dependencies. A container runs from the image inside a pod. |
| **Kubernetes** | Runs and replaces pods and manages the configured replica count. |
| **Microservice** | Executes the business logic, such as starting a payment workflow. |
| **Kafka** | Stores event records, gives each consumer group its own progress, and assigns partitions to members of an ordinary group. |

The **Orders database** answers “What’s the current status of order #101?” Kafka carries the `OrderCreated` event so other services can react and replay it while retained. Inventory can save a stock reservation and its outbox entry in one database transaction, then a relay publishes `InventoryReserved`. [Transactional outbox example](#worked-design-refund-review-for-order-481)

> **Kubernetes runs and scales the pods. Microservices do the business work. Kafka lets them share events, divide processing, and replay retained history.**

For broker storage, replicas, and more detail on assignments, see [Kafka: Partitions, Replicas, and Consumer Groups](#kafka-partitions-replicas-and-consumer-groups).

To see the application code that sends and reads `OrderCreated` for order #101, try the [Python Kafka walkthrough](#kafka-with-python-create-produce-and-consume).

### Kafka: Partitions, Replicas, and Consumer Groups

For the short example of how Kafka combines these patterns, see [Queues, Pub/Sub, Streams, and Where Kafka Fits](#queues-pubsub-streams-and-where-kafka-fits).

Kafka brokers store records in named **topics**, each divided into **partitions**. A partition is an ordered log with its own **offsets**, the positions readers use to track progress. A partition leader handles writes, while follower replicas fetch its records. A broker can lead some partitions and replicate others. [What Can a Message Carry?](#what-can-a-message-carry)

In this example, the producer keys support events by order ID. P0 and P1 are two partitions of `support-events`. The producer routes an event to one partition. Each consumer group keeps its own progress for both partitions.

```mermaid
flowchart TB
    K["KRaft controllers: cluster metadata"]
    P["Producer: key by order ID"]
    subgraph B1["Broker 1"]
        L0["P0 leader"]
        F1["P1 replica"]
    end
    subgraph B2["Broker 2"]
        L1["P1 leader"]
        F0["P0 replica"]
    end
    P -->|Chosen partition| L0
    P -->|Chosen partition| L1
    K -.-> B1
    K -.-> B2
    L0 -->|Copy records| F0
    L1 -->|Copy records| F1
    L0 --> N["Notification group"]
    L1 --> N
    L0 --> R["Reporting group"]
    L1 --> R
```

> The arrows show records flowing to consumers. Consumers initiate the fetch.

- **Partition order.** With a stable partition mapping, events for the same order can use the same partition. Partitions have separate orders. Changing the number of partitions can change key placement, so plan the transition if per-key order matters.
- **Worker assignment.** With ordinary Kafka consumer groups, each partition is assigned to one group member at a time. Adding members beyond the partition count leaves some idle. A **rebalance** changes assignments when membership or subscriptions change. Another group can read the same records independently.
- **Offsets and recovery.** If a worker has finished offset `42` and all earlier required work in that partition, it can commit `43` as its next position. If the worker saves an external result but dies before committing that position, a replacement can process `42` again. Committing past unfinished work can skip that work after recovery.
- **Retention and replay.** A consumer commit records progress. Kafka keeps records according to topic retention or compaction. A new group can read available history from a chosen position. For reconstruction, check what the topic still retains and whether its retention policy preserves the events you need.
- **Metadata and replication.** KRaft controllers coordinate cluster metadata, while brokers replicate partition data. Kafka 4.0 removed ZooKeeper mode. An older deployment diagram may show ZooKeeper as the metadata coordination service.

[Kafka introduction](https://kafka.apache.org/43/getting-started/introduction/) · [Kafka consumer positions](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html) · [Kafka KRaft](https://kafka.apache.org/43/operations/kraft/) · [Kafka 4.0 upgrade guide](https://kafka.apache.org/40/getting-started/upgrade/)

**Exactly-once boundary.** A Kafka consume-transform-produce workflow can use transactions to commit output records and input offsets together, with downstream readers using read-committed isolation. Kafka Streams can also include managed state updates within its processing guarantee when configured appropriately. A write to an unrelated database or a call to a payment API requires its own coordination or idempotency mechanism. [Kafka delivery semantics](https://kafka.apache.org/43/design/design/) · [Kafka Streams concepts](https://kafka.apache.org/43/streams/core-concepts/)

#### Kafka Record Anatomy and Partition Routing

Follow the `OrderCreated` event for order #101 from the [Kubernetes example](#kafka-on-kubernetes-one-order-three-messaging-concepts).

| What the producer supplies | Example |
| --- | --- |
| **Topic** | `orders`, the destination. |
| **Key** | The integer `101`, the order ID used for partition routing. |
| **Value** | The serialized event payload, such as `{"type":"OrderCreated","orderId":101}`. |
| **Headers** | Optional metadata, such as `correlation-id: order-101-flow` for tracing. |

With the default Java producer settings and no explicit partition, the producer hashes the **serialized key** to choose a partition. With three partitions and Java’s integer serializer, key `101` routes to **P0**. For records without a key or explicit partition, the default producer uses **sticky batching**, keeping records on the same partition for a batch before switching. [Kafka ProducerRecord](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/producer/ProducerRecord.html) · [Kafka producer configuration](https://kafka.apache.org/43/configuration/producer-configs/)

Kafka assigns the **offset** when it appends the record. Here the event lands at **P0, offset 0**. An offset is a position within one partition. Another partition in `orders` can also have an offset 0. [Kafka consumer offsets](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

#### How Kafka Stores and Fetches Records

**Throughput** measures how much data moves per second. **End-to-end latency** measures how long one record takes to travel from producer to consumer. Batching can improve throughput by spreading request overhead across more records. The first record in a batch can wait while the producer collects more.

1. **Send a batch.** The producer groups records going to the same partition and can compress them together. One request carries several records. Waiting to fill a batch can add delay.
2. **Append to a segment.** The partition leader appends the batch to the active **log segment's** data file. A partition's log is stored as a series of these segments. Kafka rolls to a new one as needed. With delete-based retention, it can remove eligible old segments as units.
3. **Find an offset.** Suppose P0 has segments starting at offsets `0` and `40`. To fetch `42`, Kafka selects the segment starting at `40`, uses its **sparse offset index** to jump to a nearby file position, and scans forward. A sparse index stores selected positions, so it can stay small.
4. **Fetch a batch.** The operating system's **page cache** can serve recently used log data from RAM. On a supported path, Kafka can use `sendfile` to transfer log bytes to the socket with fewer copies through application memory. That path depends on how traffic is served, including whether TLS is used. If too little data is available for a fetch, the broker can wait briefly before replying. This **long poll** reduces repeated empty requests.

Sequential appends and batched reads let the broker move blocks of a partition log together. For a fetch, the operating system reads from storage if the data is missing from its page cache. The two paths below show what happens once the bytes are in the cache.

```mermaid
flowchart LR
    subgraph BUFFERED["Buffered fetch"]
        direction TB
        B_CACHE["OS page cache"] --> B_APP["Broker application buffer"]
        B_APP --> B_SOCKET["Kernel socket"]
        B_SOCKET --> B_CONSUMER["Network to consumer"]
    end
    subgraph SENDFILE["Fetch with sendfile"]
        direction TB
        S_CACHE["OS page cache"] -->|sendfile| S_SOCKET["Kernel socket"]
        S_SOCKET --> S_CONSUMER["Network to consumer"]
    end
    BUFFERED ~~~ SENDFILE
```

On a supported fetch path, `sendfile` avoids copying log bytes into the broker’s application buffer before sending them. Kafka’s TLS path uses application memory to encrypt the bytes. The time it takes to acknowledge a write still depends on the replication and durability settings. Compare throughput and latency under the same message sizes, hardware, and durability requirements. [Kafka design](https://kafka.apache.org/43/design/design/) · [Kafka log implementation](https://kafka.apache.org/43/implementation/log/)

#### Kafka Acknowledgments and Consumer Lag

**When can a publish succeed?** The **in-sync replica set (ISR)** includes the leader and followers that are keeping up within Kafka's rules. With `acks=all`, a successful write waits for the full current ISR. The `min.insync.replicas` setting specifies how small that set can be for such a write to succeed.

Suppose P0 has three configured replicas and uses `acks=all` with `min.insync.replicas=2`. Assume the leader is reachable and the ISR stays the same for each write in the table.

| Replicas currently in sync | What happens when the producer writes |
| --- | --- |
| **3**, including the leader | The leader waits for all three to have the record. |
| **2**, including the leader | The write can succeed once both have the record. The third replica has dropped out of the ISR. |
| **1**, the leader | A write with `acks=all` cannot succeed with this ISR size. |

The partition's **high watermark** marks the replication boundary that limits what consumers can read. Transactional visibility can impose an additional limit. A producer acknowledgment describes the configured write outcome. The consumer records its own progress after doing its work. [Kafka topic settings](https://kafka.apache.org/43/configuration/topic-configs/) · [Kafka producer settings](https://kafka.apache.org/43/configuration/producer-configs/) · [Kafka consumer positions and isolation](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

**What happens when reporting goes offline?** After handling offset `42`, the reporting group commits `43` as its next position in P0. With the worker down, the log end advances to `48`, the next position after the newest record. The difference is `48 − 43 = 5` offsets. With consecutive, visible records, those are records `43` through `47`. The group resumes at `43` if that history is still available. Gaps, for example after compaction, can make the offset distance differ from the number of records to process. [Kafka consumer offsets](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

#### Designing and Operating a Kafka Deployment

Use the `orders` topic to follow the decisions from cluster planning to day-to-day operations. Order publishes `OrderCreated`, and Payment, Inventory, and Notification each handle their part of the workflow. [Order #101 on Kubernetes](#kafka-on-kubernetes-one-order-three-messaging-concepts)

1. **Plan the cluster.** Estimate peak event volume, record size, and read traffic from all three groups. Size broker storage and network capacity for normal traffic, replication, and catch-up after an outage. Place partition replicas on brokers across the failure boundaries you need to tolerate, such as availability zones. Size and place the KRaft controllers so a majority can remain available during those failures. [Kafka operations](https://kafka.apache.org/43/operations/basic-kafka-operations/) · [KRaft](https://kafka.apache.org/43/operations/kraft/)
2. **Design and manage the topic.** Key events by order ID to keep events for one order in the same partition under a stable partitioning scheme. Choose the partition count for throughput and consumer parallelism, the replication factor for the failure requirement, and retention for the replay window. If Payment needs to recover from a two-day outage, allow time and space for both the outage and catch-up. Revisit retention when recovery needs change. Before deleting an old topic, verify that producers and consumers have moved off it and preserve any history still needed. [Kafka topic settings](https://kafka.apache.org/43/configuration/topic-configs/)
3. **Connect the services.** Agree on the event format and grant each service the access it needs. The Order producer publishes `OrderCreated`. Payment, Inventory, and Notification use separate consumer groups. Each commits its offsets after processing and handles repeated records safely. [Python Kafka walkthrough](#kafka-with-python-create-produce-and-consume) · [Delivery and recovery](#delivery-ordering-and-recovery)
4. **Observe and tune.** Track lag by group and partition, replication health, disk space and I/O, and network throughput. If Payment falls behind while broker metrics look healthy, check its processing time and partition assignments. If brokers reach disk or network capacity during peaks or replay, measure the effect of batching or compression and assess whether more capacity is needed. [Kafka monitoring](https://kafka.apache.org/43/operations/monitoring/)

> **Size for peaks and recovery. Keep enough history to catch up. Measure where the slowdown occurs before tuning.**

### Kafka vs. RabbitMQ for Order 481

Compare a **RabbitMQ work queue** and a **Kafka retained topic** using one refund review.

| Design question | RabbitMQ work queue | Kafka retained topic |
| --- | --- | --- |
| **What do we send?** | Route `CreateRefundReview` through an exchange to a review queue. One worker handles a delivery and opens or finds the case. | Publish `RefundReviewOpened` to `support-events`. Notification and reporting groups can each read the event. |
| **What does completion mean?** | The worker acknowledges the command once the case is durable. A successful acknowledgment lets the queue remove that message. | Each group commits its position after processing. The record remains available according to the topic's retention policy. |
| **What if processing fails?** | A worker can receive the command again. A configured dead-letter exchange can route eligible failures to a bound dead-letter queue. | The group can resume from its committed position. The application or its framework decides how to retry or divert a poison record. |
| **What order can we rely on?** | Queue delivery is normally FIFO. Priorities, redelivery, and concurrent workers can affect the order observed or the order in which work completes. | Records have an order within each partition. Keying by order ID can keep changes for one order together. |
| **What happens when reporting needs history?** | A normal work queue is a backlog of jobs. RabbitMQ Streams is a separate option for retaining and replaying records. | A reporting group can start from an earlier retained position to rebuild its view. |

Use a queue when the primary requirement is **getting a job done**. Evaluate a retained topic when independent teams need **the same event history**. A system can use both: the review worker opens the case from a queue, then publishes the resulting fact for independent consumers. [RabbitMQ queues](https://www.rabbitmq.com/docs/queues) · [RabbitMQ dead-letter exchanges](https://www.rabbitmq.com/docs/dlx) · [RabbitMQ Streams](https://www.rabbitmq.com/docs/streams) · [Kafka design](https://kafka.apache.org/43/design/design/)

### Choose a Platform by Requirement

| Requirement | Candidate to evaluate | What to check |
| --- | --- | --- |
| **A managed AWS work backlog** | **Amazon SQS.** Workers receive review requests and delete them after success. | Standard versus FIFO delivery, visibility timeout, retry policy, and safe handling of repeated work. [Amazon SQS standard queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/standard-queues.html) |
| **Fan-out with separate buffered workloads on AWS** | **Amazon SNS plus SQS.** Publish one event to a topic with separate queues for notifications and reporting. | Subscription filters, queue access, delivery retries, and downstream queue capacity. [SNS fan-out to SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html) |
| **Route messages to workers or multiple queues** | **RabbitMQ.** Exchanges route messages to bound queues, including competing-worker and fan-out patterns. | Exchange and queue behavior, publisher confirms, acknowledgments, and recovery for the chosen deployment. [RabbitMQ exchanges](https://www.rabbitmq.com/docs/exchanges) · [RabbitMQ queues](https://www.rabbitmq.com/docs/queues) |
| **Independent managed subscriptions** | **Google Cloud Pub/Sub.** Each subscription has an independent delivery path, and workers can share a subscription. | Push or pull, acknowledgment deadlines, ordering or replay settings, and supported guarantee scope. [Google Cloud Pub/Sub subscriptions](https://docs.cloud.google.com/pubsub/docs/subscription-overview) |
| **Retained history with independent readers** | **Apache Kafka.** Consumer groups can process or replay partitioned event history, such as website clicks feeding analytics. | Partition keys, retention, consumer lag, replication, recovery, and operating effort. [Kafka use cases](https://kafka.apache.org/43/getting-started/uses/) |
| **Managed AWS stream ingestion and replay** | **Amazon Kinesis Data Streams.** Producers send records using partition keys, and consumer applications read from shards. | Shard capacity, retention, reader throughput, and hot keys. [Kinesis Data Streams concepts](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html) |
| **Live notifications or an existing Redis-based stream** | **Redis Pub/Sub** for live signals. **Redis Streams** for retained entries and consumer groups. | Pub/Sub messages can be missed while disconnected. With Streams, evaluate acknowledgment, trimming, persistence, and failure behavior. [Redis Pub/Sub delivery semantics](https://redis.io/docs/latest/develop/pubsub/#delivery-semantics) · [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/) |

For a worked example of streaming on AWS, see [Amazon Kinesis and the AWS Streaming Pipeline](#amazon-kinesis-and-the-aws-streaming-pipeline).

### Amazon Kinesis and the AWS Streaming Pipeline

> **Amazon Kinesis Data Streams is a managed AWS service that collects and retains events as they arrive. Producers write events, shards hold them, and applications can read or replay them within the retention window.**

A **stream** is a named collection of records divided across **shards**. Each shard holds a sequence of records. [Kinesis Data Streams overview](https://docs.aws.amazon.com/streams/latest/dev/introduction.html) · [Kinesis concepts](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)

**Kinesis Data Streams and Apache Kafka**

| Design question | Kinesis Data Streams | Apache Kafka |
| --- | --- | --- |
| **How are records organized?** | A named **stream** is divided into **shards**. | A **topic** is divided into **partitions**. |
| **How do readers resume?** | Direct stream readers can track shard sequence positions. Consumer libraries or frameworks can checkpoint progress. | A consumer group can commit the next offset to read for each partition. |
| **Who operates the infrastructure?** | AWS operates the stream infrastructure. You choose capacity mode, partition keys, retention, and access. | Teams can operate Kafka brokers themselves or use a managed Kafka service such as Amazon MSK. |

**Where Kinesis fits.** For an AWS-based system that needs replayable event intake, Kinesis Data Streams gives the team a managed stream with a direct integration to services such as Data Firehose. If the application already depends on Kafka clients, the Kafka protocol, or Kafka ecosystem tools, Amazon MSK provides a managed Kafka option on AWS. [Kafka architecture](#kafka-partitions-replicas-and-consumer-groups) · [Firehose with a Kinesis source](https://docs.aws.amazon.com/firehose/latest/dev/writing-with-kinesis-streams.html) · [Amazon MSK overview](https://docs.aws.amazon.com/msk/latest/developerguide/what-is-msk.html)

**Typical uses**

| Use case | Example |
| --- | --- |
| **Application logs and monitoring** | Collect API logs and track rising error counts by service. |
| **IoT telemetry** | Read temperature measurements from delivery robots and flag sustained overheating. |
| **Clickstream analytics** | Count product views as shoppers browse an online store. |
| **Business-event dashboards** | Update the number of refund reviews opened in each five-minute window. |

**Worked example with order #481**

![The Support Service publishes RefundReviewOpened for order 481 to the support-events Kinesis data stream. Partition key 481 routes the event to a shard. Managed Flink reads the stream to update a five-minute dashboard count. Data Firehose reads it independently and buffers raw events for delivery to Amazon S3.](assets/kinesis-support-event-flow.svg)

1. **Ingest.** At 10:01 UTC, the Support Service publishes `RefundReviewOpened` for order #481 to the `support-events` data stream. Kinesis uses partition key `481` to route the record to a shard. [Kinesis partition keys](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)
2. **Process.** Amazon Managed Service for Apache Flink reads the event from the stream. The Flink application adds it to the 10:00–10:05 UTC review count and writes the updated count to the dashboard’s read store. [Flink streaming sources](https://docs.aws.amazon.com/managed-flink/latest/java/how-sources.html) · [Flink sinks](https://docs.aws.amazon.com/managed-flink/latest/java/how-sinks.html)
3. **Deliver.** Amazon Data Firehose reads the same stream independently, buffers the raw events, and delivers them to [Amazon S3](Databases-and-Storage.md#object-storage-and-amazon-s3) for later analysis. [Firehose delivery](https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html)

> **Data Streams retains events. Flink processes them. Firehose delivers them.**

**Design details**

- **Ordering and replay.** Record order is scoped to a shard. A reader can start at an earlier position while those records are still retained. In the dashboard example, the event’s 10:01 timestamp determines its window. The shard position helps the reader resume. [Kinesis ordering and sequence numbers](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)
- **Capacity and hot keys.** In **on-demand** mode, AWS adjusts stream capacity as usage changes. In **provisioned** mode, you choose the shard count. If every review uses the same partition key such as `refund`, writes concentrate on one shard and can be throttled in either mode. Using order IDs can spread traffic when many different orders are active. [Kinesis capacity and shard concepts](https://docs.aws.amazon.com/streams/latest/dev/key-concepts.html)
- **Where processing runs.** [Kafka Streams](#kafka-streams) runs inside a Java application and reads Kafka records. Amazon Managed Service for Apache Flink runs Flink applications as a managed service and can use Kinesis Data Streams as a source. [Managed Service for Apache Flink](https://docs.aws.amazon.com/managed-flink/latest/java/what-is.html) · [Flink streaming sources](https://docs.aws.amazon.com/managed-flink/latest/java/how-sources.html)

**Names in older material.** AWS renamed **Kinesis Data Firehose** to **Amazon Data Firehose**. The legacy **Kinesis Data Analytics for SQL** service was discontinued in January 2026. AWS recommends Amazon Managed Service for Apache Flink for stream processing, including SQL workloads. [AWS rename announcement](https://aws.amazon.com/about-aws/whats-new/2024/02/amazon-data-firehose-formerly-kinesis-data-firehose/) · [AWS discontinuation guidance](https://docs.aws.amazon.com/kinesisanalytics/latest/dev/discontinuation.html)

### Kafka and RabbitMQ Command Walkthroughs

Run the two **CLI walkthroughs** in **Bash** against their respective isolated lab brokers. Both use fictional order 481 and assume the brokers and CLI tools are already available, the sample destinations and groups are new, and other clients are idle on those destinations. Use fresh lab names for a repeat run. The Python walkthrough uses order #101 and has its own setup below.

#### Kafka: Publish and Read a Retained Event

From the **Kafka 4.3** distribution directory, assume a single lab broker at `localhost:9092` with consumer groups working. Create a two-partition topic. The single replica is sufficient to show routing and reads on one broker. [Kafka quick start](https://kafka.apache.org/43/getting-started/quickstart/) · [Kafka topic configuration](https://kafka.apache.org/43/configuration/topic-configs/)

```bash
bin/kafka-topics.sh --bootstrap-server localhost:9092 --create \
  --topic support-events-lab --partitions 2 --replication-factor 1 \
  --config min.insync.replicas=1
```

Publish the event that a refund-review case has opened. The text before `|` is the partition key, so the record is keyed by order ID `481`. The text after `|` is its value. [Kafka console producer options](https://github.com/apache/kafka/blob/4.3.0/tools/src/main/java/org/apache/kafka/tools/ConsoleProducer.java) · [Kafka line reader](https://github.com/apache/kafka/blob/4.3.0/tools/src/main/java/org/apache/kafka/tools/LineMessageReader.java)

```bash
printf '%s\n' '481|{"messageId":"msg-702","type":"RefundReviewOpened","schemaVersion":1,"timestamp":"2026-11-06T10:01:00Z","correlationId":"flow-481-1","payload":{"orderId":"481","reviewRequestId":"req-481-1"}}' | \
  bin/kafka-console-producer.sh --bootstrap-server localhost:9092 --topic support-events-lab \
    --command-property acks=all --reader-property parse.key=true --reader-property 'key.separator=|'
```

Read one event with each of two fresh groups. Both should print key `481` and the `RefundReviewOpened` payload. The console commands display the record. A consumer that writes a result to a database should commit its offset after the write succeeds. [Kafka console consumer options](https://github.com/apache/kafka/blob/4.3.0/tools/src/main/java/org/apache/kafka/tools/consumer/ConsoleConsumerOptions.java) · [Kafka offset commits](https://kafka.apache.org/43/javadoc/org/apache/kafka/clients/consumer/KafkaConsumer.html)

```bash
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic support-events-lab \
  --group reporting-lab --from-beginning --max-messages 1 --timeout-ms 10000 \
  --formatter-property print.key=true

bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic support-events-lab \
  --group notifications-lab --from-beginning --max-messages 1 --timeout-ms 10000 \
  --formatter-property print.key=true
```

#### Kafka with Python: Create, Produce, and Consume

Python services use a Kafka client to publish and process records. Kafka brokers run independently and store those records in topic partitions. Kubernetes can run the application pods and, in a self-managed deployment, the broker pods. Kafka 4.0 and later use [KRaft to coordinate cluster metadata](#kafka-partitions-replicas-and-consumer-groups).

```mermaid
sequenceDiagram
    participant Order as Order Service (Python producer)
    participant Kafka as Kafka cluster
    participant Payment as Payment Service (Python consumer)
    Order->>Kafka: Publish OrderCreated
    Payment->>Kafka: Poll for records
    Kafka-->>Payment: Return OrderCreated
```

Order publishes to a topic partition. Payment fetches the stored record by polling Kafka.

| Task | Where it happens |
| --- | --- |
| **Deploy Kafka** | Use infrastructure tools such as Docker, Kubernetes, or Terraform, depending on the deployment. |
| **Create and configure topics** | Python `AdminClient` sends administrative requests to the brokers with the required permissions. |
| **Publish records** | Python `Producer` sends a key and value to a topic. |
| **Consume and track progress** | Python `Consumer` polls for records and can commit the group’s offsets. |
| **Encode and decode data** | Producers and consumers agree on a format such as JSON, Avro, or Protobuf. |
| **Monitor and tune** | Track broker and application metrics with tools such as Prometheus and Grafana. Tune broker and client settings for the workload. |

**Lab setup.** Use an existing isolated Kafka broker at `localhost:9092` with consumer groups working and permission to create, write, and read the lab topic. Install the client with `python -m pip install confluent-kafka`. Copy the three Python blocks in order into `kafka_python_lab.py`, then run `python kafka_python_lab.py` with the same interpreter. Use fresh values for `TOPIC` and `GROUP` on each run. [Confluent Python client guide](https://docs.confluent.io/kafka-clients/python/current/overview.html)

**1. Create the topic.** Give `orders-python-lab` three partitions and one replica per partition for the single-broker lab. Wait for Kafka to confirm topic creation before publishing. [Confluent AdminClient API](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html#adminclient)

```python
import json
import time

from confluent_kafka import Consumer, KafkaException, Producer
from confluent_kafka.admin import AdminClient, NewTopic

BOOTSTRAP = "localhost:9092"
TOPIC = "orders-python-lab"
GROUP = "payment-service-python-lab"

admin = AdminClient({"bootstrap.servers": BOOTSTRAP})
topic = NewTopic(
    TOPIC,
    num_partitions=3,
    replication_factor=1,
    config={"min.insync.replicas": "1"},
)
admin.create_topics([topic], request_timeout=10)[TOPIC].result(timeout=12)
```

**2. Publish `OrderCreated`.** The key is the text `101` encoded as bytes, and the value is UTF-8 JSON. `produce()` queues the record locally. `flush()` waits for the queued send and runs its delivery callback. Check both for an unconfirmed send and for a reported delivery error. The callback shows the partition the client actually chose. [Confluent Producer API](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html#producer)

```python
delivery_errors = []


def report_delivery(error, message):
    if error is not None:
        delivery_errors.append(error)
        return
    print(
        f"Published to {message.topic()} partition {message.partition()} "
        f"at offset {message.offset()}"
    )


producer = Producer({"bootstrap.servers": BOOTSTRAP, "acks": "all"})
event = {"type": "OrderCreated", "orderId": 101}
producer.produce(
    TOPIC,
    key=b"101",
    value=json.dumps(event).encode("utf-8"),
    on_delivery=report_delivery,
)
if producer.flush(10):
    raise TimeoutError("Kafka delivery was still pending after 10 seconds")
if delivery_errors:
    raise KafkaException(delivery_errors[0])
```

**3. Read and commit.** Payment subscribes and polls. Printing the decoded event stands in for the payment workflow. After processing, the consumer commits the next offset for that partition and closes. `earliest` starts from the earliest retained record when the group has no valid committed offset for a partition. If processing succeeds and the consumer stops before committing, Kafka can deliver the record again. [Confluent Consumer API](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html#consumer)

```python
consumer = Consumer({
    "bootstrap.servers": BOOTSTRAP,
    "group.id": GROUP,
    "auto.offset.reset": "earliest",
    "enable.auto.commit": False,
})

try:
    consumer.subscribe([TOPIC])
    deadline = time.monotonic() + 15
    while True:
        remaining = deadline - time.monotonic()
        if remaining <= 0:
            raise TimeoutError("No Kafka record arrived within 15 seconds")

        message = consumer.poll(min(1.0, remaining))
        if message is None:
            continue
        if message.error() is not None:
            raise KafkaException(message.error())

        event = json.loads(message.value().decode("utf-8"))
        print(f"Payment received {event['type']} for order #{event['orderId']}")
        for partition in consumer.commit(message=message, asynchronous=False):
            if partition.error is not None:
                raise KafkaException(partition.error)
        break
finally:
    consumer.close()
```

On a fresh topic, the producer reports offset `0` in its selected partition. Payment prints `Payment received OrderCreated for order #101` and commits offset `1` for that partition.

> **Python runs the service logic. Kafka stores and serves records. Kubernetes runs and manages the pods.**

#### RabbitMQ: Route and Acknowledge a Review Command

Use **`rabbitmqadmin` v2** with an existing connection alias called `messaging-lab` and permission to use the lab virtual host `/`. Declare a direct exchange, a classic queue, and a binding that matches the routing key exactly. [RabbitMQ management CLI](https://www.rabbitmq.com/docs/management-cli) · [RabbitMQ direct exchanges](https://www.rabbitmq.com/docs/exchanges)

```bash
rabbitmqadmin --node messaging-lab --vhost / exchanges declare \
  --name support.commands.lab --type direct --durable true

rabbitmqadmin --node messaging-lab --vhost / queues declare \
  --name refund-review-lab --type classic --durable true

rabbitmqadmin --node messaging-lab --vhost / bindings declare \
  --source support.commands.lab --destination-type queue \
  --destination refund-review-lab --routing-key refund.review.create
```

Publish the review command to that exchange. The binding routes the message to `refund-review-lab`. [RabbitMQ management API publish operation](https://www.rabbitmq.com/docs/http-api-reference)

```bash
rabbitmqadmin --node messaging-lab --vhost / publish message \
  --exchange support.commands.lab --routing-key refund.review.create \
  --properties '{"content_type":"application/json","delivery_mode":2}' \
  --payload '{"messageId":"msg-701","type":"CreateRefundReview","schemaVersion":1,"timestamp":"2026-11-06T10:00:00Z","correlationId":"flow-481-1","payload":{"orderId":"481","reviewRequestId":"req-481-1"}}'
```

Fetch one message and requeue it. Fetch again to see the same review request, this time acknowledging it for removal. A third fetch should return no message under the lab assumptions. [RabbitMQ management API fetch and acknowledgment modes](https://www.rabbitmq.com/docs/http-api-reference) · [RabbitMQ CLI flags](https://github.com/rabbitmq/rabbitmqadmin-ng/blob/main/src/cli/mod.rs)

```bash
rabbitmqadmin --node messaging-lab --vhost / get messages \
  --queue refund-review-lab --count 1 --ack-mode ack_requeue_true

rabbitmqadmin --node messaging-lab --vhost / get messages \
  --queue refund-review-lab --count 1 --ack-mode ack_requeue_false

rabbitmqadmin --node messaging-lab --vhost / get messages \
  --queue refund-review-lab --count 1 --ack-mode ack_requeue_false
```

These management commands let you observe routing and queue behavior in a lab. In the worked system, an AMQP (Advanced Message Queuing Protocol) client receives each delivery, creates or finds the case, then acknowledges it after the database commit. [RabbitMQ consumer acknowledgments](https://www.rabbitmq.com/docs/confirms)

## Stream Processing, CQRS, and Event Sourcing

**Stream processing** continuously transforms or analyzes arriving records. For example, an application can update a dashboard, enrich events for other services, or flag unusual activity as records arrive. Retained inputs give the application a place to resume or replay. [Batch, streaming, and interactive queries](Data-Engineering-for-Solution-Architecture.md#batch-streaming-and-interactive-queries)

### Kafka Streams

> **Kafka Streams is a Java library that lets an application read Kafka events, process them as they arrive, and publish the results.** For example, a support dashboard can use it to keep a running count of refund reviews.

![Kafka Streams counts refund reviews. The support-events topic holds reviews opened at 10:01 and 10:04. The application reads, counts, and publishes. Its running count changes from one to two, and the support-review-counts topic shows two reviews for the 10:00 to 10:05 window.](assets/kafka-streams-support-topology.svg)

**Read**, **Count**, and **Publish** are the **nodes**. The arrows between them are **directed edges** that show where records flow next. Together the nodes and edges form the **topology**. Read is the **source**, Count is the **processor**, and Publish is the **sink**. These steps run in the application, for example in a Kubernetes app pod. Kafka brokers store and serve the topics. [Kafka Streams core concepts](https://kafka.apache.org/43/streams/core-concepts/)

Both reviews fall in the same five-minute window, so the running count goes from one to two. The output topic shows an example update with the count of two. A downstream consumer writes each window’s latest count to the dashboard’s read store.

Count unique reviews opened per five-minute window using the time the case opened (**event time**) and the review ID. A case opened at 10:04 belongs to `[10:00, 10:05)` even if the processor sees it at 10:06. A design that keeps that window open for late data can revise the count. Decide how long to maintain aggregation state and how to handle arrivals beyond the cutoff. A rebuild can replay into a fresh projection so the same review contributes once.

The **Streams DSL** provides ready-made operations such as `map`, `filter`, `join`, and aggregation. The **Processor API** lets you define custom steps and work directly with state stores. [Streams DSL](https://kafka.apache.org/43/streams/developer-guide/dsl-api/) · [Processor API](https://kafka.apache.org/43/streams/developer-guide/processor-api/)

**State, scaling, and recovery.** A local state store can keep the running counts and review IDs seen in each window. Kafka Streams assigns tasks built from input partitions across instances of the same application. Adding instances helps while there are tasks available to run in parallel. If an instance stops, another can take over its tasks and restore logged stores by replaying their Kafka changelogs. [Kafka Streams core concepts](https://kafka.apache.org/43/streams/core-concepts/) · [State stores and changelogs](https://kafka.apache.org/43/streams/developer-guide/processor-api/)

**Exactly-once boundary.** With `processing.guarantee=exactly_once_v2`, Kafka Streams commits input offsets, managed state updates, and Kafka output records together. A retry can rerun the processing code. Kafka transactions govern the committed results, and a downstream reader can use `read_committed` to see committed output. Database writes and external API calls need their own delivery or deduplication strategy. [Kafka Streams configuration](https://kafka.apache.org/43/streams/developer-guide/config-streams/) · [Processing guarantees](https://kafka.apache.org/43/streams/core-concepts/#processing-guarantees)

#### Streaming ETL for Banking Transactions

**Streaming ETL** continuously extracts, transforms, and loads arriving records. In this example, a bank sends transaction events from mobile banking, ATMs, and payment services to an analytics pipeline. [ETL and ELT](Data-Engineering-for-Solution-Architecture.md#etl-and-elt)

![Banking transaction pipeline. Producers or source connectors publish to raw_transactions. A Kafka Streams application validates and enriches the events, then writes processed_transactions. A sink connector or consumer loads ClickHouse for analytics. Elasticsearch for search and PostgreSQL for a read model are optional destinations.](assets/kafka-streaming-etl.svg)

1. **Extract.** A source application publishes a transaction event, or a Kafka Connect source connector collects it from an external system. The raw event lands in `raw_transactions`.
2. **Transform.** Kafka Streams validates the event, converts its amount using a reference rate, adds a customer segment and a risk score, and publishes the enriched event to `processed_transactions`.
3. **Load.** A sink connector or a consumer writes the enriched event to ClickHouse for analytics. Other consumers can feed an Elasticsearch search index or a PostgreSQL read model. Configure the load to recognize retries by the stable `transaction_id` so repeated delivery of the same event does not inflate analytics. [Kafka Connect](https://kafka.apache.org/43/kafka-connect/overview/) · [ClickHouse](Databases-and-Storage.md#clickhouse)

**Raw event in `raw_transactions`**

```json
{
  "transaction_id": "txn-1001",
  "customer_id": 101,
  "amount": 500,
  "currency": "USD"
}
```

**Enriched event in `processed_transactions`**

```json
{
  "transaction_id": "txn-1001",
  "customer_id": 101,
  "amount_usd": 500,
  "amount_azn": 850,
  "fx_rate_azn_per_usd": 1.70,
  "customer_segment": "Premium",
  "fraud_risk": 0.12
}
```

The example uses a fictional rate of **1.70 AZN per USD**, so 500 USD becomes 850 AZN. The risk score is a sample signal for downstream review.

| Approach | When it runs | When results appear | Example |
| --- | --- | --- | --- |
| **Batch ETL** | Processes a bounded set on a schedule or trigger | As the batch output is published | Daily financial report |
| **Streaming ETL** | Processes records as they arrive | Incrementally, depending on processing, backlog, and destination writes | Transaction risk signals |

| Technology | Responsibility |
| --- | --- |
| **Kafka** | Transports and retains records in topics. |
| **Kafka Connect** | Runs connectors that bring data into Kafka or send it to external systems. |
| **Kafka Streams** | Runs transformations and stateful processing inside a Java application. |
| **Debezium** | Captures database changes through change data capture (CDC). Debezium source connectors can publish those changes to Kafka through Kafka Connect. |
| **Apache Flink** | Runs stream-processing jobs and can use Kafka as an input or output. |
| **Destination databases** | Store and serve the loaded data for analytics, search, or application queries. |

Python developers can write producers and consumers with a [Python Kafka client](#kafka-with-python-create-produce-and-consume) or build stream-processing jobs with PyFlink. For a managed AWS example, see how Kinesis Data Streams, Data Firehose, and Managed Service for Apache Flink fit together in the [AWS streaming pipeline](#amazon-kinesis-and-the-aws-streaming-pipeline). [Debezium architecture](https://debezium.io/documentation/reference/stable/architecture.html) · [Apache Flink architecture](https://flink.apache.org/what-is-flink/flink-architecture/) · [PyFlink](https://nightlies.apache.org/flink/flink-docs-master/api/python/)

> **Kafka carries and retains events. Kafka Streams transforms them. Kafka Connect moves them between Kafka and external systems.**

### CQRS and Event Sourcing

| Pattern | What it changes | Example for order 481 |
| --- | --- | --- |
| **Conventional CRUD** | Create, read, update, and delete use one application model. | The support app creates a review and queries the same review table for status. |
| **Command Query Responsibility Segregation (CQRS)** | Commands and queries use separate models. The models can share a database or use separate stores. An asynchronously updated read model can lag. | The write model enforces review rules. A read model gives agents a dashboard grouped by case status. |
| **Event sourcing** | The authoritative state history is a sequence of domain events. Replay reconstructs state, optionally using snapshots. | Build case state from facts such as `RefundReviewOpened` and `RefundReviewApproved`. |

A state-based application can keep ordinary case rows and still publish events through an outbox. CQRS can use a state-based write model. An event-sourced application needs a history that can actually rebuild the state after schema changes or retention decisions. Use a separate read model when its query or scaling needs justify maintaining and recovering it. [CQRS pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) · [Event sourcing pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)

## Operations and Design Checklist

| Area | What to make explicit |
| --- | --- |
| **Contracts and ownership** | Assign owners for each topic, queue, and subscription. Version schemas, test producer and consumer compatibility, and plan rollouts that support overlapping versions. |
| **Permissions and data handling** | Grant publishers and subscribers only the access they need. Set encryption, retention, and deletion policies for messages, replicas, and dead-letter copies. Keep sensitive fields out of payloads when IDs suffice. |
| **Flow and freshness** | Track queue depth, oldest-message age, consumer lag, arrival/completion rates, and processing latency. Compare these signals with the business deadline for opening reviews. |
| **Failure and recovery** | Monitor publisher errors, retries, dead-letter volume, and replication health. Trace message and correlation IDs. Test lost acknowledgments, worker crashes, slow consumers, and controlled replay. |
| **Audit and replay** | Decide who can replay, what a replay changes, and how to reconcile recorded actions with outcomes. Rebuilding a dashboard and reissuing an external action need separate controls. |

1. Decide which work must finish before the caller gets a response.
2. Choose a queue for competing work, subscriptions for fan-out, and a retained log when readers need history.
3. Define the business key, acknowledgment boundary, ordering scope, and recovery path.
4. Size capacity for peaks and catch-up. Validate the design with failures and realistic traffic.

> **Queues distribute work. Subscriptions distribute facts. Retained logs make history available for replay.**  
> **A broker can redeliver a message. The application decides how to make the business action safe to repeat.**

## Related Notes

- [Order 481 and the system design course concepts](Understanding-System-Design.md#course-concepts-in-the-same-request)
- [Distributed transactions](Databases-and-Storage.md#distributed-transactions)
- [Kafka KRaft and consensus](Distributed-Systems-Theorems-and-Data-Structures.md#kafka-example-flp-and-kraft)
- [Cache invalidation from events](Distributed-Cache.md#event-driven-invalidation-and-versioned-keys)
- [Ingestion, change data capture, and replay](Data-Engineering-for-Solution-Architecture.md#snapshots-cdc-and-replay)
- [Messaging in distributed robotics](Distributed-Intelligence-and-Robotics-System-Design.md#pubsub-distributed-queues-and-event-driven-architectures)

## References

- [Apache Kafka: Design and delivery semantics](https://kafka.apache.org/43/design/design/) and [KRaft operations](https://kafka.apache.org/43/operations/kraft/)
- [Apache Kafka: Kafka Streams core concepts](https://kafka.apache.org/43/streams/core-concepts/)
- [RabbitMQ: Publisher confirms and consumer acknowledgments](https://www.rabbitmq.com/docs/confirms)
- [AWS: Amazon SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-visibility-timeout.html) and [Amazon SNS fan-out to SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)
- [AWS: Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)
- [Google Cloud: Pub/Sub subscription overview](https://docs.cloud.google.com/pubsub/docs/subscription-overview)
- [Microsoft: CQRS](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs) and [event sourcing](https://learn.microsoft.com/en-us/azure/architecture/patterns/event-sourcing)
