# Chapter 9: CDNs — The Global Warehouse Network for Your Content

---

## What Is a CDN?

Think about how Amazon fulfills orders. When you order a book, Amazon doesn't ship it from a single warehouse in Seattle to your doorstep in Miami. That would take 5 days and cost a fortune. Instead, Amazon has **hundreds of fulfillment centers** across the country. The book you ordered is stored in the warehouse closest to you — maybe just 20 miles away. You get it in 1 day.

A **Content Delivery Network (CDN)** works the same way for digital content:

- Your origin server (the "Seattle warehouse") has the original copy of your files
- CDN edge servers (the "local fulfillment centers") are spread around the globe — hundreds of them
- When a user requests your content, they get it from the nearest edge server, not your origin
- Round trip from Miami to a CDN edge server in Miami: **5ms**
- Round trip from Miami to your origin in Seattle: **120ms**
- Round trip from Tokyo to your origin in Seattle: **200ms**

CDNs turn a 200ms experience into a 5ms experience for global users.

**Definition:** A Content Delivery Network is a geographically distributed network of proxy servers (edge servers) that cache content close to end users to reduce latency, improve throughput, and reduce load on origin servers.

---

## Origin Server vs Edge Server

| Concept | Description |
|---------|-------------|
| **Origin Server** | Your main server(s) where content originally lives. Single location. Can be slow for distant users. |
| **Edge Server** | CDN's server in a Point of Presence (PoP). Located in many cities globally. Serves cached content locally. |
| **Point of Presence (PoP)** | A CDN data center location in a city or region. Contains multiple edge servers. Cloudflare has 300+ PoPs. |

---

## How a CDN Works: Step-by-Step

### First Request (Cache Miss): The Origin Pull
```
1. User in Tokyo requests: https://example.com/logo.png

2. DNS resolves example.com to CDN's IP (Tokyo edge node)

3. Request hits CDN edge server in Tokyo
   CDN checks its cache: "Do I have logo.png?"
   Answer: NO (cache miss)

4. CDN edge server fetches logo.png from origin server
   (Tokyo edge → origin in Virginia → response)

5. CDN edge caches logo.png in Tokyo with TTL from Cache-Control header

6. CDN returns logo.png to user in Tokyo
   User sees it in ~200ms (had to hit origin)
```

### Second Request (Cache Hit)
```
1. Next user in Tokyo (or anywhere in Tokyo) requests logo.png

2. Hits same Tokyo CDN edge server

3. CDN checks cache: "Do I have logo.png?"
   Answer: YES (cache hit, and TTL not expired)

4. CDN returns logo.png directly from Tokyo cache
   User sees it in ~5ms (no origin needed)
   Origin server never even contacted!
```

### After TTL Expires (Cache Miss Again)
```
logo.png was cached with Cache-Control: max-age=86400 (1 day)
After 24 hours:

User requests logo.png
CDN edge: "I have logo.png but it expired"
CDN validates with origin:
  Option A: Origin says "file changed" → new file fetched and cached
  Option B: Origin says "304 Not Modified" → old cache refreshed, same file served

Result: File served with minimal extra latency
```

---

## Push CDN vs Pull CDN

### Pull CDN (Most Common)
Content is **pulled from origin on-demand** when first requested.

```
Flow:
1. First user requests the file → cache miss → CDN fetches from origin → cached
2. All subsequent users → cache hit → served from edge

Setup: Just point your CDN to your origin URL.
Nothing needs to be uploaded in advance.
```

**Pros:**
- Zero setup — just configure and go
- Only popular content gets cached (cold content doesn't waste edge storage)
- Origin is the source of truth — CDN pulls updates naturally

**Cons:**
- First user after each cache miss waits for origin round-trip
- High cache miss rate for long-tail content (rarely accessed files)

**Best for:** Websites, APIs, frequently changing content, situations where you don't know in advance what will be popular.

### Push CDN
You **proactively upload** content to CDN edge servers.

```
Flow:
1. You upload content to CDN (using their API or FTP)
2. CDN distributes it to all edge servers immediately
3. Every user hits cache from request #1
4. No origin server needed for serving
```

**Pros:**
- Zero cache misses for users (content pre-staged everywhere)
- No origin server needed at serving time
- Perfect for predictable, static content

**Cons:**
- Must manage content lifecycle yourself (upload, update, delete)
- Wastes space on edge servers for rarely accessed content
- More complex to implement

**Best for:** Large static assets (software downloads, game patches, video files), content with predictable release timing (new movie release, product launch).

| Feature | Pull CDN | Push CDN |
|---------|---------|---------|
| Setup | Easy (point to origin) | Complex (manual upload) |
| First request latency | Higher (origin hit) | Instant (pre-loaded) |
| Storage efficiency | High (only popular content) | Lower (all content pushed everywhere) |
| Freshness | Managed by TTL | Managed by you |
| Use case | Dynamic websites, APIs | Large static files, predictable releases |

---

## CDN for Static vs Dynamic Content vs Video

### Static Content
Files that don't change per user: images, CSS, JavaScript, fonts, PDFs.

**CDN behavior:** Cache forever (or until TTL). Every user gets the same file. Cache hit ratio: 95-99%.

**Cache-Control example:**
```
Cache-Control: public, max-age=31536000, immutable
```
(Cache for 1 year, content won't change)

For versioned assets (asset URLs change when content changes):
```html
<link href="/styles.abc123.css" rel="stylesheet">
<!-- URL includes content hash — when content changes, URL changes -->
<!-- New URL = cache miss → fresh content -->
<!-- Same URL = cache hit → safe to cache forever -->
```

### Dynamic Content (Personalized)
HTML pages customized per user (shopping cart, user dashboard).

**Naive approach:** Don't cache (always fetch from origin).
**Smarter approach:**
- **Edge Side Includes (ESI):** Cache the page skeleton (header, footer, nav) and fetch only the personalized fragment from origin
- **Vary header:** `Vary: Cookie, Accept-Language` — CDN stores a separate cache entry per variant
- **Cache public parts:** The product description is the same for all users; only the "add to cart" button and recommendations are personalized

### Video Streaming
Video is the king of CDN traffic. Netflix, YouTube, and Twitch together account for ~40% of global internet bandwidth.

**Per-segment caching:**
Video is not served as one huge file. It's split into small segments (typically 2-10 seconds each).

```
Video: "Avengers.mp4" (2 hours)
Split into:
  segment_000.ts (0:00-0:02)
  segment_001.ts (0:02-0:04)
  ...
  segment_3599.ts (1:59:58-2:00:00)
```

Each segment is a separate cacheable object. When you skip to the middle of a movie, only the segments near your position are fetched. Segments already served to one user are cached for subsequent users.

**Adaptive Bitrate (ABR):**
Multiple quality versions of each segment:
```
segment_001_360p.ts   (~200 KB)
segment_001_720p.ts   (~800 KB)
segment_001_1080p.ts  (~2 MB)
segment_001_4k.ts     (~8 MB)
```

Player chooses quality based on network speed. All versions cached at edge. Fast users get 4K from CDN cache; slow users get 360p from same CDN cache.

---

## Cache-Control Headers and Vary Header

HTTP headers are the primary mechanism for instructing CDNs what to cache and for how long.

### Cache-Control Directives

| Directive | Meaning |
|-----------|---------|
| `public` | Can be cached by CDN and browsers |
| `private` | Only browser can cache (not CDN) |
| `no-cache` | Must revalidate with origin before serving (cached but not served stale) |
| `no-store` | Never cache (bank statements, medical records) |
| `max-age=N` | Cache for N seconds |
| `s-maxage=N` | Cache for N seconds at CDN (overrides max-age for CDNs) |
| `immutable` | Content will never change at this URL (cache forever) |
| `stale-while-revalidate=N` | Serve stale content while fetching fresh in background |

**Examples:**
```http
# Static CSS (immutable, cache 1 year):
Cache-Control: public, max-age=31536000, immutable

# Homepage (cache 5 minutes, revalidate in background):
Cache-Control: public, max-age=300, stale-while-revalidate=60

# User profile page (private, no CDN caching):
Cache-Control: private, max-age=0

# API token (never cache):
Cache-Control: no-store
```

### The Vary Header

`Vary` tells CDNs to store separate cache entries based on the specified request headers.

```http
Vary: Accept-Encoding
```
CDN stores: one gzip version, one uncompressed version. Request with `Accept-Encoding: gzip` gets the compressed version.

```http
Vary: Accept-Language
```
CDN stores: English, French, Spanish, Japanese versions. User's browser sends `Accept-Language: ja`, gets Japanese version.

**Warning:** `Vary: Cookie` means a separate cache entry per unique cookie value. Most users have unique session cookies → effectively zero cache hit rate for those pages. Use sparingly.

---

## CDN Providers Comparison

| Provider | Key Strengths | Market Position |
|---------|--------------|----------------|
| **Cloudflare** | Security (DDoS, WAF), developer tools (Workers), 300+ PoPs, free tier, DNS | Most popular by sites served |
| **Akamai** | Oldest (1998), largest network, enterprise focus, streaming, highest PoP count | Enterprise leader |
| **AWS CloudFront** | Deep AWS integration, Lambda@Edge, low price for AWS customers | AWS ecosystem |
| **Fastly** | Real-time purging (~150ms), excellent developer API, edge computing (Compute@Edge) | Developer-friendly |
| **Azure CDN** | Azure integration, good European coverage | Microsoft/Azure users |
| **Google Cloud CDN** | GCP integration, excellent for YouTube-class streaming, anycast | GCP ecosystem |

### How to Choose:
- **AWS ecosystem:** CloudFront (deeply integrated with S3, ALB, Lambda)
- **Best developer experience:** Fastly (instant cache purge, VCL scripting)
- **Security focus:** Cloudflare (best-in-class DDoS, free tier is excellent)
- **Highest global coverage:** Akamai (enterprise, highest PoP count)
- **Video streaming at scale:** Akamai or AWS CloudFront

---

## CDN for Security: DDoS Protection and WAF

Modern CDNs do much more than caching — they're a security perimeter.

### DDoS Protection at the Edge

DDoS (Distributed Denial of Service) attacks flood your origin with traffic to overwhelm it.

Without CDN:
```
Attack: 10 million requests/sec → Your origin → OVERLOADED
```

With CDN:
```
Attack: 10 million requests/sec → Cloudflare (absorbs at edge)
                                  → Origin: 1,000 requests/sec (normal)
```

Cloudflare absorbs 148 Tbps of network capacity globally. They've mitigated attacks of 1+ Tbps. Your origin server never sees most attack traffic.

**How it works:**
- CDN has massive bandwidth — more than any attacker can saturate
- CDN can detect attack patterns (same IP, same User-Agent, same timing patterns) and block at edge
- Rate limiting: more than N requests from an IP per second → block
- Bot detection: JS challenges, CAPTCHAs (served from edge, not from your origin)

### Web Application Firewall (WAF)

A WAF inspects HTTP requests for malicious patterns at the edge:

```
Incoming request:
GET /products?id=1 OR 1=1 -- (SQL injection attempt)

CDN WAF: "This matches SQL injection pattern → BLOCK → 403 Forbidden"
Origin: never sees this request
```

Common WAF rules:
- SQL injection patterns
- XSS (Cross-Site Scripting) patterns
- Path traversal (`../../etc/passwd`)
- Known bad IP lists (Tor exit nodes, known attack sources)
- Rate limiting per IP / per user

**CloudFront + AWS WAF, Cloudflare WAF, Akamai App & API Protector** all offer this.

---

## How Netflix Built Open Connect CDN

Netflix is responsible for ~15% of global internet traffic. They couldn't rely on third-party CDNs for this scale and cost.

### The Problem
Netflix uses ISP (Internet Service Provider) networks to reach customers. Each time a Netflix video is served, data travels from Netflix's AWS data centers → through the internet backbone → through the ISP's network → to the user's home.

This transit bandwidth is expensive. Akamai was charging Netflix tens of millions of dollars per month.

### The Solution: Open Connect Appliances (OCAs)
Netflix designed custom servers (OCAs — Open Connect Appliances) and placed them **inside ISP networks** for free.

```
Traditional CDN:
Netflix data center → Internet → ISP network → Customer

Open Connect:
Netflix OCA inside ISP → ISP network → Customer
(Content never crosses the internet! 100% of bits stay within ISP network)
```

**Deal with ISPs:** Netflix gives ISPs free hardware (the OCAs, which are custom rack servers with 100 TB+ of SSDs). In return, ISPs get to serve Netflix traffic locally without transit costs. Win-win.

### Scale:
- 17,000+ OCA servers in 1,000+ ISP locations in 158 countries
- Each OCA stores the full catalog of popular content for its region
- 95% of Netflix traffic served directly from OCAs (5% from AWS)
- Netflix reports 99.9% cache hit ratio from OCAs

### Content Filling
OCAs are filled during off-peak hours (3 AM local time):
```
Netflix algorithm:
1. Calculate what content will be popular in each region tomorrow
2. Push those titles to all OCAs in that region overnight
3. When users stream tomorrow, it's all local
```

This is a massive **push CDN** at ISP scale. One of the largest private CDN deployments in the world.

---

## How YouTube Serves Video Globally

YouTube serves 1 billion hours of video per day. They've built a sophisticated caching and delivery system.

### YouTube's Multi-Tier Cache

```
Tier 1 (User's ISP): Small edge caches inside ISPs
     ↑ miss
Tier 2 (Regional): Larger regional caches (metro-level)
     ↑ miss
Tier 3 (Continental): Large caches per continent
     ↑ miss
Origin: Google data centers (US)
```

### Per-Segment Caching
Like Netflix, YouTube uses DASH (Dynamic Adaptive Streaming over HTTP). Videos are split into 2-second segments. Each segment is individually cacheable.

Popular segments (opening minutes of viral videos) are cached in Tier 1. Long-tail segments (hour 3 of a 3-hour documentary) may only be in Tier 3 or origin.

### The 30-Second Trick
YouTube doesn't let you seek more than 30 seconds ahead unless segments are downloaded. This prevents pre-fetching every segment at once (which would waste bandwidth). It also means the CDN doesn't need to have every segment cached — just the segments near where viewers actually are.

---

## Multi-CDN Strategy

Relying on a single CDN is a single point of failure. Top companies use **multiple CDNs simultaneously**.

```
Traffic split:
- 70% via Fastly
- 20% via Cloudflare
- 10% via CloudFront

If Fastly has an outage:
- 70% traffic automatically routed to Cloudflare and CloudFront
- Users may experience brief slowdown but no outage
```

**Benefits:**
- Resilience: No CDN outage = total outage
- Negotiating leverage: Can negotiate better pricing
- Performance optimization: Route to whichever CDN is fastest for a given region
- Feature combination: Use Fastly for APIs (fast purge), Cloudflare for DDoS

**How to implement:**
- GSLB (Global Server Load Balancer) routes to the best CDN based on health and performance
- Tools like NS1, Cedexis, or CDN Advisor measure CDN performance continuously

---

## Cache Invalidation at CDN Scale

You deploy a new version of your CSS file. How do you tell 300 edge servers to stop serving the old version?

### Method 1: Versioned URLs (Best Practice)
Include content hash in filename:
```
styles.abc123.css → new deploy → styles.def456.css
```
Old URL cached → new URL requested → cache miss → fresh content fetched.
**No purge needed.** Old URL stays cached until TTL (harmless — it's the old URL).

### Method 2: Short TTL
Cache for only 5 minutes. Stale content is served for at most 5 minutes after a deploy.

**Tradeoff:** Every 5 minutes, all edge servers re-fetch from origin. Higher origin load, higher cost.

### Method 3: Instant Cache Purge
CDN provides an API to purge specific URLs immediately.

```bash
# Cloudflare purge example
curl -X POST "https://api.cloudflare.com/client/v4/zones/ZONE_ID/purge_cache" \
     -H "Authorization: Bearer TOKEN" \
     --data '{"files": ["https://example.com/styles.css"]}'
```

**Fastly's claim to fame:** Cache purge propagates globally in ~150 milliseconds. Used by GitHub — when you push code, GitHub purges the raw file CDN cache almost instantly.

**Challenge at scale:** If your site has 10 million cached URLs, you can't purge them all individually. Use **surrogate keys / cache tags**:

```
When caching product page for Product #123:
Set "Surrogate-Key: product-123"

When Product #123 is updated:
Purge all cached objects tagged with "product-123"
→ product page, product images, product JSON all purged at once
```

---

## CDN Cost and Pricing Model

CDNs charge based on:

### 1. Data Transfer (Egress)
Price per GB of data delivered from edge to users.

```
Typical prices (varies by region):
Cloudflare: free tier (unlimited bandwidth), then $0.01/GB
AWS CloudFront: $0.085/GB (US), $0.12/GB (Europe), $0.19/GB (Asia)
Akamai: Enterprise pricing (~$0.01-0.06/GB depending on volume)
```

**Netflix saves hundreds of millions of dollars per year** by having ISPs host their OCAs instead of paying CDN egress fees.

### 2. Requests
Price per HTTP request (in addition to data transfer).

```
AWS CloudFront: $0.0075 per 10,000 HTTP requests
Cloudflare: free tier, then flat fee
```

### 3. Features
- WAF rules: ~$5-10/month per rule set
- SSL certificates: Usually included
- DDoS protection tiers: Free (basic) to $3,000+/month (enterprise)
- Edge computing (Lambda@Edge, Cloudflare Workers): Per-invocation pricing

### Cost Optimization Tips:
- Use long TTLs for static assets (fewer origin requests)
- Enable compression (serve gzip/Brotli — smaller files = less egress cost)
- Use versioned URLs (cache forever, no purge API calls)
- Choose CDN region pricing carefully — Asia egress is 2-3x US price

---

## ASCII Diagrams

### CDN Request Flow
```
First Request (Cache Miss):
                                               ┌────────────────┐
User in Tokyo ──────────────────────────────→ │ CDN Edge Tokyo │
                                               │  Cache: MISS   │
                                               └───────┬────────┘
                                                       │ Fetch from origin
                                                       ↓
                                               ┌────────────────┐
                                               │  Origin Server │
                                               │  (Virginia)    │
                                               └───────┬────────┘
                                                       │ Response
                                                       ↓
User in Tokyo ←────────────── Response ───── CDN caches + returns

Second Request (Cache Hit):
User in Tokyo ──────────────────────────────→ │ CDN Edge Tokyo │
                                               │  Cache: HIT    │
                      ←──── Response ──────────│                │
                      (5ms, no origin needed)  └────────────────┘
```

### CDN PoP Locations Concept
```
                            ┌─────────────────────────────────────┐
                            │              INTERNET               │
                            └─────────────────────────────────────┘
              ┌─────────────────┐                  ┌─────────────────┐
              │  CDN PoP        │                  │  CDN PoP        │
              │  New York       │                  │  London         │
              │  (edge servers) │                  │  (edge servers) │
              └────────┬────────┘                  └────────┬────────┘
                       │                                    │
        ┌──────────────┴──────┐              ┌─────────────┴────────┐
   User (Boston)         User (NJ)      User (Paris)          User (Berlin)
     ↓ 5ms                 ↓ 3ms           ↓ 8ms                  ↓ 12ms

              ┌─────────────────┐
              │  CDN PoP        │
              │  Singapore      │
              └────────┬────────┘
        ┌───────────────┴──────┐
   User (Jakarta)        User (Kuala Lumpur)
     ↓ 15ms                 ↓ 10ms

Origin Server (Virginia): Users without CDN would get 200ms+ from anywhere in Asia/Europe
```

---

## 🤖 AGENT DISCUSSION

**Junior:** What's the fundamental difference between a CDN and a load balancer? Both distribute traffic.

**Senior:** A load balancer distributes traffic across your backend servers to prevent any one from being overwhelmed. It's all within your data center or VPC. A CDN distributes your content geographically — placing copies at locations around the world so users don't have to travel far to get it. Load balancers solve the scaling problem; CDNs solve the latency problem. Most production systems use both: CDN in front (globally), load balancers behind (within region). CDN → Internet → Load Balancer → App Servers.

**Junior:** Why would anyone use a Pull CDN? Push seems better — content is always ready.

**Senior:** Push CDN requires you to know and manage all your content proactively. If you have a blog with 100,000 articles, you'd need to push all 100,000 to every edge server globally. But 99% of those articles get almost no traffic. You'd be paying to store and replicate content nobody reads. Pull CDN is lazy and efficient — only popular content gets cached (because only popular content is requested frequently). Long-tail content (that 1 article that gets 2 views per month) is fetched fresh from origin on each request without wasting edge storage. Push makes sense when you know exactly what content will be popular (a movie release, a product launch, software downloads).

**Junior:** How does the CDN know which edge server to route a user to?

**Senior:** Two main mechanisms. First, **DNS-based routing**: When a user's browser resolves your CDN-fronted domain, the CDN's DNS server responds with the IP of the nearest edge node. The DNS server knows the user's approximate location from their DNS resolver's IP. Second, **Anycast routing**: Cloudflare uses this. All their PoPs announce the same IP address via BGP. The internet's routing protocol (BGP) automatically routes packets to the nearest announcer. No DNS magic needed — the network fabric itself does the routing. Anycast is faster to fail over and more transparent, but harder to implement. DNS-based is simpler but has TTL-based propagation delays.

**Junior:** What happens if the CDN itself goes down? Does my whole site go down?

**Senior:** This happened in June 2021 when Fastly had a widespread outage. Amazon, BBC, Reddit, GitHub, Twitch all went down for about an hour because they all relied on Fastly. The answer is multi-CDN strategy — route traffic across multiple CDN providers. Companies like Netflix, Amazon, and major banks do this. You use a GSLB (like Route 53 or NS1) to monitor CDN health and failover between providers. The DNS TTL should be very short (30-60 seconds) so clients quickly get the new IP when you switch CDNs. It's more expensive to operate multiple CDNs but worth it for true high availability.

**Junior:** Can CDNs cache API responses? Not just static files?

**Senior:** Absolutely. Many teams under-utilize CDNs for API caching. You can cache `GET /products/123` at the CDN edge if that product data doesn't change often. You set `Cache-Control: public, max-age=300` and the CDN caches it. The next 10,000 users asking for product 123 all get it from the edge without touching your API server. Key conditions: the response must be the same for all users (no personalization), and you must be comfortable with up to TTL-seconds of staleness. For dynamic/personalized APIs, you can still cache with `Vary: Authorization` or `Vary: Cookie` headers — but as I mentioned, those Vary values create per-user cache entries, effectively bypassing CDN caching.

**Junior:** What is edge computing? I hear it mentioned with CDNs.

**Senior:** Traditional CDNs just cache static content. Edge computing lets you run actual code at the CDN edge. Cloudflare Workers, AWS Lambda@Edge, and Fastly Compute@Edge let you deploy JavaScript or WASM functions that run on CDN edge nodes. Example: instead of sending a request to your origin to get a user's personalized recommendations, you run a small function at the Cloudflare edge in Tokyo that reads the user's cookie, fetches from a nearby KV store, and returns personalized content — without ever reaching your US origin. This reduces latency to sub-10ms for even personalized content. It's the future of CDNs: not just caching, but computing at the edge.

**Junior:** How does the CDN handle HTTPS? Does the user's TLS terminate at the edge?

**Senior:** Yes, TLS terminates at the CDN edge, not at your origin. The user establishes a TLS session with the CDN edge server (5ms away). The edge decrypts the request, fetches from cache or origin, and returns the response over TLS. This is crucial for performance — the TLS handshake (especially for TLS 1.2) involves multiple round trips. If TLS terminated at your origin server (200ms away), that's 600ms just for handshake. With CDN, TLS handshake completes in ~15ms to the local edge. For the edge → origin connection, CDNs typically use TLS too (re-encryption) but over a persistent, pre-established connection that amortizes handshake cost.

**Junior:** What's the difference between `max-age` and `s-maxage` in Cache-Control?

**Senior:** Both set a TTL (time to live), but for different caches. `max-age` applies to all caches — both the user's browser and CDN edges. `s-maxage` applies only to "shared caches" — CDNs and proxies. The browser ignores `s-maxage`. This lets you set different TTLs: cache at CDN for 1 hour, but force browsers to revalidate every 5 minutes. Example: `Cache-Control: public, max-age=300, s-maxage=3600`. CDN serves the same cached response to all users for 1 hour (great, saves origin load). Browser fetches fresh from CDN every 5 minutes (user sees relatively fresh data).

**Junior:** How do you handle cache invalidation when a content update is urgent?

**Senior:** Three strategies ranked by urgency. Most important: design for this from the start with versioned URLs. If `styles.css` becomes `styles.abc123.css`, you never need to invalidate — the URL itself carries freshness. For content with fixed URLs (like `/sitemap.xml`), use the CDN's purge API. Cloudflare and Fastly both have APIs; purge propagates in seconds to minutes. For Fastly, it's 150ms globally. For content that absolutely cannot be served stale (a security vulnerability disclosure, a taken-down legal notice), set a very short TTL from the start (30-60 seconds). The ultimate escape hatch: some CDNs support "origin-controlled invalidation" — your origin can signal via headers during the request that the CDN should bypass cache.

**Junior:** What is cache warming for CDNs? Is it different from application cache warming?

**Senior:** Same concept, different scale. CDN cache warming is pre-populating your CDN edges before traffic hits them. Common scenarios: (1) A new CDN PoP opens in a new city — edge is cold. (2) After a full cache purge. (3) Launching a new site. How to warm a CDN: send requests from synthetic clients (bots) to your CDN, simulating real traffic. CDN caches the responses. Real users then hit the warm cache. Netflix uses a sophisticated prefill algorithm — they predict what will be popular and push content to OCAs overnight. Fastly has an "edge cache prewarming" feature. For large media sites, a CDN without warming can put enormous pressure on origins during a traffic spike.

**Junior:** Does using a CDN change how I handle CORS (Cross-Origin Resource Sharing)?

**Senior:** Yes, carefully. CDN caches are shared across users. If you have `Vary: Origin` in your CORS responses (which is common for proper CORS handling), the CDN stores separate entries per Origin header value. That's usually fine. But the tricky part: if one request comes from origin A with a preflight (OPTIONS), and CDN caches the response, a user from origin B might get the wrong cached CORS headers. The safest approach: either make CORS headers consistent for all origins (don't Vary by Origin), or ensure `Vary: Origin` is set so the CDN stores separate entries. Also, don't cache error responses — a CORS failure (403) cached at edge will affect all users for the TTL duration.

**Junior:** How does a CDN handle video streaming differently from static file serving?

**Senior:** Key differences. For video: (1) **Range requests** — browsers request partial content (`Range: bytes=0-999999`). CDN must support this to serve video segments. (2) **Chunked serving** — CDN starts streaming data to the user before the full segment is in cache (live streaming). (3) **Manifest file handling** — M3U8/DASH manifest files list all segments. They must NOT be cached long (they change frequently for live streams). Set very short TTL. (4) **Hot-cold distinction** — first few minutes of popular videos must always be in cache. CDN prioritizes keeping them hot. (5) **Long-tail** — episode 3 of an obscure show may never be cached — always origin-fetched. CDNs tune their eviction policies to keep popular video segments hot and evict cold ones.

**Junior:** What are surrogate keys and why would I use them?

**Senior:** Surrogate keys (also called cache tags) let you group related cache entries so you can purge them all at once with one API call. Example: your product page for Product 123 appears in: the product detail page URL, the category listing page, the search results page, the "related products" section. Without surrogate keys, to update Product 123, you'd need to purge 4+ different URLs. With surrogate keys: tag all of them with `product-123` when caching. Then one purge call: "purge everything tagged product-123" — all 4 pages invalidated instantly. Fastly pioneered this as "Surrogate-Key" header. Cloudflare calls them "Cache-Tag." Akamai calls them "Edge Cache Purge Tag." Enormously useful for CMS sites, e-commerce, any content-heavy site.

**Junior:** What's a PoP (Point of Presence) and how many does a CDN need?

**Senior:** A PoP is a CDN's facility in a city — it contains racks of edge servers, network equipment, and connectivity to local ISPs. The number of PoPs determines how close CDN edge servers are to your users. Cloudflare has 300+, Akamai has 4,000+ (including micro-PoPs inside ISPs, called "Aura Network Nodes"), AWS CloudFront has 400+. More PoPs = lower latency for more users. But PoP count isn't everything — the quality of the connection from PoP to local ISPs matters just as much. A CDN with 10 high-quality PoPs with fast ISP peering can outperform one with 100 poorly-connected PoPs. Netflix's Open Connect wins because it's inside ISPs — the data never even crosses the internet peering points.

**Junior:** How do I know if my CDN is actually helping? What metrics should I measure?

**Senior:** Key metrics: (1) **Cache hit ratio** — what % of requests are served from cache. Should be 90%+ for static sites, 95%+ for media. Low hit ratio means short TTLs, poor cache key design, or lots of uncacheable content. (2) **Origin offload** — % of traffic handled by CDN vs reaching origin. Aim for 95%+ offload. (3) **Time to First Byte (TTFB)** — with CDN, should be <50ms globally; without, might be 200-500ms from distant regions. (4) **p99 latency** — the 99th percentile of your response times. CDN should dramatically compress this. (5) **Origin request rate** — should drop significantly when CDN is effective. Monitor these in your CDN's dashboard (Cloudflare Analytics, CloudFront Metrics) and in your APM tool.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Q1: What is a CDN and why would you use one?

**Answer:** A CDN (Content Delivery Network) is a globally distributed network of edge servers that cache content close to users. Use it to: (1) **Reduce latency** — serve content from an edge 5ms away instead of an origin 200ms away; (2) **Reduce origin load** — 95%+ of requests served from cache, origin sees only cache misses; (3) **Handle traffic spikes** — CDN's global capacity absorbs bursts; (4) **DDoS protection** — attack traffic absorbed at edge before reaching origin; (5) **Global reach** — fast experience for users everywhere without deploying servers globally. CDNs are especially valuable for static assets, media, and global user bases.

### Q2: Explain how a CDN works for a first-time request vs a cached request.

**Answer:** **First request (cache miss):** User in Tokyo requests `example.com/logo.png`. DNS routes to Tokyo CDN edge. Edge doesn't have it → fetches from origin in Virginia (~200ms). CDN caches it with the TTL from `Cache-Control` header. Returns to user. **Cached request:** Next user in Tokyo requests same file. Edge has it in cache (TTL not expired) → returns instantly (~5ms). Origin never contacted. **After TTL expiry:** Edge revalidates with origin using `If-None-Match` or `If-Modified-Since`. If unchanged (304), cached copy refreshed at no data cost. If changed, new copy fetched and cached.

### Q3: What is the difference between Push CDN and Pull CDN?

**Answer:** **Pull CDN:** Content pulled from origin on first request (cache miss triggers fetch). Zero setup — just configure CDN to point to your origin. Only popular content gets cached. First user pays the latency cost. Best for websites and dynamic content. **Push CDN:** You proactively upload content to CDN before any user requests it. Zero cache misses for users. You must manage content lifecycle (upload, update, delete). Better for large known-static content (game patches, software releases, movie files where you know ahead of time what needs to be on every edge). Pull is simpler and more common; Push is used when predictability and instant first-request performance is critical.

### Q4: How do Cache-Control headers work with a CDN?

**Answer:** `Cache-Control` headers tell CDNs (and browsers) how to cache responses. Key directives: `public` — CDN can cache; `private` — only browser can cache (not CDN); `max-age=N` — cache for N seconds; `s-maxage=N` — CDN-specific TTL (overrides max-age for CDNs, browser uses max-age); `no-cache` — must revalidate before serving; `no-store` — never cache; `immutable` — content at this URL will never change. Best practices: use `s-maxage` for CDN TTL separate from browser TTL, use `immutable` + versioned URLs for hashed assets (CSS, JS), use `private` for authenticated/personalized responses.

### Q5: How does Netflix's Open Connect CDN work and why did they build their own?

**Answer:** Netflix built Open Connect because third-party CDN costs at their scale (15% of global internet traffic) were prohibitive — tens to hundreds of millions per month. Open Connect places custom servers (OCAs — Open Connect Appliances) inside ISP networks for free. Netflix provides the hardware; ISPs get to serve Netflix traffic locally without expensive transit bandwidth costs — mutually beneficial. Content is pre-filled to OCAs overnight using prediction algorithms. 95%+ of Netflix traffic now served from OCAs inside ISPs. Content never crosses the public internet at all — stays within the ISP's own network. Cache hit ratio: ~99.9%. This eliminates CDN egress fees and dramatically reduces latency for Netflix users.

### Q6: What is multi-CDN strategy and when should you use it?

**Answer:** Multi-CDN uses multiple CDN providers simultaneously (e.g., 70% Cloudflare, 20% Fastly, 10% CloudFront). Benefits: (1) **Resilience** — if one CDN has an outage (like Fastly's June 2021 outage that took down half the internet), traffic fails over to others; (2) **Performance optimization** — route to the fastest CDN per region based on real-time measurement; (3) **Cost negotiation** — competition between CDN providers lowers prices; (4) **Feature coverage** — use Fastly for instant cache purge, Cloudflare for DDoS protection. Implement with a GSLB (Route 53, NS1, Cedexis) doing health-based DNS routing with short TTLs. Use for high-traffic applications where any CDN outage would be business-critical.

### Q7: How do you invalidate CDN cache immediately when content changes?

**Answer:** Three approaches: (1) **Versioned URLs (best):** Include content hash in filename — `/styles.abc123.css`. When content changes, filename changes → new URL → automatic cache miss. No purge API needed. Old files expire naturally via TTL. (2) **Purge API:** Call CDN's purge API specifying the URLs to invalidate. Fastly propagates in 150ms; Cloudflare in seconds; CloudFront in minutes. For bulk purging, use **cache tags/surrogate keys** to group related objects and purge by tag. (3) **Short TTL:** Set `Cache-Control: max-age=60`. Content refreshes every 60 seconds. Simpler but increases origin load and doesn't guarantee instant freshness.

### Q8: How does CDN help with DDoS protection?

**Answer:** CDNs protect against DDoS in multiple ways: (1) **Absorption:** CDNs have massive bandwidth (Cloudflare: 148 Tbps). Most attacks can't exceed CDN capacity. Origin is shielded. (2) **Edge filtering:** CDN detects attack traffic patterns (same IP, same fingerprint, abnormal rates) and blocks at edge. Rate limiting per IP, per user agent, per geographic region. (3) **Anycast dilution:** With anycast routing (Cloudflare), attack traffic is spread across 300+ PoPs globally. No single PoP gets all the attack traffic. (4) **IP anonymity:** Your origin IP is hidden — attackers can only reach CDN IPs, which are hardened. (5) **WAF:** Web Application Firewall at edge blocks application-layer attacks (SQL injection, XSS, OWASP Top 10).

### Q9: What is edge computing and how does it extend CDN capabilities?

**Answer:** Edge computing runs application code on CDN edge servers, not just caching static content. Examples: Cloudflare Workers, AWS Lambda@Edge, Fastly Compute@Edge. Capabilities: (1) **Personalization at edge:** Read user's cookie/JWT, fetch from edge KV store, return personalized response — in <10ms, no origin needed; (2) **A/B testing at edge:** Assign user to test bucket and return appropriate variant without origin round-trip; (3) **Auth at edge:** Validate JWT tokens at edge, block unauthorized requests before they reach origin; (4) **Request transformation:** Rewrite URLs, add headers, compress responses; (5) **Bot detection:** Run ML-based bot detection code at edge. Edge computing eliminates the latency penalty of personalization — dynamic content served at CDN speeds.

### Q10: Design a CDN strategy for a global video streaming service.

**Answer:** Architecture: (1) **Content origin:** AWS S3 for master video files, Elastic Transcoder/MediaConvert to produce multi-bitrate HLS/DASH segments (360p, 720p, 1080p, 4K). (2) **Multi-CDN:** Use Akamai (best video streaming expertise, ISP peering) + CloudFront (backup). Route 53 for health-based failover between CDNs. (3) **Push strategy for hits:** Popular content (top 1,000 titles) pushed to edge before peak hours. (4) **Pull strategy for long-tail:** Less popular content pulled on first request. (5) **Per-segment caching:** 2-second segments independently cacheable. Manifest files (M3U8) cached for 30 seconds (live) or 1 hour (VOD). (6) **Cache-Control:** Segments: `public, max-age=31536000, immutable` (versioned). Manifests: `public, max-age=30` (live). (7) **DDoS at edge:** Cloudflare WAF for protection. (8) **Cost optimization:** Long TTLs for segments to maximize CDN offload. Compress manifests (text, compresses well). Monitor cache hit ratio per title, per region. Target: 95%+ hit ratio.
