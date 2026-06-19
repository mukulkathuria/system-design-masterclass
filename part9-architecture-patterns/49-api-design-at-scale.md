# Chapter 49: API Design at Scale

> "A well-designed API is a gift to every developer who uses it. A poorly designed one is a tax they pay forever."

---

## What This Chapter Covers

APIs (Application Programming Interfaces) are the contracts between software systems. When you are building
at scale — serving thousands of developers, millions of requests per day — how you design, version, and
deliver your API determines whether developers love your platform or curse it at 2am.

This chapter covers the full lifecycle of API design at scale:
- How to version APIs so you can evolve without breaking your users
- How to design APIs that developers actually enjoy using
- How webhooks work (and why they beat polling in most real-time scenarios)
- How to test that your API changes won't silently break consumers
- When internal APIs deserve the same rigor as public ones

---

## Part 1: API Versioning Strategies

### Why Versioning Matters

Imagine you work at a bank. You publish an API that lets fintech apps check account balances:

```
GET /accounts/12345/balance
Response: { "balance": 1500.00 }
```

Fifty companies integrate with this API. Their apps are in production, serving real customers.

Six months later, you need to add multi-currency support. The new response needs to look like:

```json
{
  "balance": 1500.00,
  "currency": "USD",
  "balances": [
    { "currency": "USD", "amount": 1500.00 },
    { "currency": "EUR", "amount": 1423.50 }
  ]
}
```

Problem: if you just change the existing endpoint, every one of those fifty companies breaks
instantly. Their code expected `balance` as the top-level field. Now there's an array called
`balances`. Their apps crash or return wrong numbers to customers.

**Breaking changes break people.** Versioning is the mechanism that lets you evolve your API
without pulling the rug out from your existing users.

A **breaking change** is any change that requires existing clients to modify their code:
- Removing a field from a response
- Renaming a field
- Changing a field's data type (string → integer)
- Changing a required field to required when it was optional
- Changing HTTP method (GET → POST)
- Changing error response format
- Removing an endpoint entirely

A **non-breaking change** (backwards compatible) is safe to deploy without a version bump:
- Adding a new optional field to a response
- Adding a new optional request parameter
- Adding a new endpoint
- Adding a new HTTP method to an existing resource
- Adding new values to an enum (usually — clients should handle unknown values gracefully)

---

### Strategy 1: URL Versioning

The most common approach. The version number lives in the URL path itself.

```
https://api.example.com/v1/users
https://api.example.com/v2/users
https://api.example.com/v1/accounts/12345/balance
https://api.example.com/v2/accounts/12345/balance
```

**How it works:**

```
                    API Gateway / Load Balancer
                            |
              +-------------+-------------+
              |             |             |
           /v1/*          /v2/*         /v3/*
              |             |             |
        v1 Service    v2 Service    v3 Service
```

The routing is trivial: look at the URL prefix, route to the matching service or code branch.

**Real-world example — Twitter/X API:**
```
GET https://api.twitter.com/1.1/statuses/home_timeline.json   (old API)
GET https://api.twitter.com/2/tweets                          (new API)
```

Twitter ran both versions simultaneously for years, giving developers time to migrate.

**Pros of URL Versioning:**
| Advantage | Why It Matters |
|-----------|----------------|
| Instantly visible | Open a browser, see which version you're calling |
| Easy to route | Nginx, API gateways can route on URL prefix trivially |
| Easy to document | Each version has its own docs, its own Postman collection |
| Easy to deprecate | Log all calls to /v1/*, notify those callers, then shut it down |
| Curl-friendly | `curl https://api.example.com/v1/users` just works |

**Cons of URL Versioning:**
| Disadvantage | Why It Hurts |
|--------------|--------------|
| URL pollution | /v1/users, /v2/users, /v3/users clutter your API surface |
| Cache confusion | /v1/users and /v2/users are different URLs — cache separately |
| Not "RESTful" | Purists argue the URL should identify a resource, not a version |
| Duplication | Teams maintain multiple versions of identical endpoints |

---

### Strategy 2: Header Versioning

The version is specified in an HTTP header rather than the URL. The URL stays clean.

```http
GET /users HTTP/1.1
Host: api.example.com
Accept: application/vnd.myapi.v2+json
```

Or using a custom header:
```http
GET /users HTTP/1.1
Host: api.example.com
API-Version: 2
```

The `application/vnd.myapi.v2+json` format is called a **vendor media type**. Breaking it down:
- `application/` — it's application data
- `vnd.` — vendor-specific (not a standard MIME type)
- `myapi` — your API name
- `.v2` — version 2
- `+json` — formatted as JSON

**How routing works with header versioning:**

```
Client sends:
GET /users
Accept: application/vnd.myapi.v2+json

             API Gateway
                  |
         Inspect header value
                  |
       +----------+----------+
       |                     |
  v1 handler           v2 handler
(Accept: v1+json)  (Accept: v2+json)
```

**Real-world example — GitHub API:**

GitHub uses a custom `X-GitHub-Api-Version` header:
```http
GET /repos/octocat/hello-world
X-GitHub-Api-Version: 2022-11-28
```

GitHub defaults to the oldest supported version if no header is provided — preserving backward
compatibility for old clients that don't send the header.

**Pros of Header Versioning:**
| Advantage | Why It Matters |
|-----------|----------------|
| Clean URLs | /users is /users — no version clutter |
| More "RESTful" | URL identifies resource; header modifies representation |
| No cache pollution | Same URL, different Accept header (Vary: Accept cache control) |

**Cons of Header Versioning:**
| Disadvantage | Why It Hurts |
|--------------|--------------|
| Hard to test in browser | Can't just type a URL and hit enter |
| Hidden from logs | Access logs show URLs, not headers — harder to see version usage |
| SDK complexity | Every SDK must inject the header consistently |
| Caching complexity | Must set `Vary: Accept` header or caches serve wrong version |

---

### Strategy 3: Query Parameter Versioning

The version is passed as a URL query parameter:

```
GET https://api.example.com/users?version=2
GET https://api.example.com/users?api_version=2023-10-15
```

**Routing:**

```
GET /users?version=2

     API Gateway
          |
  Read ?version param
          |
   Route to v2 handler
```

**Pros of Query Parameter Versioning:**
| Advantage | Why It Matters |
|-----------|----------------|
| Simple | Easiest to implement — read a query param |
| Visible | Shows up in URL (better than header, worse than path) |
| No extra headers needed | Works in any HTTP client without configuration |

**Cons of Query Parameter Versioning:**
| Disadvantage | Why It Hurts |
|--------------|--------------|
| Easy to forget | Developers omit ?version=2, get wrong behavior silently |
| Cache pollution | Caches treat ?version=1 and ?version=2 as different resources |
| URL clutter | Adds noise to every URL in logs, docs, examples |
| URL length | Cascades with other query params (?version=2&format=json&page=1...) |

---

### Comparison: All Three Strategies

```
                URL Versioning          Header Versioning        Query Param
Visibility:     ████████████ High       ████ Low                 ████████ Medium
Routability:    ████████████ Easy       ████████ Medium          ████████████ Easy
REST Purity:    ████ Low                ████████████ High        ████████ Medium
Browser-Test:   ████████████ Easy       ████ Hard                ████████████ Easy
Caching:        ████████ Simple         ████████ Complex (Vary)  ████ Complex
Industry Usage: ████████████ Most common ████████ Common         ████ Less common
```

**Recommendation:** For most teams, URL versioning wins. It is the most visible, easiest to
route, easiest to debug, and easiest for developers to understand. The "URL purity" argument is
academic compared to the operational benefits.

Use header versioning if you have a strong REST philosophical stance and are prepared to educate
your SDK users and configure caching correctly.

---

### The Deprecation Lifecycle

Versioning only works if you manage the lifecycle responsibly. Here is the standard four-stage
lifecycle every API version should go through:

```
Stage 1: ANNOUNCE         Stage 2: DEPRECATE        Stage 3: SUNSET           Stage 4: REMOVE
─────────────────────     ────────────────────────   ─────────────────────     ──────────────────
"v2 is available now"     "v1 still works but we     "v1 stops working         v1 code deleted
                          recommend migrating"        on March 1st"
                          
Add headers:              Add deprecation            Send final warnings.      Remove all v1
Deprecation: true         warning emails.            Block all v1 traffic.     handlers.
Sunset: 2024-03-01       Add dashboard banners.     Return 410 Gone.          Free the resources.
Link: <docs>; rel=sunset  Log every v1 caller.
```

**HTTP Deprecation Headers (RFC 8594):**

When a version is deprecated but still working, include these headers in every response:
```http
HTTP/1.1 200 OK
Deprecation: true
Sunset: Sat, 01 Mar 2025 00:00:00 GMT
Link: <https://api.example.com/docs/migration>; rel="successor-version"
```

These headers let monitoring tools automatically alert developers that they're calling deprecated
endpoints. Many API clients (like the AWS SDK) read these headers and log warnings.

---

### How Stripe Handles Versioning: The Gold Standard

Stripe's API versioning is widely considered the best in the industry. Their approach:

**Date-based versions**, not integer versions:
```
2023-10-15
2024-02-29
2024-08-01
```

**API keys are locked to a version at creation time:**

When you create a Stripe API key, it is permanently associated with the Stripe API version that
was current on that date. Every request made with that key uses that version — forever.

```
API Key sk_live_abc123 → locked to version 2023-10-15
API Key sk_live_xyz789 → locked to version 2024-08-01
```

This means:
- Stripe can release breaking changes on any date (they do it ~4x per year)
- Existing integrations are completely unaffected
- Developers choose when to upgrade by creating a new API key (or explicitly setting the version)
- Stripe can deprecate old versions by notifying owners of old keys

**Stripe's version upgrade flow:**
```
1. Stripe releases version 2024-08-01
2. Stripe Dashboard shows: "Your integration uses version 2023-10-15. Upgrade available."
3. Stripe shows diff of what changed between your version and the new one
4. You test with the new version in your staging environment
5. You upgrade your API key or add Stripe-Version: 2024-08-01 header to requests
6. You go live
```

**Why this is brilliant:**
- Developers are never surprised by breaking changes
- Stripe can move fast (they ship frequently)
- The upgrade is explicit and voluntary
- Stripe can safely remove support for old versions after announcing a sunset date

---

### How Twilio Handles Breaking Changes: Long-Term Parallel Versions

Twilio takes a different approach: they maintain major API versions (v1, v2) for very long periods
— sometimes 5+ years — with both running simultaneously.

```
https://api.twilio.com/2010-04-01/Accounts/{AccountSid}/Messages
```

That `2010-04-01` in the URL is the version date — and Twilio still supports it in 2024.
They prioritize developer trust over API cleanliness. The message: "We will never force you
to migrate on our timeline."

This is appropriate when your API is a critical dependency for businesses who cannot absorb
mandatory migration work. The trade-off is significant maintenance burden — Twilio's team
maintains 14-year-old code paths in production.

---

## Part 2: API Design for Developer Experience

### The Principle of Least Surprise

A well-designed API is **predictable**. Developers should be able to guess how your API works
before reading the docs, because it follows consistent patterns everywhere.

Bad API (inconsistent):
```
GET /user/123           (singular noun)
GET /products           (plural noun)
POST /createOrder       (verb)
DELETE /remove-item/456 (verb + hyphen)
GET /userOrders/123     (camelCase)
```

Good API (consistent):
```
GET /users/123
GET /products
POST /orders
DELETE /items/456
GET /users/123/orders
```

Patterns a good API always follows:
- **Plural nouns** for collections: /users, /orders, /products (never /getUsers)
- **Nested resources** for relationships: /users/123/orders (the orders of user 123)
- **HTTP verbs** do the action: GET=read, POST=create, PUT=replace, PATCH=update, DELETE=remove
- **Consistent error format**: every error has the same shape
- **Consistent pagination**: every list endpoint uses the same cursor/page/limit parameters

**Example consistent error format:**
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Email address is invalid",
    "field": "email",
    "request_id": "req_abc123xyz",
    "docs_url": "https://docs.example.com/errors/VALIDATION_ERROR"
  }
}
```

The same structure for every error, everywhere in the API. Developers write one error-handling
function that works for all API calls.

---

### OpenAPI / Swagger: Design-First APIs

**OpenAPI** (formerly known as Swagger) is a standard format for describing REST APIs. It is
a YAML or JSON file that describes every endpoint, every parameter, every response schema.

**Design-first vs Code-first:**

```
Code-First Approach:                    Design-First Approach:
───────────────────                     ─────────────────────
Write code → Generate spec              Write spec → Generate code stubs
                                        
Problems:                               Benefits:
- Spec reflects implementation          - API is reviewed before code written
  not intent                            - Frontend/mobile teams can build
- Spec gets out of date                   against the spec immediately
- Hard to review before coding          - SDK generation from day one
- Consumers blocked until code done     - Contract is the source of truth
```

**Example OpenAPI 3.0 snippet:**
```yaml
openapi: 3.0.0
info:
  title: Orders API
  version: 2.0.0

paths:
  /orders:
    get:
      summary: List all orders for the authenticated user
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            minimum: 1
            maximum: 100
            default: 20
        - name: cursor
          in: query
          schema:
            type: string
          description: Pagination cursor from previous response
      responses:
        '200':
          description: A paginated list of orders
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/OrderList'
        '401':
          $ref: '#/components/responses/Unauthorized'

components:
  schemas:
    Order:
      type: object
      required: [id, status, total, created_at]
      properties:
        id:
          type: string
          example: "ord_abc123"
        status:
          type: string
          enum: [pending, confirmed, shipped, delivered, cancelled]
        total:
          type: number
          format: float
          example: 99.99
        created_at:
          type: string
          format: date-time
```

From this spec, you can automatically generate:
- Interactive documentation (Swagger UI, Redoc)
- Client SDKs in 20+ languages (openapi-generator)
- Server stubs for your language
- Postman collections
- Mock servers for testing

---

### Developer Portals: The Stripe Docs Standard

Stripe's documentation is universally cited as the benchmark for API documentation. Why?

**1. Live code examples that work immediately:**
Every Stripe doc has real, runnable code. Copy it, paste it, it works. No "replace YOUR_API_KEY
with your actual key" in a comment that developers miss.

**2. Multi-language tabs everywhere:**
```
[curl] [Ruby] [Python] [PHP] [Java] [Node] [Go] [.NET]
```
Switch between languages and every example updates. Developers use their preferred language
without having to translate.

**3. The right-side response panel:**
Every API endpoint shows a real example response next to the description. Developers see the
actual JSON they will receive, not just field descriptions.

**4. Interactive testing (Stripe Shell):**
Developers can run API calls directly in the docs without leaving the browser. The result shows
in real time. Instant feedback, no setup.

**5. Deep links everywhere:**
Every section, every field, every error code has a permanent URL. Developers can link teammates
directly to the relevant doc. Support tickets say "see https://docs.stripe.com/errors/card_declined"
instead of "scroll down in the payments page to find the error section."

**6. Changelog for every version:**
Every API version change is documented with before/after examples. "Here's exactly what changed
and exactly what you need to update."

---

### SDK Design: Wrapping REST in Native Libraries

A REST API requires developers to:
- Construct URLs manually
- Set headers (Authorization, Content-Type, Accept)
- Serialize request bodies to JSON
- Parse response JSON into objects
- Handle HTTP errors (check status code, parse error body)
- Handle retries for transient failures
- Handle pagination

That is a lot of boilerplate. An SDK eliminates all of it.

**Without SDK (raw HTTP):**
```python
import requests, json

response = requests.post(
    'https://api.stripe.com/v1/charges',
    headers={
        'Authorization': 'Bearer sk_live_abc123',
        'Content-Type': 'application/x-www-form-urlencoded'
    },
    data={
        'amount': 2000,
        'currency': 'usd',
        'source': 'tok_visa'
    }
)

if response.status_code != 200:
    error = response.json()
    raise Exception(f"API error: {error['error']['message']}")

charge = response.json()
print(charge['id'])
```

**With SDK:**
```python
import stripe
stripe.api_key = 'sk_live_abc123'

charge = stripe.Charge.create(
    amount=2000,
    currency='usd',
    source='tok_visa'
)
print(charge.id)
```

The SDK handles authentication, serialization, error parsing, and rate limit retries
automatically. The developer writes business logic, not HTTP boilerplate.

**SDK design principles:**
- **Idiomatic**: match the patterns of the target language (Python uses snake_case, Java uses
  Builder pattern, Go returns errors as second values)
- **Minimal boilerplate**: set the API key once, not on every call
- **Strong types**: return typed objects, not raw dictionaries
- **Built-in retry**: automatically retry on 429 (rate limited) and 5xx (server error)
- **Sensible defaults**: pagination handled automatically, no need to write cursor loops
- **Accessible error info**: errors have properties for code, message, http_status

---

### HATEOAS: Self-Describing APIs (And Why Most Teams Skip It)

**HATEOAS** stands for **Hypermedia As The Engine Of Application State**. It is the most extreme
form of REST design, where APIs are self-describing: every response includes links telling you
what actions you can take next.

Named after Roy Fielding's REST dissertation (he invented REST).

**Example HATEOAS response:**
```json
{
  "id": "order_123",
  "status": "pending",
  "total": 99.99,
  "_links": {
    "self": { "href": "/orders/123" },
    "confirm": { "href": "/orders/123/confirm", "method": "POST" },
    "cancel": { "href": "/orders/123/cancel", "method": "POST" },
    "items": { "href": "/orders/123/items" },
    "customer": { "href": "/customers/456" }
  }
}
```

The idea: clients never need to construct URLs. They just follow links. The server controls
the navigation flow, like a website — you don't type URLs, you click links.

**The HATEOAS gap between theory and practice:**

In theory, HATEOAS enables servers to change their URL structure without breaking clients.
In practice:
- Clients must still know what link names mean ("confirm", "cancel")
- JSON parsing of _links is more complex than typed SDK methods
- Most developers find it harder to work with than a simple URL scheme
- Performance: every response carries extra link data
- Caching: harder with dynamic link structures
- Very few major public APIs implement HATEOAS (GitHub sort-of does, most others don't)

**Verdict:** HATEOAS is academically elegant. Practically, almost no major API uses it fully.
Most teams get 90% of the benefit by just having consistent URL patterns and good documentation.
Only implement HATEOAS if you have a specific need for hypermedia navigation — don't add it
as a checkbox exercise.

---

## Part 3: Webhooks

### What Is a Webhook?

A webhook is a **reverse API**. Instead of your application calling their API to get data,
they call your application to push data to you.

**The analogy: package delivery tracking**

Polling approach:
```
You (every 5 minutes): "Has my package shipped yet?"
FedEx: "No."
You (5 min later):     "Has my package shipped yet?"
FedEx: "No."
You (5 min later):     "Has my package shipped yet?"
FedEx: "No."
You (5 min later):     "Has my package shipped yet?"
FedEx: "Yes! It shipped 22 minutes ago."
```

Webhook approach:
```
FedEx → Your phone: "Your package shipped 2 minutes ago. Tracking: FX123456789"
```

Webhooks tell you when something happens, the moment it happens. No wasted requests.

---

### Polling vs Webhooks: The Trade-Off

```
POLLING                                 WEBHOOKS
──────────────────────────────────────  ──────────────────────────────────────
Your server calls their API on interval They call your server when event occurs

Pros:                                   Pros:
+ Simple to implement                   + Real-time notifications
+ Works through firewalls               + No wasted requests
+ You control the timing                + No load from polling interval
+ Works even if your server is down     + Scales to millions of events/day
  (you'll catch up next poll)

Cons:                                   Cons:
- Latency = polling interval            - Your server must be publicly reachable
- Wasted requests (99% say "no update") - Must handle retries
- Load on both sides scales with polls  - Must verify authenticity of payload
- Hard to scale to low latency          - Missed events if your server is down
                                        - More complex to debug
```

**When to use polling:**
- Your server is behind a firewall or NAT (not publicly reachable)
- You need batch processing (fetching everything since last run is fine)
- The event frequency is very low (once per hour or less)

**When to use webhooks:**
- You need near-real-time notification (payment confirmed, order shipped)
- Event volume is high (thousands/day) — polling would generate too many empty requests
- You are the consumer of a third-party API that offers webhooks

---

### Designing Webhooks: The Complete Blueprint

#### Payload Design

Every webhook payload should include these fields:

```json
{
  "id": "evt_1abc2def3ghi",
  "type": "payment.completed",
  "created_at": "2024-08-15T14:23:45Z",
  "api_version": "2024-08-01",
  "idempotency_key": "evt_1abc2def3ghi",
  "data": {
    "object": {
      "id": "pay_xyz789",
      "amount": 9999,
      "currency": "usd",
      "status": "succeeded",
      "customer_id": "cus_abc123",
      "order_id": "ord_456def"
    },
    "previous_attributes": {
      "status": "pending"
    }
  }
}
```

Field-by-field explanation:

| Field | Purpose |
|-------|---------|
| `id` | Unique identifier for this event. Used for idempotency — store processed IDs to avoid double-processing |
| `type` | What happened. Use dot-notation: `entity.action` (payment.completed, user.created, subscription.cancelled) |
| `created_at` | When the event happened (ISO 8601). Allows ordering and auditing |
| `api_version` | Which version of the event schema this payload uses |
| `idempotency_key` | Same as `id` — the key to use for idempotent processing |
| `data.object` | The current state of the object that changed |
| `data.previous_attributes` | What changed (only include fields that changed) |

**Include the full object, not just the ID.** Why?

Bad design:
```json
{ "type": "payment.completed", "payment_id": "pay_xyz789" }
```

The consumer must now immediately call your API to fetch the payment details. This adds
latency, adds load to your API, and fails if your API is briefly unavailable.

Good design: include the complete object. Consumers get everything they need in one delivery.

---

#### Webhook Architecture: End-to-End

```
Event occurs (payment completes)
         │
         ▼
┌─────────────────────┐
│   Your Application  │
│   (Event Producer)  │
│                     │
│  Creates Event      │
│  Writes to DB       │
│  Publishes to Queue │
└────────┬────────────┘
         │
         ▼
┌─────────────────────────────────────────────────┐
│              Webhook Delivery Service            │
│                                                  │
│  Reads events from queue                        │
│  Looks up subscriber URLs for this event type   │
│  For each subscriber:                           │
│    - Sign payload with HMAC-SHA256              │
│    - HTTP POST to subscriber URL               │
│    - On success (2xx): mark delivered           │
│    - On failure: schedule retry with backoff    │
└─────────────────┬───────────────────────────────┘
                  │
        ┌─────────┴──────────┐
        │                    │
        ▼                    ▼
┌──────────────┐     ┌──────────────────┐
│  Subscriber  │     │  Dead Letter     │
│  URL (yours) │     │  Queue (after    │
│              │     │  max retries)    │
│  Returns 200 │     │                  │
│  OK          │     │  Alert ops team  │
└──────────────┘     │  Manual review   │
                     └──────────────────┘
```

---

#### Retry Logic: Exponential Backoff

Webhook consumers fail. Their servers go down, deploy, restart. A good webhook system
retries with **exponential backoff** — each retry waits longer than the last.

```
Attempt 1: immediate
Attempt 2: wait 1 minute
Attempt 3: wait 5 minutes
Attempt 4: wait 30 minutes
Attempt 5: wait 2 hours
Attempt 6: wait 6 hours
Attempt 7: wait 24 hours
Max retries: 7 (or configurable by subscriber)
After max retries: send to Dead Letter Queue, alert subscriber
```

With jitter (randomization to prevent thundering herd):
```
wait_seconds = (2^attempt) * base_seconds + random(0, 1000ms)
```

This prevents all retries from hitting the subscriber at the same moment after an outage
is resolved.

**Retry timeline example:**
```
14:00:00 - Event occurs, first delivery attempt
14:00:00 - Delivery attempt 1 → FAIL (subscriber timeout)
14:01:00 - Delivery attempt 2 → FAIL (subscriber still down)
14:06:00 - Delivery attempt 3 → SUCCESS (subscriber recovered)
```

---

#### Delivery Guarantees: At-Least-Once

Most webhook systems guarantee **at-least-once delivery**. This means: an event may be
delivered more than once (especially after retries), but it will never be silently dropped.

This is different from:
- **At-most-once**: delivered zero or one times. Simple but events can be lost.
- **Exactly-once**: delivered exactly one time. Very hard to guarantee across distributed
  systems. Netflix and others have written about how it is essentially impossible at scale
  without significant coordination overhead.

Because of at-least-once delivery, consumers MUST be **idempotent**: processing the same
event twice must produce the same result as processing it once.

**Idempotent consumer pattern:**
```python
def handle_webhook(event):
    # Check if we've already processed this event
    if db.exists("processed_events", event["id"]):
        logger.info(f"Duplicate event {event['id']}, skipping")
        return 200  # Return 200 so sender stops retrying
    
    # Process the event
    process_payment_completed(event["data"]["object"])
    
    # Record that we processed it
    db.insert("processed_events", {
        "event_id": event["id"],
        "processed_at": now()
    })
    
    return 200
```

The `processed_events` table is the deduplication store. Keep event IDs for at least as long
as the maximum retry window (e.g., 7 days). After that, the sending system has given up
retrying, so duplicates won't arrive.

---

#### Security: HMAC SHA256 Signature Verification

Without verification, anyone on the internet can POST to your webhook endpoint claiming to be
Stripe/GitHub/whoever. Never trust a webhook payload without verifying its signature.

**How HMAC signing works:**

The sender (Stripe, GitHub, etc.) has a secret key that only they and you know.

When sending:
```
signature = HMAC-SHA256(secret_key, raw_payload_bytes)
```

They include this signature in a header:
```http
POST /webhooks/stripe HTTP/1.1
Stripe-Signature: t=1716825600,v1=abc123def456...
Content-Type: application/json

{"type": "payment.completed", "data": {...}}
```

When receiving:
```python
import hmac, hashlib

def verify_stripe_webhook(payload_bytes, signature_header, secret):
    # Parse the signature header
    # Stripe format: t=timestamp,v1=signature
    parts = dict(p.split("=", 1) for p in signature_header.split(","))
    timestamp = parts["t"]
    expected_sig = parts["v1"]
    
    # Reconstruct the signed payload (Stripe includes timestamp to prevent replay attacks)
    signed_payload = f"{timestamp}.{payload_bytes.decode('utf-8')}"
    
    # Compute HMAC
    computed = hmac.new(
        secret.encode('utf-8'),
        signed_payload.encode('utf-8'),
        hashlib.sha256
    ).hexdigest()
    
    # Constant-time comparison (prevents timing attacks)
    if not hmac.compare_digest(computed, expected_sig):
        raise SecurityError("Webhook signature invalid!")
    
    # Check timestamp to prevent replay attacks (reject if > 5 minutes old)
    if abs(time.time() - int(timestamp)) > 300:
        raise SecurityError("Webhook timestamp too old!")
    
    return True  # Safe to process
```

**Never skip this verification.** Real incidents have occurred where systems processed
fraudulent webhook events because they didn't verify signatures — e.g., telling a system
"payment succeeded" when no payment actually occurred.

---

#### Fanout: One Event to Many Subscribers

When one event needs to go to multiple consumers (e.g., a payment completed event goes to
your accounting system, fulfillment system, and customer notification system):

```
                   Payment Completed Event
                           │
                           ▼
                  ┌────────────────┐
                  │  Message Queue │
                  │  (e.g. Kafka)  │
                  └───────┬────────┘
                          │
           ┌──────────────┼──────────────┐
           │              │              │
           ▼              ▼              ▼
   Accounting       Fulfillment     Customer
   Service          Service         Notification
   (books the       (ships the      Service
   revenue)         order)          (sends email)
```

Each consumer subscribes to event types they care about. One event, N deliveries, each
independent. If the notification service fails, the accounting and fulfillment deliveries
are unaffected.

---

#### Webhook Debugging: The Hard Problem

Webhooks are received passively. You can't step through them with a debugger by calling
them yourself. Common debugging approaches:

**1. Webhook testing tools:**
- **ngrok** or **localtunnel**: expose your localhost to the internet. The external service
  can deliver webhooks to `https://abc123.ngrok.io/webhooks` which tunnels to your
  local machine. Essential for local development.
- **webhook.site**: catch and display webhooks in a browser. Use temporarily to see
  what exact payload you're receiving before writing the handler.
- **Stripe CLI**: `stripe listen --forward-to localhost:3000/webhooks` tunnels Stripe
  webhooks to your local server.

**2. Webhook replay:**
Good webhook platforms let you replay past events from their dashboard. You can re-send
a specific event to your endpoint, useful for debugging handlers for real payloads.

**3. Structured logging:**
Your webhook handler should log every incoming event with:
- Timestamp
- Event ID
- Event type
- Processing outcome (success, duplicate, error)
- Any error details

```python
def handle_webhook(event):
    logger.info("webhook_received", extra={
        "event_id": event["id"],
        "event_type": event["type"],
        "received_at": datetime.now().isoformat()
    })
    
    try:
        process(event)
        logger.info("webhook_processed", extra={"event_id": event["id"], "status": "success"})
    except Exception as e:
        logger.error("webhook_failed", extra={"event_id": event["id"], "error": str(e)})
        return 500  # Return 500 so the sender retries
    
    return 200
```

---

### How Stripe Implements Webhooks

Stripe's webhook system delivers hundreds of millions of events per day. Key design decisions:

**Separate event store from main database:**
Stripe writes events to an immutable event log immediately after the business action occurs.
The event log is append-only — events are never deleted or updated.

**Webhook delivery is async:**
The main payment processing code writes to the event log and returns the API response.
Separate webhook delivery workers read from the event log and make HTTP calls. This ensures
webhook delivery issues never slow down payment processing.

**Per-webhook-endpoint retry state:**
Each subscriber URL has its own delivery state. If subscriber A's endpoint is down, deliveries
to subscriber B are unaffected.

**Dashboard visibility:**
Every webhook delivery attempt is visible in the Stripe Dashboard — URL, response code,
response body, timestamp. Developers can see exactly what happened and replay failed events.

---

### How GitHub Webhooks Trigger CI/CD

GitHub webhooks are the backbone of every CI/CD pipeline:

```
Developer pushes code to GitHub
             │
             ▼
    GitHub creates push event
             │
             ▼
    GitHub sends webhook to CI system
    POST https://ci.example.com/github-webhook
    {
      "ref": "refs/heads/main",
      "after": "abc123commit",
      "repository": {...},
      "commits": [...]
    }
             │
             ▼
    CI system verifies signature
    CI system creates build job
    CI system pulls code from GitHub
    CI system runs tests
    CI system reports status back to GitHub
    (POST https://api.github.com/repos/.../statuses/{sha})
             │
             ▼
    GitHub shows ✅ or ❌ on pull request
```

Every time you push code, a webhook fires. The webhook triggers a build. The build posts
status back. All within seconds of the push.

---

### Webhook Anti-Patterns

**Anti-pattern 1: Large payloads**

Problem: sending a 10MB JSON payload for every event.
Solution: send minimal event data, let consumers fetch full details if needed.
(Exception: for events sent infrequently, include all data. The decision is context-dependent.)

**Anti-pattern 2: No idempotency key**

Problem: consumer cannot tell if they've already processed the event.
Solution: always include an event ID. Consumers store processed IDs and deduplicate.

**Anti-pattern 3: No signature verification**

Problem: anyone can fake events to your endpoint.
Solution: HMAC-SHA256 sign every payload. Consumers must verify before processing.

**Anti-pattern 4: Synchronous event emission**

Problem: HTTP POST to subscriber URL during request processing. Slow subscriber timeouts
slow down your main request.
Solution: write to a queue, deliver asynchronously.

**Anti-pattern 5: No dead letter handling**

Problem: events that fail after max retries are silently dropped.
Solution: dead letter queue + alerting + way for consumers to replay from the dashboard.

**Anti-pattern 6: Tight payload coupling**

Problem: payload structure changes break consumers.
Solution: version your webhook payloads. Include `api_version` in every event.

---

## Part 4: Consumer-Driven Contract Testing

### The Integration Testing Problem

You have a microservice ecosystem. Service A calls Service B's API. Service A's team
tests their code. Service B's team tests their code. Each team's tests pass.

Then you deploy Service B with a change — they renamed a field from `user_id` to
`userId`. Service A's tests don't catch it because they test against a mock of Service B,
not the real thing. Production breaks.

The integration gap:

```
Service A tests              Service B tests
─────────────────            ─────────────────
A code ──────► A mock of B   B code ──────► B's own tests
     Tests pass                   Tests pass

But real A talking to real B? 💥 Nobody tested this combination.
```

**Why not just write integration tests that call the real services?**

1. Test environments are expensive and complex to maintain
2. Services may not be deployed in the same environment at the same time
3. Integration tests are slow and flaky (network, timing, test data)
4. If Service B is the dependency, Service A's CI can't run until B is deployed

---

### Contract Testing: The Solution

Contract testing decouples the testing of the interface from the testing of the implementation.

A **contract** is: "Service A (the consumer) expects Service B (the provider) to return
exactly this response shape when called with these inputs."

```
Consumer (Service A)               Provider (Service B)
────────────────────               ────────────────────
Writes contract:                   Verifies against contract:
"When I GET /users/123,            "Here is my actual response
 I expect:                          for GET /users/123"
 - id: string
 - email: string                   Check: does actual response
 - status: string"                 satisfy consumer's contract?
                                   Yes → tests pass
                                   No  → alert Service B team
```

Both services test independently. No need to deploy together. No shared test environment.

---

### The Pact Framework

**Pact** is the most widely used consumer-driven contract testing library. It supports
Java, JavaScript/Node, Python, Ruby, Go, and .NET.

**Step-by-step Pact workflow:**

**Step 1: Consumer writes a pact**

```javascript
// Service A (consumer) test
const { Pact } = require('@pact-foundation/pact');

const provider = new Pact({
  consumer: 'OrderService',
  provider: 'UserService',
  port: 8080
});

describe('UserService', () => {
  before(() => provider.setup());
  after(() => provider.finalize());

  it('returns a user by ID', async () => {
    // Define what we expect from UserService
    await provider.addInteraction({
      state: 'user 123 exists',
      uponReceiving: 'a request for user 123',
      withRequest: {
        method: 'GET',
        path: '/users/123'
      },
      willRespondWith: {
        status: 200,
        body: {
          id: '123',
          email: like('user@example.com'),  // Any valid email
          status: term({ generate: 'active', matcher: '^(active|inactive)$' })
        }
      }
    });

    // Run the actual consumer code against the Pact mock
    const user = await UserServiceClient.getUser('123');
    expect(user.id).to.equal('123');
    expect(user.email).to.be.a('string');
  });
});
```

This test:
1. Starts a mock server that pretends to be UserService
2. Runs OrderService's code against it
3. Records the interaction as a pact file

**Step 2: Pact file is published to Pact Broker**

```
pact publish ./pacts \
  --broker-base-url https://pact-broker.company.com \
  --consumer-app-version $(git rev-parse HEAD)
```

The Pact Broker is a shared server where contracts are stored and matched.

**Step 3: Provider verifies against the pact**

```javascript
// UserService (provider) verification
const { Verifier } = require('@pact-foundation/pact');

it('satisfies all consumer contracts', () => {
  return new Verifier({
    provider: 'UserService',
    providerBaseUrl: 'http://localhost:3001',  // Real UserService
    pactBrokerUrl: 'https://pact-broker.company.com',
    publishVerificationResult: true,
    providerVersion: process.env.GIT_SHA
  }).verifyProvider();
});
```

This test:
1. Downloads all pacts that mention UserService as provider
2. For each pact, sets up the described state ("user 123 exists")
3. Makes the real HTTP calls to the real UserService
4. Checks that responses match the consumer's expectations

**Step 4: Can I Deploy?**

Before Service B deploys to production, the Pact Broker answers:
"Have all consumers of Service B verified that this version of Service B satisfies their
contracts?"

```
$ pact-broker can-i-deploy \
  --pacticipant UserService \
  --version $(git rev-parse HEAD) \
  --to-environment production

╔══════════════════════════════════════════════════════╗
║  Consumer: OrderService v1.2.3 ✅ VERIFIED           ║
║  Consumer: InvoiceService v0.8.1 ✅ VERIFIED         ║
║  Consumer: NotificationService v2.0.0 ✅ VERIFIED    ║
╚══════════════════════════════════════════════════════╝
Computer says YES ✅
```

If any consumer contract is not verified, deployment is blocked.

---

### Where Contract Testing Fits in the Testing Pyramid

```
                      /\
                     /  \
                    / E2E \     ← Slow, brittle, expensive
                   /      \       "Does the whole system work?"
                  /────────\
                 / Contract \    ← Medium speed, reliable
                / Testing    \     "Do interfaces match expectations?"
               /──────────────\
              / Integration     \  ← Medium speed
             / Tests             \   "Do services work together?"
            /────────────────────\
           /   Unit Tests         \  ← Fast, cheap, reliable
          /                        \   "Does this function work?"
         /──────────────────────────\
```

Contract tests are more reliable than integration tests because:
- No running infrastructure needed (consumer uses a mock)
- Provider tests against pre-recorded contracts
- Contracts are versioned and auditable

They catch a different class of bugs than unit tests:
- Structural mismatches (field renamed, removed, type changed)
- Behavioral mismatches (status codes, error formats)

---

### How Netflix Uses Contract Testing

Netflix operates hundreds of microservices, each with multiple consumer APIs. Their
contract testing setup:

- Every service publishes pacts when its consumer tests run
- A central Pact Broker stores all contracts with version info
- Every provider runs verification against current consumer contracts in CI
- "Can I deploy?" is a mandatory gate before any production deployment
- They track which version of which service is in each environment

Netflix estimates contract testing catches ~40% of integration issues before they
reach any shared environment. The feedback loop is minutes (in CI) instead of hours or
days (in shared staging environments).

---

## Part 5: Internal vs External APIs

### External (Public) APIs: The High Bar

A public API is a commitment. When Stripe publishes `POST /v1/charges`, thousands of
businesses bet their operations on that endpoint behaving exactly as documented, forever.

The commitments you make with a public API:
- **Stability**: breaking changes require a new version and migration path
- **Availability**: SLA of 99.9%+ — downtime directly impacts customer businesses
- **Documentation**: comprehensive, always current, with examples
- **Backwards compatibility**: a contract that you maintain for years, not months
- **Versioning**: clear lifecycle with advance notice of deprecation
- **SDKs**: first-class libraries for major languages
- **Rate limiting**: per-customer limits, with clear error codes and retry-after headers
- **Support**: a channel for developers to report issues

The cost of breaking a public API is not just developer frustration — it is broken
production systems, revenue loss, and erosion of trust in your platform.

---

### Internal APIs: The Pragmatic Balance

Internal APIs — between microservices in your own infrastructure — can be more flexible:
- Teams can coordinate to break and fix APIs simultaneously
- Documentation can be code-level (OpenAPI spec) rather than a developer portal
- Versioning is still important, but migration can be more aggressive
- Breaking changes can happen in a sprint, not a quarter

But "internal" is not an excuse for chaos. Internal APIs that become technical debt:

**Warning signs of bad internal API design:**
- No contract (just "look at the code")
- Schema changes without notice to consumers
- No error format consistency — every service returns different error shapes
- No versioning — consuming services just hope the provider doesn't change
- Huge god-endpoints ("GET /data?include=everything") instead of focused resources
- No ownership — "just call Service X, nobody knows who owns it"

**The internal API that secretly becomes external:**
This happens constantly. A service starts as internal, then another team wants to use it,
then a third, then a contractor, then a partner integration. Suddenly your "internal" API
has 15 consumers who depend on its behavior. Retroactively adding versioning and stability
guarantees is painful.

Design internal APIs as if they might go public. They often do.

---

### API Governance: Who Owns the Contract?

At scale, API design decisions cannot be made ad-hoc by every team independently.
Common governance models:

**Model 1: Centralized API Team**
A dedicated API platform team reviews all new APIs and breaking changes. They enforce
standards, maintain documentation, run the developer portal.

Pros: consistency, clear ownership
Cons: bottleneck, slow velocity for product teams

**Model 2: API Guild**
Representatives from each team form a guild. They collaborate on standards,
review breaking changes, and publish guidelines that teams self-enforce.

Pros: distributed ownership, faster velocity
Cons: requires discipline, easy to drift without enforcement

**Model 3: Linting + Tooling**
OpenAPI specs are linted automatically (tools: Spectral, Redocly). CI fails if the spec
violates standards (e.g., no endpoint without pagination, all errors must use standard
format). Humans review only the design, not the mechanics.

Pros: scales, consistent enforcement, fast feedback
Cons: tools cannot catch semantic issues (bad naming, confusing behavior)

**Minimum governance checklist for any API change:**
- [ ] Is this a breaking change? If yes, new version required
- [ ] Is the OpenAPI spec updated?
- [ ] Do all error responses use the standard format?
- [ ] Are new endpoints RESTful (plural nouns, correct HTTP methods)?
- [ ] Is there a changelog entry?
- [ ] Have consumer teams been notified (if breaking)?
- [ ] Is contract testing updated for the change?

---

## Architecture Diagram: Complete API Layer at Scale

```
                        ┌──────────────────────────────────────────────┐
                        │              API Gateway Layer                │
                        │                                              │
                        │  ┌──────────┐  ┌──────────┐  ┌──────────┐  │
Clients ──────────────► │  │ Auth /   │  │  Rate    │  │ Version  │  │
(mobile, web, SDKs)     │  │ API Key  │  │  Limit   │  │ Routing  │  │
                        │  └──────────┘  └──────────┘  └────┬─────┘  │
                        └───────────────────────────────────┼─────────┘
                                                            │
                              ┌─────────────────────────────┤
                              │                             │
                              ▼                             ▼
                      ┌──────────────┐              ┌──────────────┐
                      │  v1 Services │              │  v2 Services │
                      │              │              │              │
                      │  /v1/users   │              │  /v2/users   │
                      │  /v1/orders  │              │  /v2/orders  │
                      └──────┬───────┘              └──────┬───────┘
                             │                             │
                             └───────────────┬─────────────┘
                                             │
                                             ▼
                                    ┌─────────────────┐
                                    │   Event Store   │
                                    │ (append-only)   │
                                    └────────┬────────┘
                                             │
                                             ▼
                                  ┌──────────────────────┐
                                  │  Webhook Delivery    │
                                  │  Service             │
                                  │                      │
                                  │  ┌────────────────┐  │
                                  │  │  Retry Queue   │  │
                                  │  │  w/ backoff    │  │
                                  │  └────────────────┘  │
                                  └──────────┬───────────┘
                                             │
                     ┌───────────────────────┼──────────────────────┐
                     │                       │                      │
                     ▼                       ▼                      ▼
              ┌────────────┐        ┌────────────────┐    ┌──────────────┐
              │ Subscriber │        │  Subscriber B  │    │ Dead Letter  │
              │     A      │        │                │    │    Queue     │
              └────────────┘        └────────────────┘    └──────────────┘
```

---

## 🤖 AGENT DISCUSSION

*Agent-A is a junior engineer who just joined a platform team. Agent-B is a senior
engineer who has designed APIs for large-scale systems.*

---

**A: I've been reading about URL versioning vs header versioning. Which one should I actually
use for our new API?**

B: URL versioning. I know the REST purists will argue otherwise, but for a team that's
just getting started with proper versioning, URL versioning wins on every practical dimension.
Your ops team can read the version in access logs without any special configuration. Your
developers can test with curl or a browser without setting custom headers. Your API gateway
routes without any inspection of request body or headers.

**A: What about the argument that it clutters the URL?**

B: "Clutter" is relative. `/v2/users` is not cluttered — it's unambiguous. The only
thing URL versioning really costs you is the academic purity argument from Fielding's REST
thesis. Unless you're writing a PhD dissertation, that cost is zero.

**A: When should we create v2 vs just adding a new field?**

B: Only create v2 for breaking changes. Adding a new field to a response is backwards
compatible — existing clients ignore fields they don't know about (if they're written
correctly). Renaming a field from `user_id` to `userId` is breaking — that requires v2.
The rule: if a client that was working on v1 would break when you deploy the change, it's
a breaking change and needs a new version.

**A: How long do we have to maintain v1 after we launch v2?**

B: Long enough for all your clients to migrate, plus a generous grace period. For internal
APIs, that might be 3-6 months. For public APIs with paying customers, Stripe maintains
versions for years. The minimum is: announce the deprecation, give everyone 6+ months to
migrate, then sunset. Check your logs to see who's still calling v1 before you shut it
down. Never sunset blindly.

**A: We're building webhooks for our platform. How do we handle the case where a subscriber's
endpoint is down for maintenance?**

B: That's exactly what exponential backoff retry is for. Design your delivery system to
retry with increasing wait times — say, 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours,
24 hours. After 7 attempts, move to a dead letter queue and send an alert to the subscriber.
Make sure your delivery dashboard shows them that events are queued and they can replay them
once they're back up.

**A: What if the subscriber endpoint never comes back? Should we just drop the events?**

B: After max retries, you move to the dead letter queue and stop automatic delivery. Whether
you hold events indefinitely or eventually discard them is a business decision — some systems
hold dead-lettered events for 30 days, some indefinitely. The important thing is that the
subscriber can see in their dashboard that events failed and can trigger manual replay when
their endpoint is healthy.

**A: How do we make sure a subscriber processes a webhook exactly once?**

B: You can't guarantee exactly-once delivery. Network realities make it essentially impossible
to guarantee that an HTTP POST succeeded without the possibility of retrying a request that
actually succeeded but where the 200 response was lost. So you guarantee at-least-once and
require consumers to be idempotent. Every event has a unique ID. Consumers store processed
event IDs and check before processing. If the ID is already in the table, skip it and return
200 so the sender stops retrying.

**A: What's the most important thing to include in a webhook payload?**

B: The full object state. New teams make the mistake of sending a thin payload like
`{"type": "payment.completed", "payment_id": "pay_123"}` and expecting consumers to call
back for the details. That creates a tight coupling to your API availability, adds latency,
and causes issues when your API is slow during the event burst that often comes with high
event volume. Include the complete object at the time of the event. This is what Stripe does
and it is the right call.

**A: What is Pact and why would I use it instead of just writing integration tests?**

B: Pact is a consumer-driven contract testing framework. The key insight is that it decouples
consumer and provider testing. Consumer writes a spec of what they expect. Provider verifies
against that spec. Neither needs the other deployed in the same environment. Integration tests
require both deployed simultaneously, which adds complexity and flakiness. Pact can run in CI
with no shared infrastructure.

**A: If contract testing is better, why does anyone still do integration testing?**

B: Contract testing doesn't replace integration tests — it targets a specific layer. Contract
tests verify that the interface matches expectations. Integration tests verify that the actual
business logic of two systems working together produces the right outcomes. Use contract tests
to prevent API interface breakage. Use integration tests to verify actual functional outcomes.
Use end-to-end tests sparingly for the highest-value user journeys. All three have their place.

**A: How do I know if my API design is "developer-friendly"?**

B: The acid test: can a competent developer in your target language build a working
integration in under 30 minutes using only your docs? If not, something is wrong. Common
failures: no runnable code examples, error messages that don't tell you what to fix, authentication
that requires 10 steps before you can make a single API call, inconsistent field naming, missing
pagination info in list responses. Stripe scores well on all of these. Study their docs for
the benchmark.

**A: Should we build an OpenAPI spec even for internal APIs?**

B: Yes, but for different reasons than for public APIs. For internal APIs, the spec serves as
the canonical source of truth for the interface. It enables automatic generation of client
libraries in your own codebase, automatic linting of breaking changes in CI, and clear
documentation for the developers calling your service. You don't need a full developer portal,
but a machine-readable spec is always worth the investment.

**A: What's HATEOAS in plain English and should I implement it?**

B: HATEOAS is the idea that every API response includes links to related actions, so consumers
never have to construct URLs manually. In theory it's elegant. In practice, almost no real-world
API implements it, because it adds complexity without proportional benefit for most use cases.
Consumers must still know what action names mean. URL construction isn't actually a pain point
for well-documented APIs. Skip it unless you have a specific reason — you'll spend the effort
better on good documentation and a consistent URL scheme.

**A: We're debating whether our internal microservices need the same versioning rigor as our
public API. What's your take?**

B: Internal APIs need versioning, but the process can be lighter. For internal, you can often
do a coordinated migration — deploy the new version, update all internal consumers in the same
sprint, then remove the old version. For public, you cannot force consumers to migrate on your
timeline. The key question is: do you control all consumers? If yes, lighter versioning is fine.
If no, treat it like a public API. And beware of internal APIs that secretly get external consumers
over time — design defensively from the start.

**A: How does Stripe's date-based versioning actually work? Do they ship new code for every date?**

B: Not exactly. Stripe has a compatibility layer that transforms responses based on the requested
version. When a breaking change is introduced, Stripe adds a migration function: "if version <=
2023-10-15, transform the response from the new internal format back to the old format." The
internal service always uses the latest format. The versioning layer translates it. This is more
complex to build but simpler to operate — there's only one version of the business logic.

**A: Is there a difference between how you'd design a webhook for financial transactions vs,
say, a webhook for a social media "like"?**

B: Great question. For financial transactions: you need strict delivery guarantees (max retries,
dead letter, alerting), signature verification is non-negotiable, idempotency is critical (double
charging is catastrophic), and payload must include all transaction details for audit purposes.
For a social media like: eventual consistency is fine, losing an occasional delivery is not
catastrophic, you might skip the dead letter queue for simplicity. The design should match the
stakes. Financial webhooks deserve maximum reliability investment.

**A: How do we document what changed between v1 and v2 of our API?**

B: A changelog. Every version gets a dated entry documenting what changed, with before/after
examples for any breaking changes, and a migration guide that walks consumers through the exact
code changes needed. Stripe's changelog is the benchmark — every change is listed with the
exact field affected, what changed, and what to do. The format matters: developers need to scan
it quickly to understand if the change affects their integration.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Question 1: What is API versioning and why does it matter?**

API versioning is the practice of maintaining multiple versions of an API simultaneously so that
when you introduce breaking changes, existing clients continue working unchanged while new clients
can adopt the new version. It matters because once you publish an API, other systems depend on it.
Breaking changes — removing a field, renaming a field, changing behavior — can break production
systems that your customers run. Versioning decouples your release schedule from your customers'
migration schedule.

A breaking change is anything that requires existing clients to change their code. Non-breaking
changes (adding new optional fields, adding new endpoints) can be deployed without versioning.

---

**Question 2: Compare URL versioning, header versioning, and query parameter versioning.**

URL versioning (`/v1/users`) is the most common approach. Pros: visible in logs, easy to route,
browser-testable, easy to document separately. Cons: URL "clutter", not strictly RESTful.

Header versioning (`Accept: application/vnd.api.v2+json`) is cleaner from a URL perspective.
Pros: URL identifies resource without version. Cons: harder to test in browser, hidden in logs,
caching complexity (must use Vary: Accept).

Query parameter versioning (`/users?version=2`) is simplest to implement but easiest to misuse.
Pros: simple implementation. Cons: easy to forget, cache pollution, adds noise to URLs.

Recommendation: URL versioning for most teams due to operational simplicity.

---

**Question 3: What is a webhook and how does it differ from polling?**

A webhook is a reverse API — the server calls your server when an event occurs. Polling is
your server repeatedly asking theirs "anything new?" on a schedule.

Webhooks are superior when events are sparse (polling wastes requests) or when low latency
matters (you don't want to wait until next poll interval). Polling is simpler to implement
and works when your server isn't publicly reachable.

In webhook design: include event type, timestamp, unique event ID, complete object data,
and HMAC signature. Use exponential backoff for retries. Guarantee at-least-once delivery.
Require consumers to be idempotent.

---

**Question 4: How do you secure webhooks?**

HMAC-SHA256 signature verification. The sender and receiver share a secret key. The sender
signs the raw payload bytes with the secret using HMAC-SHA256 and includes the signature in
a request header. The receiver independently computes the HMAC of the received payload and
compares it (using constant-time comparison to prevent timing attacks).

Also include a timestamp in the signed payload and reject events older than 5 minutes to
prevent replay attacks. Never process a webhook payload before verifying its signature.

---

**Question 5: What is consumer-driven contract testing and how does Pact implement it?**

Consumer-driven contract testing is an approach where API consumers define their expectations
(contracts) and API providers verify they satisfy those contracts. The consumer writes tests
that produce a contract file specifying what request they make and what response shape they
expect. The provider runs these contracts against their real implementation.

Pact implements this with: a consumer-side test that generates pact files, a Pact Broker that
stores contracts, and provider-side verification that checks real responses against stored contracts.
The "can-i-deploy" command then answers whether a provider version satisfies all consumer contracts
in a given environment.

This enables testing API compatibility without deploying both services simultaneously.

---

**Question 6: What are the core principles of developer-friendly API design?**

Predictability: consistent naming (plural nouns, HTTP verbs for actions), consistent error
format, consistent pagination. Discoverability: comprehensive documentation with runnable
examples, multi-language code samples. Error clarity: error codes that tell developers exactly
what went wrong and what to do about it.

Design-first using OpenAPI spec: write the spec before code, review the contract with
stakeholders, generate documentation and SDK stubs from the spec. Versioning with lifecycle
management: announce, deprecate, sunset, remove — with advance notice and migration guides.
SDKs that eliminate boilerplate: authentication, error handling, retries, pagination.

---

**Question 7: How does Stripe handle API versioning, and why is it considered best practice?**

Stripe uses date-based versions (e.g., `2024-08-01`). Each API key is locked to the version
current when it was created. All requests made with that key use that version automatically.
Developers who want to use a newer version either create a new API key or send a `Stripe-Version`
header.

This approach is considered best practice because: existing integrations are never affected by
new versions, breaking changes can be shipped frequently without customer disruption, the dashboard
shows developers exactly what changed between their current version and the latest, and developers
can test new versions before committing to them.

---

**Question 8: What is the deprecation lifecycle for an API version?**

Four stages: Announce (version is available and recommended; old version still works, no warnings
yet), Deprecate (old version still works but triggers deprecation headers in responses — Deprecation:
true, Sunset: date), Sunset (old version stops accepting requests, returns 410 Gone or 400 with
clear migration message), Remove (old version code is deleted, resources freed).

Between announce and sunset, operators should log every call to the deprecated version, email the
developers making those calls, provide detailed migration guides, and give sufficient advance notice
— typically 6+ months for public APIs.

---

**Question 9: What are webhook anti-patterns and how do you avoid them?**

(1) Thin payloads with just an ID — consumers must call your API to get details, creating
latency and coupling. Fix: include complete object data. (2) No idempotency key — consumers
can't deduplicate. Fix: include unique event ID. (3) No signature verification — anyone can
forge events. Fix: HMAC-SHA256 sign every payload. (4) Synchronous delivery during request
processing — slow subscribers slow your API. Fix: async delivery via queue. (5) No dead letter
handling — failed events are silently dropped. Fix: dead letter queue + alerting + replay UI.
(6) No versioning on payload schema — payload changes break consumers. Fix: include api_version
in payload.

---

**Question 10: When should an internal API be treated with the same rigor as a public API?**

When you do not control all its consumers. If an "internal" API is called by another team, a
contractor, or a partner system, it effectively has external consumers and deserves external-API
rigor: versioning, changelog, stable contract, migration notice before breaking changes.

Also: internal APIs that might go public eventually should be designed to that standard from day
one. Retroactively adding versioning, documentation, and stability guarantees is extremely painful.
The heuristic is simple — if you cannot force all consumers to update their code on your timeline,
treat it as a public API. If you control all consumers and can coordinate migrations, lighter process
is acceptable.

---

*End of Chapter 49: API Design at Scale*

---

**Next Chapter:** Chapter 50 — Event-Driven Architecture: From Simple Queues to Event Sourcing
