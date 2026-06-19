# Part 10 — SRE and Reliability
# Chapter 51: High Availability and Fault Tolerance

> "Everything fails, all the time." — Werner Vogels, CTO of Amazon

This chapter explains how to build systems that stay up even when parts of them break. We will go from basic definitions through real-world architecture patterns, failure mode analysis, proven fault tolerance patterns, health monitoring, and the discipline of chaos engineering. Every concept is explained in plain English first, then backed by diagrams and specifics.

---

## 1. Availability Fundamentals

### What Is Availability?

Availability is the percentage of time a system is operational and actively serving requests. If you send a request right now, what is the probability that you get a useful response back? That probability — measured over a long time window — is availability.

Think of a 24-hour convenience store. A store that is open 24/7/365 has 100% availability. A store that closes for two weeks every year for renovation has roughly 96% availability. A store that is randomly closed for an hour every week has about 99.3% availability.

In software systems, "closed" means users get errors, timeouts, or no response at all. We track this with a simple formula:

```
Availability (%) = (Total Time - Downtime) / Total Time x 100
```

### The "Nines" of Availability

The industry shorthand for availability targets uses the number of nines in the percentage. Here is what each level means in real downtime per year:

| Availability | Downtime per Year | Downtime per Month | Common Name          |
|--------------|-------------------|--------------------|----------------------|
| 99%          | 3.65 days         | 7.3 hours          | Two nines            |
| 99.9%        | 8.76 hours        | 43.8 minutes       | Three nines          |
| 99.95%       | 4.38 hours        | 21.9 minutes       | Three and a half     |
| 99.99%       | 52.56 minutes     | 4.38 minutes       | Four nines           |
| 99.999%      | 5.26 minutes      | 26.3 seconds       | Five nines           |
| 99.9999%     | 31.5 seconds      | 2.6 seconds        | Six nines            |

**Reading the table:** 99% sounds impressive until you realize it means your system can be completely broken for 3.65 days every year. For a bank's payment system or a hospital's patient records system, that is catastrophic. 99.9% (three nines) is the baseline most production systems target. Four nines (99.99%) is what companies like Stripe or AWS target for core services. Five nines is what telephone networks historically targeted — and achieving it is extremely expensive.

**Why is five nines so hard?** To have only 5.26 minutes of downtime per year, every deployment, every maintenance window, every hardware swap must happen with zero user impact. You cannot take anything offline without a live replacement ready. Every failover must complete in seconds. The engineering investment to achieve this is enormous — redundant everything, automated failover, 24/7 on-call rotations, and constant testing.

### Planned vs Unplanned Downtime

Not all downtime is equal. Planned downtime is scheduled maintenance — you choose when to take the system offline, you warn users, and you can minimize impact by doing it at 3am on a Tuesday. Unplanned downtime is when something breaks unexpectedly — a disk fails, a bug crashes the server, a network link goes down.

Good availability engineering focuses on:
1. Eliminating planned downtime entirely (deploy without taking anything offline)
2. Reducing the frequency and duration of unplanned downtime (redundancy, fast recovery)

A system that requires four hours of maintenance every month will never reach 99.9% even if it never has an unplanned failure. This is why modern deployment practices (blue-green deployments, rolling updates, canary releases) are essential for high availability — they let you ship new code without any downtime at all.

### Availability Is Not the Same as Reliability

This distinction confuses many engineers. Here is a clear way to think about it:

- **Reliability** means the system does what it is supposed to do consistently
- **Availability** means the system responds to requests

A system can be highly available but completely unreliable. Imagine a calculator app that is always running (100% availability) but returns random wrong answers (0% reliability). It is up, but it is useless.

A system can be reliable when it works but have poor availability because it crashes often. A batch processing job that always produces correct output but fails to start 30% of the time is reliable in behavior but not available.

**In practice:** you want both. You want the system to be up (available) AND correct (reliable). SRE teams track both separately.

### SLA, SLO, and SLI — Who Cares About Which?

These three acronyms describe a hierarchy of commitments and measurements:

**SLI — Service Level Indicator**
An SLI is a specific measurement of system behavior. It is a raw number. Examples:
- The percentage of HTTP requests that return a 2xx response in the last five minutes
- The 99th percentile latency of API calls
- The number of successful payment transactions per minute

SLIs are what your monitoring system actually measures. Engineers and on-call responders look at SLIs.

**SLO — Service Level Objective**
An SLO is a target for an SLI. It is an internal goal your team commits to. Examples:
- 99.9% of HTTP requests must succeed (measured over a rolling 30-day window)
- The 99th percentile latency must be below 200ms
- Payment success rate must be above 99.95%

SLOs are what engineering teams are held to internally. If you breach an SLO, the team investigates. Product managers and engineering leadership care about SLOs.

**SLA — Service Level Agreement**
An SLA is a contract between your company and your customers. It specifies what availability you promise and what happens if you fail to deliver it (usually financial credits or refunds). Examples:
- AWS EC2 promises 99.99% availability — if they miss it, you get service credits
- Your enterprise software vendor promises to fix P1 bugs within 4 hours

SLAs are legal documents. Sales teams, legal teams, and customers care about SLAs. SLAs are usually looser than SLOs — you set your internal target (SLO) higher than your customer commitment (SLA) so you have a buffer before you have to pay penalties.

**The hierarchy:**
```
SLA (customer contract, looser)
  ^
  |
SLO (internal target, tighter)
  ^
  |
SLI (actual measurement)
```

### Composite Availability: When Services Depend on Each Other

When service A needs to call service B and service C to handle a request, the availability of A is constrained by the availability of all three.

**If they are in series (A needs B AND C):**

```
Request --> [Service A] --> [Service B]
                        --> [Service C]
```

Composite availability = Availability(A) x Availability(B) x Availability(C)

Example: A = 99.9%, B = 99.9%, C = 99.9%
Composite = 0.999 x 0.999 x 0.999 = 0.997 = **99.7%**

This is the critical insight: **adding dependencies lowers your overall availability**. Three services each with three nines combine to give you only 99.7% — barely better than two nines. This is why microservices architectures require very careful reliability engineering.

**If they are in parallel (A needs B OR C):**

When you have redundant components that can each independently serve the request, the formula reverses — availability goes UP:

Composite availability = 1 - (1 - Availability(B)) x (1 - Availability(C))

Example: B = 99%, C = 99%
Composite = 1 - (0.01 x 0.01) = 1 - 0.0001 = **99.99%**

This is the mathematical reason why redundancy works. Two 99%-available servers in parallel give you 99.99% availability.

---

## 2. Redundancy

Redundancy means having more than one of something so that if one fails, another takes over. It is the single most effective tool for improving availability.

### Active-Active: Both Instances Serve Traffic Simultaneously

In an active-active setup, multiple instances of a service all handle live traffic at the same time. A load balancer distributes requests across all of them.

```
                    +---------------+
                    |               |
   Users ---------->| Load Balancer |
                    |               |
                    +-------+-------+
                            |
               +------------+------------+
               |            |            |
               v            v            v
         +----------+ +----------+ +----------+
         | Server A | | Server B | | Server C |
         | (ACTIVE) | | (ACTIVE) | | (ACTIVE) |
         +----------+ +----------+ +----------+
               |            |            |
               +------------+------------+
                            |
                    +-------v-------+
                    |  Shared DB    |
                    +---------------+
```

**What happens when Server B fails:** The load balancer detects the failure (via health checks) and stops sending traffic to Server B. Servers A and C absorb the extra load. From the user's perspective, nothing visible happens — maybe a single request fails if it was in flight when Server B died, but the next request goes to A or C.

**The challenge:** state synchronization. If Server A handles step 1 of a user's checkout flow and Server B handles step 2, Server B needs to know what happened in step 1. This requires either a shared database (all servers read/write the same DB), sticky sessions (the load balancer always sends the same user to the same server), or a distributed cache.

| Pros | Cons |
|------|------|
| True zero-downtime failover | Complex state synchronization |
| All capacity is utilized (no idle servers) | Requires careful session handling |
| Can handle more total traffic | Split-brain risk if servers diverge |
| Scales horizontally by adding more nodes | Load balancer becomes a single point of failure (needs its own redundancy) |

### Active-Passive (Hot Standby): One Active, One Ready

In hot standby, one server actively handles all traffic while a second server runs idle, synchronized with the active server, ready to take over at any moment.

```
                    +---------------+
   Users ---------->| Load Balancer |
                    +-------+-------+
                            | (all traffic)
                            |
                    +-------v-------+
                    |  Server A     |
                    |  (ACTIVE)     |
                    +-------+-------+
                            | (replication)
                    +-------v-------+
                    |  Server B     |
                    |  (PASSIVE)    | <--- Idle, synchronized
                    |  Hot Standby  |
                    +---------------+

  When Server A fails:
  +---------------+
  | Load Balancer |---> detects failure
  +-------+-------+
          | (traffic switched, ~5-30 seconds)
  +-------v-------+
  |  Server B     |
  |  (NOW ACTIVE) |
  +---------------+
```

**The failover process:** When Server A fails, the load balancer (or a monitoring system) detects the failure and promotes Server B to active. This promotion takes seconds — typically 5 to 30 seconds depending on the health check interval and how quickly Server B can begin accepting connections. During those seconds, users experience errors or delays.

| Pros | Cons |
|------|------|
| Simpler than active-active | Failover takes seconds (brief outage) |
| No split-brain risk | Passive server is idle capacity (wasteful cost) |
| Well-understood failover model | The standby might have replication lag |
| Works for stateful systems | Promotion is not always automatic |

### Active-Passive (Cold Standby): Standby Starts Up When Needed

Cold standby is the cheapest version. The standby server is completely off (or running something else) until the active server fails. When failure is detected, the standby boots up and takes over.

```
  Normal state:
  +-------------+         +--------------+
  |  Server A   |         |  Server B    |
  |  (ACTIVE)   |         |  (OFF/Cold)  |
  +-------------+         +--------------+

  After failure:
  +-------------+         +--------------+
  |  Server A   |         |  Server B    |
  |  (FAILED) X |         |  BOOTING UP  | <-- 2-10 minutes
  +-------------+         +--------------+
```

Cold standby failover takes minutes — the server has to boot its OS, load the application, connect to databases, and warm up caches before it can serve traffic. This is acceptable for non-critical internal systems or disaster recovery scenarios where a few minutes of downtime is tolerable.

| Pros | Cons |
|------|------|
| Very cheap (standby costs nothing when off) | Failover takes minutes |
| Simple to manage | Risk that standby server itself has problems |
| Good for disaster recovery with loose SLAs | Manual intervention often required |

### Geographic Redundancy: Multi-Region, Multi-Datacenter

Geographic redundancy protects against catastrophic failures that take down an entire datacenter or region — power grid failure, natural disaster, fiber cut, or regional network outage.

```
                        +---------------+
                        |  Global DNS / |
         Users -------->|  Anycast CDN  |
                        +-------+-------+
                                |
                +---------------+---------------+
                |               |               |
         +------+------+ +------+------+ +------+------+
         |   US-EAST   | |   EU-WEST   | |  AP-SOUTH   |
         |  Datacenter | |  Datacenter | |  Datacenter |
         |             | |             | |             |
         | +---------+ | | +---------+ | | +---------+ |
         | | App     | | | | App     | | | | App     | |
         | | Servers | | | | Servers | | | | Servers | |
         | +----+----+ | | +----+----+ | | +----+----+ |
         |      |      | |      |      | |      |      |
         | +----v----+ | | +----v----+ | | +----v----+ |
         | | DB      |<+-+->DB      |<+-+->DB      | |
         | |(Primary)| | | |(Replica)| | | |(Replica)| |
         | +---------+ | | +---------+ | | +---------+ |
         +-------------+ +-------------+ +-------------+
                                |
                    cross-region replication
```

Geographic redundancy also improves latency — users in Europe get served from the EU datacenter instead of from the US. This is why major global services (Google, Netflix, Cloudflare) operate dozens of datacenters worldwide.

### Data Redundancy

Data is often the hardest thing to replace if lost. Data redundancy strategies include:

**RAID (Redundant Array of Independent Disks):** Multiple physical disks work together to protect against disk failure.
- RAID 1 (mirroring): Every write goes to two disks simultaneously. If one fails, the other has a full copy. Simple but doubles the cost of storage.
- RAID 5 (striping with parity): Data is split across three or more disks, and parity information is distributed. One disk can fail without data loss, and the system can rebuild from parity. Better storage efficiency than RAID 1.
- RAID 6: Like RAID 5 but can survive two simultaneous disk failures.

**Database Replication:** The primary database server streams every write to one or more replica servers. Replicas are used for reads (to share the load) and as failover targets.

**Erasure Coding:** Used by distributed storage systems (like Amazon S3, HDFS). Data is split into chunks and mathematical codes are added so that the original data can be reconstructed even if some chunks are lost. More storage-efficient than full replication for large data sets.

---

## 3. Failure Modes and Their Mitigations

Understanding how systems fail is essential for preventing those failures. Here are the major categories:

### Hardware Failures

Physical hardware fails constantly in large data centers. Google's research showed that in a cluster of 1,800 machines:
- ~1% of hard drives fail per year (in a 10,000-drive cluster, that is 100 drive failures per year — roughly 2 per week)
- ~0.5% of DRAM fails per year
- Power supplies fail, fans fail, network cards fail

**Mitigation:** Redundant hardware at every level. RAID for disks, ECC (Error Correcting Code) RAM, redundant power supplies, redundant network interface cards (NICs), and redundant network switches.

### Network Partitions

A network partition happens when a network failure splits a distributed system into groups that cannot communicate with each other. Imagine a cluster of six servers in two racks. If the network switch connecting the racks fails, each group of three servers thinks the other three have died. This is called a "split-brain" scenario — both sides might try to become the primary, causing data conflicts.

**Mitigation:** Multiple independent network paths between nodes. Anycast routing so traffic can flow through multiple network paths. Careful distributed systems design using consensus algorithms (Raft, Paxos) that require a majority quorum before making decisions — this prevents split-brain because a minority partition cannot make progress.

### Software Bugs

Software bugs cause more outages than hardware failures in mature infrastructure. A memory leak that crashes the process after 48 hours. A race condition that deadlocks under high concurrency. A configuration value that was wrong for months but only triggered a failure when load increased.

**Mitigation:**
- Comprehensive testing (unit, integration, end-to-end)
- Gradual rollout (deploy to 1% of servers first, watch for errors, then expand)
- Feature flags (deploy code disabled, enable it for 1% of users first)
- Automatic rollback when error rates spike after a deployment
- Code review and static analysis

### Human Error

Studies consistently show that human error causes 40-70% of production outages. A developer runs the wrong SQL command in production. An operator changes a firewall rule and locks everyone out. Someone deletes a production database thinking it was a test database.

**Mitigation:**
- Automation reduces the number of manual steps that can go wrong
- Infrastructure as code (you change code and a system applies it — never manual console clicks)
- Blast radius reduction (enforce that production access requires two-person approval)
- Soft deletes and grace periods before permanent deletion
- Pre-flight checks that ask "are you sure?" with the exact names of what will be affected

### Cascading Failures

A cascading failure is when one service failing causes other services to fail, in a chain reaction that can take down an entire system. These are the most dangerous and dramatic failures in distributed systems.

**How a cascade unfolds:**

```
Normal state:
+--------+    +--------+    +--------+
|Service |    |Service |    |Service |
|   A    |--->|   B    |--->|   C    |
|(100%   |    |(100%   |    |(100%   |
| load)  |    | load)  |    | load)  |
+--------+    +--------+    +--------+

Step 1: One instance of B goes down. A retries, doubling B's load:
+--------+    +--------+    +--------+
|Service |    |Service |    |Service |
|   A    |--->|   B    |--->|   C    |
|(100%   |    |(200%   |    |(100%   |
| load)  |    | load!) |    | load)  |
+--------+    +--------+    +--------+

Step 2: B becomes slow under overload. A's threads pile up waiting:
+--------+    +--------+    +--------+
|Service |    |Service |    |Service |
|   A    |--->|   B    |--->|   C    |
|(threads|    |(very   |    |(100%   |
| full!) |    | slow)  |    | load)  |
+--------+    +--------+    +--------+

Step 3: A's thread pool exhausted. A now fails for ALL requests,
not just B-related ones. C loses its source of work:
+--------+    +--------+    +--------+
|Service |    |Service |    |Service |
|   A    |    |   B    |    |   C    |
|(FAILED)|    |(FAILED)|    |(Starved|
|        |    |        |    | /down) |
+--------+    +--------+    +--------+
       TOTAL SYSTEM OUTAGE
```

**Real-world example — The 2021 Facebook Outage:**
On October 4, 2021, Facebook, Instagram, and WhatsApp were down for approximately six hours. The root cause was a BGP (Border Gateway Protocol) configuration change that was meant to be minor. The command accidentally removed the BGP routes that told the rest of the internet how to reach Facebook's servers. All DNS lookups for Facebook failed. But this triggered a cascade: Facebook's internal tools for fixing the problem also went down (because they relied on the same network infrastructure). Engineers could not access the internal dashboards, could not remote-access the servers, and had to physically drive to the datacenter to fix it. The cascade from one misconfiguration took the entire company offline because there was no way to manage the system from outside.

---

## 4. Fault Tolerance Patterns

These are battle-tested engineering patterns for making systems survive partial failures.

### Circuit Breaker

The circuit breaker pattern is named after the electrical component in your home's breaker box. When there is an overload, the circuit breaker trips and stops the flow of electricity, protecting the rest of the system.

In software, a circuit breaker wraps calls to a downstream service. When that service starts failing consistently, the circuit breaker "opens" and stops sending requests — it immediately returns an error or fallback without even trying to call the failing service.

```
Circuit Breaker State Machine:

         All requests succeed
         for N seconds
              |
         +----v----------------------------+
         |        CLOSED                   |
         |  (normal operation,             |
         |   requests pass through)        |
         +----+----------------------------+
              |
         Failure rate exceeds
         threshold (e.g., 50%
         of last 10 calls fail)
              |
         +----v----------------------------+
         |         OPEN                    |
         |  (requests blocked,             |<---- After timeout
         |   fallback returned             |      (e.g., 30 sec):
         |   immediately)                  |      -> HALF OPEN
         +---------------------------------+
                        |
               After timeout period
               (e.g., 30 seconds)
                        |
         +--------------v------------------+
         |         HALF OPEN               |
         |  (allow ONE test request        |
         |   through)                      |
         +--------------+------------------+
                        |
              +---------+---------+
              |                   |
         Success              Failure
              |                   |
              v                   v
           CLOSED               OPEN
         (reset to           (stay open,
          normal)             retry later)
```

**Why this helps:** Without a circuit breaker, every request to Service A that depends on failed Service B would hang for 30 seconds waiting for a timeout. If A gets 1000 requests per second, all 30,000 concurrent requests pile up waiting. With a circuit breaker, once B is detected as failing, A immediately returns a fallback — no waiting, no thread starvation.

### Bulkhead

Named after the watertight compartments in a ship's hull. The Titanic was supposed to be unsinkable because it had sixteen watertight compartments — water flooding one compartment would not flood the others. (It sank because the iceberg damage was too extensive, but the design principle is sound.)

In software, a bulkhead isolates different workloads so that a failure in one does not exhaust resources needed by the others. The most common implementation is separate thread pools per downstream service:

```
Without bulkhead:
+-------------------------------------+
|          Service A                  |
|                                     |
|   Shared Thread Pool (20 threads)   |
|   +--+--+--+--+--+--+--+--+--+--+  |
|   |B |B |B |B |B |B |B |B |C |C |  |
|   +--+--+--+--+--+--+--+--+--+--+  |
|                                     |
|   If B is slow: ALL threads fill up |
|   with B calls. C calls cannot run. |
+-------------------------------------+

With bulkhead:
+-------------------------------------+
|          Service A                  |
|                                     |
|  B Thread Pool      C Thread Pool   |
|  (15 threads)       (5 threads)     |
|  +--+--+--+--+      +--+--+--+     |
|  |B |B |B |B |      |C |C |C |     |
|  +--+--+--+--+      +--+--+--+     |
|                                     |
|  If B is slow: only B's threads     |
|  fill up. C continues working.      |
+-------------------------------------+
```

Hystrix (Netflix's famous circuit breaker library, now in maintenance) popularized bulkheads. The concept applies beyond thread pools — you can also bulkhead by connection pools, rate limits, memory quotas, or separate services entirely.

### Retry with Exponential Backoff and Jitter

When a request fails due to a transient error (network hiccup, server briefly overloaded), it is worth retrying. But naive retries cause problems:

**The thundering herd problem:** If 10,000 clients all get a 503 error at time T and all immediately retry at T+1 second, the server gets 10,000 requests again at once — the exact problem that caused the 503 in the first place.

**Exponential backoff:** Wait longer between each successive retry.
- Attempt 1: immediately
- Attempt 2: wait 1 second
- Attempt 3: wait 2 seconds
- Attempt 4: wait 4 seconds
- Attempt 5: wait 8 seconds

**Jitter:** Add random delay to spread retries across time. Instead of waiting exactly 4 seconds, wait a random amount between 2 and 6 seconds.

```
Without jitter (all clients retry at the same time):
Time ----------------------------------------------------->
T=0  ############ (10,000 requests -- server overloads)
T=1  ############ (all retry at once -- still overloaded)
T=3  ############ (all retry at once -- still overloaded)

With jitter (retries spread out):
Time ----------------------------------------------------->
T=0  ############ (10,000 requests)
T=1  #### ## # ##  (retries spread out -- manageable)
T=3  ## # ## #    (more retries -- manageable)
```

Always cap your retries with a maximum wait (e.g., never wait more than 60 seconds) and a maximum retry count (e.g., give up after 5 attempts and return an error to the caller).

### Timeout

Every call to an external service must have a timeout. Without a timeout, a slow or dead service will cause your threads to hang indefinitely, eventually exhausting your thread pool.

Setting timeouts requires judgment:
- Too short: legitimate slow responses get killed (false failures)
- Too long: resource exhaustion before the timeout fires

**What to do when a timeout fires:**
- Fail fast: return an error to the caller immediately
- Return cached data: if you have a cached version of the data, return it (stale but better than nothing)
- Return a default value: return a safe default (e.g., "features disabled" instead of fetching the feature flag service)

A useful rule of thumb: your timeout should be less than the caller's timeout. If the user's browser will give up after 5 seconds, your backend should timeout its downstream call after 2 seconds, leaving time to return a clean error response.

### Fallback

A fallback is what you do when the primary approach fails. Think of it as a backup plan. Options from best to worst:

1. **Return cached data:** Slightly stale data is usually better than no data
2. **Return a default value:** A hardcoded safe default (e.g., "show the standard price" if the personalized price service is down)
3. **Degrade gracefully:** Disable the feature that requires the failing service
4. **Queue for later:** Accept the user's request and process it when the service recovers
5. **Return an error:** The last resort — tell the user something is wrong

The right fallback depends entirely on the feature. For a recommendation engine (showing "you might also like..."), showing nothing is fine. For a checkout flow, you cannot skip the payment processing step.

### Graceful Degradation

Graceful degradation means delivering a reduced but still useful experience when the full system is not available. The key principle: never fail completely when partial functionality is possible.

Examples:
- **E-commerce site during DB issues:** Show cached product catalog (read-only mode), disable the ability to place new orders
- **Social media during recommendations failure:** Show a chronological feed instead of the ranked/personalized feed
- **Banking app during fraud-check service outage:** Allow small transactions (below a threshold), block large ones until fraud check recovers
- **Video streaming during transcoding service overload:** Offer only 720p instead of 4K until capacity frees up

```
Full functionality pyramid:
        ^
       / \       <- Core: must always work
      /-----\
     / - - - \   <- Important: degrade if needed
    /-----------\
   / - - - - - \ <- Nice-to-have: first to disable
  /-------------\
  ---------------

Graceful degradation means cutting from the top of this
pyramid downward as the system comes under stress.
Never cut the core.
```

### Hedged Requests

A hedged request sends the same request to two different servers simultaneously and uses whichever response comes back first. The slower response is cancelled.

Google described this technique in their "Tail Latency" paper. In a large cluster, even if 99% of requests complete in 10ms, 1% might take 500ms (due to garbage collection, network hiccups, or disk seeks). For a page that makes 100 backend calls, the probability of at least one slow response is: 1 - 0.99^100 = 63%. Hedged requests eliminate most tail latency by having a backup request in flight.

```
Without hedging (one slow server ruins the user experience):
Client --> Server A (slow: 500ms!) --> Client (waits 500ms)

With hedging:
Client --> Server A (slow: 500ms)  --> (cancelled when B responds)
       +-> Server B (fast: 10ms)   --> Client (gets response in 10ms)
```

The cost is extra requests to your backend — typically you send the hedge request after a short delay (e.g., after 50ms if the first request has not responded, send to a second server). This means 1% of requests use double the backend resources but 99% are unaffected.

---

## 5. Health Checks and Monitoring

You cannot fix what you cannot see. Health checks and monitoring are how systems communicate their status to the infrastructure around them.

### Liveness Probe

A liveness probe answers the question: "Is this process still alive?" If the liveness probe fails, Kubernetes (or whatever orchestration system you use) kills the container and starts a new one.

A liveness probe failure means the process is completely stuck — it cannot even respond to a basic health check. Examples of conditions that warrant a liveness probe failure:
- Deadlock (threads are stuck and will never proceed)
- Infinite loop consuming all CPU
- Unrecoverable error that has put the process in an unusable state

A liveness probe is typically as simple as: respond to GET /healthz with HTTP 200. The probe does not check whether the application logic is working — just whether the process is responsive.

### Readiness Probe

A readiness probe answers: "Is this process ready to serve user traffic?" A process can be alive but not ready — for example, it has started but has not yet:
- Connected to the database
- Loaded configuration from a config service
- Warmed up its in-memory cache
- Finished initializing background workers

If a readiness probe fails, the process is NOT killed (unlike a liveness probe failure). Instead, it is removed from the load balancer's rotation — no new traffic is sent to it. When the probe passes again, the process is added back.

This is critical for deployments. When you roll out new code, each new container should be kept out of rotation until it is fully ready. Without a readiness probe, the load balancer might send traffic to a container that just started and hasn't connected to the database yet.

### Startup Probe

Some applications take a long time to start — JVM applications loading large classpaths, services that pre-warm large caches, or applications that run database migrations on startup.

A startup probe is checked during the startup period only. Once it succeeds, the liveness and readiness probes take over. This prevents Kubernetes from killing a legitimately slow-starting container that would eventually be healthy.

### Health Check Endpoint Design

A well-designed health check endpoint does more than just return 200 OK. It actually verifies that the critical dependencies are reachable:

```
GET /health/detailed
Response:
{
  "status": "healthy",
  "checks": {
    "database": {
      "status": "healthy",
      "latency_ms": 3
    },
    "cache": {
      "status": "healthy",
      "latency_ms": 1
    },
    "disk_space": {
      "status": "healthy",
      "available_gb": 42,
      "used_percent": 31
    },
    "downstream_payment_service": {
      "status": "degraded",
      "latency_ms": 287,
      "note": "elevated latency"
    }
  }
}
```

**What to check:**
- Database connectivity (can you run a simple SELECT 1?)
- Cache connectivity (Redis PING command)
- Disk space (are you running out of space for logs or data?)
- Critical downstream services
- Memory usage (some apps have memory leaks that should trigger alerts before they crash)

### Heartbeat Monitoring

A heartbeat is a periodic signal that says "I am still alive." Like a cardiac monitor in a hospital, the absence of a heartbeat is itself the alert.

A cron job sends a heartbeat to a monitoring service every 5 minutes. If the monitoring service does not receive a heartbeat for 10 minutes, it sends an alert. This catches failures where the system crashes so hard it cannot even send error messages.

### Synthetic Monitoring

Synthetic monitoring means running fake (synthetic) transactions through your system on a schedule to verify that the end-to-end flow works, from a user's perspective. This is different from checking that servers are running — it checks that the full user journey succeeds.

Examples:
- Every 60 seconds, run a script that logs into your app, searches for a product, and adds it to the cart. If any step fails or takes more than 3 seconds, alert the on-call engineer.
- Every 5 minutes, submit a payment transaction using a test credit card number. Verify the confirmation email arrives within 30 seconds.

Tools like Datadog Synthetics, New Relic Synthetics, and Pingdom provide hosted synthetic monitoring. This is often the fastest way to detect user-facing issues because it simulates exactly what a user does.

### Dead Man's Switch

Named after the safety device on trains — if the engineer lets go of the control (falls unconscious), the switch triggers a brake. In software, a dead man's switch fires an alert if you STOP receiving a signal.

This is essential for batch jobs that run on a schedule. A nightly report job should send a heartbeat when it completes successfully. If the monitoring system does not receive that heartbeat by 6am, it alerts. This catches:
- Jobs that silently fail (exit code 0 but produced wrong output)
- Jobs that never started (scheduler bug)
- Jobs that are still running when they should have finished (stuck)

Tools like Healthchecks.io, Cronitor, and PagerDuty dead man's switch provide this functionality. You configure the expected schedule, and the tool alerts if the signal does not arrive.

---

## 6. Chaos Engineering

### The Core Principle

Chaos engineering is the discipline of intentionally injecting failures into a system to discover weaknesses before they cause user-facing outages. The core insight: your system WILL experience failures. The question is whether you discover those failure modes during a controlled experiment you run on Tuesday at 10am, or during an uncontrolled outage at 3am on Black Friday.

The formal definition from the chaos engineering community: "Chaos Engineering is the discipline of experimenting on a system in order to build confidence in the system's capability to withstand turbulent conditions in production."

The word "experiment" is deliberate. Good chaos engineering follows the scientific method:
1. Form a hypothesis ("the system will continue serving requests if we kill one database replica")
2. Define the steady-state behavior (what does normal look like?)
3. Introduce the failure (kill the database replica)
4. Observe whether steady state is maintained
5. Document findings and fix weaknesses

### Netflix Simian Army

Netflix invented many of the chaos engineering practices the industry uses today. They call their chaos tools the "Simian Army" (a group of monkeys wreaking havoc on their system).

**Chaos Monkey** is the most famous. It randomly selects production EC2 instances and terminates them during business hours. Not on weekends, not at 3am — during the day when engineers are at their desks and can respond to anything that goes wrong. The philosophy: if random instance termination breaks the system, Netflix would rather know about it now than during a Super Bowl weekend when half the country is streaming.

**Chaos Gorilla** terminates an entire AWS Availability Zone. Where Chaos Monkey kills individual servers, Chaos Gorilla simulates an entire datacenter going offline. This tests whether Netflix's systems can route all traffic to remaining zones without users noticing.

**Chaos Kong** takes down an entire AWS Region. This is the most aggressive test — simulating that all of US-East-1 (or whichever region) becomes completely unavailable. This validates multi-region failover and cross-region data replication.

**Latency Monkey** does not kill things — it just makes them slow. It adds artificial latency to network calls between services. This surfaces latency-sensitive dependencies and validates that timeout configurations are correct. A system might handle complete failures well but fall apart when its dependencies are just slow.

**Conformity Monkey** checked whether instances were following Netflix's best practices (correct security groups, proper tagging, expected configuration). Instances that did not conform were killed.

**Doctor Monkey** ran health checks and removed unhealthy instances from rotation.

```
Netflix Simian Army -- Impact Scale:

Low Impact          Medium Impact       High Impact
     |                    |                  |
     v                    v                  v
+---------+         +----------+       +----------+
|Latency  |         |  Chaos   |       |  Chaos   |
|Monkey   |         |  Monkey  |       |  Gorilla |
|(adds    |         |(kills    |       |(kills AZ)|
|latency) |         |instance) |       +----+-----+
+---------+         +----------+            |
                                            v
                                       +----------+
                                       |  Chaos   |
                                       |  Kong    |
                                       |(kills    |
                                       | region)  |
                                       +----------+
```

### How to Start Chaos Engineering at Your Organization

Do NOT start by running Chaos Monkey in production. Start with this progression:

**Phase 1 — Start in staging:** Run failure injection in your staging environment first. Identify and fix weaknesses without any user impact. Document what you learn.

**Phase 2 — Define your steady state:** Before you can detect when something is wrong, you need to know what "normal" looks like. Define your SLIs and collect baseline data. "Normal" is: 99.9% success rate, p99 latency under 200ms, error rate below 0.01%.

**Phase 3 — Form a hypothesis:** Write down what you think will happen. "We believe that killing one of the three payment service instances will not increase error rates above 0.01% because the other two instances have sufficient capacity and the load balancer will route around the failure."

**Phase 4 — Monitor blast radius:** Set up dashboards and alerts before running the experiment. Know in advance at what threshold you will abort the experiment. Have a "kill switch" ready to stop the failure injection immediately.

**Phase 5 — Run small experiments in production:** Start with low-impact experiments (latency injection, terminating one instance from a large fleet). Expand scope as you build confidence.

**Phase 6 — Automate:** Once you have confidence in your system's resilience, automate the chaos experiments to run continuously. This prevents regressions where a fix in one area accidentally breaks resilience in another.

### Game Days

A Game Day is a scheduled exercise where the whole team participates in testing failure scenarios. Unlike automated chaos experiments, a Game Day involves:
- A facilitator who injects failures according to a pre-planned script
- Engineers monitoring dashboards and practicing incident response
- A post-exercise retrospective to document what was learned

Game Days simulate realistic scenarios: "What if our primary database region has a network partition at 2pm on a Monday?" They are excellent for testing not just technical systems but also human processes — the on-call runbooks, the communication channels, the escalation paths.

### Chaos Engineering Tools

**Gremlin:** A commercial platform for chaos engineering. Has a user-friendly UI for defining attacks (CPU hog, memory fill, network packet loss, process killer). Good for teams new to chaos engineering. Integrates with Kubernetes, AWS, GCP, and Azure.

**Chaos Toolkit:** An open-source command-line tool for writing chaos experiments as code. You write experiments in JSON or YAML, define the hypothesis, the action (the failure to inject), and the rollback. Good for teams who want experiments in version control alongside their application code.

**LitmusChaos:** An open-source, Kubernetes-native chaos engineering platform. Chaos experiments are defined as Kubernetes custom resources. Integrates with Kubernetes operators. Has a library of pre-built experiments (pod deletion, node drain, network partition, disk fill). Good for Kubernetes-heavy teams.

```
Chaos Engineering Maturity Model:

Level 1: Manual testing
  +-- Manually SSH into servers and kill processes
  +-- Low repeatability, high risk, no tooling

Level 2: Scheduled experiments
  +-- Use tools (Gremlin, LitmusChaos) to define experiments
  +-- Run in staging first, then production
  +-- Manual review of results

Level 3: Continuous chaos
  +-- Automated experiments run on every deployment
  +-- Alerts fire if resilience degrades
  +-- Results integrated into CI/CD pipeline

Level 4: Hypothesis-driven chaos
  +-- Engineering teams propose hypotheses and design experiments
  +-- Chaos results inform architecture decisions
  +-- Organization-wide game days
```

### How Chaos Engineering Made Netflix More Resilient

Netflix launched Chaos Monkey in 2010. The immediate result was not fewer outages — it was the discovery of dozens of previously unknown failure modes. Engineers scrambled to fix:
- Services that had no retry logic and would fail permanently when a single request failed
- Missing circuit breakers causing cascading failures
- Stateful services with no redundancy
- Load balancers that did not detect dead instances quickly enough

Over several years of continuous chaos testing, Netflix's systems became genuinely resilient. The most striking demonstration: in April 2011, Amazon's US-East-1 region had a major outage that took down Netflix's competitors. Netflix, because it had invested so heavily in multi-region resilience and had tested those failover paths with Chaos Kong, stayed online. Their chaos investment paid for itself in that one incident.

---

## AGENT DISCUSSION

The following is a conversation between Agent-A (a junior engineer who is learning) and Agent-B (a senior engineer with years of production experience). These exchanges cover the most important and often-misunderstood aspects of high availability.

---

**Q1: Agent-A:** "Why do we need both active-active and active-passive? Isn't active-active always better?"

**Agent-B:** "Not always. Active-active is better for stateless services — HTTP API servers, microservices, web frontends. But for stateful services like primary databases, active-active is extremely complex. You have to handle write conflicts: what if two clients write to the same record at the same time on different database nodes? Resolving those conflicts correctly without losing data is a hard problem. Most teams use active-passive for primary databases — one node handles all writes, replicas are read-only. The complexity cost of active-active writes often outweighs the benefit. Use active-active where it is easy (stateless services) and active-passive where it is necessary (stateful databases)."

---

**Q2: Agent-A:** "You mentioned composite availability — if three 99.9% services in series give 99.7%, how do large companies build reliable microservices architectures with hundreds of services?"

**Agent-B:** "Great question. There are a few answers. First, not every request touches all 200 services — most user journeys only touch 3 to 10 services. Second, they use asynchronous communication heavily. If Service A does not need to call Service B synchronously (in real time), B's downtime does not directly affect A. Third, they use fallbacks and graceful degradation aggressively. If the recommendation service is down, the page loads without recommendations — the core transaction still completes. Fourth, they invest heavily in making each individual service have very high availability, so even with many dependencies the compound number is acceptable. The architecture is designed so the critical path (the steps you absolutely cannot skip) is short."

---

**Q3: Agent-A:** "What is the difference between a circuit breaker and a timeout? They seem to solve the same problem."

**Agent-B:** "They are complementary, not alternatives. A timeout is about a single request — it says 'wait at most 5 seconds, then give up.' A circuit breaker is about patterns across many requests — it says 'if 50% of the last 20 requests failed, stop trying for the next 30 seconds.' Without a circuit breaker, even with timeouts, every request to a failing service burns its 5-second timeout before giving up. With 100 requests per second, you have 500 threads waiting out their timeouts simultaneously. The circuit breaker prevents all those wasted timeout waits by proactively opening and returning errors immediately. Use both: timeouts for individual request limits, circuit breakers for systemic failure detection."

---

**Q4: Agent-A:** "Why is the circuit breaker called 'half open'? That seems like a weird name."

**Agent-B:** "The metaphor comes from electrical circuit breakers. A breaker can be 'open' (circuit broken, no electricity flows) or 'closed' (circuit complete, electricity flows). Half-open means you have cautiously closed it halfway to test whether the problem is gone. In software, the half-open state means you let one single test request through. If it succeeds, you go back to closed (normal operation). If it fails, you go back to open (block everything). The naming can be confusing because 'open circuit' means requests are BLOCKED, not flowing freely. Some libraries use clearer names like 'FAILURE,' 'SUCCESS,' and 'TESTING' states. The important thing is the behavior, not the name."

---

**Q5: Agent-A:** "We have a service that calls six different databases. Should I put one bulkhead around all database calls or a separate thread pool for each database?"

**Agent-B:** "Separate thread pools for each database is better. Consider what happens with a single shared pool: if Database 4 becomes slow and fills up all 20 threads, your service cannot complete any requests, even ones that only need Database 1 or Database 2. With separate pools — say 5 threads per database — a slow Database 4 only blocks the 5 threads dedicated to it. Requests that use Database 1, 2, 3, 5, and 6 continue normally. The total thread count increases (from 20 to 30), but the isolation is worth it. Set pool sizes based on expected concurrent usage of each database, not just split evenly."

---

**Q6: Agent-A:** "I keep hearing about 'the thundering herd problem.' Can you give me a concrete example with numbers?"

**Agent-B:** "Sure. Imagine your cache (Redis) goes down for 30 seconds. During those 30 seconds, 50,000 requests come in for product data. Normally, 99% of those would hit the cache and return instantly. With the cache gone, all 50,000 requests hit your database simultaneously. Your database normally handles 1,000 queries per second, so suddenly it gets a 50x burst. It either falls over completely or becomes so slow that queries time out — which causes your application servers to retry — which makes it even worse. This is the thundering herd. Mitigations include: probabilistic early cache refresh (start refreshing a cached value before it expires, randomly, based on how close it is to expiry), request coalescing (if 1,000 requests come in for the same key at once, only send one query to the database and return the result to all 1,000 requests), and staggered expiry times (add random jitter to cache TTLs so all entries do not expire at the same moment)."

---

**Q7: Agent-A:** "What is an SLO budget and how does it work?"

**Agent-B:** "An error budget is the flip side of an SLO. If your SLO is 99.9% availability (three nines), that means 0.1% of the time can be downtime. In a 30-day month, that is 43.8 minutes of allowed downtime — your error budget. You track how much of that budget you have spent. If you spend your budget early in the month, you slow down deployments and risky changes to protect the remaining budget. If you are well within budget, you have 'permission' to move fast and take more deployment risk. The error budget creates a shared language between product teams (who want to move fast) and SRE teams (who want to protect reliability). Nobody is arguing philosophy — you are just tracking a number."

---

**Q8: Agent-A:** "How do I choose the right timeout value for a downstream API call?"

**Agent-B:** "Look at the p99 latency of that API call under normal conditions. Let us say it is 50ms for the 99th percentile. A reasonable timeout might be 500ms — ten times the p99. This gives legitimate slow requests time to complete while cutting off runaway calls before they damage your thread pool. But also consider the caller's timeout. If your user's request will timeout after 2 seconds, setting your downstream timeout to 3 seconds is pointless — the user will be gone before you even give up. Work backwards from the user-facing timeout. If the page must load in 2 seconds, and you have five sequential API calls, each call gets at most 400ms (2000ms / 5). In practice, you also need to set socket connection timeouts separately from read timeouts. Connection timeout (how long to wait for the TCP handshake) should be very short, like 100ms. Read timeout (how long to wait for data after connecting) can be longer."

---

**Q9: Agent-A:** "Our batch job runs every night and sometimes fails silently — it exits successfully but produced wrong output. How do I detect this?"

**Agent-B:** "This is exactly what a dead man's switch is for, but you need to add output validation. First, add a heartbeat: at the end of the job, if it completes successfully AND passes validation, send a ping to a monitoring service (like Healthchecks.io). Configure the monitoring service to alert if it does not receive a ping by 7am every day. Second, add validation logic inside the job: count the output rows and compare to the input rows. Check that summary statistics are within expected bounds (total revenue today should not be 10x yesterday's unless that is explainable). Write the validation results to a log that your alerting system can scan. Third, run smoke tests on the output: load the first and last record and verify they have the expected format. A job that runs quickly but produces an empty file is a failure, even if the exit code is zero."

---

**Q10: Agent-A:** "What is the difference between a liveness probe failure and a readiness probe failure? What happens to the pod in each case?"

**Agent-B:** "Liveness failure = kill and restart the container. Kubernetes assumes the container is permanently broken and cannot recover on its own. It terminates the container and starts a new one. This is for stuck processes — deadlocks, infinite loops, memory corruption. Readiness failure = remove from service but keep running. Kubernetes stops sending traffic to the container (removes it from the Service endpoints) but lets it keep running. This is for temporarily overwhelmed containers — high CPU, waiting for a database connection, cache warming. Once the readiness probe passes again, the container is added back to rotation. An important pattern: if your service is getting overwhelmed with traffic and falling behind, you can deliberately fail your readiness probe. Kubernetes will stop sending you new traffic, giving you time to drain your queue and recover. Some services use this as a self-preservation mechanism."

---

**Q11: Agent-A:** "How does Netflix's Chaos Monkey actually work technically? How does it decide which instances to kill?"

**Agent-B:** "The original Chaos Monkey was a Spinnaker (Netflix's deployment tool) plugin. It runs on a schedule, typically once per day during business hours. It fetches the list of Auto Scaling Groups (ASGs) in Netflix's AWS account. For each ASG that has opted in to chaos (they use an opt-in flag to exclude critical systems from chaos testing), it randomly selects one instance and terminates it using the AWS API. It then monitors whether the ASG replaces the terminated instance and whether the service's metrics remain healthy. The key design decisions: (1) run during business hours so engineers are awake to respond, (2) only terminate one instance at a time per ASG to limit blast radius, (3) use an opt-in/opt-out mechanism so new services are not unexpectedly targeted, (4) log every termination for audit and retrospective purposes."

---

**Q12: Agent-A:** "You mentioned the Facebook 2021 outage was caused by a BGP misconfiguration. What exactly is BGP and why did it cause such a complete outage?"

**Agent-B:** "BGP is the Border Gateway Protocol — the routing protocol that tells the entire internet how to find IP addresses. Every large company announces to the internet which IP address ranges belong to them. When Facebook's BGP configuration change accidentally withdrew these announcements, the internet forgot how to reach Facebook's servers. But what made it a complete outage rather than just a web outage was that Facebook's internal network also relied on BGP. The internal management systems — the dashboards, the remote access tools, everything engineers would use to fix the problem — also became unreachable from the outside world. The engineers' own laptops, even on the corporate network, could not reach the servers that needed fixing. The DNS system went dark because DNS servers could not be reached. Even the physical access card readers at Facebook's data centers were reported to have had issues. It took hours of physical access to the hardware to fix. The lesson: your out-of-band management access (the network path you use to fix production problems) must be completely independent from your production network."

---

**Q13: Agent-A:** "When should I add a retry and when should I NOT retry?"

**Agent-B:** "Retry on transient failures: network timeout, HTTP 503 Service Unavailable, connection refused (server is temporarily restarting). Do NOT retry: HTTP 4xx errors (400 Bad Request, 422 Unprocessable Entity) — these mean the request itself is wrong, retrying will not help. HTTP 409 Conflict — this usually means the request was already processed. Any operation that is not idempotent and you do not know if it succeeded. If you call a payment API and get a timeout, the payment might have succeeded on the server side. Retrying could charge the customer twice. For non-idempotent operations, use idempotency keys: send a unique ID with each request, so the server can detect and ignore duplicates. Stripe's API uses this pattern — every payment request includes a client-generated idempotency key, and Stripe will return the same response for duplicate requests with the same key."

---

**Q14: Agent-A:** "What is the difference between disaster recovery and high availability? I see these terms used together a lot."

**Agent-B:** "High availability is about keeping the system running during normal partial failures — a server dies, a disk fails, a process crashes. HA is measured in seconds to minutes of disruption. Disaster recovery is about restoring the system after a catastrophic event that has destroyed significant infrastructure — a data center fire, a ransomware attack that encrypts everything, a region-wide natural disaster. DR is measured in hours. The key metrics for DR are RTO and RPO. RTO (Recovery Time Objective) is how long it takes to restore service after a disaster. RPO (Recovery Point Objective) is how much data you can afford to lose — how old can your last backup be? A company with RTO=4 hours and RPO=1 hour needs to restore service within 4 hours using data no older than 1 hour. HA systems rarely need DR because they never go fully down. But you need DR planning for HA systems too, because catastrophic failures that HA cannot handle do happen."

---

**Q15: Agent-A:** "How do I know how many nines to target for my service? Is there a formula?"

**Agent-B:** "Start with business impact. What does one hour of downtime cost? For a small SaaS product with $1M ARR, one hour of downtime might cost $114 in lost revenue ($1M / 8,760 hours). The cost to engineer three nines versus four nines might be $50,000 per year in additional infrastructure and engineering time. Three nines might be fine. For a payment processor with $1B in payment volume per day, one hour costs $41M in blocked transactions. Four or five nines make economic sense. Also look at what your users actually need. Consumer apps can often tolerate a minute of downtime (users just reload the page). A real-time trading platform cannot tolerate even 50ms of latency, let alone downtime. Talk to product and business stakeholders, not just engineers. And remember: you often do not need to engineer high availability from scratch — using AWS RDS with Multi-AZ, or Cloudflare, or GCP Cloud Spanner, buys you four or five nines for the infrastructure layer out of the box."

---

**Q16: Agent-A:** "What is synthetic monitoring and how is it different from just checking if the server is up?"

**Agent-B:** "Checking if the server is up (a ping or a simple HTTP health check) tells you the process is running and responding. Synthetic monitoring tells you the user experience is working. The difference is enormous. Imagine your server is running perfectly, responding to health checks with 200 OK. But a deploy 30 minutes ago broke the database migration, so when users try to check out, they get an error. The server health check would not catch this. A synthetic monitor that runs a test checkout every minute would catch it within 60 seconds. Synthetic monitors test the full user journey from the outside: simulate a login, navigate to a product page, add to cart, and verify the cart page loads correctly. Good synthetic monitors run from multiple geographic locations (to catch region-specific network problems), track response times (to catch performance regressions), and alert on both failure and slowness."

---

**Q17: Agent-A:** "What is erasure coding and how is it different from RAID?"

**Agent-B:** "RAID uses simple redundancy — copy the data to another disk (RAID 1) or XOR parity bits across disks (RAID 5/6). Erasure coding uses more sophisticated mathematics, specifically Reed-Solomon codes (originally developed for deep space communication by NASA). Instead of storing a full copy or simple parity, you split the data into N data chunks, compute M additional 'parity' chunks, and store all N+M chunks across different drives or nodes. You can lose any M chunks and still reconstruct all the original data from the remaining N chunks. For example, with a 10+4 erasure code, you have 10 data chunks and 4 parity chunks. You can lose any 4 chunks (drives, nodes, whatever) and still reconstruct everything. The advantage over RAID: much better storage efficiency at scale. RAID 6 uses about 33% overhead. Erasure coding with 10+4 uses only 40% overhead but can survive four simultaneous failures instead of two. Amazon S3 uses erasure coding to durably store data with eleven nines of durability (99.999999999%)."

---

**Q18: Agent-A:** "How does a load balancer itself avoid being a single point of failure? It seems like if the load balancer dies, everything dies."

**Agent-B:** "Great catch — this is a real problem and real solutions exist. Option 1: Active-passive load balancers using VRRP (Virtual Router Redundancy Protocol). Two load balancers share a Virtual IP address. The active one holds the VIP. If it dies, the passive one detects the failure and takes over the VIP within seconds. Clients connecting to the VIP do not know or care which physical box is handling their connection. Option 2: DNS-based load balancing. Instead of a single VIP, you have multiple IP addresses in DNS with low TTLs. If one IP becomes unavailable, DNS stops returning it. Option 3: Anycast routing. The same IP address is announced from multiple locations. BGP routes each client to the nearest one. Cloudflare uses anycast for all its services — if one datacenter with that IP goes offline, BGP automatically routes around it. Option 4: Client-side load balancing. In microservices (using service meshes like Istio or Envoy), each service client has a list of all instances and load-balances itself, eliminating the centralized load balancer entirely for internal traffic."

---

**Q19: Agent-A:** "I heard about 'chaos engineering' and want to try it. My manager is nervous about running failure tests in production. How do I convince them?"

**Agent-B:** "First, reframe the question. The choice is not 'run chaos tests in production vs. not run them.' The choice is 'discover failure modes in a controlled experiment or discover them during an unplanned outage.' Every uncontrolled production outage is a chaos experiment that you did not plan. The chaos monkey already exists — it is called 'production.' Second, start in staging, not production. You can run chaos experiments in your staging environment first to build confidence and identify issues with zero user risk. Show your manager what you found. Third, when you do move to production, start small. Terminate one instance from a group of twenty. Add 10ms of artificial latency to one API call. These are very low-blast-radius experiments. Fourth, point to Netflix. Netflix is the most famous streaming service in the world, handling billions of requests per day. They run Chaos Monkey in production every day during business hours. Their argument: if Netflix can afford to do it, a company with one-tenth the scale probably needs it even more, because they have less engineering capacity to respond to unexpected failures."

---

**Q20: Agent-A:** "What does it actually feel like to be on-call for a high-availability system? What do I need to know going into my first on-call rotation?"

**Agent-B:** "First, know your runbooks — the step-by-step procedures for handling the most common alerts. Before your first on-call shift, read every runbook twice and ask questions about anything unclear. When an alert fires at 2am, you do not have time to figure out the process from scratch. Second, understand the blast radius of your actions before you take them. 'Should I restart the service?' depends on whether restart causes a 30-second disruption or a 10-minute warm-up period. Know these numbers cold. Third, communicate early and often. Post in the incident channel within five minutes of acknowledging an alert, even if you have nothing to say yet. 'I am looking into this' prevents escalations and shows your team you are on it. Fourth, escalate without shame. It is better to wake up a senior engineer at 2am and find out you could have handled it yourself than to spend three hours on something you cannot solve alone, while users suffer. Fifth, write a post-incident report even for small incidents. The fifteen minutes you spend writing it will save hours in the future. And finally: install the pager app with sound on loud before your rotation starts. Nothing is worse than sleeping through a P1 outage."

---

## TOP 10 INTERVIEW QUESTIONS

### Question 1: "What does 99.99% availability mean in practical terms, and how would you design a system to achieve it?"

**Answer:** 99.99% availability means the system can be down for no more than 52.56 minutes per year — roughly 4.38 minutes per month. To achieve this in practice, you must eliminate all planned downtime (deployments, maintenance) by using rolling updates, blue-green deployments, or canary releases. Every single component must be redundant — no single points of failure. Health checks must detect failures within seconds, and automated failover must complete in under a minute. The deployment pipeline must have automated rollback that triggers when error rates spike after a release. In reality, most organizations achieve this through a combination of cloud provider managed services (which themselves offer four-nines guarantees), multi-AZ deployments, and aggressive monitoring with automated remediation.

### Question 2: "Explain the circuit breaker pattern. What problem does it solve, and what are the three states?"

**Answer:** The circuit breaker pattern prevents cascading failures by detecting when a downstream service is failing and stopping all requests to it, instead of letting each request burn its timeout. Without a circuit breaker, 100 requests per second to a failing service that has a 30-second timeout would accumulate 3,000 concurrent waiting threads within 30 seconds — enough to exhaust any thread pool. The three states are: Closed (normal operation, requests flow through), Open (failure detected, all requests are immediately rejected with a fallback, no waiting), and Half-Open (after a timeout period, one test request is allowed through — if it succeeds, go back to Closed; if it fails, return to Open). The circuit breaker is the difference between a cascade that takes down one service and a cascade that takes down the entire application.

### Question 3: "How do you calculate composite availability when services depend on each other?"

**Answer:** For services in series (A requires B AND C to all work), you multiply the availability percentages: Composite = A% x B% x C%. Three services each at 99.9% gives 99.9% x 99.9% x 99.9% = 99.7% overall availability. This is the mathematical reason why long chains of microservice dependencies are dangerous — each dependency degrades the overall availability. For components in parallel (redundant components where any one can serve the request), the formula is: Composite = 1 - (1 - A%) x (1 - B%). Two 99% components in parallel gives 1 - (0.01 x 0.01) = 99.99%. This is why redundancy is so powerful — it multiplies availability rather than dividing it. The practical implication is that you should always prefer asynchronous communication over synchronous calls in critical paths, because async calls remove the service from the composite availability calculation.

### Question 4: "What is the difference between SLA, SLO, and SLI? Who cares about each one?"

**Answer:** An SLI (Service Level Indicator) is a raw measurement — the actual number your monitoring collects, like "the percentage of HTTP requests that returned 2xx in the last 5 minutes." An SLO (Service Level Objective) is your internal target for that measurement — "99.9% of HTTP requests must succeed, measured over 30 days." An SLA (Service Level Agreement) is a legally binding contract with customers specifying what availability you promise and what penalties apply if you miss it. Engineers and on-call responders work with SLIs. Engineering teams and product managers are accountable to SLOs. Sales teams negotiate SLAs and customers enforce them. SLOs are always set tighter than SLAs — you want to catch a problem and fix it before you breach your customer commitment. The difference between your SLO (99.95%) and your SLA (99.9%) is your "buffer" that absorbs small incidents without causing customer-facing SLA breaches.

### Question 5: "Describe how you would implement a health check endpoint for a microservice. What should it check?"

**Answer:** A health check endpoint should perform lightweight verification of every critical dependency the service needs to function, not just return a trivial 200 OK. At minimum, it should verify database connectivity (run a SELECT 1), cache connectivity (Redis PING), and check disk space availability. If the service has downstream dependencies that are always required, those should be checked too, with tight timeouts so the health check itself does not hang. The endpoint should return structured JSON with the status of each check so operators can quickly identify which component is unhealthy. Importantly, distinguish between the readiness check (which checks all dependencies and should fail if any critical one is unhealthy) and the liveness check (which only checks that the process itself is responsive and should only fail if the process is fundamentally broken — checking too many things in the liveness probe can cause healthy processes to be killed unnecessarily).

### Question 6: "What is chaos engineering, and why would anyone intentionally break their production system?"

**Answer:** Chaos engineering is the practice of intentionally injecting failures into a system to discover weaknesses before those weaknesses cause unplanned outages. The core argument is that failures are inevitable in any complex distributed system — the question is whether you encounter them during a controlled experiment at 10am on a Tuesday with engineers at their desks, or during an uncontrolled outage at 2am on Christmas Eve. Controlled failures have limited blast radius, can be stopped immediately, and produce documented learnings. Uncontrolled failures have unpredictable blast radius and often occur at the worst possible time. Netflix's Chaos Monkey program demonstrated this concretely — years of chaos testing made their systems so resilient that when Amazon's US-East-1 region had a major outage in 2011 that took down Netflix's competitors, Netflix stayed online. The key principles are: form a hypothesis before each experiment, define steady-state behavior, monitor blast radius carefully, and always have a kill switch to stop the experiment immediately.

### Question 7: "Explain the bulkhead pattern with a real-world analogy. How is it different from a circuit breaker?"

**Answer:** The bulkhead pattern is named after the watertight compartments in a ship's hull. If one compartment floods, the others remain intact and the ship stays afloat. In software, bulkheads isolate resources so that a failure in one area cannot exhaust resources needed by other areas. The most common implementation is separate thread pools per downstream service — if Service B becomes slow and fills up its dedicated thread pool (say, 10 threads), calls to Services C and D are unaffected because they use their own separate pools. A circuit breaker and a bulkhead solve different problems. A circuit breaker detects that a downstream service is failing and stops sending requests to it. A bulkhead limits how many resources any one downstream service can consume, so that even if you do send requests to a slow service, it cannot starve out requests for other services. You typically use both together — bulkheads to limit resource consumption and circuit breakers to cut off failing services entirely once a failure threshold is reached.

### Question 8: "What is graceful degradation and how would you implement it for an e-commerce website?"

**Answer:** Graceful degradation means providing a reduced but still useful experience when the full system is not available, rather than failing completely. For an e-commerce website, the core transaction is: browse products, add to cart, and check out. Everything else is a feature that enhances the experience but is not essential. Implementation involves categorizing all features by criticality: core (must work — product catalog, cart, checkout), important (degrades experience significantly if missing — search, user reviews), and nice-to-have (first to disable under load — recommendations, personalization, loyalty point calculations). When the recommendation engine is down, the homepage loads without recommendations — a degraded but functional experience. When the search index is slow, show a simplified search with fewer filters. When the fraud-check service is overloaded, allow transactions below a threshold and queue large ones for manual review. The key implementation mechanism is feature flags — each non-core feature has a flag that can be disabled in seconds by on-call engineers or automatically when error rates exceed a threshold.

### Question 9: "Explain the difference between a liveness probe and a readiness probe in Kubernetes. What happens when each one fails?"

**Answer:** A liveness probe answers "is this container still alive?" — meaning, is the process responsive at all. If a liveness probe fails, Kubernetes kills the container and starts a new one, on the theory that a container that cannot respond to a simple health check is fundamentally broken and cannot recover on its own. This is used for detecting deadlocks, infinite loops, or corrupted state. A readiness probe answers "is this container ready to serve user traffic?" — meaning, has it finished initializing and are all its dependencies reachable. If a readiness probe fails, Kubernetes does NOT kill the container; instead it removes the container from the load balancer's endpoint list so no new traffic is sent to it. This is critical for deployments (new containers should not receive traffic until they have warmed up) and for temporary overload situations (a container can deliberately fail its readiness probe to get taken out of rotation and recover). The critical operational difference: liveness failures are alarming (the container is being killed repeatedly), while readiness failures may be normal during deployments.

### Question 10: "A junior engineer suggests setting all timeouts to 60 seconds 'to be safe.' Why is this wrong?"

**Answer:** Setting long timeouts is a common mistake that actually makes systems less reliable, not more. Here is why: if your service is waiting 60 seconds for a response from a failing downstream service, and you receive 100 requests per second, after 60 seconds you have 6,000 concurrent requests all waiting for their timeouts to expire. Thread pools, connection pools, and memory are finite — you will exhaust them all before those 60 seconds are up, causing your service to become unresponsive to all requests, not just those that depend on the failing downstream. A good timeout is based on the p99 latency of the downstream service under normal conditions — typically 5-10x the p99. If the p99 is 50ms, a 500ms timeout is generous and appropriate. Setting a 60-second timeout on a call that normally takes 50ms will cause massive resource exhaustion before the circuit breaker even has a chance to detect the failure pattern. Additionally, timeout values should be coordinated up the call stack — every timeout in a chain must be shorter than the caller's timeout, otherwise you will hit the upstream timeout while still waiting for the downstream one, making error handling impossible.

---

*End of Chapter 51: High Availability and Fault Tolerance*

*Next Chapter: Chapter 52 — Monitoring, Alerting, and Observability*

*Previous Chapter: Chapter 50 — Capacity Planning and Load Testing*
