# System Design

This repository documents my self-study journey in system design. It contains notes, examples, exercises, and key takeaways focused on building scalable, reliable, and high-performance software systems.

## Study Notes

### Foundations

- [Understanding System Design](Understanding-System-Design.md) — start here for the design process, architecture levels, and worked examples.
- [System Design Cheat Sheet](System-Design-Cheat-Sheet.md) — review the interview workflow and look up choices by workload or bottleneck.
- [Architecture Roles and Technical Leadership](Architecture-Roles-and-Technical-Leadership.md) — see who shapes the design, leads technical execution, and supports delivery.
- [Solution Architecture Document (SAD)](Solution-Architecture-Document.md) — document an end-to-end solution, justify decisions, review architecture views and support IT procurement.
- [Networking Fundamentals for System Design](Networking-Fundamentals-for-System-Design.md)
- [Distributed System Attributes](Distributed-System-Attributes.md)
- [API Design, Microservices, Security, and Observability](API-Design-Microservices-Security-and-Observability.md)
- [Identity and Access Management in System Design](Identity-and-Access-Management.md)

### Distributed Systems

- [Distributed Systems Building Blocks](Distributed-Systems-Building-Blocks.md)
- [Distributed Systems Theorems and Data Structures](Distributed-Systems-Theorems-and-Data-Structures.md)
- [Distributed Messaging and Event-Driven Architecture](Distributed-Messaging-and-Event-Driven-Architecture.md)

### Data and Storage

- [Databases and Storage](Databases-and-Storage.md)
- [Distributed Cache](Distributed-Cache.md)
- [Data Engineering for Solution Architecture](Data-Engineering-for-Solution-Architecture.md)
- [Overall Data Architecture Implementation Plan](Overall-Data-Architecture-Implementation-Plan.md) — practice SQL and Python with synthetic banking data, one module at a time or as an integrated Docker Compose lab.

### AI and Robotics

- [AI Systems Design](AI-Systems-Design.md)
- [ML Systems Design](ML-Systems-Design.md)
- [LLM Inference and Serving](LLM-Inference-and-Serving.md)
- [Agentic Systems Design](Agentic-Systems-Design.md)
- [Distributed Intelligence and Robotics System Design](Distributed-Intelligence-and-Robotics-System-Design.md)

### Worked System Designs

- [Netflix-Like Video Streaming System Design](Netflix-Like-Video-Streaming-System-Design.md)

## Runnable Examples

Each C++17 example links to its own guide with build and run instructions.

- [Byzantine Agreement](examples/bft/README.md)
- [Paxos](examples/paxos/README.md)
- [Raft](examples/raft/README.md)
- [Bloom Filter](examples/bloom_filter/README.md)
- [Consistent Hashing](examples/consistent_hashing/README.md)
- [Count-Min Sketch](examples/count_min_sketch/README.md)
- [HyperLogLog](examples/hyperloglog/README.md)
- [Merkle Tree](examples/merkle_tree/README.md)

## Books

- [System Design Guide for Software Professionals](https://learning.oreilly.com/library/view/system-design-guide/9781805124993/) — Dhirendra Sinha and Tejas Chopra
- [System Design: A Guide to Building Scalable, Reliable, and High-Performance Systems](https://bpbonline.com/products/system-design) — Amardeep Vishwakarma
- [System Design for the LLM Era](https://www.oreilly.com/library/view/system-design-for/9781807789930/) - Sampriti Mitra

## Topics Learned

- Functional and non-functional requirements, capacity planning, and design trade-offs
- High-level architecture, low-level design, data flow, APIs, algorithms, and data structures
- Scalability, performance, latency, availability, consistency, and cost optimization
- Database modeling, indexing, replication, partitioning, sharding, and distributed consensus
- Load balancing, caching, CDNs, traffic routing, and auto-scaling
- Microservices, asynchronous messaging, event-driven systems, and resilience patterns
- Security, fault tolerance, observability, incident response, and production operations
- End-to-end design of real-time, high-throughput, and distributed applications

> This repository is for personal learning and reference.
