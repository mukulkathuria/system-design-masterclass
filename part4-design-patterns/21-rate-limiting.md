# Rate Limiting — The Complete Guide

> *"You wouldn't let a thousand people walk through a single door at the same time. Rate limiting is the bouncer at your API's door."*

---

## Table of Contents

1. [What Is Rate Limiting and Why Do You Need It?](#1-what-is-rate-limiting)
2. [Token Bucket Algorithm](#2-token-bucket-algorithm)
3. [Leaky Bucket Algorithm](#3-leaky-bucket-algorithm)
4. [Fixed Window Counter](#4-fixed-window-counter)
5. [Sliding Window Log](#5-sliding-window-log)
6. [Sliding Window Counter](#6-sliding-window-counter)
7. [Where to Implement Rate Limiting](#7-where-to-implement-rate-limiting)
8. [Rate Limiting Keys](#8-rate-limiting-keys)
9. [Distributed Rate Limiting](#9-distributed-rate-limiting)
10. [Redis-Based Rate Limiting](#10-redis-based-rate-limiting)
11. [Lua Scripts for Atomic Operations](#11-lua-scripts)
12. [Rate Limiting Responses — 429 and Retry-After](#12-rate-limiting-responses)
13. [Throttling vs Rate Limiting](#13-throttling-vs-rate-limiting)
14. [Twitter API Rate Limiting](#14-twitter-api-rate-limiting)
15. [Stripe Rate Limiting](#15-stripe-rate-limiting)
16. [Adaptive Rate Limiting](#16-adaptive-rate-limiting)
17. [Rate Limiting for Web Scrapers](#17-rate-limiting-for-web-scrapers)
18. [Agent Discussion](#18-agent-discussion)
19. [Top 10 Interview Questions](#19-top-10-interview-questions)

---
## 1. What Is Rate Limiting?

### The Simple Explanation

Imagine you run a lemonade stand. On a normal day, you can serve 10 customers per minute comfortably.
But one day, 500 people show up at once because someone posted about you on social media.
You physically cannot serve all of them -- you'd run out of lemons, cups, and your arms would fall off.

So you put up a sign: **"Maximum 10 customers served per minute."** Anyone beyond that has to wait or come back later.

That sign is rate limiting.

In the software world, rate limiting controls how many requests a client (user, app, or machine) can make to your API or service within a given time window.

### Why Do You Need Rate Limiting?

#### 1. Protection Against Abuse

Without rate limiting, a single bad actor can:
- Send millions of requests and crash your servers (DoS attack)
- Try millions of password combinations (brute-force attack)
- Scrape your entire database of products/prices
- Spam your email-sending endpoint

```
Without Rate Limiting:
+-----------------------------------------+
|  Attacker sends 10,000 req/sec          |
|                                         |
|  -> Your database gets hammered         |
|  -> CPU spikes to 100%                  |
|  -> Legitimate users get errors         |
|  -> Service crashes                     |
|  -> Everyone is unhappy                 |
+-----------------------------------------+

With Rate Limiting:
+-----------------------------------------+
|  Attacker sends 10,000 req/sec          |
|                                         |
|  -> Rate limiter blocks 9,900 requests  |
|  -> Only 100 req/sec reach your server  |
|  -> Service stays healthy               |
|  -> Legitimate users unaffected         |
|  -> Attacker gets 429 errors            |
+-----------------------------------------+
```

#### 2. Fairness Between Users

Think of a public library with 10 computers. Without rules, one person could sit at all 10 computers all day. That's not fair to other patrons.

Rate limiting ensures that no single user can monopolize shared resources. If you have 10,000 API users but only enough server capacity for 1,000 concurrent requests, rate limiting distributes that capacity fairly.

#### 3. Cost Control

This is especially important for services that charge per use:
- Every API call to OpenAI costs money
- Every database query uses compute
- Every email sent via SendGrid costs a fraction of a cent

If you have a bug that accidentally sends 1 million API requests, rate limiting saves you from a $50,000 bill.

#### 4. Quality of Service (QoS)

Rate limiting helps you guarantee response times. If you promise "API responses in under 100ms," you need to ensure your servers aren't overwhelmed. Rate limiting is the mechanism that enforces this promise.

#### 5. Business Model Enforcement

Freemium APIs use rate limiting to enforce tiers:
- Free tier: 100 requests/day
- Pro tier: 10,000 requests/day
- Enterprise tier: Unlimited

This is how companies monetize their APIs.

### The Core Trade-Off

```
Strict Rate Limiting            Loose Rate Limiting
--------------------            -------------------
+ Better protection             + Better user experience
+ Lower server costs            + More throughput
- Legitimate users may hit it   - Easier to abuse
- Can hurt developer experience - Higher infrastructure costs
```

---
## 2. Token Bucket Algorithm

### The Analogy

Picture a bucket that holds tokens (like poker chips). Every second, the system drops new tokens into the bucket. When you want to make an API request, you take one token out. If there are no tokens left, you have to wait.

The bucket has a maximum capacity -- so tokens don't pile up forever.

```
Token Bucket Visualization:

Time 0:  [Token][Token][Token][Token][Token]   <- Bucket has 5 tokens (max capacity: 5)

Time 1:  System adds 2 tokens/sec
         User makes 3 requests (takes 3 tokens)
         
         Tokens added:   +2
         Tokens removed: -3
         
         [Token][Token][Token][Token]           <- 4 tokens remaining

Time 2:  [Token][Token][Token][Token][Token]   <- System added 2, now at max (5)
         User bursts with 5 requests
         
         [        EMPTY        ]                <- All 5 tokens used

Time 3:  User sends another request
         Bucket is empty -> REQUEST REJECTED (429)
         
         Meanwhile, system slowly adds 2 tokens/sec...
         
Time 4:  [Token][Token]                        <- 2 tokens available again
         User can send 2 more requests
```

### How It Works -- Step by Step

```
Parameters:
  - bucket_capacity = 10    (max burst size)
  - refill_rate = 2         (tokens added per second)
  - current_tokens = 10     (starts full)

Algorithm:
  1. Calculate time since last request
  2. Add (elapsed_time x refill_rate) tokens to bucket
  3. Cap tokens at bucket_capacity (no overflow)
  4. If tokens >= 1: consume 1 token, allow request
  5. If tokens < 1: reject request (429)
```

### Python Implementation

```python
import time
import threading

class TokenBucket:
    """
    Token Bucket Rate Limiter
    
    Think of it like a water bucket with a hole:
    - Water drips in at a constant rate (tokens added)
    - Each request takes water out (consumes token)
    - Bucket has a max size (burst capacity)
    """
    
    def __init__(self, capacity: int, refill_rate: float):
        self.capacity = capacity
        self.refill_rate = refill_rate
        self.tokens = capacity  # Start full
        self.last_refill_time = time.time()
        self.lock = threading.Lock()
    
    def _refill(self):
        """Add tokens based on time elapsed since last check"""
        now = time.time()
        elapsed = now - self.last_refill_time
        tokens_to_add = elapsed * self.refill_rate
        self.tokens = min(self.capacity, self.tokens + tokens_to_add)
        self.last_refill_time = now
    
    def consume(self, tokens: int = 1) -> bool:
        with self.lock:
            self._refill()
            if self.tokens >= tokens:
                self.tokens -= tokens
                return True  # Request allowed
            else:
                return False  # Rate limited!


# Usage Example
limiter = TokenBucket(capacity=10, refill_rate=2)  # 10 burst, 2/sec steady

for i in range(15):
    allowed = limiter.consume()
    status = "ALLOWED" if allowed else "BLOCKED (429)"
    print(f"Request {i+1}: {status}")
    time.sleep(0.1)
```

### Token Bucket: Pros and Cons

| Aspect | Detail |
|--------|--------|
| **Pro: Handles Bursts** | Users can burst up to `capacity` requests instantly. Great for real usage patterns. |
| **Pro: Simple to Understand** | The analogy is intuitive. Easy to explain to stakeholders. |
| **Pro: Widely Used** | Used by AWS, Stripe, Twitter, and most major APIs. |
| **Con: Memory Per User** | Need to store state (current tokens, last refill time) for every user. |
| **Con: Tricky to Tune** | Choosing the right capacity and refill rate requires experimentation. |
| **Con: Distributed Challenge** | Hard to implement correctly when you have multiple servers. |

### When to Use Token Bucket

- **Best for**: APIs where users legitimately burst (mobile apps that queue up requests)
- **Also good for**: Network bandwidth limiting
- **Classic example**: AWS API Gateway uses token bucket for throttling

---
## 3. Leaky Bucket Algorithm

### The Analogy

Imagine a bucket with a small hole in the bottom. You pour water in the top (requests come in), and it drips out the bottom at a constant rate (requests are processed).

If water pours in faster than it drips out, the bucket fills up. If it overflows -- too bad, that water (request) is lost.

The key difference from Token Bucket: the output rate is **always constant**. No bursting.

```
Leaky Bucket Visualization:

Incoming requests (bursty):     XXXXXXXX  XXXXXXXXXXXXX
                                 |||||||||  |||||||||||||
                        +------------------------------+
                        |  QUEUE (max size = 5)        |
                        |  [req][req][req][req][req]   |
                        |                              |
                        |  If queue full -> DROP (429) |
                        +--------------+---------------+
                                       |
                                       v  (constant drip: 1 req/sec)
Outgoing requests (smooth):    X X X X X X X X X X X X
```

### How Leaky Bucket Differs from Token Bucket

```
Token Bucket:                       Leaky Bucket:
-------------                       -------------
Allows bursts                       No bursts -- always smooth
Output rate varies                  Output rate is constant
Better for APIs                     Better for traffic shaping
```

### Implementation

```python
import time
import threading
from collections import deque

class LeakyBucket:
    def __init__(self, capacity: int, drain_rate: float):
        self.capacity = capacity
        self.drain_rate = drain_rate
        self.queue = deque()
        self.last_drain_time = time.time()
        self.lock = threading.Lock()
    
    def _drain(self):
        now = time.time()
        elapsed = now - self.last_drain_time
        requests_to_drain = int(elapsed * self.drain_rate)
        for _ in range(min(requests_to_drain, len(self.queue))):
            self.queue.popleft()
        if requests_to_drain > 0:
            self.last_drain_time = now
    
    def add_request(self) -> bool:
        with self.lock:
            self._drain()
            if len(self.queue) < self.capacity:
                self.queue.append(time.time())
                return True  # Request accepted
            else:
                return False  # Bucket full, request dropped
```

### Leaky Bucket: Pros and Cons

| Aspect | Detail |
|--------|--------|
| **Pro: Smooth Output** | Downstream services always get a consistent rate. Great for protecting databases. |
| **Pro: No Bursts** | Prevents sudden spikes from reaching your infrastructure. |
| **Con: No Burst Allowed** | Legitimate users with bursty patterns get worse experience. |
| **Con: Queue Complexity** | Need to manage a queue, which adds memory and complexity. |
| **Con: Delay vs Drop** | Requests can be queued (delayed) rather than immediately rejected. |

---
## 4. Fixed Window Counter

### The Analogy

Think of a bouncer at a nightclub with a clicker counter. They count how many people enter each hour. At the top of each hour, they reset the counter to zero. If 100 people have entered in the current hour and the limit is 100, the next person gets turned away -- even if it's 11:59.

```
Fixed Window Counter:

           Window 1                  Window 2
  +-------------------------+ +-------------------------+
  | 00:00          00:59:59 | | 01:00          01:59:59 |
  |                         | |                         |
  | count = 0...1...2...100 | | count = 0 <- RESET      |
  |                         | |                         |
  +-------------------------+ +-------------------------+
```

### The Critical Edge Case Problem

Here's why Fixed Window Counter is tricky. Suppose you allow 100 requests per hour:

```
The Boundary Attack:

  Window 1: 11:00 - 11:59:59    Window 2: 12:00 - 12:59:59
  --------------------------    ----------------------------
  
  At 11:59: User sends 100 requests  <->  At 12:00: User sends 100 requests
  
  In just 1 minute, the user sent 200 requests!
  
  Timeline:
  
  11:58  11:59  12:00  12:01
    |      |      |      |
    |   100 req  100 req  |
    +------+------+-------+
            ^
        200 requests in 2 minutes
        But system thinks: '100 in window 1, 100 in window 2 -- all good!'
```

This is the **"boundary spike"** problem. A user can effectively double their rate limit by making requests at the boundary of two windows.

### Implementation

```python
import time
import threading
from collections import defaultdict

class FixedWindowCounter:
    def __init__(self, limit: int, window_seconds: int):
        self.limit = limit
        self.window_seconds = window_seconds
        self.counters = defaultdict(int)
        self.lock = threading.Lock()
    
    def _get_window_key(self, user_id: str) -> str:
        window_num = int(time.time() / self.window_seconds)
        return f"{user_id}:{window_num}"
    
    def is_allowed(self, user_id: str) -> bool:
        with self.lock:
            key = self._get_window_key(user_id)
            self.counters[key] += 1
            return self.counters[key] <= self.limit
```

### Fixed Window: Pros and Cons

| Aspect | Detail |
|--------|--------|
| **Pro: Simple** | Easiest to understand and implement. |
| **Pro: Memory Efficient** | Just one counter per user per window. |
| **Pro: Fast** | Just an increment and compare. |
| **Con: Boundary Problem** | Users can double their rate by hitting boundaries. |
| **Con: Bursty at Start of Window** | All users can burst at the start of each window. |
| **Con: Inaccurate** | Doesn't accurately represent 'requests in the last N seconds.' |

---
## 5. Sliding Window Log

### The Analogy

Instead of a single counter, keep a detailed log (diary) of every request with its exact timestamp. When a new request comes in, look back exactly N seconds in the log and count. If the count is under the limit, allow the request and log it. Otherwise, reject.

```
Sliding Window Log Example (limit: 5 requests per 60 seconds):

Current time: 12:01:30

Log entries:
  12:00:10 <- [60 seconds ago would be 12:00:30, so this is OUTSIDE the window]
  12:00:45 <- INSIDE window
  12:00:52 <- INSIDE window  
  12:01:00 <- INSIDE window
  12:01:15 <- INSIDE window
  12:01:28 <- INSIDE window (just now)
  
Count in last 60 seconds: 5 -> AT LIMIT -> New request REJECTED

As time passes:
  At 12:01:46: The 12:00:45 entry falls outside the window
  Log now has 4 entries in window -> New request ALLOWED
```

### Implementation

```python
import time
import threading
from collections import deque

class SlidingWindowLog:
    def __init__(self, limit: int, window_seconds: int):
        self.limit = limit
        self.window_seconds = window_seconds
        self.logs = {}
        self.lock = threading.Lock()
    
    def is_allowed(self, user_id: str) -> bool:
        with self.lock:
            now = time.time()
            window_start = now - self.window_seconds
            
            if user_id not in self.logs:
                self.logs[user_id] = deque()
            
            log = self.logs[user_id]
            
            # Remove timestamps outside the current window
            while log and log[0] <= window_start:
                log.popleft()
            
            if len(log) < self.limit:
                log.append(now)
                return True  # Allowed
            else:
                return False  # Rate limited
```

### Sliding Window Log: Pros and Cons

| Aspect | Detail |
|--------|--------|
| **Pro: Most Accurate** | No boundary problem. Truly counts requests in last N seconds. |
| **Pro: No Spikes** | Smooth, fair rate limiting. |
| **Con: Memory Intensive** | Must store every request timestamp. |
| **Con: Hard to Distribute** | Syncing logs across servers is complex. |

---
## 6. Sliding Window Counter

### The Analogy

This is the clever hybrid. Instead of storing every timestamp (too much memory) or just counting in fixed windows (inaccurate at boundaries), we use two fixed window counters and calculate an approximation.

Think of it like blending two photos together:
- Photo 1: How many requests happened in the previous window?
- Photo 2: How many requests happened in the current window?
- Blend: Weight them based on how far we are into the current window.

```
Sliding Window Counter Example:

Limit: 100 requests per minute

Previous window (11:00-11:59): count = 80
Current window  (12:00-12:59): count = 30
Current time: 12:00:45 (45 seconds into current window, 75% through)

Weight of previous window: 1 - 0.75 = 0.25 (only 25% overlaps our 60-sec window)
Weight of current window:  1.0 (100% of it is in our window)

Estimated count = (80 x 0.25) + (30 x 1.0)
                = 20 + 30
                = 50 requests in the last 60 seconds

50 < 100 -> REQUEST ALLOWED!
```

### Visual Diagram

```
         Previous Window              Current Window
    +------------------------+------------------------+
    |  count_prev = 80       |  count_curr = 30       |
    |                        |                        |
    |  11:00                 |11:59   12:00           |12:00:45
    +------------------------+------------------------+
                              ^
                         Now = 12:00:45
                         
    Last 60 seconds: <------------------------------------------
                     11:00:45                            12:00:45
                     
    Fraction of prev window overlapping our look-back:
      = 1 - (seconds into current window / window size)
      = 1 - (45/60)
      = 0.25
```

### Implementation

```python
import time
import threading
from collections import defaultdict

class SlidingWindowCounter:
    def __init__(self, limit: int, window_seconds: int):
        self.limit = limit
        self.window_seconds = window_seconds
        self.counters = defaultdict(lambda: defaultdict(int))
        self.lock = threading.Lock()
    
    def _get_window_id(self, timestamp: float) -> int:
        return int(timestamp / self.window_seconds)
    
    def is_allowed(self, user_id: str) -> bool:
        with self.lock:
            now = time.time()
            current_window = self._get_window_id(now)
            prev_window = current_window - 1
            window_offset = (now % self.window_seconds) / self.window_seconds
            
            prev_count = self.counters[user_id].get(prev_window, 0)
            curr_count = self.counters[user_id].get(current_window, 0)
            
            estimated_count = (prev_count * (1 - window_offset)) + curr_count
            
            if estimated_count < self.limit:
                self.counters[user_id][current_window] += 1
                return True
            else:
                return False
```

### Algorithm Comparison Table

| Algorithm | Accuracy | Memory | Speed | Burst Support | Distributed Friendly |
|-----------|----------|--------|-------|---------------|----------------------|
| Fixed Window Counter | Low (boundary issue) | O(1) per user | Very Fast | Yes (at boundary) | Easy |
| Sliding Window Log | Exact | O(requests) | Medium | No | Hard |
| Sliding Window Counter | Good (~0.003% error) | O(1) per user | Fast | Limited | Medium |
| Token Bucket | Good | O(1) per user | Fast | Yes (intentional) | Hard |
| Leaky Bucket | Good | O(queue size) | Medium | No | Medium |

**Winner for most use cases: Sliding Window Counter** -- best balance of accuracy, memory, and speed.

---
## 7. Where to Implement Rate Limiting

### The Four Layers

```
                    Internet
                       |
                       v
    +----------------------------------+
    |  1. Client-Side Rate Limiting    |  <- In your SDK/app
    +------------------+---------------+
                       |
                       v
    +----------------------------------+
    |  2. API Gateway / Load Balancer  |  <- Most common place
    |     (nginx, AWS API Gateway,     |
    |      Kong, Cloudflare)           |
    +------------------+---------------+
                       |
                       v
    +----------------------------------+
    |  3. Service-Level Rate Limiting  |  <- In your application code
    |     (per microservice)           |
    +------------------+---------------+
                       |
                       v
    +----------------------------------+
    |  4. Infrastructure Level         |  <- OS/network limits
    |     (iptables, tc, ulimit)       |
    +----------------------------------+
```

### Layer 1: Client-Side Rate Limiting

The client (your mobile app, SDK, browser) throttles itself before even sending requests.

**Pros**: Saves network roundtrips, better UX (no 429 errors), reduces load on servers.
**Cons**: Clients can bypass it (malicious users just ignore your SDK), not reliable for security.

### Layer 2: API Gateway (Most Important)

This is where most production rate limiting happens. Example using Kong API Gateway:

```yaml
plugins:
  - name: rate-limiting
    config:
      minute: 100
      hour: 1000
      policy: redis
      redis_host: redis.internal
      redis_port: 6379
```

**Pros**: Central control point, applies to ALL clients, easy to configure.
**Cons**: Single point of failure (needs high availability).

### Layer 3: Service-Level Rate Limiting

Each microservice implements its own rate limiting for fine-grained control.

Use case: Payment service limits to 5 payment attempts per user per hour (regardless of what the API gateway allows). This prevents fraud even if someone bypasses the gateway.

### Layer 4: Infrastructure Level

```nginx
# nginx rate limiting
http {
    limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;
    
    server {
        location /api/ {
            limit_req zone=api burst=20 nodelay;
        }
    }
}
```

---
## 8. Rate Limiting Keys

### What Are Rate Limiting Keys?

A rate limiting key is the identifier used to track who is making requests. Different keys create different rate limit buckets.

### Option 1: Per-IP Address

```
key = client_ip_address  # e.g., '192.168.1.100'
```

**Good**: Simple, works even for unauthenticated requests.
**Bad**: Shared IPs (offices, universities, NAT) mean all employees share the same limit. Attackers can rotate IPs.

### Option 2: Per-User ID

```
key = authenticated_user_id  # e.g., 'user_12345'
```

**Good**: Fair per-user, works with authenticated APIs.
**Bad**: Only works after authentication.

### Option 3: Per-API Key

```
key = api_key  # e.g., 'sk-prod-abc123xyz'
```

**Good**: Great for developer APIs. Each integration gets its own limit.
**Bad**: API keys can be stolen and shared.

### Option 4: Per-Endpoint

```
key = f"{user_id}:{endpoint}"  # e.g., 'user_12345:/api/send-email'
```

**Good**: Different limits for different operations. 1000 reads/hour but only 10 writes/hour.
**Bad**: More complex configuration.

### Combining Keys

Production systems often combine multiple keys:

```python
def get_rate_limit_keys(request):
    return {
        'global_ip': f'ip:{request.ip}',                           # Overall IP limit
        'user_endpoint': f'user:{request.user_id}:{request.path}',  # Per-user per-endpoint
        'api_key_global': f'apikey:{request.api_key}',              # API key overall
    }

# Example limits:
# global_ip: 1000 req/hour (prevents DoS from one IP)
# user_endpoint POST /emails: 100 req/hour (prevents email spam)
# api_key_global: 10000 req/hour (service-level limit)
```

---
## 9. Distributed Rate Limiting

### The Problem

When you have a single server, rate limiting is easy -- just keep a counter in memory. But what about 10 API gateway servers?

```
Without Distributed Rate Limiting (BROKEN):

Client ->  Server A  (counter: 4/10)   <- Each server has its OWN counter!
Client ->  Server B  (counter: 3/10)   
Client ->  Server C  (counter: 5/10)   
...
Client ->  Server J  (counter: 6/10)   

Total requests made: 4+3+5+...+6 = 47 requests
But each server thinks the user is under the 10 request limit!

User effectively bypassed rate limiting just because of load balancing.
```

### Solution: Centralized Counter in Redis

```
                    +----------------------+
Client ->  Server A |                      |
Client ->  Server B |  Redis (shared       |
Client ->  Server C |  rate limit store)   |
Client ->  Server D |                      |
...                 |  user123: 47         |
Client ->  Server J |  user456: 8          |
                    +----------------------+

Now every server reads from and writes to the same counter.
user123 has made 47 requests total, regardless of which server handled each.
```

### Solution 2: Rate Limit at the Edge (CDN)

Use Cloudflare, Fastly, or AWS CloudFront which have globally distributed rate limiting built in.

```
User -> Cloudflare Edge Node (has global counter) -> Your servers
```

Best solution for most companies. Let the CDN handle the heavy lifting.

### The Clock Skew Problem

In distributed systems, server clocks can differ by 50-100ms. When calculating which window a request belongs to, different servers might assign the same request to different windows.

**Fix**: Always use server-side time from a single source. Use Redis's `TIME` command to get a consistent timestamp rather than each application server's local clock.

```python
# WRONG: Uses local server time (can differ across nodes)
current_window = int(time.time() / 60)

# RIGHT: Uses Redis server time (consistent across all nodes)
redis_time = r.time()  # Returns [seconds, microseconds]
current_window = int(redis_time[0] / 60)
```

---
## 10. Redis-Based Rate Limiting

### Why Redis?

Redis is the go-to for distributed rate limiting because:
- It's extremely fast (in-memory, microsecond operations)
- It has atomic operations (INCR, EXPIRE)
- It supports TTL (keys automatically expire)
- It's battle-tested at scale (Twitter, GitHub, Stripe all use Redis for rate limiting)

### Basic Redis Rate Limiting with INCR + EXPIRE

```python
import redis
import time

r = redis.Redis(host='localhost', port=6379, db=0)

def is_rate_limited(user_id: str, limit: int, window_seconds: int) -> bool:
    # Key includes the current time window
    window = int(time.time() / window_seconds)
    key = f'rate_limit:{user_id}:{window}'
    
    # Atomically increment
    count = r.incr(key)
    
    # Set expiry only on the first request in this window
    if count == 1:
        r.expire(key, window_seconds * 2)  # 2x for safety margin
    
    return count > limit  # Returns True if IS rate limited
```

### The Race Condition Problem

The above code has a subtle bug. Between `INCR` and `EXPIRE`, another process might execute.
If the server crashes between those two commands, the key never expires -- causing a permanent block!

```
Race Condition Timeline:

Thread 1: INCR key -> count = 1
                                Thread 2: INCR key -> count = 2
Thread 1: EXPIRE key 60
                                Thread 2: EXPIRE key 60  (resets the timer!)

Problem: Thread 2 just extended the expiry by 60 seconds!
The window doesn't reset when expected.
```

**Solution**: Use Lua scripts (next section) for atomic multi-command operations.

### Token Bucket in Redis

```python
import redis
import time

r = redis.Redis(host='localhost', port=6379)

def token_bucket_redis(user_id: str, capacity: int, refill_rate: float) -> bool:
    key = f'token_bucket:{user_id}'
    now = time.time()
    
    state = r.hmget(key, 'tokens', 'last_refill')
    
    current_tokens = float(state[0]) if state[0] else capacity
    last_refill = float(state[1]) if state[1] else now
    
    elapsed = now - last_refill
    new_tokens = min(capacity, current_tokens + (elapsed * refill_rate))
    
    if new_tokens >= 1:
        new_tokens -= 1
        pipe = r.pipeline()
        pipe.hset(key, mapping={'tokens': new_tokens, 'last_refill': now})
        pipe.expire(key, int(capacity / refill_rate) * 2)
        pipe.execute()
        return True  # Allowed
    else:
        return False  # Rate limited
```

---
## 11. Lua Scripts for Atomic Redis Rate Limiting

### Why Lua Scripts?

Lua scripts run atomically inside Redis -- no other command can execute while your Lua script is running. It's like a database transaction for Redis.

```
Without Lua (race condition possible):
  Thread 1: GET count -> 99
  Thread 2: GET count -> 99
  Thread 1: count < 100, so SET count 100 -> ALLOWED
  Thread 2: count < 100, so SET count 100 -> ALLOWED (WRONG! Should be blocked)
  
  Result: 101 requests went through instead of 100

With Lua (atomic):
  Thread 1: Runs entire Lua script atomically -> GET, check, SET -> ALLOWED (count=100)
  Thread 2: Runs Lua script -> GET -> count=100 -> BLOCKED
  
  Result: Exactly 100 requests go through
```

### Sliding Window Counter in Lua

```lua
-- sliding_window.lua
-- Keys: [rate_limit_key, previous_window_key]
-- Args: [limit, window_seconds, current_time]

local key = KEYS[1]
local prev_key = KEYS[2]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

-- How far into current window are we?
local window_offset = (now % window) / window

-- Get counts from both windows
local curr_count = tonumber(redis.call('GET', key) or 0)
local prev_count = tonumber(redis.call('GET', prev_key) or 0)

-- Estimate total requests in last N seconds
local estimated = curr_count + (prev_count * (1 - window_offset))

if estimated < limit then
    redis.call('INCR', key)
    redis.call('EXPIRE', key, window * 2)
    return {1, math.floor(limit - estimated)}  -- {allowed, remaining}
else
    return {0, 0}  -- {blocked, remaining=0}
end
```

### Using the Lua Script in Python

```python
import redis
import time
import math

r = redis.Redis(host='localhost', port=6379)

SLIDING_WINDOW_SCRIPT = '''
local key = KEYS[1]
local prev_key = KEYS[2]
local limit = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local window_offset = (now % window) / window
local curr_count = tonumber(redis.call('GET', key) or 0)
local prev_count = tonumber(redis.call('GET', prev_key) or 0)
local estimated = curr_count + (prev_count * (1 - window_offset))
if estimated < limit then
    redis.call('INCR', key)
    redis.call('EXPIRE', key, window * 2)
    return {1, math.floor(limit - estimated - 1)}
else
    return {0, 0}
end
'''

script = r.register_script(SLIDING_WINDOW_SCRIPT)

def check_rate_limit(user_id: str, limit: int = 100, window: int = 60):
    now = time.time()
    current_window = math.floor(now / window)
    prev_window = current_window - 1
    
    key = f'rl:{user_id}:{current_window}'
    prev_key = f'rl:{user_id}:{prev_window}'
    
    result = script(
        keys=[key, prev_key],
        args=[limit, window, now]
    )
    
    return {
        'allowed': result[0] == 1,
        'remaining': result[1],
        'limit': limit,
        'reset_at': int((current_window + 1) * window)
    }
```

---
## 12. Rate Limiting Responses -- 429 and Retry-After

### HTTP 429 Too Many Requests

The standard HTTP response for rate limiting. Always return 429, never 503 (which means 'service unavailable').

```
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1735689600
Retry-After: 3600

{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "You have exceeded your rate limit of 100 requests per hour.",
    "limit": 100,
    "window": "1h",
    "reset_at": "2024-01-01T00:00:00Z",
    "retry_after_seconds": 3600,
    "docs": "https://api.example.com/docs/rate-limiting"
  }
}
```

### The Standard Rate Limiting Headers

Include these on EVERY response, not just 429s:

```
X-RateLimit-Limit: 100          <- Max requests allowed in this window
X-RateLimit-Remaining: 73       <- Requests remaining in this window
X-RateLimit-Reset: 1735689600   <- Unix timestamp when the window resets
Retry-After: 3600               <- Only on 429: seconds until they can retry
```

### Python Flask Example

```python
from flask import Flask, jsonify, request
import time

app = Flask(__name__)

@app.route('/api/data')
def get_data():
    user_id = request.headers.get('X-User-ID', 'anonymous')
    result = check_rate_limit(user_id, limit=100, window=3600)
    
    headers = {
        'X-RateLimit-Limit': str(result['limit']),
        'X-RateLimit-Remaining': str(result['remaining']),
        'X-RateLimit-Reset': str(result['reset_at']),
    }
    
    if not result['allowed']:
        retry_after = result['reset_at'] - int(time.time())
        headers['Retry-After'] = str(retry_after)
        return jsonify({'error': {'code': 'RATE_LIMIT_EXCEEDED'}}), 429, headers
    
    return jsonify({'data': 'your data here'}), 200, headers
```

### Client-Side: Handling 429 Gracefully

```python
import requests
import time

def api_request_with_backoff(url: str, max_retries: int = 3):
    for attempt in range(max_retries):
        response = requests.get(url)
        
        if response.status_code == 200:
            return response.json()
        
        elif response.status_code == 429:
            # Respect the server's Retry-After header
            retry_after = int(response.headers.get('Retry-After', 60))
            print(f'Rate limited! Waiting {retry_after} seconds...')
            time.sleep(retry_after)
        
        else:
            response.raise_for_status()
    
    raise Exception('Max retries exceeded')
```

---
## 13. Throttling vs Rate Limiting

### They Are Different Things!

People use these terms interchangeably, but they're distinct:

```
Rate Limiting                       Throttling
-------------                       ----------
Binary: allow or reject             Gradual: slow down requests
Hard limit on request count         Slows down processing speed
Returns 429 when exceeded           Returns 200 but with delays
User knows they're being limited    User might not realize
'You can't make any more requests'  'Your requests will go slower'
```

### Rate Limiting (Hard Stop)

```
User sends 101st request:
  -> Server responds immediately with 429
  -> User must wait
  -> Server barely touched this request (very efficient)
```

### Throttling (Gradual Slowdown)

```
User sends 101st request:
  -> Server accepts the request
  -> Server adds it to a slow queue
  -> Response comes back after 30 seconds instead of 100ms
  -> User thinks the API is slow, doesn't know they're being throttled
```

### When to Use Which

| Situation | Use Rate Limiting | Use Throttling |
|-----------|------------------|----------------|
| Protecting server resources | Yes | No |
| Preventing abuse | Yes | Partially |
| Graceful degradation | No | Yes |
| Background batch jobs | No | Yes |
| Real-time user APIs | Yes | No |
| When you want silent enforcement | No | Yes |

---
## 14. Twitter API Rate Limiting

### How Twitter Does It

Twitter (now X) has one of the most well-documented rate limiting systems. Their API uses a combination of approaches tailored to different use cases.

### Twitter's Rate Limit Tiers

```
Twitter API v2 Rate Limits:

Basic tier (Free):
  - GET /2/tweets: 10 requests / 15 minutes
  - POST /2/tweets: 17 posts / 24 hours
  
Pro tier ($5,000/month):
  - GET /2/tweets/search/recent: 300 requests / 15 minutes  
  - GET /2/tweets: 900 requests / 15 minutes
  
Enterprise tier (custom pricing):
  - Custom limits negotiated with Twitter
  - Access to Firehose (100% of all tweets)
```

### Twitter's Rate Limit Headers

Twitter returns remaining requests and reset time with every response:

```
HTTP/1.1 200 OK
x-rate-limit-limit: 300
x-rate-limit-remaining: 297
x-rate-limit-reset: 1735693200
content-type: application/json; charset=utf-8
```

When you hit the limit:

```
HTTP/1.1 429 Too Many Requests
x-rate-limit-limit: 300
x-rate-limit-remaining: 0
x-rate-limit-reset: 1735693200

{
  "errors": [
    {
      "message": "Too Many Requests",
      "code": 88
    }
  ]
}
```

### Twitter's Window: 15 Minutes

Twitter uses 15-minute sliding windows (900 seconds). Why 15 minutes? Long enough to discourage rapid hammering, short enough that legitimate users don't wait too long.

### Per-Endpoint Limits

Different endpoints have different costs and limits:

```
Cheap endpoints (just reads):
  GET /2/users/:id               -> 300 req / 15 min per app
  
Expensive endpoints (database-intensive):
  GET /2/tweets/search/recent    -> 300 req / 15 min (Pro)
  GET /2/tweets/search/all       -> Academic/Enterprise only
  
Write endpoints (prevent spam):
  POST /2/tweets                 -> 17 / 24 hours (Basic)
  POST /2/dm/conversations       -> 1000 / 24 hours (Pro)
```

### Handling Twitter Rate Limits in Code

```python
import tweepy
import time

class TwitterRateLimitHandler:
    def __init__(self, client: tweepy.Client):
        self.client = client
    
    def post_tweet_safely(self, text: str):
        try:
            response = self.client.create_tweet(text=text)
            return response
        except tweepy.TooManyRequests as e:
            reset_time = int(e.response.headers.get('x-rate-limit-reset', time.time() + 900))
            wait_time = reset_time - time.time() + 5  # 5 second buffer
            print(f'Rate limited. Waiting {wait_time:.0f} seconds...')
            time.sleep(max(0, wait_time))
            return self.post_tweet_safely(text)  # Retry
```

---
## 15. Stripe Rate Limiting

### Stripe's Approach

Stripe is a payment API used by millions of businesses. Their rate limiting is designed for reliability and predictability -- when you're processing payments, you need to know exactly what to expect.

### Stripe's Rate Limits

```
Stripe's limits (as of 2024):

Live mode:
  - 100 requests per second per account (default)
  - Some endpoints: 25 requests per second
  
Test mode:
  - 25 requests per second
  
Special limits:
  - Balance retrieval: 5 req/sec
  - Payout creation: 5 per day (for most accounts)
  - Webhook endpoints: 100 max per account
```

### Stripe's Response Headers

```
HTTP/1.1 429 Too Many Requests
Stripe-Version: 2023-10-16
Request-Id: req_abc123
Retry-After: 1

{
  "error": {
    "type": "rate_limit_error",
    "message": "Too many requests hit the API too quickly.",
    "code": "rate_limit"
  }
}
```

### Why Stripe Returns `Retry-After: 1`

Stripe often allows you to retry after just 1 second. Their rate limiting is designed to smooth out bursts, not permanently block you. They use a token bucket algorithm that refills quickly.

### Stripe's Idempotency Keys -- The Critical Feature

Every write request should include an idempotency key. This prevents duplicate charges if you retry a rate-limited request.

```python
import stripe
import time
import uuid
import random

stripe.api_key = 'sk_live_...'

def create_payment_with_retry(amount: int, currency: str, customer_id: str):
    idempotency_key = str(uuid.uuid4())  # Unique for this payment attempt
    max_retries = 5
    
    for attempt in range(max_retries):
        try:
            charge = stripe.PaymentIntent.create(
                amount=amount,
                currency=currency,
                customer=customer_id,
                idempotency_key=idempotency_key,  # Safe to retry -- won't double-charge
            )
            return charge
        
        except stripe.error.RateLimitError:
            if attempt == max_retries - 1:
                raise
            # Exponential backoff: 1s, 2s, 4s, 8s, 16s
            wait_time = (2 ** attempt) + (random.random() * 0.5)  # Add jitter
            time.sleep(wait_time)
```

### Stripe's Retry Guidance: Exponential Backoff + Jitter

```
Attempt 1: Wait 1 second
Attempt 2: Wait 2 seconds
Attempt 3: Wait 4 seconds
Attempt 4: Wait 8 seconds
Attempt 5: Wait 16 seconds
+ Random jitter (0-500ms) to prevent thundering herd

WHY JITTER?
If 1000 clients all hit the rate limit and all wait exactly 1 second,
they'll all retry at the same time and hit the rate limit AGAIN.
Jitter spreads retries out over time, breaking the synchronized wave.
```

---
## 16. Adaptive Rate Limiting

### What Is Adaptive Rate Limiting?

Standard rate limiting says '100 requests per minute, always.' Adaptive rate limiting says '100 requests per minute when things are fine, but drop to 10 per minute when our CPU is at 95%.'

### The Concept

```
Normal Operation:              High Load:
+----------------------+       +----------------------+
| CPU: 30%             |       | CPU: 95%             |
| Latency: 50ms        |       | Latency: 2000ms      |
| Error Rate: 0.1%     |       | Error Rate: 5%       |
|                      |       |                      |
| Rate Limit: 1000/min |       | Rate Limit: 100/min  |
| (normal operation)   |       | (protective mode)    |
+----------------------+       +----------------------+
```

### Implementation

```python
import time
import threading
from dataclasses import dataclass

@dataclass
class SystemMetrics:
    cpu_percent: float
    error_rate: float  # Last 60 seconds
    avg_latency_ms: float

class AdaptiveRateLimiter:
    def __init__(self, base_limit: int, min_limit: int, metrics_fetcher):
        self.base_limit = base_limit
        self.min_limit = min_limit
        self.metrics_fetcher = metrics_fetcher
        self.current_limit = base_limit
        self._update_thread = threading.Thread(target=self._update_limits, daemon=True)
        self._update_thread.start()
    
    def _calculate_limit(self, metrics: SystemMetrics) -> int:
        if metrics.cpu_percent < 70:
            cpu_factor = 1.0
        elif metrics.cpu_percent >= 95:
            cpu_factor = 0.1  # Only 10% of normal limit
        else:
            cpu_factor = 1.0 - ((metrics.cpu_percent - 70) / 25 * 0.9)
        
        error_factor = max(0.1, 1.0 - (metrics.error_rate * 10))
        latency_factor = 1.0 if metrics.avg_latency_ms < 200 else max(0.2, 200 / metrics.avg_latency_ms)
        
        combined_factor = min(cpu_factor, error_factor, latency_factor)
        return max(self.min_limit, int(self.base_limit * combined_factor))
    
    def _update_limits(self):
        while True:
            time.sleep(10)
            try:
                metrics = self.metrics_fetcher()
                new_limit = self._calculate_limit(metrics)
                if new_limit != self.current_limit:
                    print(f'Adaptive limit changed: {self.current_limit} -> {new_limit}')
                    self.current_limit = new_limit
            except Exception as e:
                print(f'Error updating adaptive limits: {e}')
```

### When to Use Adaptive Rate Limiting

- **Best for**: Services with unpredictable load patterns
- **Best for**: Services with expensive operations that spike under load
- **Important**: Always have a hard floor (minimum limit) -- never drop to 0
- **Real world**: Netflix uses adaptive limits to protect their recommendation engine
- **Also real world**: Google's load shedding uses a form of adaptive throttling

---
## 17. Rate Limiting for Web Scrapers

### The Challenge

Web scrapers are a constant battle. They want your data, you don't want to give it for free. Rate limiting is just one layer of defense.

### Detection Methods

#### 1. Request Rate Analysis

```
Legitimate user pattern:
  12:00:01 - page load
  12:00:05 - click link (4 seconds later - human speed)
  12:00:12 - read content (7 seconds later)
  12:00:25 - click another link (13 seconds later)

Scraper pattern:
  12:00:01.000 - request 1
  12:00:01.050 - request 2  (50ms later - inhuman speed!)
  12:00:01.100 - request 3
  12:00:01.150 - request 4
```

```python
class ScraperDetector:
    def __init__(self):
        self.request_times = {}
    
    def is_suspicious(self, ip: str) -> bool:
        now = time.time()
        times = self.request_times.get(ip, [])
        times = [t for t in times if now - t < 60]
        times.append(now)
        self.request_times[ip] = times
        
        if len(times) < 3:
            return False
        
        intervals = [times[i+1] - times[i] for i in range(len(times)-1)]
        avg_interval = sum(intervals) / len(intervals)
        
        if avg_interval < 0.5:  # Less than 500ms average = likely bot
            return True
        
        # Check if intervals are suspiciously regular (bots are metronomic)
        variance = sum((i - avg_interval)**2 for i in intervals) / len(intervals)
        if variance < 0.01 and avg_interval < 2:
            return True  # Too regular to be human
        
        return False
```

#### 2. User-Agent Analysis

```python
SUSPICIOUS_USER_AGENTS = [
    'python-requests', 'scrapy', 'wget', 'curl',
    'Go-http-client', 'node-fetch', 'axios',
    'Java/', 'Apache-HttpClient'
]

def check_user_agent(user_agent: str) -> bool:
    return any(s.lower() in user_agent.lower() for s in SUSPICIOUS_USER_AGENTS)
```

#### 3. Behavioral Fingerprinting

Real browsers vs. scrapers:

```
Real Browsers:                      Scrapers:
--------------                      --------
Load CSS, images, JS (many reqs)    Only request HTML
Execute JavaScript                  No JS execution (usually)
Send cookies and referrer           Missing cookies or referrer
Consistent fingerprints             Changing fingerprints
Delay between clicks (human)        Instant requests
```

#### 4. Honeypot Traps

Put invisible links on your page that only bots would follow:

```html
<!-- Hidden from real users with CSS -->
<style>.trap-link { display: none; }</style>
<a class='trap-link' href='/api/trap-endpoint'>hidden</a>
```

If anyone hits `/api/trap-endpoint`, they're a bot -- no real user would click an invisible link.

#### 5. Progressive Penalties

Instead of immediately blocking, gradually increase friction:

```
Requests 1-100/hour:      Normal response (< 10ms)
Requests 101-200/hour:    Add 500ms artificial delay
Requests 201-300/hour:    Add 2 second delay + incomplete data
Requests 301-400/hour:    Return 429, mark as suspicious
Requests 401+/hour:       Ban IP for 24 hours, require CAPTCHA on unban
```

---
## 18. Agent Discussion

### 🤖 AGENT DISCUSSION

---

**Agent-A (Junior)**: I keep hearing about rate limiting in interviews but I'm confused -- is it something every company needs, or just big ones like Twitter?

**Agent-B (Senior)**: Every company that has an API needs rate limiting. Even internal APIs. The moment you expose an endpoint -- even to yourself -- you risk someone accidentally calling it in a loop and taking down the service. I've seen a single misconfigured cron job DDoS an internal API. Start with a simple Redis counter from day one.

---

**Agent-A**: What about very early-stage startups? Should they add rate limiting from day one?

**Agent-B**: Absolutely. Add it before you need it, not after. Retrofitting rate limiting into a production system is painful -- you have to coordinate across services, handle backwards compatibility, and do it while traffic is live. A basic Redis INCR/EXPIRE rate limiter takes an hour to add. Don't over-engineer early, but do add the basics.

---

**Agent-A**: When an interviewer asks 'design a rate limiter,' what's the first thing I should say?

**Agent-B**: Clarify requirements. Ask: 'What scale are we designing for? Single server or distributed? Per-user, per-IP, or both? What's the time window? Is accuracy critical or can we accept approximations?' Interviewers love these questions because they show you think like a systems designer, not just a coder who immediately jumps to implementation.

---

**Agent-A**: Why is Token Bucket the most popular algorithm?

**Agent-B**: Because it maps perfectly to real user behavior. Humans are bursty. You might browse Netflix calmly and then click Next Episode, Next Episode, Next Episode rapidly. Token bucket allows those bursts while still enforcing an overall rate. Fixed window would reject those burst requests even if the user's overall rate is fine. The algorithm models human behavior naturally.

---

**Agent-A**: I implemented a rate limiter using a Python dictionary. My coworker said it won't work in production. Why?

**Agent-B**: Three reasons. First, if you restart the service, the dictionary is gone -- all rate limit state is lost, and suddenly every user can send another 100 requests. Second, if you have multiple instances (horizontal scaling), each has its own dictionary and they don't share state -- a user can bypass your limit by hitting different instances. Third, dictionaries grow in memory forever unless you explicitly clean them up, eventually causing an OOM crash. Use Redis for production: it's fast, persistent, and shared.

---

**Agent-A**: What's the actual Redis command sequence for a basic rate limiter?

**Agent-B**: Two commands: `INCR key` which atomically increments the counter (and creates it at 1 if it doesn't exist), then `EXPIRE key seconds` to set the TTL. The subtlety: only call EXPIRE when the count equals 1, meaning it's the first request in this window. If you call EXPIRE on every request, you keep resetting the timer and the window never closes. And ideally, wrap both in a Lua script so there's no race condition between them.

---

**Agent-A**: Why does the race condition matter so much? Can't we just deal with a few extra requests?

**Agent-B**: For a simple counter, sure, a few extra requests might be fine. But consider 'failed login attempts' where you allow 10 before locking the account. If a race condition lets 11, 12, or 15 attempts through, you've weakened your security. For financial transactions -- payment attempts, funds transfers -- every single request matters. Race conditions in rate limiting can mean the difference between catching fraud and missing it.

---

**Agent-A**: What's the thundering herd problem in rate limiting?

**Agent-B**: When a rate limit window resets, every user who was blocked tries to send requests simultaneously. Imagine 10,000 users all waiting for the top of the hour. When the clock ticks to 12:00:00, they all fire requests at once. This spike can overwhelm your server even though you thought you controlled the rate. Solutions: add random jitter (0-500ms delay) when clients retry, use sliding windows instead of fixed windows so resets are gradual, and distribute users across different time-offset windows.

---

**Agent-A**: If I'm designing a distributed rate limiter for a company with 50 API gateway servers, what architecture would you recommend?

**Agent-B**: Redis Cluster for the rate limit store -- it shards across multiple Redis nodes for both capacity and availability. Each API gateway queries Redis before forwarding the request. Use Lua scripts for atomic operations. For ultra-low latency needs (under 1ms), add a local in-memory cache per gateway node that syncs to Redis every 100ms -- you might allow a tiny overage during the sync window but the latency improvement is massive. Also add a circuit breaker: if Redis goes down, fail open so your service stays up.

---

**Agent-A**: How do I handle the case where Redis goes down? Do I fail open or fail closed?

**Agent-B**: Great question that most people don't think about. Fail open means 'if Redis is down, allow all requests' -- your service stays up but rate limiting is disabled. Fail closed means 'if Redis is down, reject all requests' -- you're protected but your service is completely broken. For most APIs, fail open is correct: a temporary rate limiting outage is better than complete service outage. For security-critical endpoints (login, payment processing), fail closed might be appropriate to prevent abuse during the outage window.

---

**Agent-A**: What's adaptive rate limiting? Is it overkill for most companies?

**Agent-B**: It's not overkill if you have variable load patterns. The idea is your rate limit changes based on system health metrics -- CPU, latency, error rate. When CPU hits 90%, drop limits to 10% of normal to protect the service. When CPU recovers to 30%, limits return to normal automatically. Netflix and Google use this at scale. For most smaller companies, a simpler approach is to alert on-call when load is high and manually adjust, but if you're getting to hundreds of thousands of requests per second, automation is necessary.

---

**Agent-A**: How does Twitter handle the case where the same user makes requests to multiple endpoints? Do they share a rate limit?

**Agent-B**: Each endpoint has its own independent bucket. Your 300 GET /tweets/search requests per 15 minutes don't affect your 17 POST /tweets per 24 hours. They're completely separate counters. Some platforms also add a global bucket on top -- you might have 5000 API calls per day total across all endpoints, plus per-endpoint limits. Your code needs to check all applicable buckets and respect whichever one is the most restrictive.

---

**Agent-A**: I see some APIs that return 503 instead of 429 for rate limiting. Is that wrong?

**Agent-B**: Yes, that's wrong but unfortunately common in older APIs. 503 means 'Service Unavailable' -- it implies the server is down or overwhelmed. Many clients are configured to retry 503s immediately (since it usually means temporary overload). 429 correctly signals 'you've sent too many requests, slow down.' The Retry-After header with 429 tells the client exactly when to try again. Returning 503 for rate limiting creates confusion and can lead to clients hammering you harder, making the problem worse.

---

**Agent-A**: What's the difference between rate limiting an API endpoint and rate limiting bandwidth?

**Agent-B**: Request-count rate limiting says 'maximum 100 API calls per minute.' Bandwidth limiting says 'maximum 10MB of data per minute.' They're complementary but different concerns. A user might make only 5 requests per minute but each response is 2MB -- that's 10MB/min of bandwidth even though the request count is very low. You might want to rate limit by both: '100 requests OR 10MB, whichever comes first.' Streaming APIs, file download endpoints, and data export endpoints especially need bandwidth limiting alongside request count limits.

---

**Agent-A**: How would I rate limit a WebSocket connection? There are no individual HTTP requests, just a continuous stream.

**Agent-B**: For WebSockets, you rate limit messages within the connection, not the connections themselves. Every message the client sends through the WebSocket counts against their rate limit. Implement it in your message handler: before processing each incoming message, check the rate limiter. If they're over limit, you can drop the message, send an error frame, or disconnect them. Some systems also rate limit by payload size (bytes per second) since WebSocket messages can vary in size. Connection-level rate limiting (max new connections per IP per second) is a separate concern for preventing connection flooding.

---

**Agent-A**: If someone asked me to design Twitter's rate limiting system in a system design interview, what would be the main components?

**Agent-B**: Five main components. First, the request interceptor at the API gateway -- every request passes through. Second, the identity resolver -- extract user ID or OAuth token from the request headers. Third, the policy store -- a database or config service that maps (user_tier, endpoint) to rate limits. Fourth, the counter store -- a Redis Cluster for distributed, atomic sliding window counters. Fifth, the response enricher -- adds X-RateLimit headers to every response, not just 429s. Then discuss how these components interact and the failure modes: what happens if the policy store or Redis is unavailable.

---

**Agent-A**: What's the hardest part of rate limiting to get right in practice?

**Agent-B**: The clock skew problem in distributed systems. Your 50 API servers might have clocks that differ by 50-100ms due to NTP drift. When calculating 'which window does this request belong to,' different servers might assign the same request to different windows, leading to inconsistent rate limiting where users get different limits depending on which server handles their request. The fix: always use time from a single source. Use Redis's TIME command to get a consistent timestamp rather than each application server's local clock. This adds a tiny bit of latency (one extra Redis call) but eliminates the clock skew problem entirely.

---

**Agent-A**: One last question -- when should I use a service like Cloudflare for rate limiting versus building my own?

**Agent-B**: Use both, for different things. Cloudflare for: DDoS protection, bot detection, IP-based limits at the edge (they can absorb millions of requests per second, and their Turnstile and bot detection is excellent). Build your own for: business-logic rate limiting -- per-user quotas, tier-based limits, per-endpoint rules. These require knowledge of your users, their subscription tiers, and your business rules that Cloudflare doesn't have. In production, you want Cloudflare at the edge for blunt protection against volumetric attacks, and your own Redis-based rate limiter inside your infrastructure for fine-grained control. Defense in depth.

---
## 19. Top 10 Interview Questions

### 🎯 TOP 10 INTERVIEW QUESTIONS

---

### Q1: Design a rate limiter that handles 1 million users making up to 100 requests per minute each.

**Answer:**

Start by clarifying requirements, then describe the architecture:

```
Architecture:

Client -> API Gateway (10 nodes) -> Redis Cluster -> Backend Services

Rate Limit Store: Redis Cluster with 6 shards
Algorithm: Sliding Window Counter (best accuracy/memory trade-off)
Key format: 'rl:{user_id}:{window_number}'
Window: 60 seconds

Capacity Planning:
  - 1M users x 2 Redis keys (current + prev window) = 2M keys
  - Each key: ~50 bytes
  - Total: 100MB -- trivial for Redis

Throughput:
  - 1M users x 100 req/min = ~1.67M req/sec peak
  - Redis handles ~1M ops/sec per node
  - 6-node cluster: ~6M ops/sec capacity -- sufficient

Implementation: Atomic Lua script for sliding window check
Failure mode: If Redis unavailable, fail open (allow requests)
Monitoring: Alert when rate limit hit rate exceeds 5%
```

---

### Q2: What algorithm would you choose and why?

**Answer:**

For most production APIs, choose **Sliding Window Counter** because:
- More accurate than Fixed Window (no boundary spike problem)
- Far more memory-efficient than Sliding Window Log (O(1) vs O(requests))
- Easy to implement atomically in Redis with Lua
- Approximately 0.003% error rate -- acceptable for rate limiting

Choose **Token Bucket** when: clients have legitimately bursty access patterns and you want to allow burst capacity. AWS API Gateway and most cloud providers use Token Bucket.

Choose **Fixed Window** only when: simplicity is paramount and the boundary double-rate issue is acceptable -- for example, internal dashboards with generous limits where the occasional boundary breach doesn't matter.

Never choose **Sliding Window Log** for high-traffic public APIs -- the memory overhead is prohibitive (must store every request timestamp for every user).

---

### Q3: How do you handle distributed rate limiting when you have multiple API gateway nodes?

**Answer:**

The core problem: local state doesn't work when you have N servers, because each server only sees 1/N of the traffic.

The standard solution is a shared Redis store:
1. All API gateway nodes connect to the same Redis Cluster
2. Every request triggers an atomic Lua script on Redis that checks AND increments in one operation
3. No race conditions because Lua scripts execute atomically
4. Circuit breaker: if Redis is unavailable, fail open (allow requests) for most APIs

For ultra-low latency: add a local in-memory cache per gateway node that syncs to Redis every 100ms. Accept tiny overshoot (maybe 110% of limit during sync lag) in exchange for sub-millisecond latency.

Avoid sticky sessions (server failures reset user state) and gossip protocols (complex and still has sync lag).

---

### Q4: What HTTP status code and headers should a rate limiter return?

**Answer:**

Always return **429 Too Many Requests** -- never 503 (service down) or 400 (bad request).

Headers on ALL responses (not just 429s -- this is important):
- `X-RateLimit-Limit: 100` -- the maximum allowed in this window
- `X-RateLimit-Remaining: 43` -- how many are left
- `X-RateLimit-Reset: 1735693200` -- Unix timestamp when window resets

Additional header only on 429 responses:
- `Retry-After: 3600` -- exact seconds until client can retry

The response body should include:
- Machine-readable error code (`RATE_LIMIT_EXCEEDED`)
- Human-readable message
- The specific limit that was exceeded
- Link to documentation

---

### Q5: Explain the boundary spike problem with Fixed Window Counter and how to fix it.

**Answer:**

Fixed Window Counter resets at the top of each time window. The boundary spike problem:

```
Limit: 100 requests per hour

11:59:50 -- User sends 100 requests (end of Window 1) -- ALLOWED
12:00:05 -- User sends 100 more requests (start of Window 2) -- ALLOWED

In 15 seconds, the user sent 200 requests -- double the limit!
System didn't catch it because each window independently showed 100.
```

Fixes:
1. **Sliding Window Counter**: Uses two adjacent fixed windows weighted by position. Reduces boundary spike to effectively zero with only O(1) memory. Best option.
2. **Sliding Window Log**: Stores exact timestamps, perfectly accurate, but memory-heavy.
3. **Token Bucket**: No windows at all, so no boundary -- tokens refill gradually.

For production: switch to Sliding Window Counter. It eliminates the boundary problem with minimal overhead.

---

### Q6: What is the difference between rate limiting and throttling?

**Answer:**

**Rate limiting** is binary: requests are either accepted or immediately rejected with a 429 status code. The decision is instant and the server does minimal work on rejected requests. It's protective -- it prevents the server from being overwhelmed by simply turning requests away.

**Throttling** is gradual: requests are slowed down but not rejected. The client still gets a 200 response, just after a delay. It's graceful -- the service remains available but with reduced throughput.

Example: An email API that rate limits will reject your 101st email with 429. An email API that throttles will accept your 101st email but process it 5 minutes later instead of immediately.

Use rate limiting for: protecting against abuse, enforcing API tiers, security endpoints (login, payment).
Use throttling for: background jobs, batch processing, protecting downstream services from spikes.

In practice, you'll use both: rate limit at the API gateway, throttle expensive internal operations.

---

### Q7: How do you prevent users from gaming rate limits by using multiple IP addresses?

**Answer:**

IP-based rate limiting alone is easily bypassed -- cloud providers sell thousands of IPs cheaply. Defense in depth:

1. **Rate limit by authenticated user ID** -- the primary defense. IP rotation doesn't help if you're tracking the user account. Requires authentication for all endpoints.

2. **Rate limit by API key** -- for developer APIs. The API key identifies the integration. If a key is abused, revoke it.

3. **TLS fingerprinting** -- each client's TLS implementation has a unique fingerprint. Even if the IP rotates, the fingerprint stays the same. Cloudflare Bot Management uses this.

4. **Behavioral analysis** -- request timing, data access patterns, error rates. ML models can identify automated clients even across IP changes.

5. **CAPTCHA challenges** -- when suspicious behavior is detected, require CAPTCHA. Prevents automated bypasses.

6. **Account-level limits** -- even if a user uses 100 IPs, their account has a daily limit that accumulates regardless of IP.

---

### Q8: How does Stripe's idempotency key interact with rate limiting?

**Answer:**

Idempotency keys and rate limiting solve different problems but interact critically for payment APIs.

**The problem**: You make a payment request. You get a 429 (rate limited). Was the payment processed or not? If you retry without an idempotency key, you might double-charge the customer.

**How Stripe solves it**: Every payment request should include an idempotency key (a UUID you generate). If you retry with the same key, Stripe returns the same result as the original request -- if the payment succeeded, you get back the success; if it failed, you get back the failure. No duplicate charges, regardless of how many retries.

**Pattern for any financial API**:
1. Generate a UUID idempotency key for each logical operation
2. Store the key locally (database, cache)
3. Always include it when retrying after a 429
4. Combine with exponential backoff + jitter to spread retries

This decouples 'did we send the request' from 'did the operation succeed.'

---

### Q9: How would you implement rate limiting for a multi-tenant SaaS where different customers have different limits?

**Answer:**

Store limits in a configuration service, not hardcoded:

```
Database Table: rate_limit_policies
  tenant_id | endpoint    | limit | window | tier
  --------------------------------------------------
  tenant_1  | /api/*      | 1000  | 3600   | free
  tenant_2  | /api/*      | 10000 | 3600   | pro
  tenant_2  | /api/export | 10    | 86400  | pro
  tenant_3  | /api/*      | 50000 | 3600   | enterprise
```

At request time:
1. Identify tenant from API key or JWT claims
2. Fetch their rate limit policy (cache in Redis with 5-minute TTL to avoid DB hit per request)
3. Apply the appropriate limit using your sliding window counter
4. Return tier-appropriate rate limit headers

When a customer upgrades tiers:
- Update the database
- Invalidate their policy cache in Redis immediately
- Their new limits take effect within seconds

This gives you performance (no DB query per request) and flexibility (limit changes propagate quickly).

---

### Q10: Your rate limiter is working but users complain about 'random' 429s. How do you debug this?

**Answer:**

'Random' 429s usually indicate one of five root causes:

**1. Clock skew between servers**: Different API nodes have slightly different clocks. A request at 11:59:59.8 on Server A goes into window 1, but the same user's next request 100ms later on Server B (with clock 200ms ahead) goes into window 2. They're counted in the wrong windows. Fix: use Redis TIME command for all timestamp calculations.

**2. Fixed Window boundary problem**: User sends 100 requests at 11:59 and 100 at 12:00 -- 200 in 2 minutes. Fix: switch to Sliding Window Counter.

**3. Shared IP from corporate NAT**: Multiple users behind the same office IP are sharing an IP-based rate limit. Fix: rate limit by user ID, not just IP.

**4. Burst behavior hitting window start**: Users accumulate requests during a window, hit the limit, then all reset at the same time. Fix: use Token Bucket for endpoints where burst is legitimate.

**5. Stale distributed counters**: Using gossip or async sync between nodes, counters are stale and users are being counted twice. Fix: use synchronous Redis for all rate limit checks.

**Debug approach**: Log every rate limit decision with user_id, key, current_count, limit, window_id, and server_id. Compare logs from different servers for the same user in the same time window. Check Redis directly with `GET rate_limit:user_123:window_42` to see the actual counter value. Look for the specific timestamp where users first hit the 429 to identify the pattern.

---

*End of Rate Limiting Guide*