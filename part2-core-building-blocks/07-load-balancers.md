# Chapter 7: Load Balancers — The Traffic Cop of the Internet

---

## What Is a Load Balancer?

Imagine a theme park on a Saturday. There are 10 ticket counters. Without any organization, everyone rushes to Counter #1 — it has a line of 500 people, while Counters 2-10 are empty. That's absurd and inefficient.

A **traffic cop** stands at the entrance and directs people: "You go to Counter 1, you go to Counter 3, you go to Counter 7." The work gets distributed evenly, and wait times drop dramatically.

A **load balancer** is that traffic cop — but for network traffic.

When you type `google.com`, your request doesn't go to a single Google server. It goes to a load balancer, which decides which of Google's thousands of servers should handle your request, based on capacity, health, and routing strategy.

**Definition:** A load balancer is a device (hardware or software) that **distributes incoming network traffic across multiple backend servers** to ensure no single server becomes overwhelmed.

---

## Why You Need a Load Balancer

### Problem 1: Single Server Failure
If your entire application runs on one server and it crashes, **everyone is down**. Load balancers solve this by routing around failures. If server A goes down, the load balancer stops sending it traffic and distributes to servers B, C, D.

### Problem 2: Capacity Limits
A single server has CPU, RAM, and network limits. At some point, it simply can't handle more concurrent requests. With a load balancer, you can add more servers (horizontal scaling) and spread the load.

### Problem 3: Software Updates
With a load balancer, you can do **rolling deployments**: take one server out of rotation, update it, put it back, repeat. Users never see downtime.

### Problem 4: Geographic Distribution
Load balancers can route users to the nearest data center, reducing latency from 200ms (cross-continent) to 5ms (local).

---

## Layer 4 vs Layer 7 Load Balancers

This is the most important conceptual distinction. It refers to the OSI (Open Systems Interconnection) model.

### Layer 4 Load Balancer (Transport Layer)
Operates on **IP addresses and TCP/UDP ports**. It doesn't look at the content of packets.

```
Client: "I want to connect to 203.0.113.5:443"
L4 LB: "I see a TCP connection request on port 443.
        I'll forward this to Server B at 10.0.0.3:443.
        I don't know or care if it's HTTP, FTP, or anything else."
```

**Analogy:** A post office worker who sorts mail by ZIP code only. They don't open the envelopes.

**Characteristics:**
- Extremely fast (no packet inspection)
- Works for any TCP/UDP traffic (not just HTTP)
- Can't make routing decisions based on URL, headers, or cookies
- Used when you need raw speed and protocol-agnostic routing
- AWS Network Load Balancer (NLB) is an example

### Layer 7 Load Balancer (Application Layer)
Operates on **HTTP/HTTPS content** — it reads the actual request.

```
Client: "GET /api/video/stream HTTP/1.1 Host: example.com"
L7 LB: "Ah, this is a video streaming request.
        I'll route it to the Video Server Pool.
        But GET /api/user/profile goes to the User Service Pool."
```

**Analogy:** A smart receptionist who reads the letter and directs it to the right department based on content.

**Characteristics:**
- Slower than L4 (must read and parse HTTP)
- Can route based on URL path, headers, cookies, query params
- Can do SSL termination
- Can do content-based compression
- Can inject headers
- Most web applications use L7 load balancers
- AWS Application Load Balancer (ALB) is an example

| Feature | L4 (Transport) | L7 (Application) |
|---------|---------------|-----------------|
| Operates on | IP/TCP/UDP | HTTP/HTTPS content |
| Speed | Very fast | Slightly slower |
| Content awareness | No | Yes |
| URL-based routing | No | Yes |
| SSL termination | Sometimes | Yes |
| Cookie-based routing | No | Yes |
| Protocol support | Any TCP/UDP | HTTP/HTTPS |
| Examples | AWS NLB, HAProxy TCP | AWS ALB, Nginx, HAProxy HTTP |

---

## Load Balancing Algorithms

How does the load balancer decide which server gets the next request?

### 1. Round Robin
The simplest algorithm. Each server gets requests in turn, cycling through the list.

```
Servers: [A, B, C]
Request 1 → A
Request 2 → B
Request 3 → C
Request 4 → A
Request 5 → B
...
```

**Best for:** Stateless applications where every server is identical and requests are roughly equal in cost.

**Weakness:** Doesn't account for server capacity or request complexity. A 100ms request and a 10-second request are treated equally.

### 2. Weighted Round Robin
Like Round Robin, but servers with more capacity get proportionally more traffic.

```
Servers: A (weight=3), B (weight=1), C (weight=2)
Sequence: A, A, A, B, C, C, A, A, A, B, C, C...
```

**Best for:** Mixed server fleets (some newer/larger servers).

### 3. Least Connections
Send the request to the server with the fewest active connections right now.

```
Servers: A (50 connections), B (5 connections), C (25 connections)
Next request → B (fewest connections)
```

**Best for:** Long-lived connections, variable request durations (like video streaming or WebSockets). Handles uneven load better than Round Robin.

### 4. IP Hash (Sticky Hash)
A hash of the client's IP address determines which server handles the request. The same client always goes to the same server.

```
Client IP: 192.168.1.1
hash(192.168.1.1) % 3 = 2 → Server C (always)
```

**Best for:** When you need the same client to always reach the same server (session persistence). 

**Weakness:** If a server goes down, all clients mapped to that server need to be remapped, causing a thundering herd on the remaining servers.

### 5. Least Response Time
Send to the server with the lowest average response time and fewest active connections combined.

```
A: avg 100ms, 10 connections → score: high
B: avg 5ms, 2 connections → score: low  ← CHOSEN
C: avg 50ms, 8 connections → score: medium
```

**Best for:** Systems where response time varies significantly across servers.

### 6. Resource-Based (Adaptive)
Load balancer monitors actual CPU/memory on each server and routes to the one with most available resources. Requires health agents running on each server reporting metrics.

| Algorithm | Best For | Weakness |
|-----------|----------|----------|
| Round Robin | Simple stateless apps | Ignores server capacity and request cost |
| Weighted Round Robin | Mixed-capacity fleets | Static weights, doesn't adapt |
| Least Connections | Long-lived connections | Doesn't account for response time |
| IP Hash | Session persistence | Uneven distribution, failover issues |
| Least Response Time | Variable request durations | More complex to implement |
| Resource-Based | Dynamic environments | Requires agent on each server |

---

## Sticky Sessions

### What Are They?
A "sticky session" means a specific user is always routed to the **same backend server** for the duration of their session.

**Why needed:** Some applications store session state in server memory (not in a shared database or cache). If you use server A to log in, your shopping cart is stored in A's memory. If request 2 goes to server B, it doesn't have your cart.

### How Implemented
1. **Cookie-based stickiness:** Load balancer sets a cookie (`AWSALB=...`) in the user's browser, encoding which server to use. Subsequent requests include this cookie.
2. **IP-based stickiness:** Based on client IP (same as IP Hash algorithm).

### Why Sticky Sessions Cause Problems

```
Normal load distribution (no stickiness):
Server A: 33% traffic
Server B: 33% traffic
Server C: 33% traffic

After 1 hour with stickiness:
Server A: 60% traffic (busy users stuck here)
Server B: 20% traffic
Server C: 20% traffic (quieter users stuck here)
```

**Other problems:**
- Server A crashes → all sticky sessions lost → users must re-login
- Can't scale down (you can't remove Server A while it has sticky sessions)
- Defeats the purpose of load balancing

**Better solution:** Store session state in a shared store (Redis) rather than server memory. Then any server can handle any user's request.

---

## Health Checks

How does the load balancer know if a server is alive and healthy?

### Active Health Checks
The load balancer **proactively pings** each server at regular intervals.

```
Every 10 seconds:
LB → GET /health → Server A
Server A → 200 OK → "I'm healthy"

Every 10 seconds:
LB → GET /health → Server B
Server B → (no response after 3 seconds) → LB waits...
After 3 failed checks → LB marks Server B as DOWN
Server B stops receiving traffic
```

**Health check types:**
- **TCP check:** Can I establish a TCP connection to port 80? (Layer 4)
- **HTTP check:** Does `GET /health` return 200? (Layer 7)
- **HTTPS check:** SSL handshake + HTTP check
- **Custom check:** Check the database connection, check disk space, etc.

**Common settings:**
- **Interval:** Check every 10 seconds
- **Timeout:** Response must come within 3 seconds
- **Unhealthy threshold:** Mark DOWN after 3 consecutive failures
- **Healthy threshold:** Mark UP again after 2 consecutive successes

### Passive Health Checks
The load balancer watches responses to actual user traffic. If 5 consecutive responses from Server A are 503s or timeouts, mark it DOWN.

Less intrusive (no extra /health traffic), but slower to detect failures.

### Health Check Endpoint Design
```python
@app.route("/health")
def health_check():
    # Check database connectivity
    try:
        db.execute("SELECT 1")
    except:
        return {"status": "unhealthy", "error": "db_down"}, 503
    
    # Check Redis connectivity
    try:
        redis.ping()
    except:
        return {"status": "unhealthy", "error": "cache_down"}, 503
    
    return {"status": "healthy", "version": "2.1.3"}, 200
```

---

## SSL Termination

### What Is It?
HTTPS uses SSL/TLS encryption. Decrypting SSL is computationally expensive. 

**SSL Termination** means the load balancer handles the SSL decryption, then forwards **unencrypted HTTP** to backend servers on the internal network.

```
Client ──HTTPS──→ [Load Balancer] ──HTTP──→ [Server A]
                  (decrypts SSL)           (no SSL overhead)
```

### Why Do It at the Load Balancer?
1. **Performance:** Offload SSL compute from application servers to dedicated hardware/software at the LB
2. **Centralized certificate management:** One SSL certificate at the LB, not on every server
3. **Simplicity:** Servers don't need SSL configuration
4. **Backend communication is on trusted internal network** — HTTP is fine

### When NOT to Terminate at LB
For high-security applications (healthcare, banking), you may need end-to-end encryption (E2E). In this case, use **SSL Passthrough** at the L4 LB — traffic is forwarded encrypted all the way to the backend server.

Or use **re-encryption** — LB terminates SSL from client, then re-encrypts before sending to backend.

---

## Active-Active vs Active-Passive High Availability

### The Meta-Problem: What If the Load Balancer Fails?

The load balancer itself can be a single point of failure (SPOF). To solve this, you run multiple load balancers.

### Active-Active Configuration
All load balancers are running and handling traffic simultaneously.

```
DNS: example.com → [203.0.113.1, 203.0.113.2]

Client → 203.0.113.1 (LB1 - active) → Servers
Client → 203.0.113.2 (LB2 - active) → Servers

If LB1 fails:
DNS / anycast removes 203.0.113.1
All traffic → 203.0.113.2 → Servers
```

**Pros:** Full capacity all the time, no wasted standby server.
**Cons:** More complex to coordinate, need to ensure both LBs have consistent config.

### Active-Passive Configuration
One load balancer is active (primary); the other is on standby (backup).

```
Client → 203.0.113.10 (virtual IP / VIP)
                │
            ┌───┴───┐
           LB1      LB2
         (active) (passive/standby)
         
Heartbeat: LB1 → "I'm alive" → LB2
If LB1 fails:
LB2 detects missing heartbeat
LB2 takes over 203.0.113.10 (VIP floating IP)
Client traffic now reaches LB2 (via ARP broadcast)
Failover: ~1-5 seconds
```

**Mechanism:** Virtual IP (VIP) floats between LBs. Uses protocols like VRRP (Virtual Router Redundancy Protocol) or Keepalived.

**Pros:** Simpler, one clear primary.
**Cons:** Standby is wasted capacity during normal operation.

| Config | Capacity | Complexity | Failover Speed |
|--------|----------|------------|----------------|
| Active-Active | 2x (full) | Higher | Near-instant |
| Active-Passive | 1x (half wasted) | Lower | ~1-30 seconds |

---

## Software Load Balancers

### HAProxy
- Open-source, extremely high performance
- Both L4 and L7 support
- Industry standard for TCP and HTTP load balancing
- Used by Reddit, Stack Overflow, GitHub
- Config is text-based, very flexible

### Nginx
- Open-source web server that also does reverse proxy and L7 load balancing
- Handles millions of concurrent connections efficiently (event-driven)
- Also does static file serving, SSL termination, compression
- Config is simple and readable

### AWS Elastic Load Balancing

| AWS LB Type | Layer | Best For |
|------------|-------|----------|
| **ALB** (Application) | L7 | HTTP/HTTPS, microservices, containers, path/header routing |
| **NLB** (Network) | L4 | Ultra-high performance, TCP/UDP, static IPs, low latency |
| **GLB** (Gateway) | L3 | Security appliances, traffic inspection, third-party firewalls |
| **CLB** (Classic) | L4+L7 | Legacy, being phased out |

### Cloudflare / Akamai
Edge-based load balancers that run on globally distributed networks. Used for global traffic management and DDoS protection.

---

## DNS Load Balancing vs Real Load Balancing

### DNS Load Balancing
Return multiple IP addresses for a hostname, rotating which one is returned.

```
example.com → DNS returns [1.2.3.4, 5.6.7.8]
Client A gets 1.2.3.4
Client B gets 5.6.7.8
```

**The problem:** DNS responses are cached by clients, ISPs, and systems. A client may stick to the same IP for minutes/hours even if you want to change routing. If server 1.2.3.4 goes down, clients with cached DNS still try to reach it.

**DNS LB is useful for:** Coarse-grained geographic routing ("all EU users → EU servers").

**Real LB is better for:** Fine-grained routing, fast failover, health-aware routing.

---

## GSLB: Global Server Load Balancing

GSLB routes users to the **nearest or best-performing data center** globally.

```
User in Tokyo → DNS query → GSLB answers: "Use Tokyo DC at 1.2.3.1"
User in London → DNS query → GSLB answers: "Use London DC at 5.6.7.1"

Tokyo DC goes down:
User in Tokyo → DNS query → GSLB answers: "Use Singapore DC at 9.8.7.1"
```

GSLB uses geographic routing, latency-based routing, or health-based routing. It integrates DNS with health checking — unlike standard DNS, it removes unhealthy endpoints from DNS responses quickly (low TTL + health-aware DNS).

**AWS Route 53** is a popular GSLB service. **Cloudflare** does this too.

---

## How Netflix Uses Load Balancing

Netflix serves 247 million subscribers in 190 countries. Their load balancing architecture is a masterclass in resilience.

### Zuul: Netflix's API Gateway / Edge Load Balancer
Zuul (now Zuul 2) is a JVM-based gateway that handles:
- Routing to microservices
- Authentication and authorization
- Rate limiting per user
- Request/response transformation
- Traffic shaping and canary deployments

### Eureka: Service Registry
Netflix's microservices register themselves with Eureka (service registry). Ribbon (client-side LB library) fetches the list of healthy instances from Eureka and load-balances requests.

```
Microservice A wants to call Microservice B:
A asks Eureka: "Give me all healthy instances of B"
Eureka: "B is at [10.0.0.1:8080, 10.0.0.2:8080, 10.0.0.3:8080]"
A uses Ribbon to round-robin across those three
```

### Chaos Engineering and LBs
Netflix intentionally kills random servers (Chaos Monkey) to ensure their load balancing and failover actually work. "We test by breaking things in production."

---

## How Cloudflare Routes 50 Million Requests/Second

Cloudflare operates 300+ Points of Presence (PoPs) in 100+ countries.

### Anycast Routing
Cloudflare uses **Anycast** — the same IP address is announced from all 300 data centers.

```
Client sends packet to 1.1.1.1 (Cloudflare's DNS)
Internet routing (BGP) automatically routes the packet to
the CLOSEST Cloudflare data center
```

There's no central router making this decision — the internet's own BGP routing protocol handles it. Each of Cloudflare's 300 PoPs says "I can handle 1.1.1.1" and the internet routes to the nearest one.

### Within a PoP
Inside each data center, they run multiple tiers of load balancers:
- Layer 4 (hardware-accelerated) for raw packet distribution
- Layer 7 (Nginx + custom software) for HTTP routing
- ECMP (Equal-Cost Multi-Path) for distributing across multiple links

### Load Shedding
At Cloudflare's scale, sometimes the traffic is simply too much. They use intelligent load shedding — accepting less traffic and sending 503s rather than letting the whole system collapse.

---

## ASCII Diagrams

### Load Balancer in System Architecture
```
                          Internet
                             │
                             ▼
                    ┌─────────────────┐
                    │   Load Balancer  │
                    │  (HAProxy/Nginx) │
                    └────────┬────────┘
                             │
               ┌─────────────┼─────────────┐
               │             │             │
               ▼             ▼             ▼
        ┌──────────┐  ┌──────────┐  ┌──────────┐
        │ Server A  │  │ Server B  │  │ Server C  │
        │ 10.0.0.1 │  │ 10.0.0.2 │  │ 10.0.0.3 │
        └──────────┘  └──────────┘  └──────────┘
               │             │             │
               └─────────────┼─────────────┘
                             │
                    ┌─────────────────┐
                    │    Database     │
                    └─────────────────┘
```

### Health Check Flow
```
Load Balancer                 Servers
     │                          │
     │──GET /health──────────→  A (200 OK ✓)
     │──GET /health──────────→  B (200 OK ✓)
     │──GET /health──────────→  C (timeout ✗)
     │                          │
     │     (10 seconds later)   │
     │──GET /health──────────→  A (200 OK ✓)
     │──GET /health──────────→  B (200 OK ✓)
     │──GET /health──────────→  C (timeout ✗) [2nd failure]
     │                          │
     │     (10 seconds later)   │
     │──GET /health──────────→  A (200 OK ✓)
     │──GET /health──────────→  B (200 OK ✓)
     │──GET /health──────────→  C (timeout ✗) [3rd failure]
     │                          │
     │    MARK C AS DOWN        │
     │    Remove C from pool    │
     │                          │
  Future requests: Only A and B receive traffic
```

### Active-Passive HA Load Balancers
```
             ┌──────────────────────────┐
             │   Virtual IP: 10.0.0.1   │
             └──────────────────────────┘
                    │           │
             ┌──────┴──┐   ┌───┴─────┐
             │   LB1   │   │   LB2   │
             │ PRIMARY │←──│ STANDBY │
             │ ACTIVE  │   │(heartbeat)
             └────┬────┘   └─────────┘
                  │
          Traffic flows through LB1
          
LB1 fails:
             ┌──────────────────────────┐
             │   Virtual IP: 10.0.0.1   │ ← Now owned by LB2
             └──────────────────────────┘
                          │
             ┌──────────┐ │ ┌─────────┐
             │   LB1   │   │   LB2   │
             │ (DOWN)  │   │  NOW     │
             │         │   │  PRIMARY │
             └─────────┘   └────┬────┘
                                │
                       Traffic flows through LB2
```

---

## 🤖 AGENT DISCUSSION

**Junior:** I keep hearing "don't have a single point of failure" — but isn't the load balancer itself a single point of failure?

**Senior:** Exactly the right question, and exactly why load balancers are deployed in pairs or clusters. You run two or more LBs in Active-Active or Active-Passive configuration with a floating virtual IP. If one dies, the other takes over the VIP using a protocol like VRRP or Keepalived within seconds. At the DNS level, you can also have multiple LB IPs in the DNS record.

**Junior:** When should I use L4 vs L7 load balancing?

**Senior:** Use L4 when you need raw speed, protocol-agnosticism, or you're not dealing with HTTP (e.g., routing TCP traffic for a game server or database proxy). Use L7 when you need content-aware routing — different URL paths go to different microservices, you need to read cookies for stickiness, you want to inject headers, or you're doing SSL termination. Most modern web applications use L7. AWS's ALB is L7; NLB is L4.

**Junior:** What's the problem with sticky sessions again?

**Senior:** Three problems. One: you lose load balancing effectiveness — a server with heavy users gets hammered while others sit idle. Two: horizontal scaling becomes harder — you can't easily remove a server from the pool while users are stuck to it. Three: if the server goes down, all sessions on it are lost. The real fix is to stop storing session state in server memory entirely. Put sessions in Redis. Then any server can handle any user, and sticky sessions become unnecessary.

**Junior:** How does a load balancer know a server is healthy? What if the /health endpoint returns 200 but the server is actually struggling?

**Senior:** That's a real problem called "false positive health." The /health endpoint should do real checks — verify DB connectivity, check cache, maybe check that a background job is running. Some teams include response time in health: if avg_latency > 5 seconds, return 503. More sophisticated systems use "outlier detection" — if a server's error rate is 5x higher than its peers, automatically remove it even if health checks pass. This is what Envoy proxy does. No health check is perfect; you design for graceful degradation.

**Junior:** What's the difference between AWS ALB, NLB, and CLB?

**Senior:** CLB is legacy — avoid it. ALB is L7, purpose-built for HTTP/HTTPS and microservices. It can route `/api/*` to one target group and `/static/*` to another, or route by host header. It integrates with ECS, EKS, Lambda. NLB is L4, extremely high performance (millions of requests per second), supports static IP addresses, handles TCP/UDP/TLS directly. Use ALB for web apps and microservices, NLB when you need static IPs, extreme throughput, or non-HTTP protocols.

**Junior:** What's the thundering herd problem specifically for load balancers?

**Senior:** Two scenarios. First: if a server is marked DOWN and then immediately UP (flapping), every connection that was queued on the LB suddenly floods the recovering server. Second: if you remove many servers at once for maintenance, the remaining servers get hit with all the redistributed traffic at once. Solutions: gradual drain (slowly redirect traffic away from a server before taking it down), connection rate limiting on new server additions, and "slow start" mode where a new server gets a small percentage of traffic initially and ramps up.

**Junior:** How does SSL termination work at the LB, and does this create a security problem?

**Senior:** It can. The traffic from LB to backend is unencrypted HTTP over your internal network. In AWS VPCs or private data centers, that internal network is trusted and isolated, so it's generally acceptable. For highly regulated industries (healthcare, finance), some require end-to-end encryption. In that case, you do re-encryption: LB terminates the client SSL, then opens a new TLS connection to the backend. This is slower (two SSL handshakes) but maintains encryption throughout. AWS ALB supports this as "HTTPS target groups."

**Junior:** What is anycast routing and how is it different from regular routing?

**Senior:** In regular (unicast) routing, each IP address maps to exactly one server. Client sends a packet to 1.2.3.4 — there's exactly one 1.2.3.4 in the world. In anycast, the same IP address (like 1.1.1.1 or 8.8.8.8) is announced from hundreds of locations simultaneously. The internet's BGP routing protocol routes each packet to the nearest location announcing that IP. From the client's perspective, they just connect to 1.1.1.1 — they don't know or care which data center answered. Cloudflare and Google use this for their DNS services. It's also used for DDoS mitigation — attacks are naturally distributed across all PoPs.

**Junior:** How do you do canary deployments with a load balancer?

**Senior:** You add a weighted routing rule. Say 95% of traffic goes to the stable pool, 5% goes to the canary pool (new version). You watch error rates and latency on the canary. If it looks good, gradually shift to 10%, 25%, 50%, 100%. AWS ALB supports weighted target groups natively. Nginx also supports `weight` in upstream definitions. This is also called "traffic splitting." If something goes wrong, you shift weight back to 0% for the canary and only 5% of users were affected.

**Junior:** Why is least connections better than round robin for video streaming?

**Senior:** In video streaming, some users start a 2-hour movie, some watch a 30-second clip. A round-robin LB doesn't know this — it just keeps sending new connections to each server in turn. Server A might have 500 people watching 2-hour movies (high load), while Server B has 500 people who just finished watching (low load). Least connections tracks active connections, so Server B (low active connections) gets new requests. It's a proxy for actual load. Response time algorithms are even better — they directly measure how fast each server is responding.

**Junior:** What happens to in-flight requests when a server goes down?

**Senior:** They fail. The client gets a connection reset or timeout. This is why your application should handle these gracefully — retry logic, proper error messages, or automatic failover at the client. Some LBs can detect a server failure mid-connection and retry the request on another server automatically (this is called connection draining or retry). AWS ALB has built-in retry for certain error conditions. But for non-idempotent requests (POST to submit an order), auto-retry can be dangerous — you might charge the card twice. For those, the client retry logic must be idempotent (include a unique idempotency key).

**Junior:** What is connection draining?

**Senior:** Before removing a server from the pool (for maintenance or scale-in), connection draining means: stop sending new requests to this server, but let existing requests finish. You set a drain timeout (say 5 minutes). During those 5 minutes, the server handles its in-flight requests and completes them. After the timeout, any remaining connections are forcibly closed. This prevents abrupt session termination for users mid-action. AWS calls it "deregistration delay." Google Cloud and Nginx support it too.

**Junior:** Is Nginx a web server or a load balancer?

**Senior:** Both! Nginx started as a web server for static files, then added reverse proxy and load balancing capabilities. Today many organizations use it primarily as a reverse proxy / load balancer, not a web server. It's excellent at both. For pure load balancing at extreme scale, HAProxy is often preferred — it was purpose-built for load balancing and has more advanced health checking, detailed statistics, and traffic management features. Nginx is often preferred when you also need it to serve static files, do SSL termination, and handle HTTP caching in the same component.

**Junior:** What's ECMP and when does it come up?

**Senior:** Equal-Cost Multi-Path routing. At the network layer (L3), if you have multiple equal-cost paths to a destination, ECMP distributes packets across all of them. Used inside data centers to balance traffic across multiple network links. For example, if you have 4 × 10 Gbps links between two switches, ECMP can use all 4 simultaneously (effectively 40 Gbps bandwidth). It's distinct from application-layer load balancing — ECMP is about distributing packets across network paths, not distributing HTTP requests across servers. Cloudflare uses ECMP internally to distribute traffic across their machines within a PoP.

**Junior:** How does the load balancer handle WebSocket connections?

**Senior:** WebSockets are a persistent full-duplex connection — once established, client and server communicate bidirectionally over the same TCP connection. L4 load balancers handle these easily because they just pass through the TCP stream. L7 load balancers need explicit WebSocket support — the connection starts as HTTP (the upgrade handshake), then switches protocol. AWS ALB and Nginx both support WebSocket passthrough. The challenge is that sticky sessions matter more for WebSockets — you want the WebSocket to stay on the same backend server for its lifetime. Connection draining is also important: when you take a server down, don't kill its active WebSocket connections abruptly.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Q1: What is a load balancer and why do we need one?

**Answer:** A load balancer distributes incoming network traffic across multiple backend servers. We need one for three main reasons: (1) **High availability** — if one server fails, the LB routes around it; (2) **Scalability** — add more servers to handle more traffic horizontally; (3) **Better performance** — distribute load so no single server is overwhelmed. Without a LB, you have a single point of failure and a vertical scaling limit. With a LB, you can add/remove servers dynamically and survive server failures transparently.

### Q2: What is the difference between Layer 4 and Layer 7 load balancing?

**Answer:** **L4 (Transport Layer)** operates on IP addresses and TCP/UDP ports. It forwards traffic without inspecting the content — fast but content-blind. Can't route by URL or HTTP headers. **L7 (Application Layer)** reads HTTP content — can route based on URL path, host headers, cookies, query parameters. Enables microservices routing (different paths to different services), SSL termination, cookie-based stickiness. L7 is slightly slower due to content inspection but is far more flexible. Most modern web apps use L7 LBs (like AWS ALB or Nginx).

### Q3: Explain the Round Robin, Least Connections, and IP Hash algorithms with pros and cons.

**Answer:** **Round Robin** cycles requests through servers equally. Simple, but doesn't account for server load or request duration — a server doing heavy work gets treated the same as an idle one. **Least Connections** sends to the server with fewest active connections. Better for uneven workloads (video streaming, WebSockets), but doesn't account for processing speed. **IP Hash** hashes the client IP to always route to the same server — enables session persistence but can cause uneven distribution (all corporate users from one IP go to same server) and makes failover disruptive. Choose based on workload: Round Robin for stateless equal-cost work, Least Connections for variable-duration requests, IP Hash only if you must have session persistence without a shared state store.

### Q4: What are sticky sessions and why are they problematic?

**Answer:** Sticky sessions route a specific user to the same backend server every time, typically implemented via a cookie that identifies which server handles that user. Needed when applications store session state in server memory. Problems: (1) Uneven load distribution — heavy users pile up on one server; (2) If the server fails, all sticky sessions are lost; (3) Makes horizontal scaling complex — can't remove a server while users are stuck to it. **Better solution:** Store session state in a shared external store like Redis. Then any server can handle any user, and stickiness is unnecessary.

### Q5: How do health checks work? What should a health check endpoint verify?

**Answer:** The load balancer proactively pings each server's health endpoint at regular intervals (e.g., every 10 seconds). If a server fails N consecutive checks (e.g., 3 timeouts), it's marked DOWN and removed from the pool. When it recovers and passes M checks, it's re-added. A good health check endpoint should verify: (1) Application process is running; (2) Database connectivity (`SELECT 1`); (3) Cache connectivity (Redis ping); (4) Any critical dependencies. Return 200 if healthy, 503 if unhealthy. Don't make health checks too expensive (no heavy queries), but make them meaningful (not just "process is up").

### Q6: What is SSL termination? Why is it done at the load balancer?

**Answer:** SSL termination means the load balancer handles the SSL/TLS decryption, then forwards unencrypted HTTP to backend servers. Done at LB because: (1) Offloads CPU-intensive cryptography from app servers; (2) Centralized certificate management — one certificate at LB instead of on every server; (3) Simplifies backend server configuration; (4) Internal network between LB and servers is typically private/trusted. Downside: traffic is unencrypted inside the data center. For high-security requirements, use re-encryption (LB decrypts from client, re-encrypts to backend) or SSL passthrough (LB forwards encrypted traffic without decrypting, handled by backend).

### Q7: What is the difference between Active-Active and Active-Passive load balancer configurations?

**Answer:** **Active-Active:** Multiple load balancers are all handling traffic simultaneously. If one fails, the others absorb its traffic. Maximizes utilization — no wasted standby capacity. Requires traffic distribution across LBs (via Anycast or DNS). **Active-Passive:** One LB handles all traffic; the second is on standby. Uses a Virtual IP (VIP) that floats to the standby LB when primary fails (via VRRP). Failover takes 1-30 seconds. Simpler but wastes 50% of LB capacity. Choose Active-Active for maximum performance and capacity; Active-Passive for simplicity and clear primary ownership.

### Q8: What is connection draining and why is it important?

**Answer:** Connection draining (or deregistration delay) is the process of gracefully removing a server from the load balancer pool. Instead of immediately stopping all traffic, the LB stops sending new requests to the server but allows in-flight requests to complete within a configurable timeout (e.g., 300 seconds). After the timeout, remaining connections are forcibly closed. Important for: (1) Zero-downtime deployments — users in the middle of a checkout aren't abruptly disconnected; (2) Graceful scaling-in — servers can safely complete their current work; (3) Rolling updates — servers are taken out of rotation one at a time with draining. AWS ALB, GCP Load Balancer, and Nginx all support it.

### Q9: What is GSLB (Global Server Load Balancing) and how does it work?

**Answer:** GSLB routes users to the best data center globally based on geographic location, latency, or health. It integrates with DNS — when a client queries for `example.com`, the GSLB-aware DNS server checks which data center is closest/healthiest and returns that data center's IP. It keeps DNS TTLs short (30-60 seconds) so routing decisions propagate quickly. If a data center goes down, the GSLB removes it from DNS responses and users are automatically routed elsewhere within TTL seconds. AWS Route 53 with latency-based routing and geolocation routing is a managed GSLB service. Cloudflare and Akamai offer similar capabilities.

### Q10: How would you design a highly available load balancer setup for a global application?

**Answer:** At the global level: Use Anycast or GSLB to route users to the nearest regional data center. Route 53 or Cloudflare for DNS with health checks and short TTLs. At each region: Run two+ load balancers in Active-Active configuration with Anycast within the region, or Active-Passive with VRRP floating VIP. Use an L7 LB (like AWS ALB) for HTTP routing to microservices. Configure health checks with realistic checks (not just TCP ping, but HTTP 200 from /health with real dependency checks). Enable connection draining for rolling deployments. SSL termination at the LB with certificate auto-renewal. For ultra-high availability: multi-CDN in front of the LBs to absorb DDoS and add another caching/protection layer. The whole stack: CDN → Global LB (Anycast/GSLB) → Regional L7 LB cluster → Application servers.
