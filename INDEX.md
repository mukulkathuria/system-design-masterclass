# 🏗️ System Design Masterclass — From Zero to Hero

> Written by a Senior Engineer with 20+ years of experience. Every topic explained in plain English with real-world examples, architecture diagrams, case studies, and interview Q&A. If you can read this, you can ace any system design interview.

---

## 📖 How to Use This Guide

- **Complete Beginner?** Start at Part 1 and go in order.
- **Know the basics?** Jump to Part 3 (Scalability) or Part 4 (Design Patterns).
- **Interview prep?** Go straight to Part 5 (Case Studies) after Part 3.
- **Senior Engineer?** Part 6 (Advanced Topics) has the deep-dives.

Each chapter follows this format:
1. 🔍 **Plain English explanation** — no jargon to start
2. 📐 **Diagrams** — ASCII art architecture diagrams
3. 🌍 **Real-world examples** — how Netflix, Instagram, Uber actually do it
4. ⚡ **Pros & Cons** — honest trade-offs
5. 🔧 **Limitations & How to Fix Them** — things textbooks skip
6. 🤖 **Agent Q&A** — two engineers debate the topic, going deep
7. 🎯 **Interview Questions** — 10 questions you WILL be asked

---

## 📚 Table of Contents

---

### PART 1 — FOUNDATIONS
*Start here if you've never done system design before*

| # | Chapter | What You'll Learn |
|---|---------|-------------------|
| 1 | [What is System Design?](./part1-foundations/01-what-is-system-design.md) | Why system design matters, vocabulary, mental models |
| 2 | [How the Internet Works](./part1-foundations/02-how-internet-works.md) | DNS, TCP/IP, HTTP/HTTPS, packets, routing |
| 3 | [Client-Server Architecture](./part1-foundations/03-client-server-architecture.md) | Clients, servers, the request-response cycle |
| 4 | [APIs — REST, GraphQL & gRPC](./part1-foundations/04-apis-rest-graphql-grpc.md) | How services talk to each other |

---

### PART 2 — CORE BUILDING BLOCKS
*The lego bricks of every system*

| # | Chapter | What You'll Learn |
|---|---------|-------------------|
| 5 | [Databases — SQL vs NoSQL](./part2-core-building-blocks/05-databases-sql-vs-nosql.md) | When to use which, trade-offs, real examples |
| 6 | [Caching — The Speed Secret](./part2-core-building-blocks/06-caching.md) | Redis, Memcached, cache strategies, cache invalidation |
| 7 | [Load Balancers](./part2-core-building-blocks/07-load-balancers.md) | Round robin, consistent hashing, L4 vs L7 |
| 8 | [Message Queues & Streaming](./part2-core-building-blocks/08-message-queues.md) | Kafka, RabbitMQ, async systems, event streaming |
| 9 | [CDN — Content Delivery Networks](./part2-core-building-blocks/09-cdn.md) | How Netflix serves video globally |
| 10 | [Proxies — Forward & Reverse](./part2-core-building-blocks/10-proxies.md) | Nginx, API Gateways, what sits between client and server |

---

### PART 3 — SCALABILITY & DISTRIBUTED SYSTEMS
*How to go from 100 to 100 million users*

| # | Chapter | What You'll Learn |
|---|---------|-------------------|
| 11 | [Vertical vs Horizontal Scaling](./part3-scalability/11-scaling.md) | Scale up vs scale out, limits of each |
| 12 | [Database Sharding](./part3-scalability/12-database-sharding.md) | Splitting data, hotspots, resharding nightmares |
| 13 | [Database Replication](./part3-scalability/13-database-replication.md) | Master-slave, multi-master, read replicas |
| 14 | [CAP Theorem](./part3-scalability/14-cap-theorem.md) | The most misunderstood theorem in distributed systems |
| 15 | [ACID vs BASE](./part3-scalability/15-acid-vs-base.md) | Consistency trade-offs explained simply |
| 16 | [Consistent Hashing](./part3-scalability/16-consistent-hashing.md) | How DynamoDB and Cassandra distribute data |
| 17 | [Distributed Systems Fundamentals](./part3-scalability/17-distributed-systems.md) | Consensus, leader election, Raft, Paxos |

---

### PART 4 — DESIGN PATTERNS & MICROSERVICES
*The patterns that power modern systems*

| # | Chapter | What You'll Learn |
|---|---------|-------------------|
| 18 | [Monolith vs Microservices](./part4-design-patterns/18-monolith-vs-microservices.md) | When to choose what, migration strategies |
| 19 | [API Gateway](./part4-design-patterns/19-api-gateway.md) | The front door to your microservices |
| 20 | [Circuit Breaker Pattern](./part4-design-patterns/20-circuit-breaker.md) | How to stop cascade failures |
| 21 | [Rate Limiting & Throttling](./part4-design-patterns/21-rate-limiting.md) | Protecting your system from being overwhelmed |
| 22 | [Event Sourcing & CQRS](./part4-design-patterns/22-event-sourcing-cqrs.md) | Separating reads from writes, audit trails |
| 23 | [Saga Pattern](./part4-design-patterns/23-saga-pattern.md) | Distributed transactions without 2PC |
| 24 | [Service Mesh](./part4-design-patterns/24-service-mesh.md) | Istio, Envoy, mTLS, observability for free |

---

### PART 5 — REAL-WORLD CASE STUDIES
*Tear apart how the biggest systems in the world actually work*

| # | Chapter | What You'll Design |
|---|---------|-------------------|
| 25 | [Design Instagram](./part5-case-studies/25-design-instagram.md) | Photo upload, feed generation, stories at 2B users |
| 26 | [Design Netflix](./part5-case-studies/26-design-netflix.md) | Video streaming, CDN, recommendation engine |
| 27 | [Design WhatsApp](./part5-case-studies/27-design-whatsapp.md) | Real-time messaging, end-to-end encryption, 100B msgs/day |
| 28 | [Design Twitter/X](./part5-case-studies/28-design-twitter.md) | Tweets, feed fanout, trending topics |
| 29 | [Design Uber](./part5-case-studies/29-design-uber.md) | Geo-spatial matching, surge pricing, real-time tracking |
| 30 | [Design YouTube](./part5-case-studies/30-design-youtube.md) | Video ingestion, transcoding, global delivery |
| 31 | [Design Google Search](./part5-case-studies/31-design-google-search.md) | Web crawling, inverted index, PageRank |
| 32 | [Design a URL Shortener](./part5-case-studies/32-design-url-shortener.md) | Hashing, redirects, analytics — the classic interview question |

---

### PART 6 — ADVANCED TOPICS
*For senior engineers and the truly curious*

| # | Chapter | What You'll Learn |
|---|---------|-------------------|
| 33 | [Search Systems & Elasticsearch](./part6-advanced-topics/33-search-systems.md) | Inverted indexes, ranking, full-text search at scale |
| 34 | [Distributed Caching Deep Dive](./part6-advanced-topics/34-distributed-caching.md) | Redis Cluster, Memcached, cache coherence |
| 35 | [Bloom Filters & Probabilistic DS](./part6-advanced-topics/35-bloom-filters.md) | Space-efficient data structures with trade-offs |
| 36 | [Time Series Databases](./part6-advanced-topics/36-time-series-databases.md) | InfluxDB, Prometheus, metrics at scale |
| 37 | [Observability — Logs, Metrics, Traces](./part6-advanced-topics/37-observability.md) | How to know when your system is broken |
| 38 | [Security in System Design](./part6-advanced-topics/38-security.md) | Auth, JWT, OAuth2, API security, DDoS protection |
| 39 | [Storage Systems Deep Dive](./part6-advanced-topics/39-storage-systems.md) | Object/Block/File storage, S3 internals, HDFS |
| 40 | [Consensus Algorithms — Raft & Paxos](./part6-advanced-topics/40-consensus-algorithms.md) | How distributed systems agree on anything |

---

## 🧠 Key Concepts Quick Reference

### The "10 Questions to Ask in Any Interview"
1. **Who are the users?** (consumers, businesses, internal)
2. **What's the scale?** (users, requests/sec, data size)
3. **What are the read/write patterns?** (read-heavy? write-heavy?)
4. **What's the latency requirement?** (real-time? eventual?)
5. **What's the consistency requirement?** (strong? eventual?)
6. **Do we need global distribution?**
7. **What are the peak traffic patterns?**
8. **What's the budget/cost constraint?**
9. **What are the reliability requirements?** (99.9%? 99.999%?)
10. **What are the security/compliance requirements?**

### Powers of 10 — Memorize These
```
1 millisecond    = 1ms    (L1 cache: 0.5ns, RAM: 100ns, SSD: 100μs, Network: 1-10ms)
1 KB             = 1,000 bytes
1 MB             = 1,000,000 bytes
1 GB             = 1,000,000,000 bytes
1 TB             = 1,000,000,000,000 bytes
1 million/day    = ~12 requests/second
1 billion/day    = ~12,000 requests/second
```

### The Golden Rules
- **Cache aggressively** — most reads should never hit the database
- **Async everything** that doesn't need to be synchronous
- **Design for failure** — every component will fail eventually
- **Start simple** — a monolith is fine for 10,000 users
- **Measure before optimizing** — don't guess, profile

---

## 📊 Comparison Tables

### Database Quick Selector
| Use Case | Best Choice | Why |
|----------|-------------|-----|
| User profiles, orders | PostgreSQL/MySQL | Structured, ACID, JOINs |
| Session data, caching | Redis | In-memory, O(1) lookups |
| Social graph, recommendations | Neo4j | Graph traversal is native |
| Product catalog, CMS | MongoDB | Flexible schema |
| IoT, metrics, monitoring | InfluxDB/TimescaleDB | Time series optimized |
| Logs, full-text search | Elasticsearch | Inverted index |
| High-write, geo-distributed | Cassandra | Masterless, partition tolerant |
| Shopping cart (high-write) | DynamoDB | Predictable latency, auto-scale |

### Scaling Cheat Sheet
| Users | Architecture |
|-------|-------------|
| 1–1K | Single server, SQLite or MySQL |
| 1K–100K | Add caching (Redis), read replicas, CDN |
| 100K–1M | Load balancer, multiple app servers, start sharding |
| 1M–10M | Microservices, message queues, dedicated DB clusters |
| 10M+ | Global distribution, consistent hashing, purpose-built services |

---

*Start with [Chapter 1: What is System Design?](./part1-foundations/01-what-is-system-design.md)*
