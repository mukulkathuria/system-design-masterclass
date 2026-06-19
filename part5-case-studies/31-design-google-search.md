# Case Study 31: Design Google Search

## Introduction

Google Search is the most-used software system in human history. It indexes the **entire public internet** — over 100 billion web pages — and answers **8.5 billion queries per day** (roughly 99,000 queries per second) with results returned in under 200 milliseconds. Building such a system requires solving some of the hardest problems in distributed systems: crawling at planetary scale, building inverted indexes over petabytes of data, ranking documents with 200+ signals in real time, and serving results globally with sub-200ms latency.

### Scale Numbers to Internalize

| Metric | Value |
|--------|-------|
| Daily searches | 8.5 billion |
| Peak QPS | ~200,000 queries/sec |
| Web pages indexed | ~100 billion |
| Index size (compressed) | ~100+ petabytes |
| Crawl rate | Billions of pages/day |
| Average result latency | < 200ms |
| Data centers | 20+ globally |
| Engineers working on Search | ~1,000+ |

---

## 1. Requirements Gathering

### Functional Requirements

1. **Web Crawling**: Discover and download web pages continuously across the entire public internet.
2. **Indexing**: Parse downloaded content and build a searchable index.
3. **Query Processing**: Accept user queries, parse intent, handle typos, and expand to related terms.
4. **Ranking**: Score documents against query using relevance signals (PageRank, text match, freshness, etc.).
5. **Result Serving**: Return top-10 ranked results with title, URL, and snippet in < 200ms.
6. **Index Freshness**: New or updated pages should appear in results within hours (news), days (general).
7. **Personalization**: Optionally adjust results based on user location, language, search history.
8. **Special Result Types**: Knowledge panels, featured snippets, image carousels, local results.

### Non-Functional Requirements

1. **Latency**: P99 latency < 500ms; median < 200ms.
2. **Availability**: 99.999% uptime (< 5 minutes downtime/year). Search cannot go down.
3. **Throughput**: 100,000+ QPS globally, with spikes during breaking news events.
4. **Scalability**: Index must scale to 1 trillion URLs. Infrastructure must handle 10x traffic surges.
5. **Consistency**: Eventual consistency for index updates is acceptable. Not all users need to see the exact same index state simultaneously.
6. **Durability**: Crawled data and index must never be lost.
7. **Security**: Protect against spam, SEO manipulation, and adversarial content injection.

### Out of Scope (for this case study)

- Image Search, Video Search, Maps
- Ads serving infrastructure (though it's deeply coupled)
- Google Workspace integration
- Voice search processing

---

## 2. Back-of-Envelope Estimation

### Crawling Estimation

```
Public web pages:     ~100 billion pages
Target re-crawl:      Every 30 days average (popular pages daily, old pages monthly)
Pages to crawl/day:   100B / 30 = ~3.3 billion pages/day
Pages/second:         3.3B / 86,400 = ~38,000 pages/second

Average page size:    50 KB (compressed HTML)
Crawl bandwidth:      38,000 * 50KB = 1.9 GB/second = ~150 TB/day
Annual crawl data:    ~55 PB/year (raw HTML)
```

### Storage Estimation

```
Stored per URL:
  - Raw HTML:         50 KB
  - Parsed text:      10 KB
  - Metadata:         1 KB
  - Index entry:      2 KB
Total per URL:        ~63 KB

100 billion URLs:     100B * 63KB = ~6.3 PB (raw)
With replication 3x: ~19 PB
Index size:           ~100+ PB (inverted index, forward index, link graph)
```

### Query Estimation

```
Daily queries:        8.5 billion
QPS average:          8.5B / 86,400 = ~98,380 ≈ 100,000 QPS
Peak QPS:             ~3x average = 300,000 QPS

Per query processing: ~1,000 index shards consulted
Total shard hits/sec: 300,000 * 1,000 = 300 million/sec
```

### Bandwidth (Serving)

```
Average result page: 50 KB (HTML + snippets, no images)
QPS:                 100,000
Outbound bandwidth:  100,000 * 50KB = 5 GB/second outbound
```

---

## 3. High Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          GOOGLE SEARCH ARCHITECTURE                          │
└─────────────────────────────────────────────────────────────────────────────┘

  ┌──────────────────────────────────────────────────────────────────────┐
  │                         CRAWLING SUBSYSTEM                           │
  │                                                                      │
  │  ┌──────────────┐    ┌──────────────────┐    ┌──────────────────┐   │
  │  │  Crawl       │───▶│   Googlebot      │───▶│   Raw Page       │   │
  │  │  Frontier    │    │  (Distributed    │    │   Store          │   │
  │  │  (URL Queue) │    │   Fetchers)      │    │   (Colossus/GCS) │   │
  │  └──────┬───────┘    └──────────────────┘    └────────┬─────────┘   │
  │         │                                             │              │
  │         │◀────────── URL Extractor ◀─────────────────┘              │
  │         │            (New URLs discovered from pages)                │
  └─────────┼────────────────────────────────────────────────────────────┘
            │
            ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                       PROCESSING PIPELINE                            │
  │                                                                      │
  │  Raw HTML ──▶ Parser ──▶ Content Extractor ──▶ Link Extractor       │
  │                              │                       │               │
  │                              ▼                       ▼               │
  │                         Text Tokens            Link Graph DB         │
  │                              │                 (WebGraph)            │
  │                              ▼                                       │
  │                       Index Builder                                  │
  │                   (MapReduce / Dataflow)                             │
  └──────────────────────────────┬───────────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                         INDEX STORAGE                                │
  │                                                                      │
  │  ┌──────────────────┐    ┌──────────────────┐    ┌───────────────┐  │
  │  │  Inverted Index  │    │  Forward Index   │    │  BigTable     │  │
  │  │  (term→doc IDs)  │    │  (doc→metadata)  │    │  (crawl data) │  │
  │  │  Colossus/       │    │  Colossus        │    │               │  │
  │  │  Bigtable        │    │                  │    │               │  │
  │  └──────────────────┘    └──────────────────┘    └───────────────┘  │
  └──────────────────────────────┬───────────────────────────────────────┘
                                 │
                                 ▼
  ┌──────────────────────────────────────────────────────────────────────┐
  │                        SERVING LAYER                                 │
  │                                                                      │
  │  User Query                                                          │
  │      │                                                               │
  │      ▼                                                               │
  │  ┌─────────────┐   ┌──────────────┐   ┌─────────────────────────┐   │
  │  │   Query     │──▶│   Spell      │──▶│   Query Understanding   │   │
  │  │   Parser    │   │   Corrector  │   │   (NLP, intent)         │   │
  │  └─────────────┘   └──────────────┘   └───────────┬─────────────┘   │
  │                                                    │                 │
  │                                                    ▼                 │
  │                                        ┌─────────────────────┐      │
  │                                        │  Index Lookup       │      │
  │                                        │  (1000s of shards,  │      │
  │                                        │   fan-out queries)  │      │
  │                                        └──────────┬──────────┘      │
  │                                                   │                 │
  │                                                   ▼                 │
  │                                        ┌─────────────────────┐      │
  │                                        │  Ranker             │      │
  │                                        │  (200+ signals,     │      │
  │                                        │   ML models)        │      │
  │                                        └──────────┬──────────┘      │
  │                                                   │                 │
  │                                                   ▼                 │
  │                                        ┌─────────────────────┐      │
  │                                        │  Result Composer    │      │
  │                                        │  (snippets, titles, │      │
  │                                        │   URLs, knowledge)  │      │
  │                                        └──────────┬──────────┘      │
  │                                                   │                 │
  │                                                   ▼                 │
  │                                              Search Results         │
  └──────────────────────────────────────────────────────────────────────┘
```

---

## 4. Deep Dive: Web Crawling

### 4.1 Crawl Frontier

The **crawl frontier** is a distributed URL queue that decides:
- **Which URLs** to crawl next
- **When** to revisit a page
- **Priority** ordering

**Implementation:**

```
Frontier Architecture:
┌─────────────────────────────────────────────────────┐
│                    URL Frontier                      │
│                                                      │
│  Priority Queues (by importance):                    │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐     │
│  │ HIGH (P0)  │  │  MED (P1)  │  │  LOW (P2)  │     │
│  │ News sites │  │ Wikipedia  │  │ Old blogs  │     │
│  │ .gov/.edu  │  │ Top 1M     │  │ Deep pages │     │
│  └────────────┘  └────────────┘  └────────────┘     │
│                                                      │
│  Per-Host Politeness Queues:                         │
│  ┌─────────────────────────────────────┐             │
│  │ example.com → [url1, url2, url3]   │             │
│  │ Wait 1 second between hits         │             │
│  └─────────────────────────────────────┘             │
└─────────────────────────────────────────────────────┘
```

**Priority Formula:**

```
Priority(URL) = f(PageRank, ChangeFrequency, LastCrawlAge, ContentQuality)

- High PR + frequent change = crawl every hour (news sites)
- High PR + rare change    = crawl every week (Wikipedia)
- Low PR + no change       = crawl every 90 days (dead blogs)
```

**Politeness Rules (robots.txt compliance):**
```
User-agent: Googlebot
Crawl-delay: 1
Disallow: /private/
Allow: /public/
```

Google respects `robots.txt` and enforces minimum delays between requests to the same domain to avoid overwhelming servers.

### 4.2 Googlebot Architecture

Googlebot is a fleet of distributed crawlers, running on thousands of machines across Google's data centers.

```
Googlebot Cluster (per data center):
┌──────────────────────────────────────────────┐
│                                              │
│  Frontier Worker    Frontier Worker   ...    │
│       │                   │                  │
│       ▼                   ▼                  │
│  HTTP Fetcher       HTTP Fetcher     ...    │
│       │                   │                  │
│       ▼                   ▼                  │
│  DNS Cache          DNS Cache        ...    │
│       │                   │                  │
│       ▼                   ▼                  │
│   [Internet]         [Internet]      ...    │
└──────────────────────────────────────────────┘
```

**Key Features:**
- **DNS caching**: Avoid redundant DNS lookups for same domain
- **Keep-alive connections**: Reuse TCP connections to same host
- **Gzip decompression**: Fetch compressed content to save bandwidth
- **Politeness enforcement**: Throttle per domain
- **Robots.txt cache**: Cache disallow rules per domain
- **IP geolocation**: Crawl from diverse IPs to avoid geo-blocked content

### 4.3 Deduplication

The web has massive duplication (mirrors, scrapers, syndication). Before storing or indexing, content is deduplicated:

```
Methods:
1. URL Normalization:
   http://www.example.com/page  →  http://example.com/page
   http://example.com/page?utm_source=x  →  http://example.com/page

2. Near-Duplicate Detection (SimHash):
   - Compute 64-bit SimHash of document
   - Two documents with Hamming distance < 3 are near-duplicates
   - Keep only canonical version

3. Exact Duplicate (MD5 of content):
   - Different URLs with identical content → only index one
```

---

## 5. Deep Dive: Content Processing Pipeline

### 5.1 HTML Parsing

```
Raw HTML Input:
<html>
  <head><title>Google Search Design</title></head>
  <body>
    <h1>System Design</h1>
    <p>Learn how Google Search works...</p>
    <a href="/next-page">Next</a>
  </body>
</html>

Extracted:
  title:   "Google Search Design"
  h1:      "System Design"
  body:    "Learn how Google Search works..."
  links:   ["/next-page"]
  lang:    "en"
  charset: "UTF-8"
```

**Steps in the Parser:**
1. HTML tokenization (handle malformed HTML gracefully)
2. DOM tree construction
3. Text extraction with structural weights (h1 > h2 > p > footer)
4. Link extraction (absolute URL resolution)
5. Metadata extraction (Open Graph, Schema.org, meta tags)
6. Language detection
7. Content quality scoring (word count, reading level, spam signals)

### 5.2 Tokenization and Normalization

```
Raw text:    "Google's Search Engine Works!"
Tokenized:   ["google's", "search", "engine", "works"]
Lowercased:  ["google's", "search", "engine", "works"]
Stemmed:     ["googl", "search", "engin", "work"]
Stop removed: ["googl", "search", "engin", "work"]  (no stops here)

Positions stored:
  googl  → [0]
  search → [1]
  engin  → [2]
  work   → [3]
```

### 5.3 The Inverted Index

The inverted index maps each **term** to a **posting list** of documents containing that term.

```
Inverted Index Structure:

Term         Posting List (doc_id, term_freq, positions)
─────────────────────────────────────────────────────────
"search"  → [(doc:42, tf:3, pos:[1,15,89]),
              (doc:187, tf:1, pos:[5]),
              (doc:2041, tf:7, pos:[0,3,9,...])]

"engine"  → [(doc:42, tf:2, pos:[2,16]),
              (doc:551, tf:4, pos:[1,8,...])]

"google"  → [(doc:1, tf:50, pos:[0,5,8,...]),
              (doc:42, tf:3, pos:[0,14,88]),
              ...]
```

**Posting List Entry Fields:**
- `doc_id`: 64-bit document identifier
- `tf`: term frequency in document (raw count)
- `positions`: byte-compressed list of token positions (for phrase queries)
- `field_flags`: which fields the term appears in (title, URL, body, anchor text)
- `page_rank`: pre-computed score attached at index build time

**Index Compression:**
- Doc IDs stored as delta-encoded (gaps between sorted IDs), then VarInt encoded
- Positions stored as delta-encoded offsets within document
- Posting lists can be billions of entries long — compression is critical
- `"the"` alone has billions of entries; Google likely has separate strategies for ultra-high-frequency terms

### 5.4 Index Sharding Strategy

```
Index Sharding:

Option 1 — Document Sharding (used by Google):
  Shard 1: doc_ids 0 – 10B
  Shard 2: doc_ids 10B – 20B
  ...
  Shard N: doc_ids (N-1)*10B – N*10B

  Query hits ALL shards in parallel, each shard returns its top-K results
  Results merged and re-ranked globally

Option 2 — Term Sharding (NOT used at Google scale):
  Shard A: terms a–f
  Shard B: terms g–m
  ...
  Each query hits a different set of shards based on query terms
  Problem: multi-term queries need cross-shard joins → complex

Why Document Sharding Wins:
- Each shard is self-contained
- Easy to add shards (horizontal scale)
- Fault tolerance: losing a shard loses fraction of results, not entire terms
```

---

## 6. Deep Dive: PageRank Algorithm

PageRank models the web as a directed graph where a link from page A to page B is a "vote" for B. More votes + votes from authoritative pages = higher rank.

### Simple PageRank Formula

```
PR(A) = (1 - d) + d * Σ [ PR(T_i) / C(T_i) ]

Where:
  d       = damping factor (0.85) — models random surfer who sometimes
            starts fresh rather than following links
  T_i     = pages that link to A
  C(T_i)  = number of outbound links from page T_i
  PR(T_i) = PageRank of page T_i (iteratively computed)
```

### Worked Example

```
Web Graph:
  A → B
  A → C
  B → C
  C → A

Starting PR: A=0.33, B=0.33, C=0.33
Damping d = 0.85

Iteration 1:
  PR(A) = 0.15 + 0.85 * (PR(C)/1)       = 0.15 + 0.85*0.33 = 0.43
  PR(B) = 0.15 + 0.85 * (PR(A)/2)       = 0.15 + 0.85*0.165 = 0.29
  PR(C) = 0.15 + 0.85 * (PR(A)/2 + PR(B)/1) = 0.15 + 0.85*(0.165+0.33) = 0.57

Iteration 2:
  PR(A) = 0.15 + 0.85 * (0.57/1)        = 0.63
  PR(B) = 0.15 + 0.85 * (0.43/2)        = 0.33
  PR(C) = 0.15 + 0.85 * (0.43/2 + 0.33) = 0.61

Converges after ~50-100 iterations on full web graph.
```

### At Google Scale

- Web graph has ~1 trillion edges
- PageRank computed with MapReduce / Pregel (Google's graph processing system)
- Full recomputation takes days — incremental updates more frequent
- Modern Google uses many PageRank variants (topic-sensitive PR, TrustRank to fight spam)

---

## 7. Deep Dive: Query Processing

### 7.1 Query Understanding Pipeline

```
User types: "resturant near me open now"
                │
                ▼
        ┌───────────────────┐
        │  Spell Correction │  →  "restaurant near me open now"
        └───────────────────┘
                │
                ▼
        ┌───────────────────┐
        │  Query Parsing    │  →  tokens: [restaurant, near_me, open, now]
        └───────────────────┘
                │
                ▼
        ┌───────────────────┐
        │  Intent Detection │  →  LOCAL_BUSINESS_SEARCH
        └───────────────────┘
                │
                ▼
        ┌───────────────────┐
        │  Query Expansion  │  →  + "dining", "eatery", "food"
        └───────────────────┘
                │
                ▼
        ┌───────────────────┐
        │  Geo Resolution   │  →  lat=37.7749, lng=-122.4194 (from IP)
        └───────────────────┘
                │
                ▼
            Index Lookup
```

### 7.2 Spell Correction

Google's spell corrector uses:
- **N-gram language models**: P("restaurant") >> P("resturant") in large corpus
- **Edit distance**: Suggest words within edit distance 1-2
- **Query log statistics**: Most common correction for that misspelling in logs
- **Context-aware**: "weather whether" → context determines correction

### 7.3 Query Expansion

```
Original:   "java tutorial"
Expanded:   "java tutorial" OR "java programming" OR "java guide" OR "learn java"

Methods:
- Synonym dictionaries (WordNet + custom)
- Co-occurrence analysis (terms that appear together in docs)
- Query log clustering (queries users rephrase together)
- Knowledge Graph synonyms (Java → programming language)
```

---

## 8. Deep Dive: Ranking

### 8.1 Two-Phase Ranking

Ranking 100 billion documents per query in < 200ms requires a multi-phase approach:

```
Phase 1 — Retrieval (< 50ms):
  - Hit posting lists for query terms
  - Each shard returns top-1000 candidates
  - Simple scoring: TF-IDF * PageRank
  - Hundreds of shards in parallel

Phase 2 — Ranking (< 100ms):
  - Merge candidates from all shards
  - Apply full 200+ ranking signals
  - Neural ranking models (BERT, MUM)
  - Return top-10 results

Phase 3 — Result Composition (< 50ms):
  - Fetch titles, snippets from forward index
  - Knowledge panel lookup
  - Ad insertion
  - Format final JSON/HTML
```

### 8.2 Core Ranking Signals (Sample of 200+)

**Relevance Signals:**
| Signal | Description |
|--------|-------------|
| TF-IDF | Term frequency × inverse document frequency |
| BM25 | Improved TF-IDF with document length normalization |
| Phrase match | Exact phrase in title/body gets boost |
| Title match | Query terms in `<title>` tag |
| URL match | Query terms in URL |
| Anchor text | How other pages link to this page |
| Heading tags | H1/H2 contain query terms |

**Authority Signals:**
| Signal | Description |
|--------|-------------|
| PageRank | Link-based authority score |
| Domain authority | Overall domain quality |
| TrustRank | Distance from trusted seed sites |
| Link diversity | Links from varied IPs/domains |

**Quality Signals:**
| Signal | Description |
|--------|-------------|
| E-E-A-T | Experience, Expertise, Authoritativeness, Trust |
| Content depth | Word count, topic coverage |
| Page speed | Core Web Vitals (LCP, FID, CLS) |
| Mobile-friendly | Responsive design |
| HTTPS | Secure connection |
| Spam score | Link spam, keyword stuffing |

**Contextual Signals:**
| Signal | Description |
|--------|-------------|
| User location | Local results for local queries |
| User language | Language preference |
| Search history | Personalization (if signed in) |
| Device type | Mobile vs desktop results may differ |
| Query freshness | News queries need recent results |
| SafeSearch | Adult content filtering |

### 8.3 Neural Ranking: BERT and MUM

**BERT (Bidirectional Encoder Representations from Transformers):**
- Launched 2019 — "biggest leap in last 5 years" per Google
- Understands query context bidirectionally
- Example: "2019 brazil traveler to usa need a visa" — BERT understands "traveler" modifies the subject, not USA's perspective

**MUM (Multitask Unified Model, 2021):**
- 1000x more powerful than BERT
- Understands text, images, video simultaneously
- Handles complex multi-step queries: "I hiked Mt. Adams, want to hike Mt. Fuji, what do I prepare differently?"

---

## 9. Data Models

### 9.1 Crawl Metadata (BigTable)

```
Table: crawl_data
Row Key: SHA256(url) + url

Column Families:
  meta: {
    url:          "https://example.com/page"
    first_seen:   timestamp
    last_crawled: timestamp
    crawl_status: 200 / 301 / 404
    content_hash: MD5 of content
    canonical:    canonical URL if redirect
    language:     "en"
    content_type: "text/html"
  }
  
  crawl: {
    raw_html:     [stored in Colossus, pointer here]
    robots_txt:   cached robots.txt for domain
    crawl_delay:  seconds
  }
  
  pagerank: {
    score:        float64
    in_links:     int64
    out_links:    int64
    last_pr_calc: timestamp
  }
```

### 9.2 Document Index (Colossus / SSTable)

```
Forward Index (doc_id → document metadata):
  doc_id:     uint64 (8 bytes)
  url:        string (variable)
  title:      string (variable)
  snippet:    string (160 chars)
  language:   string (2 bytes)
  page_rank:  float32 (4 bytes)
  freshness:  timestamp (8 bytes)
  checksum:   uint32 (4 bytes)

Inverted Index (term → posting list):
  term:       string (variable length)
  doc_count:  uint32
  posting_list: [
    {
      doc_id:    uint64 (delta-encoded)
      term_freq: uint16
      fields:    bitmask (TITLE=1, URL=2, H1=4, BODY=8, ANCHOR=16)
      positions: [uint16] (delta-encoded)
    }
  ]
```

### 9.3 Link Graph (Spanner)

```sql
-- WebGraph table (Spanner for strong consistency during updates)
CREATE TABLE WebGraph (
  source_doc_id  INT64 NOT NULL,
  target_doc_id  INT64 NOT NULL,
  anchor_text    STRING(500),
  link_type      STRING(20),   -- 'follow', 'nofollow', 'ugc', 'sponsored'
  discovered_at  TIMESTAMP,
  PRIMARY KEY (source_doc_id, target_doc_id)
);

CREATE INDEX idx_target ON WebGraph (target_doc_id, source_doc_id);
```

---

## 10. API Design

### 10.1 Search Query API (Internal)

```
GET /search?q={query}&lang={lang}&country={country}&page={page}&num={num}

Parameters:
  q:        URL-encoded query string (max 2048 chars)
  lang:     ISO 639-1 language code ("en", "es", "zh")
  country:  ISO 3166-1 country code ("US", "GB", "IN")
  page:     Result page number (default: 1)
  num:      Results per page (default: 10, max: 100)
  safe:     SafeSearch level ("off", "moderate", "strict")
  tbs:      Time-based search ("qdr:h"=past hour, "qdr:d"=past day)
  near:     Geographic override ("San+Francisco,CA")

Response:
{
  "query": "restaurant near me open now",
  "corrected_query": null,
  "total_results": 42000000,
  "results": [
    {
      "rank": 1,
      "url": "https://example-restaurant.com",
      "title": "The Best Italian Restaurant | Open Now",
      "snippet": "Award-winning Italian cuisine in downtown...",
      "display_url": "example-restaurant.com",
      "freshness": "2025-06-18",
      "rich_result": {
        "type": "local_business",
        "rating": 4.8,
        "review_count": 2341,
        "hours": "Open until 10 PM",
        "distance": "0.3 miles"
      }
    }
  ],
  "knowledge_panel": null,
  "related_searches": ["italian restaurants", "best restaurants nearby"],
  "latency_ms": 127
}
```

### 10.2 Crawl Submit API (for Google Search Console)

```
POST /api/indexing/v3/urlNotifications:publish
Content-Type: application/json
Authorization: Bearer {oauth_token}

{
  "url": "https://mysite.com/new-article",
  "type": "URL_UPDATED"
}

Response:
{
  "urlNotificationMetadata": {
    "url": "https://mysite.com/new-article",
    "latestUpdate": {
      "url": "https://mysite.com/new-article",
      "type": "URL_UPDATED",
      "notifyTime": "2025-06-19T10:00:00Z"
    }
  }
}
```

---

## 11. Scale Deep Dive

### Handling 10x Load (1 million QPS)

```
Current:     100,000 QPS
10x target:  1,000,000 QPS

Bottlenecks to address:
1. Index serving layer:
   - Current: 1,000 index shards
   - 10x: 10,000 shards OR increase replicas per shard (8x → 80x)
   - Add more serving nodes (horizontal scale)

2. Query frontend:
   - Add more load-balanced frontend nodes
   - Google's frontend is stateless → easy horizontal scale

3. Ranking models:
   - GPU-accelerated inference for BERT/neural models
   - Model compression (quantization, distillation) to lower latency
   - Serve lighter model for common queries, heavy model for rare

4. Caching:
   - Popular queries cached at CDN edge: "weather", "news", "sports scores"
   - Top 1% of queries = ~60% of traffic → huge cache hit rate
   - Result cache TTL: 1-60 minutes depending on freshness requirements
```

### Handling 100x Load (10 million QPS)

```
This is effectively a global system requiring:
- 30+ data centers globally (Google has this)
- Anycast DNS routing to nearest data center
- Regional index replicas (each DC has full copy of index)
- Each DC independently serves queries with local index copy
- Index updates propagated to all DCs (eventual consistency)

Data center selection:
  User in Tokyo → Tokyo DC
  User in London → Europe DC
  User in NYC → US-East DC

Cross-DC for high PR pages: all DCs have full index
Cross-DC for rare tail queries: may redirect to master DC
```

### Handling 1000x Load (100 million QPS)

```
At this scale, you've basically built a global information utility.
Reality check: Google's actual peak is ~300,000 QPS, so 100M is
theoretical. Approaches:
- Every major ISP becomes an edge server with partial index
- Compressed "lite" index at edge for common queries
- Full index only in ~100 major PoPs globally
- Heavy use of query result prediction ("pre-caching" for trending topics)
```

### Index Freshness at Scale

```
Freshness Tiers:
┌─────────────────────────────────────────────────────────┐
│  Tier 1 (Real-time, minutes):                           │
│  - Breaking news, social signals                        │
│  - Caffeine system: streaming index updates             │
│  - ~1-2 billion URLs in this tier                       │
│                                                         │
│  Tier 2 (Hours):                                        │
│  - Popular sites, frequently updated content            │
│  - ~10 billion URLs                                     │
│                                                         │
│  Tier 3 (Days-Weeks):                                   │
│  - General web, stable content                          │
│  - ~80+ billion URLs                                    │
│                                                         │
│  Tier 4 (Months):                                       │
│  - Rarely accessed, low-quality pages                   │
│  - De-prioritized crawl queue                           │
└─────────────────────────────────────────────────────────┘

Google Caffeine (2010):
  - Replaced batch index updates with continuous streaming updates
  - New content appears in search 50% faster
  - Uses a "layered" index: base layer (stable) + fresh layer (streaming)
```

---

## 12. Real-World Architecture: How Google Actually Does It

### Google's Key Technologies

| Component | Google Technology | Open Source Equivalent |
|-----------|------------------|----------------------|
| Distributed storage | Colossus (GFS v2) | HDFS |
| Columnar store | BigTable | HBase, Cassandra |
| Global SQL | Spanner | CockroachDB |
| Batch processing | MapReduce / Dataflow | Hadoop, Apache Beam |
| Graph processing | Pregel | Apache Giraph |
| Index format | SSTable (sorted string table) | LevelDB, RocksDB |
| RPC framework | gRPC (they invented it) | gRPC |
| ML platform | TensorFlow / TPUs | PyTorch |
| CDN | Google's own global network | Cloudflare |

### Known Google Search Components

1. **Googlebot**: The crawler, runs on Google's crawl infrastructure
2. **Google Web Server (GWS)**: Front-end server handling HTTP connections
3. **Shard / Index Server**: Per-shard index lookup
4. **Document Server (DocServer)**: Returns document data (title, snippets)
5. **Ads Server**: Inserts ads alongside organic results
6. **Universal Search Blender**: Merges web, image, video, news, shopping results
7. **Caffeine**: Continuous index update pipeline

### Architecture Paper References
- "The Anatomy of a Large-Scale Hypertextual Web Search Engine" (Brin & Page, 1998) — original PageRank paper
- "Bigtable: A Distributed Storage System for Structured Data" (Chang et al., 2006)
- "The Google File System" (Ghemawat et al., 2003)
- "MapReduce: Simplified Data Processing on Large Clusters" (Dean & Ghemawat, 2004)

---

## 13. Trade-offs

### Trade-off 1: Freshness vs. Stability

```
Option A — Aggressive Re-crawl (max freshness):
  + Index reflects web changes within hours
  + Better for news, dynamic content
  - Enormous crawl bandwidth cost
  - Server load on crawled websites
  - More noise in index (pages temporarily down)

Option B — Conservative Re-crawl (stability):
  + Lower bandwidth, less server load
  + More stable index (less churn)
  - Stale results for breaking news
  - Missed newly published content

Google's Solution:
  Tiered freshness (Caffeine): aggressive for high-PR/high-change sites,
  conservative for stable/low-PR sites. Best of both worlds, but complex.
```

### Trade-off 2: Relevance vs. Authority

```
Purely Relevance-Based (TF-IDF only):
  + Content that exactly matches query ranks high
  - Easily spammed (keyword stuffing wins)
  - Quality irrelevant

Purely Authority-Based (PageRank only):
  + Hard to spam, high-quality sites win
  - CNN ranks #1 for every query even if irrelevant
  - New/niche sites can't rank

Combined (Google's approach):
  Multiply relevance × authority × quality signals
  + Balances content match with domain trust
  - Complex to tune, susceptible to gaming at the margins
```

### Trade-off 3: Shard Count vs. Query Latency

```
Few Large Shards:
  + Less fan-out overhead, fewer network hops
  + Cheaper hardware (fewer machines)
  - Each shard handles more load → potential bottleneck
  - Adding capacity requires expensive resharding

Many Small Shards:
  + Easy horizontal scale (add shard = add machine)
  + Better fault tolerance (shard failure = small % of results missing)
  - More fan-out per query → more network overhead
  - Result merging becomes more complex

Google uses thousands of shards with multiple replicas each.
```

---

## 14. Agent Discussion: Junior vs. Senior Engineer

**Q1: Why can't we just use a SQL database (like Postgres) to store and search web pages?**

Senior: SQL databases are not designed for full-text search at planetary scale. A `SELECT * FROM pages WHERE content LIKE '%search%'` query would require scanning terabytes of data sequentially. Even with text indexes, Postgres can handle maybe 10 million documents comfortably. Google has 100 billion. Also, SQL databases don't natively support ranking, PageRank computation, or the posting-list data structures that make inverted indexes efficient. You'd use Elasticsearch or Solr for smaller scale, but at Google's scale, you need custom-built inverted index infrastructure.

**Q2: Why does Google crawl pages multiple times? Isn't once enough?**

Senior: The web changes constantly. A news site publishes 500 articles a day. A product page's price updates hourly. If Google crawled each page once and never revisited, its index would be a historical snapshot, not a representation of the current web. The freshness of results is a core quality signal. Users searching "covid cases today" need today's data, not data from 6 months ago. Google uses change frequency heuristics — if a page changes every hour, crawl it every hour; if it hasn't changed in a year, crawl it every few months.

**Q3: What is TF-IDF and why is it a starting point for relevance scoring?**

Senior: TF-IDF stands for Term Frequency-Inverse Document Frequency. It answers the question: "How important is this word to this document, relative to the whole corpus?" TF (term frequency) = how often the query term appears in the document — more mentions = more relevant. IDF (inverse document frequency) = log(total docs / docs containing term) — common words like "the" have low IDF (appear everywhere), rare words like "hyperparameter" have high IDF (appear rarely, so if a doc has it, it's specifically about that topic). TF-IDF alone is easily gamed and doesn't capture authority, but it's the mathematical foundation for all modern relevance scoring, including BM25 and neural models.

**Q4: How does Google know if a search result is "high quality" if it's a brand new website with no backlinks?**

Senior: This is the "cold start" problem for new websites. Initially, they rely mostly on content quality signals: E-E-A-T (Experience, Expertise, Authoritativeness, Trust) signals from the content itself, Core Web Vitals (is the site fast and mobile-friendly?), content uniqueness and depth, structured data markup (Schema.org). New sites generally don't rank well initially for competitive queries — they might rank for very specific long-tail queries where there's little competition. As they gain backlinks over time, their authority increases. Google Search Console helps site owners track how Google sees their site.

**Q5: Why is the target latency 200ms? What happens if it's 500ms?**

Senior: Amazon famously found that every 100ms of latency cost 1% in sales. Google's own internal research (published around 2009) showed that adding 400ms of latency reduced searches by 0.74%. At 100,000 QPS and millions in ad revenue per search result page, that's a massive revenue impact. More fundamentally, 200ms is near the threshold of what humans perceive as "instantaneous." Under 200ms feels instant; 500ms feels like a brief pause; 1000ms feels slow. Google needs results to feel instantaneous or users switch to competitors. The 200ms target is business-critical.

**Q6: What is the difference between crawling, indexing, and ranking?**

Senior: These are three distinct pipeline stages. **Crawling** is downloading web pages — Googlebot fetches the HTML from web servers. The web is being downloaded. **Indexing** is processing that downloaded content — parsing the HTML, extracting text, computing tokens, building the inverted index data structure. The content is being transformed into a searchable format. **Ranking** happens at query time — when a user searches, the index is consulted and candidate documents are scored using 200+ signals and returned in order. Only crawled and indexed pages can be ranked. You could have a page crawled but not indexed (if Google finds it low quality). You could have a page indexed but ranked poorly (if it has little authority).

**Q7: How does Google handle the "spider trap" problem?**

Senior: Spider traps are URLs that generate infinite unique pages — like a calendar that lets you navigate forward forever (`/calendar/2025/01/`, `/calendar/2025/02/`, ... `/calendar/9999/12/`), or session ID parameters (`/page?session=abc123`, `/page?session=xyz789` — same content, infinite URLs). Google handles this with URL normalization (strip session IDs), URL depth limits (don't follow more than N levels deep on a domain), URL pattern detection (if a URL pattern generates too many similar pages, stop following it), content hash deduplication (detect near-duplicate content from these traps), and crawl budget enforcement (each domain gets a budget of pages to crawl per day, after which Googlebot stops).

**Q8: Why use sharded index instead of one giant distributed hash table?**

Senior: A distributed hash table would let you look up a single term's posting list by hashing the term to find the right node. But search queries have multiple terms, and you need to intersect posting lists. With a DHT, "python tutorial" would require two separate lookups to different nodes, then merging on the client — for a 3-word query across an index with thousands of nodes, you're doing N network round trips plus massive data transfer for the merge. With document-sharded indexes, every shard has ALL terms for its subset of documents. You fan out the full query to all shards in parallel, each shard returns its local top-K, and you merge K*shards results — much more network-efficient, and the merge is small (K=1000 per shard).

**Q9: What does "eventual consistency" mean in the context of Google's index?**

Senior: When Google crawls a new page or updates an existing one, that change doesn't instantly appear across all 20+ data centers globally. The update propagates over time — maybe within minutes for Tier 1 freshness, hours for Tier 2, days for Tier 3. If two users in different countries search the same query simultaneously, they might get slightly different results — one DC might have the new article, another might not yet. This is "eventual consistency" — the system will converge to the same state eventually, but not immediately. This is acceptable for search because: (1) the alternative (strong consistency across all DCs) would require locking across data centers, adding hundreds of milliseconds of latency, and (2) users generally don't notice small differences in freshness at the query level.

**Q10: How does Google's search handle queries in languages it has little training data for?**

Senior: Google has invested heavily in multilingual models, particularly since their MUM model in 2021 which supports 75 languages in a single model. For low-resource languages, they use: transfer learning from high-resource languages (if you understand Spanish well and Portuguese has similar structure, you can generalize); cross-lingual embedding spaces (words with similar meanings in different languages map to similar vector regions); machine translation as a bridge (translate query to English, search English index, translate results back — though lossy); and web crawls of content in those languages to build language-specific indexes. Google also relies on local search partners for some regional markets.

**Q11: What is the "long tail" in search and how do you handle it?**

Senior: The long tail refers to the distribution of search queries: roughly 15-20% of daily queries have never been searched before. These are highly specific queries like "error code 0x80070005 windows 11 when installing python 3.11 on arm laptop". For head queries (top 1000 most common), you can cache results, have pre-computed rankings, and have human quality raters evaluate results. For tail queries, you rely entirely on your relevance algorithms because you have no cached results and no human evaluations. The index and ranking must work without any prior signal for that exact query. This is where semantic understanding (BERT, MUM) is crucial — understanding query intent without having seen that exact query before.

**Q12: Why does Google use its own file system (Colossus) instead of buying commercial storage?**

Senior: Commercial storage solutions (even cloud storage from AWS or Azure) cannot match the performance and cost profile Google needs at its scale. Colossus is designed specifically for Google's access patterns: sequential reads of large files (index shards), high throughput over high IOPS (streaming index data is more important than random-access latency), petabyte-scale with commodity hardware (cheap disks + redundancy in software, not expensive RAID arrays), tight integration with Google's other systems (BigTable, MapReduce all assume Colossus). Using HDFS or S3 at Google's scale would mean paying AWS billions per year and accepting worse performance. At a certain scale, you build your own.

**Q13: How does Google prevent website owners from gaming PageRank?**

Senior: PageRank gaming was rampant in the early 2000s — "link farms," "link selling," and paid links were common. Google's defenses evolved over years: the `rel="nofollow"` attribute (2005) tells Googlebot not to pass PageRank through a link; **Google Penguin** algorithm (2012) penalizes sites with unnatural link patterns (too many links from low-quality domains, anchor text over-optimization); **TrustRank** seeds trust from known-good sites (universities, government sites) and propagates trust through the web — sites far from trusted seeds are penalized; **link diversity** requirements — 1000 links from 1000 different domains is valued over 1000 links from 1 domain; **manual spam actions** — human reviewers issue manual penalties; and **machine learning** models trained to detect link manipulation patterns.

**Q14: What happens if a key shard goes down during query serving?**

Senior: This is a fault tolerance design question. Google's solution is multi-layered. First, each shard has multiple replicas — if one replica fails, another serves the request. The replication factor is typically 3-5x for serving shards. Second, the query orchestrator knows which shards are available via health checking. Third, if an entire shard cluster goes down (not just one replica), the system degrades gracefully — results from missing shards are omitted, and the query still returns results from healthy shards, just with potentially lower coverage. This means a few relevant results might be missing, but the user still gets a response. Fourth, Google's serving layer has circuit breakers — a slow shard won't hold up the entire query; there's a timeout after which the orchestrator returns whatever it has.

**Q15: How does Google compute snippets (the description text under each result)?**

Senior: Snippets are generated dynamically at query time, not stored as a fixed string. The document server fetches the raw text of the document (or a cached version), then finds the passage most relevant to the query. The snippet algorithm: (1) split the document into sentences; (2) score each sentence by how many query terms it contains and their positions; (3) select the highest-scoring sentence or two; (4) concatenate with "..." between them if non-adjacent; (5) bold query terms in the snippet. Google also uses structured data (Schema.org, meta description tags) as snippet candidates. Featured snippets — the answer box at the top — are selected when Google detects a question-form query and a page has a clear direct answer in a structured format (list, table, paragraph).

**Q16: How would you add real-time indexing of social media (Twitter/X) posts?**

Senior: Twitter (now X) has a firehose API that provides a real-time stream of all public tweets. For real-time indexing: First, consume the tweet stream via Kafka (high-throughput message queue). Second, apply content filtering (spam detection, minimum quality threshold — no point indexing "lol" tweets). Third, extract entities (URLs, hashtags, mentioned users), expand URLs (unshorten t.co links). Fourth, write to a "fresh layer" of the index — a specialized real-time index optimized for recency rather than PageRank. Fifth, for search queries with freshness intent (news, trending topics), blend results from the fresh index with the main web index. Twitter's search uses this approach natively for their own search. Google had a partnership with Twitter for real-time data, which lapsed and was revived.

**Q17: Why is anchor text such a strong relevance signal?**

Senior: Anchor text is the clickable text in a hyperlink — like "click here for the best pizza in NYC." When thousands of sites link to "restaurant.com" with anchor text "best pizza NYC," that's a strong external signal that restaurant.com is about pizza in NYC — even if the page itself doesn't mention "best pizza NYC" in those exact words. It's the link-equivalent of a citation in an academic paper. If 1,000 researchers cite your paper with the description "foundational work on neural networks," you're probably an authoritative source on neural networks even if your paper's title is just "Backpropagation Redux." Anchor text aggregated across millions of linking pages creates a crowd-sourced labeling of web content. It's hard to fake (you'd need thousands of real sites to link with fake anchor text) and extremely informative.

**Q18: What is the "Knowledge Graph" and how does it power featured results?**

Senior: The Knowledge Graph (launched 2012) is Google's database of entities and their relationships — people, places, things, and how they connect. It has billions of entities: "Albert Einstein" is a person, born 1879, nationality German-American, known for "Theory of Relativity," worked at "Institute for Advanced Study," etc. Each entity has dozens of attributes and relationships to other entities. When you search "albert einstein birthday," Google's query understanding detects it's an entity query about a specific attribute (birthday) of a known entity (Einstein). Instead of returning blue links, it directly answers "March 14, 1879" from the Knowledge Graph. The graph is built from structured data sources (Wikidata, Freebase initially, now internal), web extraction (mining facts from text), and user interaction signals. Featured snippets, Knowledge Panels (the card on the right side), and "People Also Ask" boxes all draw from this.

**Q19: How does caching work at Google's scale and what are the cache invalidation challenges?**

Senior: Google uses multi-layer caching. L1: local in-process cache in each serving node for the most common query results (microsecond access). L2: shared distributed cache (like Memcached/Redis) per data center for recently computed results (millisecond access). L3: result pages cached at CDN edge for static-ish queries. Cache invalidation is the hard part. If a page in the index updates, any cached results containing that page need invalidation — but the cache doesn't know which queries would return that page. Solution: TTL-based expiry rather than active invalidation. Common queries cache for 1-5 minutes; news queries for 30 seconds or no cache; stable queries ("capital of France") for hours or days. The cost of a stale result for 5 minutes is acceptable. For breaking news queries, freshness is prioritized over caching — Google bypasses cache and hits the fresh index layer directly.

**Q20: How does Google measure search quality and decide if a ranking change is an improvement?**

Senior: Google uses a multi-pronged approach to quality measurement. **Human evaluators**: Google employs thousands of Search Quality Raters worldwide who follow a detailed guidelines document (the "Search Quality Evaluator Guidelines," actually publicly available). They rate search results on "Needs Met" (did results satisfy the query?) and "Page Quality" (is the result high quality?) scales. These ratings don't directly change rankings but train the models. **A/B testing**: Ranking algorithm changes are tested on a small % of traffic (0.1-1%) and compared to control group. Metrics tracked: click-through rate, time to click (longer = users struggled to find result), return-to-search rate (user came back = result wasn't satisfying), long click rate (user stayed on result = satisfied). **Evaluation benchmarks**: Standardized query sets with known good results, measured by NDCG (Normalized Discounted Cumulative Gain) score. **Side-by-side experiments**: Raters compare control vs. experiment results side by side and indicate which is better.

---

## 15. Top 10 Interview Questions with Detailed Answers

### Q1: Design the web crawler component of Google Search.

**Answer:** Start with requirements: crawl the entire public web (~100 billion pages), revisit based on freshness, respect robots.txt, avoid spider traps. Architecture: URL Frontier (priority queue, politeness enforcement, per-domain queues), Fetcher Pool (thousands of distributed HTTP clients with DNS caching and keep-alive), Content Processor (dedup via SimHash, parse HTML, extract links, store in Colossus), Link Extractor (feed newly discovered URLs back to Frontier), Crawl Metadata Store (BigTable for per-URL state: last crawled, crawl status, content hash). Key design decisions: politeness (1 request/second/domain minimum), URL normalization before enqueuing, distributed frontier to avoid single point of failure, separate high-priority queue for fresh/important pages. Scale: 38,000 pages/second requires thousands of crawler machines.

### Q2: What is an inverted index and why is it used for search?

**Answer:** An inverted index maps each term to the list of documents containing it (a "posting list"). It inverts the natural relationship of document→terms to term→documents. Without it, a full-text search requires scanning every document for every query (O(N) per query, where N is billions of documents). With an inverted index, a query lookup is O(posting_list_length), which for rare terms might be just a few thousand documents, and for common terms, the posting list is pre-sorted and can be intersected efficiently. The inverted index is built offline during the indexing pipeline (expensive but done once) and queried at serve time (cheap because the hard work is pre-done). For phrase queries like "machine learning", you intersect the posting lists of "machine" and "learning" and check if any doc has them at adjacent positions — which is why positions are stored in the posting list entries.

### Q3: Explain PageRank in simple terms.

**Answer:** Imagine the web as a popularity contest where votes come in the form of links. If a highly popular page (like Wikipedia) links to your page, that's worth more than a link from a random blog with no traffic. PageRank models a random web surfer who starts at a random page and follows links randomly. The PageRank of a page is the probability that the random surfer is on that page at any given time. Pages that many people link to, and pages that popular pages link to, will be visited more often — they have higher PageRank. The damping factor (0.85) models the probability that the surfer follows a link vs. teleports to a random page (0.15). PageRank is computed iteratively — start with equal scores, repeatedly update based on neighbors, until scores converge (usually 50-100 iterations). The final scores become one of the ranking signals in search.

### Q4: How would you design the query processing pipeline for Google Search?

**Answer:** The query pipeline stages: (1) **Tokenization** — split query into tokens, normalize case, punctuation. (2) **Spell correction** — use n-gram language model and edit distance to identify likely misspellings; query log statistics to suggest most likely correction. (3) **Intent classification** — is this a navigational query (user wants a specific site), informational (user wants to learn), transactional (user wants to buy), or local? Different intents get different result types. (4) **Query expansion** — add synonyms, related terms to increase recall; use co-occurrence data from query logs. (5) **Index lookup** — for each query term, retrieve posting lists from all shards in parallel; scoring uses TF-IDF + PageRank for initial candidate selection. (6) **Ranking** — apply full 200+ signal ranking with ML models on merged candidates. (7) **Result assembly** — fetch titles, snippets, structured data for top-10; compose final JSON response.

### Q5: How does Google achieve sub-200ms latency with 200+ ranking signals?

**Answer:** The key insight is that 200+ signals sounds overwhelming but Google uses several techniques to make it fast. First, **pre-computation**: PageRank, domain authority, and many other signals are computed offline and stored with each document in the index — they're not computed at query time. Second, **two-phase ranking**: Phase 1 uses fast signals (TF-IDF + PageRank) to reduce candidate set from billions to thousands, processed in parallel across shards; Phase 2 applies expensive ML models (BERT) only on the small candidate set (~1000 docs), not all documents. Third, **hardware acceleration**: BERT and other neural models run on TPUs (Google's custom ML chips), which are 10-30x faster than CPUs for matrix operations. Fourth, **parallelism**: all ~1000 index shards are queried simultaneously; results stream back and are merged as they arrive. Fifth, **caching**: popular query results are cached; the "expensive" computation is rare. The target is not to apply 200 signals sequentially — it's all parallelized and pre-computed where possible.

### Q6: How would you handle the freshness problem — keeping the index up-to-date?

**Answer:** Google's solution is **tiered freshness with the Caffeine system** (launched 2010). Tier 1 (real-time, minutes): high-priority sites (major news, social platforms) are crawled within minutes of change detection; changes flow into a "fresh layer" of the index that's updated incrementally without full index rebuild. Tier 2 (hours): important general web content; changes detected via sitemaps, crawl scheduling. Tier 3 (days-weeks): general web; standard recrawl scheduling. Tier 4 (months): low-priority, rarely-changing pages. The "Caffeine" innovation was replacing the batch index rebuild (once every few weeks) with continuous streaming updates — new pages can appear in search within hours of being published. The trade-off: streaming updates are more complex to implement and slightly less efficient per page than batch, but freshness improvements are dramatic. For queries with freshness intent (news, events), Google blends fresh layer results to the top even if their PageRank is lower than older results.

### Q7: Design the index sharding strategy for 100 billion documents.

**Answer:** Use **document sharding** (not term sharding) for the reasons: each shard is self-contained, horizontal scale is easy, fault isolation is clean. Shard size target: 100-500 million docs per shard. With 100 billion docs and 100M per shard: 1,000 shards minimum. Each shard has multiple replicas (3-5x) for availability and load distribution. Query fan-out: every query hits all 1,000 shards in parallel; each shard returns its local top-K results (K=1000); the query orchestrator merges 1,000,000 candidates and re-ranks to return top-10. Shard assignment: document IDs are assigned sequentially or via consistent hashing; resharding when growing requires splitting existing shards (takes days for large shards). Alternative: hierarchical sharding (meta-shards containing sub-shards) to reduce fan-out, but Google likely uses flat sharding at massive scale. The merge step is CPU-intensive but manageable (1M candidates × sorting = microseconds on modern hardware).

### Q8: What are the most important ranking signals and why?

**Answer:** The most important signals fall into three categories. **Authority signals**: PageRank is the original authority signal — the link graph is hard to fake at scale and reflects the editorial judgment of millions of website owners. Domain authority (overall site quality) prevents low-quality sites from ranking well for any query just because one page is optimized. **Relevance signals**: BM25 (improved TF-IDF) measures how well the document's content matches the query, penalizing both too-rare and too-common terms, and normalizing for document length. Phrase matching (query terms appearing adjacent) is a strong signal of exact intent match. Anchor text from linking pages is extremely informative — it's crowd-sourced labeling. **Quality signals**: E-E-A-T (Experience, Expertise, Authoritativeness, Trust) — is the author demonstrably expert in this topic? Core Web Vitals measure user experience (load speed, visual stability, interactivity). **Contextual signals**: user location (for local queries), language, query freshness intent. Modern Google heavily weights ML model scores from BERT and MUM, which synthesize hundreds of sub-signals rather than hard-coding individual weights.

### Q9: How would you design the data storage layer for Google Search?

**Answer:** The storage layer needs to handle fundamentally different access patterns for different types of data. **Raw crawl data (write-heavy during crawl, rarely read)**: Colossus (GFS v2) — large files, high throughput sequential writes, distributed across thousands of disks. Each crawled page stored as compressed HTML with metadata. **Crawl metadata (random reads and writes per URL)**: BigTable — key-value with column families, row key is URL hash. Stores last crawled time, crawl status, content hash for dedup, PageRank. **Inverted index (read-heavy, massive sequential reads per query)**: SSTable files on Colossus, loaded into memory on serving nodes. Index shards are essentially giant sorted files. Loaded into RAM for fastest access. **Forward index (doc_id → metadata for snippet generation)**: Document servers with in-memory cache of hot documents, backed by Colossus for cold storage. **Link graph (for PageRank computation)**: Spanner for ACID properties, used during offline PR computation. **Knowledge Graph**: Spanner (for strong consistency of entity data shown to users). The key insight: different data has different consistency, latency, and scale requirements, hence different storage systems.

### Q10: How would you ensure Google Search availability of 99.999% (5 nines)?

**Answer:** 99.999% allows only ~5 minutes of downtime per year. Achieving this requires: **No single points of failure** — every component replicated 3-5x, every service deployed across multiple racks, data centers, and geographic regions. **Regional independence** — each data center can serve all queries independently; losing one DC loses capacity but not availability. Anycast routing directs users to nearest healthy DC. **Graceful degradation** — if the Knowledge Graph is down, return blue links without the knowledge panel; if one index shard cluster is down, return results from other shards; if the ranker's ML model is slow, fall back to simpler ranking. **Circuit breakers** — if a downstream service (ads, images) is slow, timeout quickly and serve organic results without it. **Canary deployments** — code changes rolled out to 0.1% of traffic, then 1%, then 10% before full rollout, with automatic rollback on error spike detection. **Chaos engineering** — randomly kill production components to ensure redundancy works (Google does this). **Health monitoring** — thousands of synthetic query probes running globally 24/7; any degradation triggers alerts in seconds.

---

## Summary

Designing Google Search reveals the interplay between four hard problems:
1. **Data acquisition at scale** (crawling petabytes/day)
2. **Data structures for fast lookup** (inverted index, posting lists)
3. **Quality ranking in real-time** (200+ signals, ML models, < 200ms)
4. **Global infrastructure** (20+ DCs, 100,000 QPS, 99.999% uptime)

The key insight: **pre-computation is the foundation of fast serving**. PageRank, document quality scores, TF-IDF statistics — all computed offline so query time is fast. The serving layer's job is to look up pre-computed data, intersect posting lists, and merge-sort results — all operations that modern hardware can do in microseconds to milliseconds.

The evolution of Google Search also illustrates a broader principle: **start with simple algorithms (TF-IDF + PageRank), then layer complexity as you understand failure modes** (Penguin for spam, BERT for semantics, MUM for multimodal queries). Each major algorithm update addressed a specific way the previous ranking was being exploited or was failing users.
