# System Design Cheat Sheet

Use this sheet to structure an interview or review a design. For each choice, name the requirement it serves, the cost it introduces and how you would verify it.

## Table of Contents

1. [How to Structure a System Design Interview](#how-to-structure-a-system-design-interview)
2. [Which Data Store Fits the Workload?](#which-data-store-fits-the-workload)
3. [Which Data Structure Fits the Question?](#which-data-structure-fits-the-question)
4. [Which System Component Solves the Problem?](#which-system-component-solves-the-problem)
5. [Which Communication Pattern Fits?](#which-communication-pattern-fits)
6. [Which Technique Addresses the Bottleneck?](#which-technique-addresses-the-bottleneck)
7. [Worked Recall with Harbor Lights](#worked-recall-with-harbor-lights)

## How to Structure a System Design Interview

1. **Clarify the problem.** Ask who uses the system, what they need to do and which scenarios are in scope.
2. **List functional requirements.** Identify the essential actions, such as starting a video or resuming it on another device.
3. **Set non-functional requirements.** Name measurable targets for latency, availability, capacity, freshness or recovery where they matter. State assumptions when numbers are missing.
4. **Sketch the APIs.** Name the main operations, their inputs, expected results and important errors or retry behavior.
5. **Estimate the load.** Calculate average and peak requests, storage growth and bandwidth. Show units and use the results to revisit earlier choices.
6. **Draw a baseline design.** Trace one request through the client, services and stores. Mark background work separately.
7. **Investigate the hardest problems.** Find where the baseline falls short. Compare feasible choices and explain their costs.
8. **Revise the architecture.** Show the new request and data paths, including a representative failure and recovery path.
9. **Check the requirements.** Walk through the original scenarios, test the numerical assumptions and say what you would measure first.

```mermaid
flowchart TD
    Scope["Clarify scope and requirements"] --> API["Sketch APIs"]
    API --> Estimate["Estimate traffic, storage and bandwidth"]
    Estimate --> Baseline["Draw and trace the baseline"]
    Baseline --> Bottlenecks["Investigate bottlenecks and trade-offs"]
    Bottlenecks --> Revise["Revise the design"]
    Revise --> Verify{"Does it meet the requirements?"}
    Verify -->|Yes| Explain["Explain the design and how to verify it"]
    Verify -->|Needs a change| API
```

Read more in the [design process](Understanding-System-Design.md#design-process) and the [worked capacity estimates](Netflix-Like-Video-Streaming-System-Design.md#capacity-estimation--scaling-calculations).

## Which Data Store Fits the Workload?

Start with the reads and writes that must work well. Name their keys, expected volume and consistency requirements before picking a database.

| Access pattern | Candidate technologies | Example and trade-off |
| --- | --- | --- |
| Update related records under transaction and integrity rules | PostgreSQL, MySQL, Oracle Database | Change an account balance and record the transfer together. Check the query plan and indexes as the workload grows. |
| Read a nested record whose fields vary by item | MongoDB, Couchbase | Fetch a product and its attributes in one read. Plan how to update embedded or duplicated data consistently. |
| Sustain keyed writes and read bounded ranges within a key | Apache Cassandra, Apache HBase | Read a device’s measurements for one day. Design keys around the queries and distribute hot writes. |
| Aggregate a few columns across many rows | Analytical column store such as ClickHouse | Count views by region over a week. Check scan cost, data freshness and update patterns. |
| Look up temporary values by key | Redis, Memcached | Cache a catalog response. Define expiry, eviction and how to rebuild on a miss. |
| Match and rank words in text | Elasticsearch or Solr, both built on Lucene | Add typo-tolerant title search. Track index freshness and rebuild from authoritative records. |
| Store and retrieve large files | Object storage such as Amazon S3 | Store video packages and images. Use a CDN to reuse copies near viewers. |
| Traverse several hops through relationships | Graph database such as Neo4j | Follow links among users, devices and accounts. Bound traversal depth and compare cost against relational joins. |
| Find items with similar embeddings | Vector index or database such as pgvector or Qdrant | Retrieve related images or documents. Measure recall, latency and filtering behavior together. |
| Ingest timestamped measurements and query time windows | Time-series store such as OpenTSDB or TimescaleDB | Aggregate CPU metrics by hour. Budget cardinality and set retention or downsampling. |
| Find entities within a radius | Spatial index such as PostGIS with GiST | Find nearby stores. Use an index to narrow candidates and check actual distance. Geohashes and quadtrees also help organize spatial data. |

**Wide-column** describes a keyed data model used by systems such as Cassandra and HBase. **Analytical columnar** describes a storage layout that lets a query scan selected columns. Compare consistency and availability using the database’s actual replication settings, read and write policies and failure conditions. [Database selection](Databases-and-Storage.md#database-selection-by-requirements) · [Wide-column and analytical columnar storage](Databases-and-Storage.md#wide-column-vs-analytical-columnar-storage) · [CAP theorem](Distributed-Systems-Theorems-and-Data-Structures.md#cap-theorem)

| Need | Option | Check |
| --- | --- | --- |
| Fast access to hot data | Keep the working set in memory or on SSD. Add a cache for repeated reads where useful. | Hit rate, memory cost and stale reads. |
| More read capacity | Add read replicas where the database supports them. | Replication lag and whether callers need to see their own writes immediately. |
| Low-cost retention of cold data | Move infrequently read objects to a lower-cost tier such as S3 Glacier Flexible Retrieval. | Restore time, minimum storage duration and retrieval cost. |

## Which Data Structure Fits the Question?

| Question | Structure | Example | Limit |
| --- | --- | --- | --- |
| Might this key exist? | [Bloom filter](examples/bloom_filter/README.md) | Skip a disk lookup when a key is definitely absent. | A positive result can be false. Confirm it before dropping a URL as a duplicate or rejecting a message. |
| How often did this item appear? | [Count-Min Sketch](examples/count_min_sketch/README.md) | Estimate views per title to identify trending candidates. | Hash collisions can inflate counts in an insert-only stream. Keep a separate way to identify candidate items. |
| How many distinct users did we see? | [HyperLogLog](examples/hyperloglog/README.md) | Estimate the number of viewers who saw a promotion. | The result is approximate. It cannot tell you which individuals were counted. |
| Which parts of the data differ? | [Merkle tree](examples/merkle_tree/README.md) | Compare replica roots, then descend through differing branches to locate ranges to repair. | Comparisons need the same partitioning and hashing rules. For integrity verification, obtain the expected root from a trusted source. |

See [replica repair and Merkle trees](Databases-and-Storage.md#replica-repair-and-merkle-trees) for the database workflow.

## Which System Component Solves the Problem?

| Need | Component | Typical workload and design check |
| --- | --- | --- |
| Spread incoming requests across healthy instances | [Load balancer](Distributed-Systems-Building-Blocks.md#load-balancers) | Send store traffic to web replicas. Use health checks and respect write-leader and read-replica roles for databases. |
| Apply a policy to traffic leaving clients | Forward proxy | Filter employee web access. Define what the proxy can see and what it logs. |
| Route requests arriving at backend services | [Reverse proxy](Distributed-Systems-Building-Blocks.md#reverse-proxy-vs-load-balancer) | Route requests by host or path and optionally terminate TLS. Define how downstream traffic is secured. |
| Bound how much traffic a caller may send | [Rate limiter](API-Design-Microservices-Security-and-Observability.md#rate-limiting-and-throttling) | Limit login attempts or API calls per account. Define the quota, burst policy and client response. |
| Stop repeated calls to an unhealthy dependency | [Circuit breaker](AI-Systems-Design.md#timeouts-circuit-breakers-and-fallbacks) | Fail quickly or return an allowed fallback while a provider is unavailable. Probe for recovery with bounded traffic. |
| Provide a common entry point for API traffic | [API gateway](API-Design-Microservices-Security-and-Observability.md#api-gateway) | Validate tokens, apply API quotas and route calls. Keep resource-specific permission checks in the responsible service. |
| Run work independently of the caller | [Message queue](Distributed-Messaging-and-Event-Driven-Architecture.md#work-queues-pubsub-and-retained-logs) | Queue orders, feed updates or video encoding jobs. Monitor backlog age and make repeated deliveries safe. |
| Serve reusable bytes near viewers | [CDN](Distributed-Systems-Building-Blocks.md#cdns-and-origin-traffic) | Serve assets and video segments at the edge. Define cache keys, access checks and a plan for misses or invalidation. |

## Which Communication Pattern Fits?

| Need | Pattern | Connection and operational considerations |
| --- | --- | --- |
| A client submits a request and gets a result | **HTTP request–response** for CRUD, forms and file transfers | Supports text and binary bodies. Connections can be reused. Set deadlines and retry only when the operation is safe to repeat. |
| The browser receives a stream of server updates | **Server-Sent Events (SSE)** for alerts, live feeds and dashboards | The browser’s `EventSource` reads a UTF-8 `text/event-stream` response and normally reconnects after interruption. A missed-event replay needs server support. The browser can send actions through separate HTTP requests. |
| Both sides send updates independently | **WebSocket** for chat, collaboration and games | A persistent connection carries text or binary messages. The app manages reconnection and restores session state or subscriptions. Budget memory and fan-out for concurrent connections. |

A simple chat can send messages with HTTP and receive updates with SSE. A market ticker can use SSE for a one-way feed or WebSocket when clients need to change subscriptions frequently on the same connection. Measure latency under the expected traffic and connection count. [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html) · [SSE standard](https://html.spec.whatwg.org/multipage/server-sent-events.html) · [WebSocket protocol](https://www.rfc-editor.org/rfc/rfc6455.html) · [HTTP connection reuse](Networking-Fundamentals-for-System-Design.md#http-connection-reuse-and-the-ai-gateway-example)

## Which Technique Addresses the Bottleneck?

| Challenge | First option to evaluate | When to escalate and what to verify |
| --- | --- | --- |
| **High write throughput** | Check transaction size, index maintenance and disk flushes. Batch where the latency budget allows. | Partition when one write node caps throughput. Check hot keys, commit latency and recovery. A write-ahead log (WAL) records changes before data pages are written so committed work can be recovered. [PostgreSQL WAL](https://www.postgresql.org/docs/current/wal-intro.html) |
| **Data consistency** | Keep related changes within one transaction boundary when possible. | For multiple owners, choose between coordinating a commit and allowing temporary divergence with reconciliation. Check invariants under timeouts, retries and concurrent writes. [Distributed transactions](Databases-and-Storage.md#distributed-transactions) |
| **Low latency** | Measure the slowest hop. Improve the query or cache a reusable result. | Move eligible reads to memory or to a nearby edge when cost and freshness allow. Measure p95 and p99 latency, including cache misses. [Cache layers](Distributed-Cache.md#cache-layers-browser-cdn-and-application) |
| **Scalability** | Scale stateless replicas behind a load balancer and identify shared dependencies. | Separate or partition the constrained workload when measurements justify it. Load-test the shared database, queues and external dependencies too. |
| **Fault tolerance** | Use timeouts and bounded retries. Replicate critical state across failure domains. | Add failover and circuit breakers appropriate to the dependency. Test recovery time, data loss and behavior when a dependency stays unhealthy. |
| **Data partitioning** | Choose a key from the access patterns. Use ranges for ordered scans or hashing for spreading point requests. | Consider consistent hashing to limit key movement as nodes change. Measure distribution, hotspot frequency and movement during rebalancing. [Partitioning and sharding](Databases-and-Storage.md#partitioning-and-sharding) · [Consistent hashing example](examples/consistent_hashing/README.md) |
| **Search performance** | Use an inverted index for keyword lookup. | Add dedicated search capacity or caching when query load warrants it. Measure relevance, lookup latency and freshness after catalog changes. |
| **Traffic bursts** | Cache repeated work and give each dependency a capacity budget. | Queue work that can wait, reject excess work when queues fill and scale if demand persists. Test how quickly the backlog drains after a spike. |
| **Distributed locking** | Try a transaction, uniqueness constraint or single owner for the protected resource. | If a distributed lease is needed, choose a coordination mechanism such as ZooKeeper or an appropriate Redis lock design. After expiration, a paused old holder can still wake up. Use fencing tokens so the resource rejects writes from older holders. Test that failure explicitly. [Redis locking trade-offs](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) |

## Worked Recall with Harbor Lights

| Requirement | Design choice | What to verify |
| --- | --- | --- |
| Many viewers request the same video segments | Store published files in S3 and serve reusable segments through the CDN. A four-second segment at 6 Mb/s is about 3 MB before overhead. | Measure playback startup, buffering, cache hits and origin traffic under peak load. [CDN design](Netflix-Like-Video-Streaming-System-Design.md#cdn) |
| Uploads must return while encoding runs in the background | Queue the encoding job so workers can process it independently. Make retries safe using the job ID. | Verify duplicate deliveries leave one result and track the age of the oldest waiting job. [Encoding workflow](Netflix-Like-Video-Streaming-System-Design.md#video-encoding-and-transcoding) |
| A viewer can resume on another device | Commit a durable checkpoint per profile and playable. Order updates by session epoch and then client sequence. | Check the five-second p95 freshness target and verify that delayed updates from the TV cannot overwrite newer phone progress. [Cross-device resume](Netflix-Like-Video-Streaming-System-Design.md#cross-device-resume) |

