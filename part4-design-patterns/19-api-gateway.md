# API Gateway — The Front Door of Your Microservices

> Part 4, Chapter 19 | System Design Masterclass

---

## Table of Contents

1. [What Is an API Gateway?](#what-is-an-api-gateway)
2. [Problems It Solves](#problems-it-solves)
3. [API Gateway vs Load Balancer](#api-gateway-vs-load-balancer)
4. [Core Functions](#core-functions)
5. [Backend For Frontend (BFF) Pattern](#backend-for-frontend-bff-pattern)
6. [API Gateway vs Service Mesh](#api-gateway-vs-service-mesh)
7. [AWS API Gateway](#aws-api-gateway)
8. [Popular API Gateway Tools](#popular-api-gateway-tools)
9. [High Availability — Avoiding Single Point of Failure](#high-availability)
10. [Caching at the Gateway Level](#caching-at-the-gateway-level)
11. [Protocol Translation](#protocol-translation)
12. [GraphQL as an API Gateway Pattern](#graphql-as-an-api-gateway-pattern)
13. [Security at the API Gateway](#security-at-the-api-gateway)
14. [Netflix Zuul — A Real-World Story](#netflix-zuul)
15. [API Gateway Anti-Patterns](#api-gateway-anti-patterns)
16. [Agent Discussion](#-agent-discussion)
17. [Top 10 Interview Questions](#-top-10-interview-questions)

---

## What Is an API Gateway?

Imagine you walk into a large company headquarters — say, a hospital with 30 different departments: radiology, cardiology, pharmacy, billing, HR, reception, labs, and so on. If every patient who walked in had to find each department themselves, know which floor it's on, learn the internal phone system, and navigate the building without help, the whole experience would be chaos. Most patients would get lost, waste time, and probably end up in the wrong place.

That's exactly why hospitals have a **reception desk**. You walk in, tell the receptionist what you need, and they route you to the right place. They also check your ID, handle paperwork, tell you visiting hours (rate limits), and make sure you don't wander into a restricted area.

**An API Gateway is that reception desk for your microservices.**

In a modern application, you might have dozens of backend services:

- `user-service` handles login and profile
- `order-service` manages purchases
- `inventory-service` tracks stock
- `payment-service` processes money
- `notification-service` sends emails and SMS
- `recommendation-service` suggests products

Without an API Gateway, a mobile app or web browser would need to:
1. Know the address of every service
2. Make separate HTTP calls to each one
3. Handle authentication with each service independently
4. Deal with different response formats from each service
5. Figure out which service is healthy and which one is down

That's a nightmare. The API Gateway sits in front of all these services and becomes the **single entry point** that every client talks to.

```
WITHOUT API GATEWAY:
                                        +------------------+
                             +--------> |  user-service    |
                             |          |  :8001           |
        +----------+         |          +------------------+
        |          |---------+
        |  Mobile  |          +--------> +------------------+
        |   App    |          |          | order-service    |
        +----------+          |          |  :8002           |
                              |          +------------------+
        +----------+          |
        |          |----------+--------> +------------------+
        |  Web App |          |          | payment-service  |
        +----------+          |          |  :8003           |
                              |          +------------------+
        +----------+          |
        |          |----------+--------> +------------------+
        | 3rd Party|                     | inventory-service|
        |  Client  |                     |  :8004           |
        +----------+                     +------------------+

Each client must know every service address. Every service handles its own auth.
Chaos. Coupling. Nightmare.


WITH API GATEWAY:
                                         +------------------+
                              +--------> |  user-service    |
                              |          +------------------+
        +----------+          |
        |  Mobile  |          +--------> +------------------+
        |   App    |---+      |          | order-service    |
        +----------+   |      |          +------------------+
                       |   +--+-------+
        +----------+   +-->|          |  +------------------+
        |  Web App |------>| API      |->| payment-service  |
        +----------+   +-->| GATEWAY  |  +------------------+
                       |   |          |
        +----------+   |   +--+-------+  +------------------+
        | 3rd Party |--+      +--------->| inventory-service|
        |  Client  |                     +------------------+
        +----------+
                        Single entry point. Auth once.
                        Routing, rate limits, transforms.
                        Everything in one place.
```

---

## Problems It Solves

### 1. Client Complexity

Without a gateway, your frontend teams have to maintain a map of every backend service. When you add a new service or change a port or hostname, you have to update every client. With an API Gateway, clients only ever talk to one URL — the gateway. Backend changes become invisible to clients.

**Analogy:** When you call a company's customer support number, you dial one number. The phone system routes you to the right department. You don't need to know the direct extension of every employee.

### 2. Cross-Cutting Concerns

Some things need to happen for **every** API call, regardless of which service handles it:
- Authentication (is the user who they say they are?)
- Authorization (are they allowed to do this?)
- Logging (what happened, when?)
- Rate limiting (is this user sending too many requests?)
- Request tracing (how long did each step take?)

If you implement these in every microservice, you duplicate code 30 times. When the security requirements change, you update 30 services. When a bug appears in logging, you have to patch 30 places. The API Gateway handles these cross-cutting concerns **once**, in one place.

### 3. Protocol Translation

Your mobile client speaks HTTP/REST. Your internal services might speak gRPC (for speed). Your legacy system speaks SOAP. Your real-time service speaks WebSockets. The API Gateway can translate between these protocols so internal systems can evolve independently of external clients.

### 4. Response Aggregation (Fan-Out and Fan-In)

A single page on Amazon might need data from:
- The product service (title, description, price)
- The review service (star ratings, comments)
- The inventory service (in stock or not)
- The recommendation service (similar items)
- The seller service (merchant info)

Without aggregation, the client makes 5 separate HTTP calls. With the API Gateway acting as an aggregator, the client makes 1 call and the gateway fans out to all 5 services, collects the results, and returns a single combined response.

### 5. Security Perimeter

Microservices should not be exposed directly to the public internet. The API Gateway creates a security perimeter — all traffic enters through the gateway, which enforces authentication and authorization before a single packet reaches your internal services.

---

## API Gateway vs Load Balancer

This is one of the most common points of confusion. Let's clear it up with a concrete analogy.

**Load Balancer Analogy:** Imagine a restaurant with 5 identical chefs. A host stands at the door and sends each customer to whichever chef is least busy. The host doesn't care what you're ordering — they just distribute customers evenly. They can't change your order, they can't check your ID, they can't tell you about specials. They just balance the load.

**API Gateway Analogy:** Now imagine a **maître d'** at a fancy restaurant. They check your reservation (authentication), verify you're dressed appropriately (authorization), take note of your food allergies (request transformation), seat you in the right section (routing), and keep track of how long each table has been eating (monitoring). They're doing intelligent work, not just directing traffic.

```
LOAD BALANCER:                    API GATEWAY:
  
  Client                             Client
    |                                  |
    v                                  v
+----------+                     +----------+
|   Load   |  (Just routes)      |   API    |  (Auth, rate limit,
| Balancer |  (Layer 4 or 7)     | Gateway  |   routing, transform,
+----------+  (No auth, no biz   +----------+   logging, caching,
    |          logic)                 |          aggregation)
    |                                 |
  +-+-+---+                       +-+-+---+
  |   |   |                       |   |   |
 [S] [S] [S]                    [Svc][Svc][Svc]
 Same     Same                   Diff  Diff  Diff
 service  service                service service service
```

| Feature | Load Balancer | API Gateway |
|---|---|---|
| Primary purpose | Distribute traffic evenly | Manage API traffic intelligently |
| Operates at | L4 (TCP) or L7 (HTTP) | L7 (HTTP/HTTPS) exclusively |
| Authentication | No | Yes |
| Rate limiting | Basic or none | Yes, sophisticated |
| Request transformation | No | Yes |
| Response aggregation | No | Yes |
| Protocol translation | No | Yes |
| Routing logic | Round-robin, least-connections | Path-based, header-based, business rules |
| SSL termination | Sometimes | Yes, always |
| Caching | No | Yes |
| Typical latency added | ~1ms | ~5-20ms |
| Handles | Same service, multiple instances | Different services, different purposes |

**The key insight:** A load balancer routes to multiple instances of the **same** service to spread load. An API Gateway routes to many **different** services based on what the request is asking for. They are complementary — you often have both: the API Gateway routes to different services, and a load balancer sits in front of each service cluster to distribute requests across instances.

```
COMBINED ARCHITECTURE:

Client --> [API Gateway] --> [Load Balancer A] --> [User Service Pod 1]
                                                --> [User Service Pod 2]
                                                --> [User Service Pod 3]
                        --> [Load Balancer B] --> [Order Service Pod 1]
                                              --> [Order Service Pod 2]
                        --> [Load Balancer C] --> [Payment Service Pod 1]
                                              --> [Payment Service Pod 2]
```

---

## Core Functions

### 1. Routing

The most basic job. When a request comes in for `/api/users/123`, the gateway knows to send it to the user service. When a request comes in for `/api/orders/456`, it goes to the order service. This routing is usually configured as a table of rules.

```
Routing Table Example:
  
  /api/users/*       --> user-service:8001
  /api/orders/*      --> order-service:8002
  /api/payments/*    --> payment-service:8003
  /api/inventory/*   --> inventory-service:8004
  /api/products/*    --> product-service:8005
  /api/v1/*          --> legacy-service:8006
  /api/v2/*          --> new-service:8007
```

### 2. Authentication and Authorization

The gateway validates that the caller is who they claim to be (authentication) and that they have permission to do what they're asking (authorization).

**How it works:**
- Client sends a request with a JWT token in the `Authorization: Bearer <token>` header
- Gateway validates the token signature against the public key of your identity provider
- If valid, gateway extracts user info (user ID, roles) and passes it to the backend service
- If invalid, gateway returns 401 Unauthorized — the request never reaches the backend

This means your individual microservices don't need to implement auth logic. They can trust that any request reaching them has already been authenticated.

### 3. Rate Limiting

Rate limiting protects your services from being overwhelmed. It's like a nightclub bouncer who only lets in a certain number of people per minute.

Different strategies:
- **Per-user:** User X can make 100 requests per minute
- **Per API key:** This API key can make 1000 requests per day
- **Per IP:** This IP address is limited to 60 requests per minute
- **Per endpoint:** The `/search` endpoint can handle 500 requests per second total

When a client exceeds the limit, the gateway returns `429 Too Many Requests` with a `Retry-After` header.

### 4. Request/Response Transformation

Sometimes the format a client expects and the format a backend service provides don't match. The gateway can transform both.

**Request transformation examples:**
- Add a header: inject `X-User-ID: 12345` so the backend knows who's calling without the backend parsing the JWT
- Remove a header: strip out internal headers before forwarding to the backend
- Rewrite a URL: translate `/api/v2/users` to `/internal/v3/accounts`
- Convert body format: translate a REST JSON body to a gRPC protobuf message

**Response transformation examples:**
- Filter fields: remove sensitive fields from the response before sending to the client
- Rename fields: translate `user_id` from the backend to `userId` for the frontend
- Add fields: inject metadata like response time or gateway version

### 5. SSL Termination

SSL (HTTPS) encryption has a cost — every packet must be encrypted/decrypted. If every single service in your cluster had to handle SSL, that's a lot of overhead multiplied by many services.

SSL Termination means the API Gateway handles the SSL connection from the client, decrypts it, and then communicates with backend services over plain HTTP on your internal (trusted) network. This is safe because your internal network is private, and it offloads SSL processing from your services.

```
Internet (encrypted HTTPS)  |  Internal network (plain HTTP)
                             |
Client <---HTTPS TLS--> [API Gateway] <---HTTP---> [Services]
                             |
                         SSL terminated here.
                         Internal traffic is plain.
```

### 6. Logging, Monitoring, and Tracing

Every request flowing through the gateway can be logged in one place. This gives you:
- A single audit log for compliance
- Centralized error tracking
- Latency metrics for every API call
- Distributed tracing headers (correlation IDs) injected into every request

### 7. Circuit Breaking

If a downstream service is failing, the gateway can detect this and stop sending requests to it for a period. Instead of piling up failed requests and timeouts, the gateway immediately returns an error (or a cached fallback response) while the service recovers. This is the **circuit breaker pattern** — prevents cascading failures.

```
Circuit Breaker States:

CLOSED (normal):                 OPEN (service failing):
Client -> Gateway -> Service     Client -> Gateway -> [Error/Fallback]
                                                     (no request sent)

HALF-OPEN (testing recovery):
Client -> Gateway -> [Try one request]
                  -> Success? -> Back to CLOSED
                  -> Failure? -> Back to OPEN
```

---

## Backend For Frontend (BFF) Pattern

The BFF pattern solves a specific problem: different clients have wildly different needs from the same data.

**The Problem:** A mobile app on a small screen with limited battery needs small, efficient payloads. A desktop web app needs rich data for a full-page layout. A smart TV app needs a different data shape entirely. An internal admin panel needs data that's not available to regular users.

If you have one generic API, you end up with one of two bad outcomes:
1. **Too much data:** You return everything and every client filters what it needs. Mobile apps download megabytes of data they'll never display.
2. **Too little data:** You return the bare minimum and desktop apps have to make multiple calls to build up what they need.

**The BFF Solution:** Create a separate gateway (or gateway route) for each type of client. Each BFF is tailored to the exact needs of its client.

```
BFF Architecture:

+----------+      +------------------+
| Mobile   |----->|  Mobile BFF      |
|   App    |      | (compressed,     |
+----------+      |  minimal fields, |
                  |  battery-friendly)|
                  +--------+---------+
                           |
+----------+      +--------+---------+      +------------------+
|  Web App |----->|    Web BFF       |----->|  Shared Backend  |
+----------+      | (rich data,      |      |  Microservices   |
                  |  full fields,    |      |                  |
                  |  complex queries)|      | user-service     |
                  +--------+---------+      | order-service    |
                           |               | product-service  |
+----------+      +--------+---------+      | payment-service  |
|  Smart   |----->|   TV BFF         |      +------------------+
|  TV App  |      | (image-heavy,    |
+----------+      |  simplified nav) |
                  +------------------+

+----------+      +------------------+
|  Admin   |----->|   Admin BFF      |
|  Panel   |      | (full access,    |
+----------+      |  audit fields,   |
                  |  bulk operations)|
                  +------------------+
```

**BFF Benefits:**
- Each client team can optimize their gateway independently
- Mobile team can optimize for bandwidth without affecting web team
- Different security policies per client type
- Easier to version per client

**BFF Trade-offs:**
- More code to maintain — you now have multiple gateways
- Risk of duplication — common logic (auth, logging) might be repeated
- More infrastructure to deploy and monitor

| Aspect | Single Gateway | BFF Pattern |
|---|---|---|
| Simplicity | High — one thing to maintain | Lower — multiple gateways |
| Client optimization | Hard — one size fits all | Easy — tailored per client |
| Code duplication | None | Possible, use shared libraries |
| Team ownership | Shared/platform team | Each client team owns theirs |
| Best for | Small teams, few client types | Large teams, many client types |

---

## API Gateway vs Service Mesh

This is another common source of confusion. Both involve network-level infrastructure, but they solve different problems at different layers.

**Simple way to think about it:**
- **API Gateway:** The border between your system and the outside world (north-south traffic)
- **Service Mesh:** The network layer between services inside your system (east-west traffic)

```
                          INTERNET
                              |
                              v
                      [API GATEWAY]           <-- Controls what gets IN
                      (auth, rate limit,          and what goes OUT
                       routing, SSL)
                              |
            +-----------------+-----------------+
            |                 |                 |
            v                 v                 v
      [user-service]   [order-service]   [payment-service]
            ^   |             ^  |              ^  |
            |   v             |  v              |  v
       [sidecar]          [sidecar]          [sidecar]
            |                 |                 |
            +--------SERVICE MESH---------------+
                   (mTLS, retries, circuit breaking,
                    observability, traffic shaping
                    between services)
```

| Concern | API Gateway | Service Mesh |
|---|---|---|
| Traffic direction | North-South (external to internal) | East-West (service to service) |
| Authentication | External JWT, API keys, OAuth | Mutual TLS between services |
| Scope | At the edge | Inside the cluster |
| Examples | Kong, AWS API Gateway, Nginx | Istio, Linkerd, Consul Connect |
| Operates as | Standalone proxy | Sidecar proxy per pod |
| Configuration | Centralized | Distributed (per pod) |
| Purpose | API management | Service-to-service reliability |

**They're complementary, not competing.** A mature microservices architecture uses both:
- API Gateway at the edge handles external traffic
- Service Mesh handles internal service communication

You can start with just an API Gateway (simpler), and add a Service Mesh later when your internal service communication complexity grows.

---

## AWS API Gateway

AWS API Gateway is Amazon's fully managed API Gateway service. You don't manage any servers — you configure it and AWS handles scaling, availability, and infrastructure.

### How It Works

```
AWS API Gateway Architecture:

                        +---------------------------+
                        |       API Gateway         |
Client HTTPS Request -> |                           |
  POST /users           |  1. Authenticate (Cognito |
  GET  /orders          |     or Lambda authorizer) |
  PUT  /products        |  2. Route to integration  |
                        |  3. Transform request     |
                        |  4. Forward to backend    |
                        |  5. Transform response    |
                        |  6. Return to client      |
                        +---------------------------+
                               |          |
                   +-----------+          +-----------+
                   |                                  |
          +--------v-------+              +-----------v------+
          |  AWS Lambda    |              |   HTTP endpoint  |
          |  Function      |              |   (ECS, EC2,     |
          |  (serverless)  |              |   on-premise)    |
          +----------------+              +------------------+
```

### Integration Types

**1. Lambda Integration (most common)**

The gateway receives the HTTP request, serializes it as a JSON event, and invokes a Lambda function. The Lambda does the work and returns a response, which the gateway serializes back to HTTP.

```
HTTP Request -> API Gateway -> Lambda Event:
{
  "httpMethod": "POST",
  "path": "/users",
  "headers": { "Authorization": "Bearer xyz..." },
  "body": "{\"name\": \"Alice\"}",
  "queryStringParameters": null
}

Lambda Response -> API Gateway -> HTTP Response:
{
  "statusCode": 201,
  "headers": { "Content-Type": "application/json" },
  "body": "{\"id\": \"user_123\", \"name\": \"Alice\"}"
}
```

**2. HTTP Integration**

Proxy requests to any HTTP endpoint — could be an ECS service, an EC2 instance, or even an on-premise server (via Direct Connect or VPN).

**3. Mock Integration**

Return a fixed response without hitting any backend. Useful for testing and development.

### Key AWS API Gateway Features

| Feature | Description |
|---|---|
| Usage Plans | Set throttle and quota limits per API key (per customer billing) |
| API Keys | Issue keys to customers, track usage per key |
| Stages | Deploy the same API to different environments (dev/staging/prod) |
| Canary Deployments | Route a percentage of traffic to a new version |
| Request Validators | Validate request body, headers, params before hitting Lambda |
| Custom Domain Names | Map your domain to the gateway instead of using the AWS URL |
| WAF Integration | Attach AWS WAF for DDoS protection and IP blocking |
| VPC Link | Route through a private VPC link to internal services |
| Caching | Built-in response cache, configurable TTL and invalidation |

### Pricing Model

AWS API Gateway charges per API call plus data transfer. No upfront cost. For serverless architectures (Lambda + API Gateway), you pay only when requests come in.

---

## Popular API Gateway Tools

### Kong

Kong is one of the most popular open-source API Gateways. It's built on top of Nginx and Lua, and extended through plugins.

```
Kong Architecture:

        +----------+       +----------+       +----------+
Clients |  Kong    |       |  Kong    |       |  Kong    |
  -->   |  Node 1  |  <--> |  Node 2  |  <--> |  Node 3  |
        +----------+       +----------+       +----------+
              |                  |                  |
              +------------------+------------------+
                                 |
                         +-------v------+
                         | PostgreSQL / |
                         | Cassandra    |
                         | (config DB)  |
                         +--------------+
```

**Kong Plugins (examples):**
- `rate-limiting` — token bucket or sliding window rate limiting
- `jwt` — validates JWT tokens
- `oauth2` — full OAuth2 server
- `key-auth` — API key validation
- `cors` — Cross-Origin Resource Sharing headers
- `prometheus` — exports metrics for Prometheus/Grafana
- `zipkin` — distributed tracing
- `request-transformer` — add/remove/rename headers and body fields
- `response-transformer` — modify responses

### Apigee (Google Cloud)

Apigee is an enterprise-grade API management platform. It's designed for large organizations that need sophisticated API lifecycle management — developer portals, API monetization, detailed analytics, and policy enforcement.

- Full-featured developer portal (docs, sandboxes, API keys)
- API monetization (charge per call, per tier)
- Advanced analytics and dashboards
- Policy-based programming model (XML-based policies)
- Acquired by Google, now deeply integrated with GCP

### Nginx as an API Gateway

Nginx is primarily a web server and reverse proxy, but it can function as an API Gateway with the right configuration and modules.

```nginx
# Nginx as API Gateway example
upstream user_service {
    server user-service-1:8001;
    server user-service-2:8001;
}

upstream order_service {
    server order-service-1:8002;
    server order-service-2:8002;
}

server {
    listen 443 ssl;
    server_name api.example.com;
    
    # SSL termination
    ssl_certificate /etc/nginx/certs/cert.pem;
    ssl_certificate_key /etc/nginx/certs/key.pem;
    
    # Rate limiting
    limit_req_zone $binary_remote_addr zone=api:10m rate=100r/m;
    
    location /api/users/ {
        limit_req zone=api burst=20;
        proxy_pass http://user_service;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header Authorization $http_authorization;
    }
    
    location /api/orders/ {
        limit_req zone=api burst=20;
        proxy_pass http://order_service;
    }
}
```

**Nginx tradeoffs:** Very fast and lightweight, but you write configuration in Nginx config syntax (no GUI, no admin API). Authentication requires additional modules (like `ngx_http_auth_request_module`). Best for teams comfortable with config-as-code.

| Tool | Best For | Pricing | Language |
|---|---|---|---|
| Kong | Mid-to-large companies, plugin ecosystem | Free (open source) + Enterprise | Lua/Go |
| Apigee | Enterprise, API monetization, dev portals | GCP pricing (expensive) | XML policies |
| Nginx | High-performance, config-driven, simple | Free (open source) + NGINX Plus | Nginx config |
| AWS API Gateway | AWS-native, serverless architectures | Pay-per-request | No code (managed) |
| Traefik | Kubernetes-native, container environments | Free (open source) + Enterprise | YAML/TOML |
| Envoy | High-performance, used in service meshes | Free (open source) | YAML |

---

## High Availability

The API Gateway is the entry point for all traffic. If it goes down, **everything** goes down. This makes it a critical single point of failure that must be engineered for high availability.

### Strategy 1: Multiple Gateway Instances + Load Balancer

Don't run one API Gateway — run many, and put a load balancer (like AWS ALB or GCP Load Balancer) in front of them.

```
DNS (api.example.com)
          |
          v
+------------------+
|  Cloud Load      |  (AWS ALB, GCP LB, or hardware LB)
|  Balancer        |  -- health checks gateways
|  (HA itself)     |  -- routes to healthy instances
+------------------+
       |    |    |
       v    v    v
   [GW-1] [GW-2] [GW-3]   <-- Multiple gateway instances
                              (stateless, identical config)
```

The load balancer itself must also be HA. Cloud load balancers (AWS ALB, GCP LB) are managed and inherently highly available — the cloud provider runs multiple instances behind the scenes.

### Strategy 2: Multi-Region Deployment

Deploy gateways in multiple geographic regions. If an entire AWS region goes down (rare but happens), traffic fails over to another region.

```
              DNS with Geo-routing / Health checks
                     (Route53, Cloudflare)
                         /           \
                        /             \
             [US-EAST Region]    [EU-WEST Region]
             [API Gateway Cluster]  [API Gateway Cluster]
                    |                      |
             [US Services]          [EU Services]
```

### Strategy 3: Stateless Gateway Design

API Gateways should be **stateless**. Session state, caching, and rate limit counters should live in external stores (Redis, Memcached), not in the gateway process itself. This means:
- Any gateway instance can handle any request
- You can kill and replace gateway instances without data loss
- Horizontal scaling is trivial — add more instances

```
Stateless Gateway with Shared State:

[GW-1]  [GW-2]  [GW-3]
  |       |       |
  +-------+-------+
          |
    +-----v-----+
    |   Redis   |   <-- Rate limit counters, cached tokens
    |  Cluster  |       shared across all gateway instances
    |   (HA)    |
    +-----------+
```

### Strategy 4: Health Checks and Auto-Healing

Configure the load balancer to health-check each gateway instance. If a gateway instance fails its health check (stops responding to `/health`), the load balancer stops routing to it and the orchestration system (Kubernetes, ECS) replaces it.

---

## Caching at the Gateway Level

The API Gateway sits in the perfect position to cache responses — after auth/validation but before hitting the backend. This reduces load on your services and speeds up responses dramatically.

**What to cache:**
- Read-heavy data that changes infrequently (product catalog, user profiles)
- Expensive queries (recommendation results, aggregated reports)
- Third-party API responses (avoid re-fetching from external APIs)

**What NOT to cache:**
- Write operations (POST, PUT, DELETE) — these should always hit the backend
- User-specific sensitive data — unless you key the cache by user ID
- Real-time data that must always be fresh (stock prices, inventory counts)

```
Cache Hit Flow (fast):

Client -> [API Gateway] -> [Cache] -> Response returned immediately
                              (no backend hit!)

Cache Miss Flow (normal):

Client -> [API Gateway] -> [Cache: MISS]
                        -> [Backend Service]
                        -> [Store in Cache with TTL]
                        -> Response returned to client
```

### Cache Key Design

The cache key determines what gets stored and what gets retrieved. A bad cache key causes bugs:

```
WRONG cache key (too broad):
  Key: "/api/products"
  Problem: User A and User B get same response even if they have
           different permissions or currencies

RIGHT cache key (includes relevant context):
  Key: "/api/products?category=electronics&currency=USD&region=us-east"
  Or for user-specific: "/api/cart/{user_id}"
```

### Cache Invalidation

This is the hard part. When the underlying data changes, how do you clear the cached version?

**Strategies:**
- **TTL (Time-To-Live):** Cache expires automatically after N seconds. Simple, but stale data can persist up to TTL duration.
- **Event-based invalidation:** When a service updates data, it publishes an event. The gateway listens and clears the relevant cache entries.
- **Cache-aside:** The gateway never writes to cache; the backend service writes to both the database and cache simultaneously.

---

## Protocol Translation

One of the most powerful features of an API Gateway is translating between different protocols so clients and services can evolve independently.

### REST to gRPC Translation

**Why this matters:** gRPC is significantly faster than REST for internal service communication. But browsers and mobile apps don't natively support gRPC (HTTP/2 with binary protobuf). The API Gateway bridges the gap.

```
Client (HTTP/1.1 REST + JSON)
          |
          v
+-------------------+
|    API Gateway    |
|                   |
|  Deserialize JSON |
|  Serialize to     |
|  Protobuf         |
|  Switch to HTTP/2 |
+-------------------+
          |
          v
Internal Service (gRPC + Protobuf)
(faster, binary, streaming capable)
```

### HTTP to WebSocket

REST is request-response — the client asks, the server answers, connection closes. WebSocket is a persistent, bidirectional connection — both sides can send messages anytime.

The API Gateway can upgrade HTTP connections to WebSocket for specific routes, allowing clients to make a standard HTTP request that gets transparently upgraded to a WebSocket connection to the backend real-time service.

```
Client                API Gateway              Chat Service
  |                        |                       |
  |-- HTTP Upgrade req --> |                       |
  |                        |-- WebSocket connect ->|
  |<-- 101 Switching -----  |                       |
  |                        |                       |
  |<------- message ------  |<------ message -------|
  |-------- message ------> |-------> message ----->|
  |        (bidirectional, persistent connection)   |
```

### SOAP to REST Translation

Many enterprises have decades-old SOAP/XML services. Rather than rewriting them, the API Gateway can accept modern REST/JSON requests from new clients and translate them to SOAP/XML for the legacy backend.

---

## GraphQL as an API Gateway Pattern

GraphQL can serve as an API Gateway of sorts — specifically as a data aggregation layer. Instead of having multiple REST endpoints, you have one GraphQL endpoint where clients can ask for exactly the data they need.

```
Traditional REST (over-fetching):
GET /users/123     --> Returns ALL user fields (200+ fields)
GET /orders/456    --> Returns ALL order fields (150+ fields)
                       Client uses 10 fields total, ignores the rest

GraphQL (fetch exactly what you need):
POST /graphql
{
  "query": "{ user(id: 123) { name email } order(id: 456) { status total } }"
}
--> Returns ONLY: name, email, status, total
    Single request, no over-fetching, no under-fetching
```

### GraphQL Federation — Gateway-Level Architecture

Apollo Federation is a powerful pattern where you have multiple GraphQL services (one per domain), and a central **Gateway** stitches them together into a single unified GraphQL schema.

```
GraphQL Gateway Architecture (Apollo Federation):

Client --> [GraphQL Gateway / Apollo Router]
                    |
         +----------+----------+
         |          |          |
    [User Graph]  [Order Graph] [Product Graph]
         |          |          |
    user-service  order-service  product-service
```

When a client query touches multiple domains, the gateway automatically:
1. Parses the query
2. Identifies which subgraphs can resolve which fields
3. Plans the optimal execution order (parallel when possible)
4. Fetches from each subgraph
5. Merges the results
6. Returns a single response

**GraphQL as Gateway: Pros and Cons**

| Pros | Cons |
|---|---|
| No over-fetching or under-fetching | N+1 query problem (without DataLoader) |
| Single endpoint for all data | Complex caching (each query is unique) |
| Self-documenting schema (introspection) | Learning curve for teams used to REST |
| Strong typing catches errors early | Unbounded queries can overload backend |
| Flexible — clients evolve without API changes | File uploads are awkward |

---

## Security at the API Gateway

The API Gateway is your security perimeter. Implement security here once, rather than in every microservice.

### JWT Validation

JSON Web Tokens are the most common way to authenticate API calls. A JWT is a signed token containing claims about the user.

```
JWT Structure:
  header.payload.signature

  Header: {"alg": "RS256", "typ": "JWT"}
  Payload: {
    "sub": "user_123",
    "email": "alice@example.com",
    "roles": ["user", "admin"],
    "iat": 1718000000,
    "exp": 1718003600
  }
  Signature: (signed with private key, verified with public key)
```

**Gateway JWT validation flow:**
1. Client sends `Authorization: Bearer <jwt_token>`
2. Gateway extracts the token
3. Gateway verifies the signature using the IdP's public key (or JWKS endpoint)
4. Gateway checks `exp` claim — is the token expired?
5. Gateway checks `iss` claim — is this from a trusted issuer?
6. Gateway extracts `sub`, `roles`, and other claims
7. Gateway adds claims as headers (`X-User-ID`, `X-User-Roles`) to the forwarded request
8. Backend services trust these headers — no need to re-validate the JWT

### OAuth2 Token Introspection

For OAuth2 opaque tokens (not JWTs), the gateway calls the authorization server's introspection endpoint to validate the token and get its metadata.

```
Token Introspection Flow:

Client --> [API Gateway] ---> [Auth Server /introspect]
                                    |
                              {"active": true,
                               "sub": "user_123",
                               "scope": "read write",
                               "exp": 1718003600}
                                    |
            [Cache token result]   <+
            (avoid calling auth server on every request)
            [Forward to backend with user context]
```

### API Keys

API keys are simpler than OAuth2/JWT but useful for server-to-server integrations or third-party access.

- Keys are generated and stored by the gateway
- Each key is associated with a customer, plan, and set of permissions
- Gateway validates the key on every request
- Rate limits are tracked per key
- Keys can be revoked instantly

### Defense in Depth at the Gateway

```
Layers of Security at the API Gateway:

Request arrives
      |
      v
+-- IP Allowlist/Blocklist --+   Block known bad actors by IP
      |
      v
+-- DDoS Protection ---------+   Rate limit by IP before even parsing
      |
      v
+-- SSL/TLS Termination -----+   Decrypt HTTPS
      |
      v
+-- WAF (Web App Firewall) --+   Block SQLi, XSS, etc.
      |
      v
+-- Authentication ----------+   JWT/OAuth2/API Key validation
      |
      v
+-- Authorization -----------+   Does this user have permission for this resource?
      |
      v
+-- Rate Limiting -----------+   Is this user within their quota?
      |
      v
+-- Request Validation ------+   Does the request match the expected schema?
      |
      v
Forward to backend service (safe!)
```

---

## Netflix Zuul

Netflix is one of the most iconic microservices stories. In 2007, they were a DVD-by-mail company with a monolithic application running on a single database. By 2016, they had hundreds of microservices serving 83 million subscribers. Zuul was their API Gateway.

### Zuul 1 (2013 — Blocking I/O)

Zuul 1 is built on a filter chain model. Every incoming request passes through a pipeline of filters:

```
Zuul 1 Filter Pipeline:

HTTP Request
     |
     v
+------------------+
| PRE Filters      |  (Auth, rate limiting, logging, routing decision)
+------------------+
     |
     v
+------------------+
| ROUTING Filters  |  (Forward request to the origin server)
+------------------+
     |
     v
+------------------+
| POST Filters     |  (Add headers to response, logging, metrics)
+------------------+
     |
     v
+------------------+
| ERROR Filters    |  (Handle any filter or routing error)
+------------------+
     |
     v
HTTP Response to Client
```

Zuul 1 runs on a thread-per-connection model. Each incoming HTTP connection gets a thread from a thread pool. This is simple and easy to reason about, but threads are expensive — you need one thread per concurrent connection, which limits scalability.

### The Problem Netflix Faced

Netflix handles millions of requests per second. With 1 thread per connection, you need millions of threads to handle a spike. Threads consume memory (~1MB each) and the OS context-switches between them — extremely expensive at scale.

When a backend service is slow (common — some recommendation queries take seconds), threads sit blocked waiting for the response. You run out of threads. New requests can't be accepted. The gateway crashes.

### Zuul 2 (2018 — Non-Blocking Async I/O)

Netflix rewrote Zuul from scratch using Netty (a non-blocking I/O framework for Java). Instead of one thread per connection, Zuul 2 uses an event loop model:

- A small number of threads (typically CPU count x 2) handle all connections
- When a request is waiting for a backend response, the thread moves to the next request
- When the response arrives, a callback fires and the thread processes the response
- No thread sits idle waiting

```
Zuul 2 Event Loop Model:

             Event Loop Thread 1           Event Loop Thread 2
                  |                               |
  Handle Req A    |    Req A waits for backend    |    Handle Req B
       |          |         (non-blocking)        |         |
       v          |                               v         |
  [Parse A]       |    [Parse B]                  |    [Parse B done]
       |          |         |                     |         |
  [Route A] ---async send-->|                     |    [Route B] -async->
       |          |         |                     |         |
  (thread free)  <--response arrives for A ---   <-- response B
       |          |         |                     |         |
  [Send Response A]         |                 [Send Response B]
```

This model can handle hundreds of thousands of concurrent connections with the same number of threads that Zuul 1 needed for thousands.

### Netflix's Key Contributions Through Zuul

- **Hystrix integration:** Circuit breakers on every downstream call
- **Ribbon:** Client-side load balancing to backend services
- **Eureka:** Service discovery — Zuul asks Eureka "where is the user-service?" instead of hardcoding addresses
- **A/B testing:** Route 10% of traffic to a new version of a service
- **Canary deployments:** Gradually roll out new code with confidence

---

## API Gateway Anti-Patterns

Knowing what NOT to do is as important as knowing what to do.

### Anti-Pattern 1: Putting Business Logic in the Gateway

**The mistake:** Using the gateway as a place to compute things, apply business rules, or make decisions beyond routing.

```
BAD: Gateway decides pricing based on user tier, location, and promotions
     Gateway calculates shipping cost
     Gateway validates complex business rules

GOOD: Gateway authenticates, routes, rate limits, and transforms format.
      Business logic lives in backend services.
```

**Why it's bad:** The gateway becomes a bottleneck. It's hard to test. Deploying business logic changes requires gateway deployments. The gateway team becomes a dependency for every feature team.

### Anti-Pattern 2: Too Many Hops Through the Gateway

**The mistake:** Internal services call each other through the public API Gateway.

```
BAD:
order-service --> [API Gateway] --> user-service
                  (crosses the network boundary twice,
                   adds latency, wastes gateway capacity)

GOOD:
order-service --> user-service  (direct internal call, or via service mesh)
```

The API Gateway is for external traffic. Internal service-to-service calls should use direct internal routes.

### Anti-Pattern 3: The "God Gateway" — One Gateway for Everything

**The mistake:** One gateway that handles every type of client, every protocol, every business domain — and the config becomes thousands of lines of rules that nobody understands.

**Why it's bad:** It becomes a monolith at the edge. Changes are risky. Any misconfiguration affects all traffic. The team managing it becomes a bottleneck.

**Solution:** The BFF pattern (separate gateways per client type), or domain-specific gateways.

### Anti-Pattern 4: No Circuit Breaking

**The mistake:** The gateway blindly forwards requests to backend services even when they're known to be failing.

```
BAD: Backend is down. Gateway keeps forwarding. 
     Requests pile up. Timeouts accumulate. 
     Client experience: 30-second hangs.

GOOD: Circuit breaker opens after N failures.
      Gateway immediately returns 503 with a clear error.
      Client experience: instant failure, can retry or show error.
```

### Anti-Pattern 5: Synchronous Aggregation of Slow Services

**The mistake:** The gateway waits for all backend calls to complete before responding, even when some are fast and some are slow.

```
BAD: Gateway calls 5 services sequentially.
     Each takes 200ms. Total: 1 second.

ALSO BAD: Gateway calls 5 services in parallel,
          but waits for ALL of them.
          If one takes 5 seconds, response takes 5 seconds.

GOOD: Parallel calls with timeouts and fallbacks.
      If recommendation-service takes >500ms, 
      return without recommendations rather than waiting.
```

### Anti-Pattern 6: Caching Everything Indiscriminately

**The mistake:** Turning on caching for all endpoints without thinking about what can safely be cached.

Problems this causes:
- POST requests cached → duplicate operations suppressed
- User A's private data returned to User B (missing user-specific cache key)
- Stale data served long after the data has changed

### Anti-Pattern 7: No Versioning Strategy

**The mistake:** Changing the API without versioning, breaking all existing clients.

**Solution:** Version your API from day one.

```
Good versioning:
  /api/v1/users  --> old behavior (maintained for existing clients)
  /api/v2/users  --> new behavior (new clients use this)

Gateway routes both, backend can serve both or translate.
You can deprecate v1 with advance notice.
```

---

## 🤖 AGENT DISCUSSION

*The following is a simulated Q&A between Agent-A (junior engineer) and Agent-B (senior engineer) to help solidify concepts through conversation.*

---

**Agent-A:** I keep hearing "API Gateway" and "reverse proxy" used interchangeably. Are they the same thing?

**Agent-B:** They overlap but they're not the same. A reverse proxy is a more general term — it's any server that sits between clients and backend servers, forwarding requests. An API Gateway is a specialized kind of reverse proxy that's designed specifically for managing API traffic. It has auth, rate limiting, analytics, and transformation built in or as first-class features. Every API Gateway is a reverse proxy, but not every reverse proxy is an API Gateway. Nginx is a reverse proxy that can be configured to act like a gateway. Kong is purpose-built as an API Gateway.

---

**Agent-A:** When I look at our architecture, we have an API Gateway and Istio (service mesh). Is that redundant? Should we remove one?

**Agent-B:** No, don't remove either — they serve different traffic flows. Your API Gateway handles north-south traffic: requests coming in from the outside world. Istio handles east-west traffic: service-to-service calls within your cluster. The Gateway enforces external auth, rate limits external clients, and provides a stable external URL. Istio provides mutual TLS between your services, retries, circuit breaking, and observability for internal calls. They complement each other. Think of it like this: the API Gateway is the security checkpoint at the building entrance, and Istio is the badge-access system for internal rooms. You need both.

---

**Agent-A:** How does the API Gateway authenticate requests without introducing a huge latency hit? Calling the auth server on every request sounds slow.

**Agent-B:** Great question. For JWT tokens, the gateway doesn't need to call anything external — it just validates the token signature locally using the auth server's public key. It downloads the public key once (usually from a JWKS endpoint) and caches it. Signature verification is a local cryptographic operation that takes microseconds. For opaque OAuth tokens, you do need to call the introspection endpoint — but you cache the result. If token introspection returns that token XYZ is valid for user_123 with scope "read write" and expires in an hour, you cache that for say 5 minutes. 99% of requests hit the cache, not the auth server. The cache hit adds maybe 1ms (a Redis lookup).

---

**Agent-A:** What happens if the Redis cache for rate limiting goes down? Do all requests fail or do all requests go through?

**Agent-B:** This is a policy decision you have to make explicitly. The two options are "fail open" (allow requests if you can't check limits) and "fail closed" (deny requests if you can't check limits). Most production systems fail open for rate limiting — if Redis is down, you'd rather let traffic through than block everyone. The temporary risk of slightly more traffic is better than a full outage from your rate limiting system taking down your gateway. You should alert on the Redis failure and fix it quickly, but don't bring down your business waiting. For authentication, though, you'd typically fail closed — if you can't verify auth, reject the request. Different concerns, different policies.

---

**Agent-A:** We're building a mobile app and a web app. Do we really need two separate BFFs, or can we have the mobile app just filter the response from the web API?

**Agent-B:** You can start with one API and filter on the client side — many companies do. But as you scale, you'll feel the pain. Mobile apps on cellular networks download every byte you send. If your web response is 50KB and mobile only needs 5KB, you're wasting 90% of bandwidth and battery on every request. On a slow 3G connection in a developing market, that matters a lot. Also, over time the web app needs features that mobile doesn't need, and vice versa. They start diverging and you're constantly adding optional fields and special cases to the shared API. The BFF isn't mandatory from day one, but it's a natural evolution as your product matures. Start with one API, split when the pain is real.

---

**Agent-A:** How does Netflix know to route 5% of traffic to a canary deployment using Zuul?

**Agent-B:** Zuul has a routing filter that can be configured with traffic-splitting rules. You might say "5% of requests to /api/feed get routed to feed-service-v2, 95% go to feed-service-v1." The rule can be based on percentage, or smarter: maybe only internal Netflix employees (detected by a special header or employee user IDs) see the new version. Or only users in Canada test it first. This is how they can do experimentation and canary deployments on live traffic without having a separate testing environment. The routing filter checks the request context, applies the rules, and sets the destination. The actual load balancing to the right service instance is handled by Ribbon talking to Eureka.

---

**Agent-A:** What is the "thundering herd" problem with caching at the API Gateway, and how do you solve it?

**Agent-B:** Imagine a popular product page is cached and the cache expires at noon. At noon, thousands of requests all arrive at exactly the same time. They all miss the cache (cache is empty), they all hit the backend simultaneously — this is the thundering herd. Your backend, which was comfortably handling 10 requests/second via cache, suddenly gets 10,000 requests/second for a brief moment and collapses. Solutions: "cache stampede lock" — only one request is allowed through to the backend when cache misses, the others wait for that one to populate the cache. "Probabilistic early expiration" — randomly start refreshing the cache a little before expiration, so it never actually expires. "Background refresh" — on a near-expiration, the gateway serves the stale cached value and simultaneously triggers a background refresh. The client gets a fast response, the cache gets refreshed asynchronously.

---

**Agent-A:** You mentioned GraphQL as an API Gateway pattern. But GraphQL is a query language, not a gateway. How is that a "pattern"?

**Agent-B:** Think of it this way: a traditional REST API Gateway routes requests to different services based on the URL path. GraphQL as a gateway takes a different approach — clients describe exactly what data they want in a query, and the GraphQL layer figures out which backend services to call and how to assemble the response. In Apollo Federation, the GraphQL router acts as a gateway: it receives a query, analyzes which parts can be resolved by which subgraph (user-graph, product-graph, order-graph), executes them in parallel or sequence as needed, and merges the results. You're not calling user-service then order-service separately — you write one query and the GraphQL gateway handles the fan-out and aggregation. It's a different flavor of the same concept.

---

**Agent-A:** How do I handle WebSocket connections at the API Gateway? WebSockets are persistent connections — doesn't that mess up the stateless gateway model?

**Agent-B:** WebSockets are tricky because once a connection is established, it stays open. The gateway needs to maintain a mapping of which WebSocket connection is being proxied to which backend service. For this reason, WebSocket connections should stick to a specific gateway instance (sticky sessions) — you can't load-balance individual messages across multiple gateway instances because each gateway instance holds the WebSocket connection state. In practice, you often separate WebSocket traffic from REST traffic: WebSockets go to dedicated gateway instances or a dedicated real-time service, while REST API traffic goes to the regular stateless gateway cluster. AWS API Gateway supports WebSockets natively — it manages the connection and invokes Lambda functions on each message, which is a nice serverless abstraction.

---

**Agent-A:** What's the difference between a 401 and a 403 response from the API Gateway?

**Agent-B:** Classic interview question hiding in here. 401 Unauthorized means "I don't know who you are" — you haven't provided valid authentication credentials, or your token is expired/invalid. Think of it as "you haven't proven your identity." 403 Forbidden means "I know who you are, but you don't have permission for this resource." You've authenticated successfully (the gateway knows you're User Alice), but Alice doesn't have the `admin` role required to access `/admin/dashboard`. The naming is historically confusing — 401 should really be called "Unauthenticated" and 403 should be "Unauthorized" — but the status codes are standardized so we live with the confusion. API Gateways typically return 401 for JWT validation failures and 403 for authorization check failures.

---

**Agent-A:** If I put caching at the API Gateway, don't I also have caching in the service, and maybe in the database layer? Isn't that too many caches?

**Agent-B:** Multi-layer caching is intentional and good when done right. Each layer serves a different purpose. Database-level caching (query cache, index) reduces the cost of expensive SQL. Service-level caching (in-memory or Redis) reduces database calls for frequently accessed objects. API Gateway caching reduces the number of requests that even reach your services. They're not redundant — they're each catching traffic at different points and for different reasons. The danger is inconsistency: if data changes and you have 3 caches, you have to invalidate all 3. The answer is clear cache TTLs and event-driven invalidation. For truly real-time data, skip caching entirely or use very short TTLs (1-5 seconds). For mostly-static data (product catalog, config), use longer TTLs (minutes to hours) with explicit invalidation on writes.

---

**Agent-A:** How do you handle API versioning at the Gateway level? When do you break the API?

**Agent-B:** Best practice is to avoid breaking changes as long as possible. Breaking changes are things like: removing a field from the response, changing a field's type, changing a URL path, making a previously optional parameter required. Non-breaking changes (adding a new optional field, adding a new endpoint) can be deployed without versioning. When you must make a breaking change, you introduce a new version: `/api/v2`. The gateway routes both `/v1` and `/v2` simultaneously. You announce a deprecation timeline for v1 (typically 6-12 months for external APIs, 3-6 months for internal). After the timeline, you decommission v1. Some teams use header-based versioning (`Accept: application/vnd.myapi.v2+json`) instead of URL versioning, but URL versioning is easier to understand, test, and cache.

---

**Agent-A:** What's the latency overhead of an API Gateway? Is it significant?

**Agent-B:** It depends heavily on what the gateway is doing. A simple reverse proxy with no auth or transformation might add 1-3ms. A gateway doing JWT validation, rate limit check, request transform, and logging might add 10-30ms. For most human-facing applications, 20ms is imperceptible — your total page load is already 500ms+. For machine-to-machine calls or high-frequency trading systems, even 5ms matters. For those cases, people either bypass the gateway for internal calls (using service mesh instead) or use highly optimized gateways written in C/Rust. The Nginx-based gateways (Kong, Nginx Plus) are typically fastest because Nginx itself is extremely efficient. AWS API Gateway is managed but can add 10-50ms. Latency is a real consideration, but for most applications it's not the limiting factor.

---

**Agent-A:** What happens during a gateway deployment? If we push a new gateway config, does traffic drop?

**Agent-B:** Good production gateways are designed for zero-downtime deployments. The pattern is: run multiple gateway instances behind a load balancer. To deploy new config, update one instance at a time (rolling update). While instance 1 is being updated, instances 2 and 3 are still serving traffic. The load balancer detects when instance 1 is healthy with the new config, then updates instance 2, and so on. Zero downtime. In Kubernetes, this is a standard rolling deployment. The risk is config errors — a bad routing rule in the new config could cause 500 errors before you catch it. Solution: automated canary testing before rolling the change to all instances, and instant rollback capability. Tools like Argo Rollouts or Spinnaker can automate this.

---

**Agent-A:** When should I NOT use an API Gateway?

**Agent-B:** Good question — not every architecture needs one. If you have a monolith or a very simple microservices setup (3-4 services) where you control all the clients, the overhead of running and managing a gateway might not be worth it. A simple reverse proxy like Nginx might be enough. Also, if you're building an internal tool used only by your own backend services (no external clients), there's no need for a gateway — use a service mesh for internal routing. Where gateways shine is when you have: multiple client types (mobile, web, third-party), many microservices, external developers using your API (developer portal, API keys), or compliance requirements (centralized audit logging, PCI DSS). Start simple, add the gateway when the need is proven.

---

**Agent-A:** What's the difference between API Gateway "passthrough" mode and "proxy" mode?

**Agent-B:** In **proxy** mode (also called "pass-through integration"), the gateway forwards the original request to the backend almost unchanged. The backend receives the raw HTTP request, processes it, and the gateway passes the response back to the client. The backend has to deal with whatever format the client sends. In **integration** mode (or "mapping" mode), the gateway transforms the request before forwarding it. You can map request parameters to a specific format the backend expects, add headers, reshape the body. The backend always receives a consistent, well-defined format regardless of what the client sends. AWS API Gateway calls this the difference between "Lambda Proxy Integration" and "Lambda Custom Integration." Proxy is simpler to set up; custom integration gives you more control over what the backend receives.

---

**Agent-A:** How do you debug issues at the API Gateway? If a request fails, how do you know if the problem is at the gateway or in the backend service?

**Agent-B:** Distributed tracing is your best friend here. Inject a unique `X-Request-ID` or `X-Trace-ID` at the gateway for every incoming request. Log this ID at the gateway level with timing info. Forward this header to all backend services, which also log it. Now you can search for one trace ID across all your logs and reconstruct exactly what happened: "Gateway received request at T=0ms, forwarded to user-service at T=5ms, got response at T=45ms, sent response to client at T=50ms." If the response came back wrong, you can look at the user-service log for that trace ID and see what it returned. Also: enable detailed gateway logging in non-production environments. In production, sample 1-5% of requests for detailed logging to avoid logging costs while still having a sample for debugging. Tools like AWS X-Ray, Jaeger, or Datadog APM visualize these traces beautifully.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

### Q1: What is an API Gateway and what problems does it solve?

**Answer:**

An API Gateway is a server that acts as the single entry point for all client requests to a microservices backend. Think of it as the front desk receptionist of a large company — every visitor goes through reception rather than wandering to individual offices directly.

**Problems it solves:**

1. **Client complexity:** Without a gateway, every client must know the address of every microservice. When services change, all clients break. The gateway provides a stable external interface.

2. **Cross-cutting concerns:** Authentication, authorization, rate limiting, logging, and tracing need to happen for every request. Without a gateway, you duplicate this code in every service. The gateway handles these once, centrally.

3. **Protocol translation:** Clients speak REST; backends might speak gRPC or have SOAP legacy systems. The gateway translates between them.

4. **Response aggregation:** A single user-facing operation might require data from multiple services. The gateway can fan out to multiple services and merge responses, reducing client round trips.

5. **Security perimeter:** Backend services shouldn't be directly exposed to the internet. The gateway creates a controlled entry point where all traffic is inspected and validated.

---

### Q2: What is the difference between an API Gateway and a Load Balancer?

**Answer:**

A Load Balancer distributes traffic across multiple identical instances of the **same** service. Its job is simple: send this request to the least-busy copy of service X. It operates at Layer 4 (TCP) or basic Layer 7 (HTTP), with no understanding of the content or business meaning of the request.

An API Gateway routes traffic to many **different** services based on intelligent rules. It operates at Layer 7 (HTTP/HTTPS) and understands the content of requests. It can authenticate, authorize, rate limit, transform requests, aggregate responses, and route based on path, headers, or business logic.

**Key differences:**
- A Load Balancer routes to instances of one service; a Gateway routes to many different services.
- A Load Balancer has no auth; a Gateway is the auth checkpoint.
- A Load Balancer doesn't change requests; a Gateway can transform them.
- Latency added by a Load Balancer: ~1ms. By a Gateway: 5-30ms.

In practice, you use both: the API Gateway routes to different services, and each service has a Load Balancer distributing traffic across its instances.

---

### Q3: What is the Backend for Frontend (BFF) pattern? When would you use it?

**Answer:**

The BFF pattern is an architectural approach where instead of one generic API Gateway, you have a separate gateway (or gateway route) tailored for each type of client.

For example, an e-commerce company might have:
- **Mobile BFF:** Returns minimal, compressed responses optimized for cellular bandwidth and small screens
- **Web BFF:** Returns rich data with all fields needed for a full desktop layout
- **TV BFF:** Returns image-heavy content optimized for TV remote navigation

**Why it exists:** Different clients have radically different data needs. A generic API has to either return the maximum data every client might need (wasteful for mobile) or force clients to make multiple calls to assemble what they need (complex and slow).

**When to use it:**
- Multiple client types with genuinely different data requirements
- Large teams where each client team wants independence in API evolution
- Performance requirements differ dramatically between clients (mobile bandwidth vs desktop)

**When NOT to use it:**
- Small team maintaining one or two clients — overhead isn't worth it
- Clients that have largely the same data needs
- Early stage where shared API is simpler to build and evolve

---

### Q4: How does authentication work at the API Gateway level?

**Answer:**

Authentication at the API Gateway typically uses JWT (JSON Web Tokens) for modern stateless architectures.

**JWT validation flow:**
1. The client obtains a JWT from an identity provider (Auth0, Okta, Cognito, or your own)
2. The client sends the JWT in `Authorization: Bearer <token>` on every request
3. The gateway extracts the token and validates its cryptographic signature using the identity provider's public key (downloaded once and cached)
4. The gateway checks the `exp` (expiration) claim and the `iss` (issuer) claim
5. If valid, the gateway extracts user claims (user ID, roles, email) and injects them as HTTP headers for backend services
6. If invalid, the gateway returns 401 — the request never reaches the backend

**Why this is efficient:** JWT validation is a local cryptographic operation (no network call required). The public key is cached. This adds microseconds, not milliseconds.

For opaque OAuth2 tokens, the gateway calls the authorization server's introspection endpoint and caches the result. Cache TTL is set shorter than token expiration so revoked tokens are detected within the cache window.

**Result:** Backend services receive pre-validated requests with user context in trusted headers. They don't need to implement auth themselves.

---

### Q5: How would you make an API Gateway highly available? What are the risks of it being a single point of failure?

**Answer:**

An API Gateway is the entry point for all traffic. If it fails, the entire application is unreachable. Making it highly available is non-negotiable for production systems.

**Strategies:**

1. **Multiple instances + Load Balancer:** Run 3+ gateway instances behind a cloud load balancer (AWS ALB, GCP LB). The load balancer health-checks each gateway and routes only to healthy instances. If one gateway instance fails, the load balancer removes it and traffic flows to the remaining instances.

2. **Stateless gateway design:** Gateway instances must be stateless. Rate limit counters, cached tokens, and session data live in an external Redis cluster (itself HA). This allows any gateway instance to handle any request — you can scale up, scale down, and replace instances freely.

3. **Multi-region deployment:** Deploy gateway clusters in multiple AWS/GCP regions. Use DNS-based routing (Route53, Cloudflare) with health checks to failover between regions.

4. **Auto-healing via orchestration:** In Kubernetes, the Deployment controller automatically replaces unhealthy gateway pods. In ECS, similar auto-replacement applies.

5. **Graceful deployments:** Use rolling deployments so gateway updates happen one instance at a time, with health checks before continuing.

**The remaining risk:** The load balancer itself is a potential point of failure, but cloud load balancers (ALB, GLB) are inherently HA — the cloud provider runs multiple instances under the hood.

---

### Q6: Explain API Gateway vs Service Mesh. Where does each belong?

**Answer:**

These two technologies address network concerns at different layers:

**API Gateway (North-South traffic):**
- Handles requests coming FROM the outside world INTO your system
- Manages external authentication (JWT from users, API keys for partners)
- Enforces rate limits on external clients
- Provides a stable external URL that decouples clients from internal service topology
- Examples: Kong, AWS API Gateway, Apigee, Nginx

**Service Mesh (East-West traffic):**
- Handles requests BETWEEN services inside your system
- Provides mutual TLS (mTLS) — services authenticate each other with certificates
- Implements retries, timeouts, circuit breaking for internal calls
- Provides observability (distributed tracing) for internal traffic
- Runs as sidecar proxies deployed alongside each service pod
- Examples: Istio, Linkerd, Consul Connect

**They are complementary, not competing:**

A mature microservices platform uses both:
- All external traffic enters through the API Gateway
- Service-to-service traffic is handled by the service mesh

Think of the API Gateway as the border checkpoint between countries (external to internal) and the service mesh as the roads and traffic lights within the country (internal to internal).

---

### Q7: What is protocol translation in an API Gateway, and give a real-world example?

**Answer:**

Protocol translation is the ability of the API Gateway to accept a request in one protocol and forward it to a backend using a completely different protocol.

**Real-world example — REST to gRPC:**

Your mobile app speaks REST/JSON over HTTP/1.1 because that's what mobile frameworks natively support. Your backend services speak gRPC (binary protobuf over HTTP/2) because it's 5-10x faster for internal communication.

Without translation: You'd have to expose gRPC to the mobile app, requiring gRPC client libraries, making your mobile app more complex, and you'd lose the human-readable JSON you need for debugging.

With the API Gateway translating:
1. Mobile app sends: `POST /api/users HTTP/1.1` with JSON body
2. Gateway receives the REST request, deserializes JSON
3. Gateway serializes the data to protobuf (gRPC's binary format)
4. Gateway makes a gRPC call to user-service over HTTP/2
5. user-service responds with protobuf
6. Gateway deserializes protobuf back to JSON
7. Mobile app receives a normal REST/JSON response

The mobile app knows nothing about gRPC. The user-service knows nothing about REST. The gateway bridges the two.

Other translation examples: HTTP to WebSocket (for real-time features), REST to SOAP (for legacy backend integration), HTTP/1.1 to HTTP/2 (performance upgrade for backend while keeping compatibility).

---

### Q8: What is the role of caching at the API Gateway? What should and shouldn't be cached?

**Answer:**

The API Gateway is perfectly positioned for caching — it sits after authentication (so it knows who the user is) but before backend services (so it can intercept repeated identical requests).

**What to cache:**
- Read-heavy, infrequently changing data: product catalog, article content, user profile
- Expensive aggregated responses: recommendation results, report summaries
- External API responses: rather than calling a third-party weather API on every request, cache the response for 10 minutes

**What NOT to cache:**
- POST, PUT, DELETE requests — these modify state and must reach the backend
- Private user-specific data — unless the cache key includes the user ID
- Real-time data: stock prices, live sports scores, inventory counts (or use very short TTL)

**Cache key design** is critical. A naive cache key of just the URL path causes data leaks (User A sees User B's private data). A good cache key includes: URL path + query parameters + relevant headers (like user ID or currency).

**Cache invalidation strategies:**
- **TTL:** Cache expires after N seconds. Simple but allows stale data up to TTL duration.
- **Event-driven:** When data changes, publish an event; the gateway clears the cache entry.
- **Stale-while-revalidate:** Serve stale data immediately while fetching fresh data in background.

**The thundering herd problem:** When a cache entry expires and thousands of requests all miss simultaneously and hit the backend. Solution: "cache lock" (only one request goes to backend, others wait) or probabilistic early expiration (start refreshing before expiry to prevent the cliff-edge miss).

---

### Q9: Describe how Netflix uses Zuul. How did they evolve from Zuul 1 to Zuul 2 and why?

**Answer:**

Netflix built Zuul as their edge service — the API Gateway through which all 83+ million subscribers' traffic flows.

**Zuul 1 (Blocking I/O):**
Zuul 1 uses a filter pipeline: pre-filters (auth, routing decision, logging), routing filter (forward to origin), post-filters (add headers, final logging), and error filters. It runs on a Servlet thread-per-connection model: each incoming HTTP connection gets its own thread. This is easy to reason about but doesn't scale well — each thread consumes ~1MB of memory, and blocked threads (waiting for backend response) waste resources.

**The problem at Netflix scale:**
Netflix handles millions of concurrent connections. With blocking I/O, you need millions of threads to handle millions of concurrent requests. A spike in backend latency (say, the recommendation service slows down) causes threads to block waiting for responses. Thread pool fills up. New connections are rejected. The gateway becomes the bottleneck.

**Zuul 2 (Non-Blocking Async I/O):**
Netflix rewrote Zuul using Netty, a non-blocking I/O framework. Instead of one thread per connection, a small pool of event loop threads handles all connections. When a request is waiting for a backend response, the thread is free to handle other requests. The response arrives via a callback and is processed when ready.

**Result:** Zuul 2 handles an order of magnitude more concurrent connections with the same compute resources. It's also better at handling backend latency spikes gracefully.

**Beyond routing:** Netflix uses Zuul for canary deployments (route X% to new service version), A/B testing (send different user segments to different experiences), and chaos engineering (inject failures to test resilience).

---

### Q10: What are common API Gateway anti-patterns? How would you identify them in a system design review?

**Answer:**

**1. Business logic in the gateway:**
*Signal:* The gateway config has if/else conditions based on product categories, user types, or pricing tiers.
*Problem:* The gateway team becomes a dependency for every feature. Logic is hard to test. Breaking things affects all traffic.
*Fix:* Gateway does routing and cross-cutting concerns only. Business logic stays in services.

**2. Services calling each other through the public gateway:**
*Signal:* Order-service HTTP calls go to `api.example.com/users` instead of `user-service:8001`.
*Problem:* Traffic crosses the external network boundary unnecessarily, adds latency, wastes gateway capacity.
*Fix:* Internal calls use internal DNS/service discovery. Only external traffic goes through the gateway.

**3. No circuit breaking:**
*Signal:* When a downstream service is slow or failing, client requests time out after 30 seconds.
*Problem:* Slow backend causes thread/connection pool exhaustion in the gateway. Cascading failure.
*Fix:* Configure circuit breakers with appropriate thresholds. Fail fast with a clear error when a service is known to be down.

**4. Synchronous aggregation without timeouts:**
*Signal:* A gateway endpoint calls 5 services and always waits for all of them.
*Problem:* The slowest service determines the total response time. One slow service makes the entire gateway slow.
*Fix:* Set per-service timeouts. Return partial results if non-critical services are slow. Separate critical data from nice-to-have data.

**5. The God Gateway — everything in one config:**
*Signal:* A single 10,000-line gateway config file that handles mobile, web, TV, admin, partners, internal tools.
*Problem:* Any misconfiguration affects all traffic. Nobody fully understands the config. Changes are risky.
*Fix:* Apply the BFF pattern or domain-based gateway separation. Different gateway instances for different concerns.

**6. Caching without cache-key discipline:**
*Signal:* Cache hit rate is high but users occasionally see each other's data.
*Problem:* Cache key doesn't include user ID or tenant ID.
*Fix:* Audit cache keys. Include all dimensions that make a response unique (user, tenant, currency, region).

**7. No API versioning strategy:**
*Signal:* Breaking changes are pushed and clients break. No `/v1` vs `/v2` distinction.
*Fix:* Version APIs from day one. Maintain old versions during a deprecation window. Use the gateway to route by version.

---

*End of Chapter 19 — API Gateway*

---

> **Next Chapter:** Chapter 20 — Event-Driven Architecture and Message Queues

> **Previous Chapter:** Chapter 18 — Service Discovery and Registration

