# Chapter 33: Full-Text Search Systems

> **Target audience:** Senior engineers preparing for staff/principal-level interviews  
> **Prerequisites:** Basic understanding of databases, distributed systems, inverted index concept  
> **Estimated reading time:** 45–60 minutes

---

## 1. Plain English First: What Problem Are We Solving?

Imagine you run a library with 10 million books. Someone walks in and asks: *"Find me every book that mentions 'distributed consensus' near 'leader election'."*

A database with a `LIKE` clause would have to open every single book, read every single page, and check every single sentence. That is the exact behavior of `SELECT * FROM books WHERE content LIKE '%distributed consensus%'`. At 10 million books this takes minutes. At 1 billion documents (think: Gmail, Slack, Amazon product catalog) it takes forever.

Full-text search systems solve this by doing the **work upfront** — they pre-process every document at index time and build a data structure that lets you answer "which documents contain word X?" in **microseconds**, not minutes.

The analogy: a library with no card catalog vs. one with a perfectly organized card catalog where every word in every book is cross-referenced. The card catalog is the **inverted index**.

---

## 2. Why LIKE Queries Don't Scale

### The Sequential Scan Problem

```sql
-- This seems innocent...
SELECT * FROM products WHERE description LIKE '%wireless headphones%';

-- But the database must:
-- 1. Load EVERY row into memory
-- 2. Scan EVERY byte of EVERY description column
-- 3. Return matching rows
```

**Performance characteristics:**
- Time complexity: O(N × M) where N = number of rows, M = avg document length
- No index can help a leading wildcard (`%word%`)
- At 100M rows with 500-byte descriptions: scanning 50GB of data per query
- Concurrent users multiply this problem linearly

### What LIKE Also Can't Do

| Capability | SQL LIKE | Full-Text Search |
|---|---|---|
| Relevance ranking | No | Yes (TF-IDF, BM25) |
| Stemming (run/running/ran) | No | Yes |
| Synonyms (car/automobile) | No | Yes (with config) |
| Fuzzy matching (typ0s) | No | Yes |
| Language analysis | No | Yes |
| Facets/aggregations | Slow | Fast |
| Sub-second at 1B docs | No | Yes |

---

## 3. The Inverted Index: The Data Structure That Makes Everything Work

### The Core Idea

An **inverted index** maps from **terms** to the **documents** that contain them. It "inverts" the document→words relationship into a words→documents relationship.

```
FORWARD INDEX (document-centric):
  doc_1 → ["apple", "is", "a", "fruit"]
  doc_2 → ["apple", "makes", "iphones"]
  doc_3 → ["fruit", "flies", "like", "bananas"]

INVERTED INDEX (term-centric):
  "apple"   → [doc_1, doc_2]
  "fruit"   → [doc_1, doc_3]
  "iphones" → [doc_2]
  "flies"   → [doc_3]
  "bananas" → [doc_3]
```

### Anatomy of an Inverted Index Entry

Each entry in a production inverted index stores far more than just document IDs:

```
Term: "elasticsearch"
  ├── Document Frequency: 4,230  (how many docs contain this term)
  └── Posting List:
        ├── doc_id: 1001
        │     ├── term_frequency: 3      (appears 3 times in doc)
        │     ├── positions: [12, 45, 89] (token positions within doc)
        │     └── offsets: [(54,67),(198,211),(401,414)] (byte offsets for highlighting)
        ├── doc_id: 1007
        │     ├── term_frequency: 1
        │     ├── positions: [4]
        │     └── offsets: [(15,28)]
        └── ...
```

### Why This Enables Fast Lookup

```
Query: "apple iphone"

Step 1: Look up "apple"   → [doc_1, doc_2]       O(1) hash lookup
Step 2: Look up "iphone"  → [doc_2, doc_5, doc_9] O(1) hash lookup
Step 3: Intersect lists   → [doc_2]               O(min(|A|, |B|))

Total: microseconds, regardless of corpus size
```

### Posting List Intersection — The Core Algorithm

```pseudocode
FUNCTION intersect_posting_lists(list_A, list_B):
  // Both lists are sorted by doc_id
  result = []
  i = 0, j = 0
  
  WHILE i < len(list_A) AND j < len(list_B):
    IF list_A[i].doc_id == list_B[j].doc_id:
      result.append(list_A[i].doc_id)
      i++, j++
    ELSE IF list_A[i].doc_id < list_B[j].doc_id:
      i++
    ELSE:
      j++
  
  RETURN result
  // Time: O(|A| + |B|) — linear, not quadratic
```

**Optimization:** Process shortest posting list first to minimize work (Galago, Lucene both do this).

---

## 4. Text Analysis Pipeline: From Raw Text to Index Terms

### The Full Pipeline

```
Raw Text: "The RUNNING foxes quickly jumped over 12 lazy dogs!"
             │
             ▼
    ┌─────────────────┐
    │  CHARACTER      │  Remove HTML tags, normalize unicode,
    │  FILTERING      │  handle special chars
    └────────┬────────┘
             │ "The RUNNING foxes quickly jumped over 12 lazy dogs!"
             ▼
    ┌─────────────────┐
    │  TOKENIZATION   │  Split on whitespace/punctuation
    └────────┬────────┘
             │ ["The","RUNNING","foxes","quickly","jumped","over","12","lazy","dogs"]
             ▼
    ┌─────────────────┐
    │  LOWERCASE      │  Normalize case
    └────────┬────────┘
             │ ["the","running","foxes","quickly","jumped","over","12","lazy","dogs"]
             ▼
    ┌─────────────────┐
    │  STOP WORD      │  Remove high-frequency, low-signal words
    │  REMOVAL        │
    └────────┬────────┘
             │ ["running","foxes","quickly","jumped","12","lazy","dogs"]
             ▼
    ┌─────────────────┐
    │  STEMMING /     │  Reduce words to root form
    │  LEMMATIZATION  │
    └────────┬────────┘
             │ ["run","fox","quick","jump","12","lazi","dog"]
             ▼
    ┌─────────────────┐
    │  SYNONYM        │  Optionally expand with synonyms
    │  EXPANSION      │
    └────────┬────────┘
             ▼
        INDEXED TERMS
```

### Tokenization

Splitting text into tokens is harder than it looks:

```
"U.S.A. citizens" → ["usa", "citizens"]  (NOT ["u", "s", "a", "citizens"])
"email@example.com" → ["email", "example.com"] or ["email@example.com"]?
"don't" → ["don't"] or ["do", "not"]?
"New York" → ["new", "york"] or ["new york"]? (bigram!)
"C++" → ["c++"] or ["c"]?
"$1,000.00" → ["$1,000.00"] or ["1000"]?
```

Lucene/Elasticsearch uses language-specific tokenizers. The `standard` tokenizer handles most European languages. The `icu_tokenizer` handles CJK (Chinese, Japanese, Korean) where words aren't space-separated.

### Stop Words

Stop words are extremely common words that add almost no discriminative power to search:

```
English stop words: the, a, an, is, are, was, were, be, been, being,
                    have, has, had, do, does, did, but, if, or, and,
                    in, on, at, to, for, of, with, by, from...
```

**The stop-word trade-off:**
- **Removing them:** Index is smaller, queries are faster. Problem: "to be or not to be" becomes empty after stop-word removal. "The Who" (band) becomes nothing.
- **Keeping them:** Index is larger, slower, but exact phrase queries work correctly.
- **Modern approach:** Keep stop words but weight them very low, or use `position_increment_gap` to handle phrase queries correctly.

### Stemming vs. Lemmatization

| Feature | Stemming | Lemmatization |
|---|---|---|
| Approach | Chop word endings (heuristic) | Use dictionary/grammar |
| Speed | Very fast | Slower |
| "running" | "run" | "run" |
| "better" | "better" | "good" |
| "studies" | "studi" | "study" |
| "cats" | "cat" | "cat" |
| Quality | Good enough | More accurate |
| Common impl. | Porter, Snowball | WordNet, spaCy |

```pseudocode
// Porter Stemmer (simplified Step 1a)
FUNCTION porter_step1a(word):
  IF word ends with "sses": RETURN word[:-2]     // "caresses" → "caress"
  IF word ends with "ies":  RETURN word[:-2]     // "ponies" → "poni"
  IF word ends with "ss":   RETURN word          // "caress" → "caress"
  IF word ends with "s":    RETURN word[:-1]     // "cats" → "cat"
  RETURN word
```

---

## 5. TF-IDF: Classic Relevance Scoring

### The Intuition

Two core ideas:

1. **Term Frequency (TF):** A document mentioning "elasticsearch" 10 times is probably more about elasticsearch than one mentioning it once.
2. **Inverse Document Frequency (IDF):** "elasticsearch" appearing in only 100 of 10 million documents is a very specific signal. "the" appearing in all 10 million documents tells us nothing.

### The Math

```
TF(t, d)  = (number of times term t appears in document d) / (total terms in d)

IDF(t, D) = log(N / df(t))
            where N = total number of documents
                  df(t) = number of documents containing term t

TF-IDF(t, d, D) = TF(t, d) × IDF(t, D)
```

### Worked Example

```
Corpus: 1,000,000 documents

Query: "machine learning"

Document A: 500 words, "machine" appears 5 times, "learning" appears 3 times
Document B: 200 words, "machine" appears 2 times, "learning" appears 1 time

"machine"  appears in 50,000 docs  → IDF = log(1M/50K)  = log(20)  ≈ 1.30
"learning" appears in 100,000 docs → IDF = log(1M/100K) = log(10)  ≈ 1.00

Score(A):
  TF("machine",  A) = 5/500  = 0.010
  TF("learning", A) = 3/500  = 0.006
  Score = (0.010 × 1.30) + (0.006 × 1.00) = 0.013 + 0.006 = 0.019

Score(B):
  TF("machine",  B) = 2/200  = 0.010
  TF("learning", B) = 1/200  = 0.005
  Score = (0.010 × 1.30) + (0.005 × 1.00) = 0.013 + 0.005 = 0.018

Document A ranks slightly higher.
```

### Limitations of TF-IDF

- **Length normalization is crude:** A 10,000-word document naturally has higher term frequency than a 100-word document, but isn't necessarily more relevant.
- **Term saturation problem:** Going from 1 mention to 2 mentions matters more than going from 50 to 51 mentions. TF-IDF treats them the same.
- **No concept of term proximity:** "machine" on page 1 and "learning" on page 50 vs. "machine learning" in the same sentence score identically.

---

## 6. BM25: The Modern Relevance Algorithm

BM25 (Best Match 25, from the Okapi BM25 probabilistic framework) directly addresses TF-IDF's limitations. It's the default scoring algorithm in Elasticsearch, Solr, and most modern search systems.

### The Formula

```
BM25(d, q) = Σ IDF(qi) × [TF(qi,d) × (k1 + 1)] / [TF(qi,d) + k1 × (1 - b + b × |d|/avgdl)]

Where:
  qi    = each query term
  |d|   = length of document d (in words)
  avgdl = average document length across corpus
  k1    = term frequency saturation parameter (typically 1.2 – 2.0)
  b     = length normalization parameter (typically 0.75)
```

### What the Parameters Control

```
k1 PARAMETER — term frequency saturation:
  
  k1 = 0.0:  TF has NO effect (pure IDF scoring)
  k1 = 1.2:  Moderate saturation (default, good for most)
  k1 = ∞:    No saturation (same as raw TF-IDF)

  TF contribution curves:
  
  Score |  k1=0.5          k1=1.2      k1=2.0
  ──────|─────────────────────────────────────
  High  |  ●●●●●●●●●●●     ●●●●●●●     ●●●●●
        |  (saturates fast)(balanced)  (slow)
  Low   |
        |──────────────────────────────────────
             1  5  10  50    TF count


b PARAMETER — document length normalization:
  
  b = 0.0:  No length normalization (long docs always score higher)
  b = 0.75: Typical default
  b = 1.0:  Full normalization (fully penalize long docs)
  
  Use b=0.0 for: legal documents (length = depth of coverage, a good signal)
  Use b=1.0 for: tweets (short by nature, length is not a quality signal)
```

### BM25 vs. TF-IDF Comparison

```
For term appearing 1 time in a 100-word doc vs. 50 times in a 1000-word doc:

TF-IDF:
  Score(1 in 100)  = (1/100)  × IDF = 0.01 × IDF
  Score(50 in 1000) = (50/1000) × IDF = 0.05 × IDF  [5x higher, possibly misleading]

BM25 (k1=1.2, b=0.75, avgdl=200):
  len_norm(100-word)  = 1 - 0.75 + 0.75×(100/200)  = 0.625
  len_norm(1000-word) = 1 - 0.75 + 0.75×(1000/200) = 4.0

  BM25(1 in 100)  = IDF × [1 × 2.2] / [1 + 1.2 × 0.625]  = IDF × 1.12
  BM25(50 in 1000) = IDF × [50 × 2.2] / [50 + 1.2 × 4.0] = IDF × 2.02

  Only 2x difference — much more reasonable. Term saturation at work.
```

### BM25 Pseudocode Implementation

```pseudocode
FUNCTION bm25_score(query_terms, document, corpus):
  k1 = 1.2
  b  = 0.75
  avgdl = corpus.average_document_length()
  N = corpus.total_documents()
  
  score = 0.0
  
  FOR EACH term IN query_terms:
    df = corpus.document_frequency(term)
    tf = document.term_frequency(term)
    dl = document.length()
    
    // IDF component (with smoothing to avoid log(0))
    idf = log((N - df + 0.5) / (df + 0.5) + 1)
    
    // TF normalization with length penalty
    tf_norm = tf * (k1 + 1) / (tf + k1 * (1 - b + b * dl / avgdl))
    
    score += idf * tf_norm
  
  RETURN score
```

---

## 7. Elasticsearch Architecture

### The Big Picture

```
                        ┌─────────────────────────────────────────┐
                        │            ELASTICSEARCH CLUSTER         │
                        │                                          │
  Client Request        │  ┌──────────┐  ┌──────────┐            │
  ──────────────►       │  │  NODE 1  │  │  NODE 2  │            │
                        │  │ (Master) │  │  (Data)  │            │
                        │  │          │  │          │            │
                        │  │ Shard P0 │  │ Shard P1 │            │
                        │  │ Shard R1 │  │ Shard R0 │            │
                        │  └──────────┘  └──────────┘            │
                        │                                          │
                        │  ┌──────────┐  ┌──────────┐            │
                        │  │  NODE 3  │  │  NODE 4  │            │
                        │  │  (Data)  │  │  (Coord) │            │
                        │  │          │  │          │            │
                        │  │ Shard P2 │  │ (routes  │            │
                        │  │ Shard R2 │  │ requests)│            │
                        │  └──────────┘  └──────────┘            │
                        │                                          │
                        │  Index "products": 3 shards, 1 replica  │
                        │  P0,P1,P2 = Primary shards              │
                        │  R0,R1,R2 = Replica shards              │
                        └─────────────────────────────────────────┘
```

### Node Types

| Node Type | Responsibilities | Memory | CPU |
|---|---|---|---|
| Master-eligible | Cluster state, shard allocation | Low | Low |
| Data | Store shards, execute queries | HIGH | HIGH |
| Ingest | Pre-process documents (pipelines) | Medium | High |
| Coordinating | Route requests, merge results | Medium | Medium |
| ML | Machine learning tasks | HIGH | HIGH |

**Production rule:** Never let Master nodes double as Data nodes. Cluster state management must not compete with query execution.

### Indices, Shards, and Replicas

```
INDEX "orders" configuration:
  number_of_shards:   5    ← Set at creation time, CANNOT change later
  number_of_replicas: 1    ← Can change at any time

Physical layout across a 3-node cluster:

  Node 1: [P0] [P2] [R1] [R3]
  Node 2: [P1] [P3] [R0] [R2]
  Node 3: [R4] [P4]

  P = Primary shard (writes go here first)
  R = Replica shard (copies of primaries)

  Rules enforced by Elasticsearch:
  - A primary and its replica CANNOT be on the same node
  - If a node fails, replicas on surviving nodes get promoted
```

### The Segment Architecture (Lucene Underneath)

Each Elasticsearch shard is a Lucene index. Each Lucene index consists of **segments** — immutable units of storage.

```
SHARD (Lucene Index)
  ├── Segment 1 (10,000 docs) — immutable, fully indexed
  ├── Segment 2 (8,000 docs)  — immutable, fully indexed
  ├── Segment 3 (5,000 docs)  — immutable, fully indexed
  ├── Segment 4 (500 docs)    — immutable, fully indexed
  └── In-memory buffer         — newly indexed docs (NOT yet searchable)
       └── Periodic refresh → new segment (default: every 1 second)

MERGE PROCESS (background):
  Segment 1 + Segment 2 → Merged Segment A (18,000 docs, smaller total size)
  Segment 3 + Segment 4 → Merged Segment B (5,500 docs)
  
  This reduces segment count, improving query performance.
  Merged segments also apply deletions (tombstone records removed).
```

### Write Path

```
Client → POST /orders/_doc
          │
          ▼
    Coordinating Node
    (or any node)
          │ Hash routing: shard = hash(doc_id) % num_shards
          ▼
    Primary Shard Node
          │
          ├─1. Write to Transaction Log (translog) — durable on disk
          │
          ├─2. Write to in-memory buffer
          │
          ├─3. Forward to replica shards (parallel)
          │
          ├─4. Replicas acknowledge
          │
          └─5. Return 200 OK to client

Background processes:
  Every 1s:  refresh() — flush buffer to new Lucene segment (now searchable)
  Every 30m: flush()   — fsync translog, create new translog
  As needed: merge()   — combine small segments into larger ones
```

### Read Path

```
Client → GET /orders/_search?q=product:laptop
          │
          ▼
    Coordinating Node
          │
          ├── Phase 1: SCATTER (Query Phase)
          │     ├── Send query to one copy of each shard (round-robin between primary/replica)
          │     ├── Each shard: execute query locally, return top-N doc IDs + scores
          │     └── Coordinating node: merge all results, re-rank, determine final top-N
          │
          └── Phase 2: GATHER (Fetch Phase)
                ├── Request full documents for only the final top-N doc IDs
                ├── Shards return full document _source
                └── Coordinating node: assemble final response
```

**Why two phases?** If you have 5 shards and want top-10 results, each shard must return its top-10 (50 total candidates). The coordinating node re-ranks these 50 and picks the true global top-10. Only then does it fetch the full source for those 10 documents. This minimizes data transferred over the network.

---

## 8. Index Creation and Mapping

### Creating an Index with Explicit Mapping

```json
PUT /products
{
  "settings": {
    "number_of_shards": 5,
    "number_of_replicas": 1,
    "analysis": {
      "analyzer": {
        "product_analyzer": {
          "type": "custom",
          "tokenizer": "standard",
          "filter": ["lowercase", "stop", "snowball", "synonym_filter"]
        },
        "autocomplete_analyzer": {
          "type": "custom",
          "tokenizer": "edge_ngram_tokenizer",
          "filter": ["lowercase"]
        }
      },
      "tokenizer": {
        "edge_ngram_tokenizer": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 15,
          "token_chars": ["letter", "digit"]
        }
      },
      "filter": {
        "synonym_filter": {
          "type": "synonym",
          "synonyms": ["laptop, notebook", "tv, television, tele"]
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "product_id": { "type": "keyword" },
      "name": {
        "type": "text",
        "analyzer": "product_analyzer",
        "fields": {
          "raw":          { "type": "keyword" },
          "autocomplete": { "type": "text", "analyzer": "autocomplete_analyzer" }
        }
      },
      "description": { "type": "text", "analyzer": "product_analyzer" },
      "price":       { "type": "float" },
      "category":    { "type": "keyword" },
      "brand":       { "type": "keyword" },
      "in_stock":    { "type": "boolean" },
      "rating":      { "type": "float" },
      "created_at":  { "type": "date" },
      "tags":        { "type": "keyword" }
    }
  }
}
```

### Field Type Decisions

```
text    → Full-text analyzed. Use for descriptions, product names, reviews.
          Tokenized, stemmed, stop-words removed. NOT for exact matching.
          NOT sortable, NOT aggregatable.

keyword → Exact match only. Use for IDs, categories, status codes, brands.
          NOT tokenized. Sortable. Aggregatable (for facets).
          "Apple iPhone" is ONE token, not two.

Multi-fields: Store the same value two ways simultaneously.
  name.text    → analyzed for search
  name.keyword → exact value for sorting/aggregation
  name.autocomplete → edge-ngram indexed for typeahead
```

---

## 9. Query Types Deep Dive

### match Query (Full-Text)

```json
{
  "query": {
    "match": {
      "name": {
        "query": "wireless bluetooth headphones",
        "operator": "or",
        "minimum_should_match": "75%",
        "fuzziness": "AUTO"
      }
    }
  }
}
```

`match` analyzes the query text with the same analyzer used for the field. `"wireless bluetooth headphones"` becomes three separate terms; OR means match any, AND means match all, minimum_should_match gives you control in between.

### term Query (Exact Match)

```json
{
  "query": {
    "term": {
      "category": "electronics"
    }
  }
}
```

No analysis performed. The value must match exactly as stored. Use for keyword fields, IDs, statuses. Never use `term` on a `text` field — you'll get no results because `text` fields store analyzed tokens.

### bool Query (Combining Queries)

```json
{
  "query": {
    "bool": {
      "must": [
        { "match": { "name": "laptop" } }
      ],
      "filter": [
        { "term":  { "in_stock": true } },
        { "range": { "price": { "gte": 500, "lte": 2000 } } },
        { "term":  { "category": "computers" } }
      ],
      "should": [
        { "match": { "brand": "apple" } },
        { "term":  { "tags": "bestseller" } }
      ],
      "must_not": [
        { "term": { "status": "discontinued" } }
      ],
      "minimum_should_match": 1
    }
  }
}
```

| Clause | Affects Score | Cached | Use For |
|---|---|---|---|
| `must` | Yes | No | Required, score contribution |
| `filter` | No | Yes | Required, no scoring (faster!) |
| `should` | Yes | No | Optional, boost if match |
| `must_not` | No | Yes | Exclude, no scoring |

**Critical insight:** `filter` clauses are cached at the bitset level. `{ "term": { "in_stock": true } }` executes once and the result is cached as a bitfield. Subsequent queries with the same filter skip the filter entirely. This is why filters should handle "hard constraints" (in stock, price range, category) and `must` should handle scoring ("finds laptop").

### fuzzy Query

```json
{
  "query": {
    "fuzzy": {
      "name": {
        "value": "iphon",
        "fuzziness": "AUTO",
        "prefix_length": 2,
        "max_expansions": 50
      }
    }
  }
}
```

Fuzzy matching uses **Levenshtein edit distance**. `fuzziness: "AUTO"` means:
- Length 1-2: no fuzziness (exact match required)
- Length 3-5: up to 1 edit
- Length 6+: up to 2 edits

`prefix_length: 2` — first 2 characters must match exactly (huge performance optimization; limits candidate expansion).

---

## 10. Relevance Tuning — Boosting and Custom Scoring

### Field Boosting

```json
{
  "query": {
    "multi_match": {
      "query": "apple laptop",
      "fields": ["name^3", "brand^2", "description^1", "tags^1.5"],
      "type": "best_fields",
      "tie_breaker": 0.3
    }
  }
}
```

`name^3` means the `name` field's score contribution is multiplied by 3. A match in `name` counts 3x more than a match in `description`.

`type` options:
- `best_fields` — uses the single field with the highest score (+ tie_breaker contribution from others)
- `most_fields` — sums scores across all matching fields (good for same content across multiple analyzed versions)
- `cross_fields` — treats all fields as one big field (good for "first_name last_name" queries)

### Function Score — Custom Business Logic

```json
{
  "query": {
    "function_score": {
      "query": { "match": { "name": "laptop" } },
      "functions": [
        {
          "filter": { "term": { "tags": "sponsored" } },
          "weight": 2.0
        },
        {
          "field_value_factor": {
            "field":    "rating",
            "factor":   1.2,
            "modifier": "log1p",
            "missing":  1.0
          }
        },
        {
          "gauss": {
            "created_at": {
              "origin": "now",
              "scale":  "30d",
              "decay":  0.5
            }
          }
        }
      ],
      "score_mode": "multiply",
      "boost_mode": "multiply"
    }
  }
}
```

This combines:
1. BM25 text relevance score
2. 2x boost for sponsored products
3. Logarithmic boost from product rating
4. Decay function — documents older than 30 days get 50% of their score (freshness signal)

Final score = BM25_score × 2.0 (if sponsored) × log1p(rating × 1.2) × gauss_decay(age)

---

## 11. Faceting and Aggregations

Facets are the "Filter by Brand: Apple (234), Samsung (189), Sony (87)" sidebar you see on every e-commerce site. In Elasticsearch these are called **aggregations**.

### Architecture of Aggregations

```
Search Query + Aggregations execute simultaneously:

┌─────────────────────────────────────────┐
│  POST /products/_search                  │
│  {                                        │
│    "query": { "match": {"name":"laptop"} },│
│    "aggs": {                              │
│      "brands": {                          │
│        "terms": { "field": "brand" }     │
│      },                                   │
│      "price_ranges": {                    │
│        "range": {                         │
│          "field": "price",               │
│          "ranges": [                      │
│            { "to": 500 },               │
│            { "from": 500, "to": 1000 }, │
│            { "from": 1000 }             │
│          ]                                │
│        }                                  │
│      },                                   │
│      "avg_rating": {                      │
│        "avg": { "field": "rating" }      │
│      }                                    │
│    }                                      │
│  }                                        │
└─────────────────────────────────────────┘

Response:
  hits: [top 10 results]
  aggregations:
    brands:       {Apple: 234, Samsung: 189, Sony: 87, Dell: 65}
    price_ranges: {<$500: 45, $500-$1000: 189, >$1000: 342}
    avg_rating:   4.2
```

### Global vs. Filter Aggregations

The critical UX challenge: when user selects "Brand: Apple", do we still show counts for other brands? YES — because the user might change their mind. This requires **global aggregations**:

```json
{
  "query": {
    "bool": {
      "must":   { "match": { "name": "laptop" } },
      "filter": { "term": { "brand": "Apple" } }
    }
  },
  "aggs": {
    "all_brands": {
      "global": {},
      "aggs": {
        "filtered_to_query": {
          "filter": { "match": { "name": "laptop" } },
          "aggs": {
            "brands": { "terms": { "field": "brand" } }
          }
        }
      }
    }
  }
}
```

This returns: filtered results (Apple laptops) + counts for all brands (in the laptop universe). Two-pass aggregation, but correct UX.

---

## 12. Near-Real-Time Search: The Refresh Mechanism

### The Problem

Elasticsearch is built on Lucene. A Lucene segment, once written to disk, can be searched. But writing to disk (fsync) is expensive — 100ms+ for a commit.

If we only made documents searchable after fsyncing, we'd have multi-second write latency. For log ingestion or chat search, that's unacceptable.

### The Solution: OS Page Cache + Refresh

```
Write Path:

Client → Index request
          │
          ▼
    Translog (WAL) — fsync'd to disk immediately for durability
          │
          ▼
    In-memory indexing buffer
          │
          │  Every 1 second: refresh()
          ▼
    New Lucene segment written to OS page cache (NOT fsynced)
          │
          ▼
    Segment is SEARCHABLE (OS cache counts as readable)
          │
          │  Every 30 minutes (or translog threshold): flush()
          ▼
    fsync all segments to disk
    Truncate translog (data is now safely on disk)
```

**Key insight:** Linux's page cache allows reading a file even before it's been fsynced. Elasticsearch exploits this — a segment written to page cache is immediately searchable. The translog provides durability: if the node crashes before fsync, the translog replays.

### Tuning the Refresh Rate

```json
// Increase throughput during bulk indexing (trade NRT for write speed)
PUT /products/_settings
{
  "index.refresh_interval": "30s"
}

// Disable refresh for initial bulk load
PUT /products/_settings
{
  "index.refresh_interval": "-1"
}
// Then manually refresh when done:
POST /products/_refresh

// Re-enable after bulk load
PUT /products/_settings
{
  "index.refresh_interval": "1s"
}
```

---

## 13. Autocomplete / Typeahead

### Approach 1: Edge N-Grams (Index Time)

```
Input: "iphone"
Edge n-grams (min=2, max=10):
  "ip", "iph", "ipho", "iphon", "iphone"

Index these as tokens. Query "iph" → exact match on "iph" token → hit!

Advantages:
  - Fast query (just term lookup)
  - Works with all query types
  
Disadvantages:
  - Large index (stores many tokens per word)
  - Must know n-gram sizes at index time
```

### Approach 2: Completion Suggester (Elasticsearch Native)

```json
// Mapping
{
  "mappings": {
    "properties": {
      "suggest": {
        "type": "completion",
        "analyzer": "simple",
        "search_analyzer": "simple"
      }
    }
  }
}

// Indexing
{
  "suggest": {
    "input": ["iPhone", "iPhone 15", "iPhone 15 Pro"],
    "weight": 34
  }
}

// Querying
POST /products/_search
{
  "suggest": {
    "product_suggest": {
      "prefix": "ipho",
      "completion": {
        "field": "suggest",
        "size": 5,
        "fuzzy": { "fuzziness": 1 }
      }
    }
  }
}
```

The completion suggester uses an **FST (Finite State Transducer)** data structure stored in heap memory. FSTs provide prefix lookup in O(prefix_length) time and are extremely memory-efficient. Lucene's `SuggestField` implementation stores the entire FST in RAM at startup.

### Approach 3: Search-As-You-Type Field Type

```json
{
  "mappings": {
    "properties": {
      "name": {
        "type": "search_as_you_type",
        "max_shingle_size": 3
      }
    }
  }
}
```

This automatically creates sub-fields:
- `name` (standard match)
- `name._2gram` (bigrams)
- `name._3gram` (trigrams)
- `name._index_prefix` (edge n-grams for prefix)

Query automatically uses all of these with the `multi_match` cross_fields type.

### Trie-Based Autocomplete (Outside Elasticsearch)

For ultra-low latency typeahead (<5ms), many companies run a separate trie service:

```pseudocode
CLASS PrefixTrie:
  root = TrieNode()

  FUNCTION insert(phrase, popularity_score):
    node = root
    FOR char IN phrase.lower():
      IF char NOT IN node.children:
        node.children[char] = TrieNode()
      node = node.children[char]
      // Keep top-K suggestions at every node
      node.top_suggestions.insert(phrase, popularity_score)
      node.top_suggestions = node.top_suggestions.top(K=10)
    node.is_end = true

  FUNCTION autocomplete(prefix):
    node = root
    FOR char IN prefix.lower():
      IF char NOT IN node.children:
        RETURN []  // No completions
      node = node.children[char]
    RETURN node.top_suggestions  // O(prefix_length)
```

Pre-materialized top suggestions at each node mean suggestions are returned in O(prefix_length) time — no traversal needed.

---

## 14. Phonetic Search

For name matching in healthcare, HR, or CRM systems, users misspell names phonetically. "Shmidt" should match "Schmidt". "Jon" should match "John".

### Soundex Algorithm

```
Rules:
  1. Keep the first letter
  2. Encode remaining consonants:
     B, F, P, V         → 1
     C, G, J, K, Q, S, X, Z → 2
     D, T               → 3
     L                  → 4
     M, N               → 5
     R                  → 6
     A, E, I, O, U, H, W, Y → (removed/ignored)
  3. Remove consecutive duplicates
  4. Pad to 4 characters

Examples:
  "Robert"  → R163
  "Rupert"  → R163  ← SAME! They match.
  "Smith"   → S530
  "Smythe"  → S530  ← SAME!
  "Thompson"→ T512
  "Thomson" → T525  ← Different! (Soundex limitation)
```

### Metaphone / Double Metaphone

Metaphone (and its successor Double Metaphone) is more accurate than Soundex, producing phonetic keys based on English pronunciation rules:

```
"Smith"   → SM0  (Double Metaphone: SM0, XMT)
"Smyth"   → SM0  ← Match!
"Schmidt" → XMT  (Double Metaphone also returns SM0)  ← Match via alternate key!
"Knight"  → NT
"Night"   → NT   ← Match!
```

Double Metaphone generates TWO keys per name (primary + alternate) to handle multiple pronunciations. This makes name matching substantially more robust.

### Elasticsearch Phonetic Plugin

```json
PUT /people
{
  "settings": {
    "analysis": {
      "analyzer": {
        "phonetic_analyzer": {
          "tokenizer": "standard",
          "filter": ["lowercase", "dmetaphone"]
        }
      },
      "filter": {
        "dmetaphone": {
          "type": "phonetic",
          "encoder": "double_metaphone",
          "replace": false
        }
      }
    }
  },
  "mappings": {
    "properties": {
      "name": {
        "type": "text",
        "fields": {
          "phonetic": {
            "type": "text",
            "analyzer": "phonetic_analyzer"
          }
        }
      }
    }
  }
}
```

Query both fields and combine:
```json
{
  "query": {
    "bool": {
      "should": [
        { "match": { "name":          { "query": "Schmitt", "boost": 2 } } },
        { "match": { "name.phonetic": { "query": "Schmitt", "boost": 1 } } }
      ]
    }
  }
}
```

---

## 15. Scaling Elasticsearch

### Sharding Strategy

```
The number of shards is the MOST critical decision and CANNOT be changed.
(Data reindex required to change shard count.)

Shard sizing rules of thumb:
  - Target shard size: 10GB–50GB per shard
  - Max shard size: 50GB (beyond this, query performance degrades)
  - Target docs per shard: < 200M documents
  - Never allocate more shards than you have data nodes

Common mistake: over-sharding
  - 100M products, 5 shards = 20M docs/shard ← Good
  - 100M products, 100 shards = 1M docs/shard ← Wasteful
    (Small shards: overhead of coordinating many shards outweighs benefits)
    (Each shard = one JVM thread, file handles, heap usage)

Computing initial shard count:
  daily_data_GB = 50
  retention_days = 30
  total_data_GB  = 50 × 30 = 1,500 GB
  target_shard_GB = 40
  num_shards = ceil(1,500 / 40) = 38 → round up to 40
```

### Index Lifecycle Management (ILM)

For time-series data (logs, events, metrics), use ILM to automatically manage indices:

```
HOT PHASE (active writes + queries)
  - High-performance SSDs
  - Primary + 1 replica
  - Max shard size: 50GB or 30 days
  - Rollover when: size > 50GB OR age > 7d
          │
          │ Rollover triggered
          ▼
WARM PHASE (still queried, no writes)
  - Cheaper hardware (spinning disks OK)
  - Shrink to 1 shard (fewer resources)
  - Force merge (1 segment per shard — optimal for read-only)
  - Replicas: 1
          │
          │ After 30 days
          ▼
COLD PHASE (rarely queried)
  - Move to cheaper storage tier (S3 backed via Searchable Snapshots)
  - Reduce replicas to 0 (saves storage, slightly slower to query)
          │
          │ After 90 days
          ▼
DELETE PHASE
  - Index deleted
```

```json
PUT /_ilm/policy/logs_policy
{
  "policy": {
    "phases": {
      "hot": {
        "min_age": "0ms",
        "actions": {
          "rollover": { "max_size": "50gb", "max_age": "7d" },
          "set_priority": { "priority": 100 }
        }
      },
      "warm": {
        "min_age": "7d",
        "actions": {
          "shrink": { "number_of_shards": 1 },
          "forcemerge": { "max_num_segments": 1 },
          "set_priority": { "priority": 50 }
        }
      },
      "cold": {
        "min_age": "30d",
        "actions": { "freeze": {} }
      },
      "delete": {
        "min_age": "90d",
        "actions": { "delete": {} }
      }
    }
  }
}
```

### Cross-Cluster Search and Replication

```
MULTI-DATACENTER SETUP:

  US-EAST Cluster          EU-WEST Cluster
  ┌──────────────┐        ┌──────────────┐
  │  Primary     │◄──────►│  Replica     │
  │  Cluster     │  CCR   │  Cluster     │
  │  (writes)    │        │  (reads)     │
  └──────────────┘        └──────────────┘
          │                       │
          └──────────┬────────────┘
                     │ CCS (Cross-Cluster Search)
                     │ Single query, results merged
                     ▼
               Search Client

CCR = Cross-Cluster Replication (Elasticsearch 6.5+)
  - Unidirectional: leader → follower
  - ~1-5 second replication lag
  - Follower is read-only
  - Used for: geo-local reads, DR, analytics separation
```

---

## 16. Real-World Applications

### E-Commerce Search (Amazon/Shopify Scale)

Amazon's product search is one of the most complex search systems in the world. Key design decisions:

```
QUERY UNDERSTANDING LAYER:
  "iphone case for iphone 15 red"
    │
    ├── Entity extraction: product=["iphone case"], 
    │                      compatibility=["iphone 15"],
    │                      color=["red"]
    │
    ├── Category classification: Electronics > Phone Accessories
    │
    └── Intent: navigational vs. informational vs. transactional

RETRIEVAL LAYER (Elasticsearch + Custom ANN):
  ├── Keyword match (inverted index) — for exact product name matches
  ├── Semantic search (vector embeddings + ANN) — for conceptual matches
  └── Merged with Reciprocal Rank Fusion (RRF)

RANKING LAYER (ML Model — LambdaMART/BERT-based):
  Features:
    ├── BM25 relevance score
    ├── Product rating (4.7 stars)
    ├── Review count (10,000+ reviews)
    ├── Conversion rate (click → purchase)
    ├── Return rate (lower = better quality signal)
    ├── Shipping speed (Prime eligible)
    ├── Price competitiveness
    ├── Inventory availability
    └── Sponsored bid amount

PERSONALIZATION LAYER:
  ├── User purchase history
  ├── Browsing history
  ├── Demographic signals
  └── Collaborative filtering (users like you bought...)
```

### Logs Search: The ELK Stack

```
INGEST PIPELINE:

  Application Servers
        │ logs
        ▼
  Filebeat (lightweight log shipper, runs on each server)
        │ beats protocol
        ▼
  Logstash (parsing, enrichment, filtering)
        │ 
        ├── Grok patterns to parse unstructured logs
        │   "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} %{GREEDYDATA:message}"
        │
        ├── GeoIP enrichment (add country from IP)
        │
        └── User agent parsing
        │
        ▼
  Elasticsearch (storage + search)
        │
        ├── Daily indices: logs-2024.01.01, logs-2024.01.02...
        ├── ILM manages hot/warm/cold/delete
        └── Rollup jobs for long-term metrics
        │
        ▼
  Kibana (visualization + dashboards)
        ├── Log explorer (full-text search across all logs)
        ├── Dashboard (error rate, latency P99, etc.)
        └── Alerting (error rate > 1% → PagerDuty)
```

**Log-specific optimizations:**
- Disable `_source` for low-cardinality fields you'll never retrieve individually
- Use `doc_values` only for fields you aggregate on
- `@timestamp` is always the primary sort; optimize for time-range queries
- Use data streams (replaces manual index pattern management)

---

## 17. Limitations of Elasticsearch

### What Elasticsearch Is NOT Good At

| Limitation | Why | Workaround |
|---|---|---|
| ACID transactions | No multi-document transactions | Use primary RDBMS for transactional data |
| Complex JOINs | Denormalization required | Embed child docs, or use parent-child mapping |
| Strong consistency | Documents have 1-second NRT lag | Don't use ES as primary store for financial data |
| Frequent updates | Updates = delete + reindex | Minimize update-heavy workloads |
| Small cluster reliability | Split-brain possible | Minimum 3 master-eligible nodes |
| Schema changes | Can't change field types | Reindex to new index, use aliases to swap |
| Exact count over 10K | `hits.total.relation: "gte"` | Use `track_total_hits: true` (slower) |
| Complex aggregations | High memory, slow | Pre-aggregate if possible |
| Joins across indices | Not supported | Application-level joins |

### The Split-Brain Problem

```
5-node cluster, network partition:

  Group A: [Node1, Node2, Node3]   ← 3 nodes, quorum achieved
  Group B: [Node4, Node5]          ← 2 nodes, cannot achieve quorum

  With minimum_master_nodes = 3:
    Group A → elects master, continues operating ✓
    Group B → cannot elect master, stops accepting writes ✓

  WITHOUT minimum_master_nodes (or wrong value):
    Group A → elects Node2 as master
    Group B → elects Node5 as master
    TWO MASTERS → split brain → data corruption risk

  Elasticsearch 7.0+ uses Raft-based consensus (no manual configuration needed)
```

### Memory Pressure and GC Pauses

Elasticsearch is JVM-based. Large heaps (>30GB) can cause stop-the-world garbage collection pauses lasting seconds. During a GC pause, the node appears unresponsive; the master may remove it from the cluster.

```
Rules:
  - Never allocate more than 50% of RAM to JVM heap
  - Never allocate more than 30–32GB JVM heap (beyond this, compressed OOPs disabled)
  - Remaining RAM: used by OS for Lucene file system cache (equally important!)
  
  64GB RAM server:
    JVM heap: 31GB
    OS cache: 33GB (Lucene loves this)
    
  128GB RAM server:
    JVM heap: 31GB (NOT 64GB!)
    OS cache: 97GB (more is better for Lucene segments)
```

---

## 18. Pros, Cons, and Unsolved Problems

### Pros

- **Scalability:** Horizontal scaling to petabytes with automatic shard distribution
- **Near-real-time:** Documents searchable within 1 second of indexing
- **Rich query language:** Match, bool, fuzzy, spatial, vector — all in one system
- **Aggregations:** Count, sum, avg, cardinality, percentiles, histograms — built in
- **Ecosystem:** Kibana, Logstash, Beats, Machine Learning, Alerting
- **Schema flexibility:** Dynamic mapping for rapid prototyping
- **RESTful API:** Simple HTTP interface, client libraries for every language

### Cons

- **Operationally complex:** Sharding, JVM tuning, cluster sizing, ILM configuration
- **No transactions:** Cannot atomically update multiple documents
- **Eventual consistency:** NRT means recently indexed docs may be missed briefly
- **Resource hungry:** Both CPU (query execution) and RAM (heap + OS cache)
- **Write amplification:** Updates are reindex operations; high-update workloads suffer
- **Schema migration pain:** Changing field types requires full reindex
- **Cost:** Elastic license changes (2021) removed some features from open source

### Unsolved and Open Problems in the Field

1. **Neural vs. Lexical search balance:** Keyword search (BM25) still outperforms dense vector search on exact matches and rare terms. Hybrid approaches (RRF) help but aren't theoretically unified. The optimal combination is still an open research problem.

2. **Real-time vector search:** Approximate Nearest Neighbor (ANN) search doesn't support efficient updates. HNSW graphs require expensive re-linking when new vectors are inserted. True real-time semantic search at write-heavy workloads is unsolved.

3. **Index freshness vs. consistency trade-off:** The 1-second refresh window means search is always slightly behind writes. For financial or legal search, this is unacceptable. Synchronous indexing with acceptable latency is an open engineering challenge.

4. **Relevance evaluation at scale:** How do you measure whether your ranking is getting better? Human evaluation is expensive. Implicit feedback (clicks) is biased. A/B testing requires traffic. Offline metrics (NDCG, MRR) don't always predict online performance. This is the core unsolved problem of search evaluation.

5. **Cold start problem for personalization:** New users have no history, new products have no click data. How do you rank cold items fairly? Current approaches (content similarity, demographic proxies) are imperfect.

6. **Multilingual semantic equivalence:** "Heart attack" and "myocardial infarction" mean the same thing. Current approaches use synonym files (manual maintenance) or multilingual embeddings (expensive inference). Neither is fully satisfactory at scale.

7. **Explainability:** Why did document X rank above document Y? BM25 is explainable; BERT-based neural rankers are not. For high-stakes domains (medical, legal), explainability is regulatory requirement and still largely unsolved.

---

## 19. Vector Search and Semantic Search (Modern Frontier)

Traditional lexical search (BM25) finds exact word matches. Semantic search finds conceptually similar content even without shared vocabulary.

```
Query: "I need something to write with"
BM25 would find: documents containing "write", "writing", "wrote"
Semantic would find: "pen", "pencil", "marker", "stylus" — none of these words appear in the query!

HOW:
  1. Embed query into 768-dimension vector using BERT/sentence-transformers
  2. Index all documents as vectors
  3. Find nearest neighbors in vector space (cosine similarity)

ARCHITECTURE:
  ┌─────────────────────────────────────────────────────┐
  │                                                      │
  │  Query → Embedding Model → [0.23, -0.45, 0.67, ...]│
  │                                    │                 │
  │                                    ▼                 │
  │  HNSW Index (Hierarchical Navigable Small World)    │
  │  ├── Layer 3 (sparse long-range connections)         │
  │  ├── Layer 2                                         │
  │  ├── Layer 1                                         │
  │  └── Layer 0 (dense neighborhood connections)       │
  │       └── Approximate Nearest Neighbors found        │
  │                                                      │
  └─────────────────────────────────────────────────────┘
```

Elasticsearch supports `dense_vector` fields and `knn` queries natively since version 8.0. The challenge: vector search and BM25 produce incomparable scores — combining them requires normalization or Reciprocal Rank Fusion.

---

## 🤖 AGENT DISCUSSION

### Q1: Why can't we just add a regular B-tree index on a text column in PostgreSQL to speed up LIKE queries?

A B-tree index indexes the whole column value. For `LIKE 'wireless%'` (prefix), a B-tree CAN help — it can seek to the "wireless" prefix. But for `LIKE '%wireless%'` (contains), the index is useless because the B-tree has no way to jump to the middle of a string. The index entries are sorted by the full string value from the start. PostgreSQL does offer `pg_trgm` (trigram) indexes which break text into 3-character windows and CAN support substring searches — but at the cost of very large index size and no relevance scoring. Full-text search inverted indexes are fundamentally a different data structure designed specifically for this problem.

### Q2: Why does Elasticsearch use segments instead of updating the index in place?

Immutability is the key insight. An immutable data structure never needs locking. Multiple concurrent readers can access the same segment simultaneously with zero coordination overhead. Lucene can use memory-mapped files (mmap) for segment access, letting the OS handle caching efficiently. When you "update" a document, Elasticsearch marks the old document as deleted in a tombstone file and writes a new document to a new segment. The old space is reclaimed during segment merges. This trade-off (higher write amplification for better read concurrency) is exactly right for search workloads, which are typically read-heavy.

### Q3: How does Elasticsearch handle the deep pagination problem (getting page 10,000 of results)?

Deep pagination is expensive and fundamentally hard. For `from: 100000, size: 10`, Elasticsearch must retrieve the top 100,010 documents from every shard and merge them. For 5 shards, that's 500,050 documents processed just to show 10 results. Memory usage and latency grow linearly with the offset. Solutions: (1) `search_after` — cursor-based pagination using the last document's sort values; efficient but only supports sequential pagination, no jumping to page 500. (2) Point-in-time API — opens a consistent snapshot and combines with `search_after` for stable pagination even while index updates happen. (3) Scroll API — deprecated for user-facing pagination, but useful for bulk data export. For most e-commerce use cases, displaying more than 100 pages is bad UX; cap your pagination and use `search_after` for sequential navigation.

### Q4: Explain the difference between `filter` and `query` context in Elasticsearch and why it matters for performance.

Query context: the clause contributes to `_score`. Elasticsearch must calculate relevance for every matching document. Results are NOT cached. Filter context: the clause is binary — yes/no. Score is not computed. Results ARE cached as bitsets in the filter cache. The cache persists across requests, so `{ "term": { "in_stock": true } }` in a filter is computed once and reused for all subsequent queries that include it. This is the single most impactful performance optimization in Elasticsearch. Pattern: ALL hard constraints (status, category, price range) go in `filter`. Only the user's search text goes in `must` (query context). Switching a boolean flag from `must` to `filter` can reduce query latency by 50-80% in high-traffic scenarios.

### Q5: What happens during a rolling restart of an Elasticsearch cluster?

Rolling restart procedure: (1) Disable shard allocation: `PUT /_cluster/settings { "transient": { "cluster.routing.allocation.enable": "none" } }`. Without this, when you stop a node, Elasticsearch immediately starts moving its shards to other nodes — wasteful since you're bringing it right back. (2) Stop the node. (3) Upgrade/restart the node. (4) Wait for the node to rejoin: `GET /_cat/nodes`. (5) Re-enable allocation: `PUT /_cluster/settings { "transient": { "cluster.routing.allocation.enable": "all" } }`. (6) Wait for green health (all shards allocated). (7) Repeat for next node. During the restart window, the cluster is yellow (primary shards up, some replicas missing). Queries still work because primaries are available. The minimum 1 replica means no data loss if one node fails mid-rolling-restart.

### Q6: How do you handle index schema changes when you can't change field types after creation?

The standard pattern is: create new index with updated mapping → reindex data → atomically swap aliases. Step-by-step: (1) Create `products_v2` with the new mapping. (2) Start reindexing: `POST /_reindex { "source": {"index": "products_v1"}, "dest": {"index": "products_v2"} }`. For a large index this may take hours. (3) Meanwhile, new writes go to `products_v1` (or both). (4) Once reindex completes, do a "catch-up" reindex for documents added during the reindex. (5) Use an alias `products` pointing to the current live index. (6) Atomically swap: `POST /_aliases { "actions": [{"remove": {"index": "products_v1", "alias": "products"}}, {"add": {"index": "products_v2", "alias": "products"}}] }`. Zero downtime, atomic cutover. This is why you should ALWAYS use an alias, never the direct index name, in your application.

### Q7: How would you implement "did you mean" spell-check in Elasticsearch?

Elasticsearch provides the `phrase_suggester` for spell-check style suggestions. It uses a candidate term model: for each position in the query, it generates candidate corrections (within edit distance 1 or 2), then scores candidate phrases using a shingle-based language model trained on your corpus. This is important — "did you mean" suggestions should reflect actual content in YOUR index, not a generic English dictionary. The phrase suggester builds a 2-gram and 3-gram language model from your indexed text and scores candidate corrections based on how often those word combinations appear together. This means "elasticsearch" might be suggested because it appears frequently in your index, even though it's not a standard dictionary word.

### Q8: What is the N+1 problem in search and how do Elasticsearch parent-child relationships cause it?

In relational databases, the N+1 problem is making one query to get N records, then N additional queries to get related data. Elasticsearch's parent-child mapping (join field) has an analogous problem. When you query child documents, the response includes child data but you may need parent data for each. You either: embed parent data in each child document (denormalization — increases index size), or make application-level lookups for parent documents (N+1). Elasticsearch's `has_child` and `has_parent` queries allow filtering based on related documents, but they don't perform JOINs in the traditional sense — you can't get parent and child data in a single document result. The routing requirement for parent-child (parent and children must be on the same shard) also complicates sharding decisions. Best practice: denormalize aggressively. Embed all data needed for display into each document, even if it duplicates data.

### Q9: How does Elasticsearch ensure durability — what happens if a node loses power mid-write?

Elasticsearch uses a transaction log (translog) for durability. When a document is indexed: (1) Written to translog (fsynced to disk). (2) Written to in-memory Lucene buffer. (3) Acknowledged to client. If the node loses power after step 1 but before a Lucene flush: the node restarts, reads the translog, and replays all operations since the last flush. The translog is the write-ahead log (WAL). On a flush (every 30 minutes by default, or when translog exceeds a size threshold), Lucene commits its segments to disk and the translog is truncated (now redundant since data is in Lucene segments). `index.translog.durability` can be set to `request` (fsync on every write) for maximum durability or `async` (fsync on interval) for higher write throughput with slightly weaker durability guarantees.

### Q10: Explain how BM25's IDF component handles a term that appears in ALL documents.

If a term appears in every single document, `df(t) = N` and `IDF = log((N - N + 0.5) / (N + 0.5) + 1) = log(0.5/N + 1) ≈ log(1) = 0`. The term gets zero IDF weight — it contributes nothing to the score. This is mathematically elegant: if a term is everywhere, it discriminates between nothing. In practice, stop words like "the" appear in >99% of documents and have near-zero IDF. This is why stop-word removal and IDF are somewhat redundant — IDF naturally handles ubiquitous terms by giving them zero weight. However, removing stop words is still valuable for query processing speed (fewer terms to look up in the posting lists).

### Q11: What is the "curse of dimensionality" and how does it affect vector search in Elasticsearch?

As vector dimensions increase (sentence embedding models typically produce 768 or 1536 dimensions), all vectors become approximately equidistant from each other. This breaks the intuition that "nearest neighbor" is meaningfully different from "average neighbor." At 1536 dimensions, the difference in cosine similarity between the nearest and 100th nearest neighbor may be only 0.02. This means: (1) ANN indexes like HNSW become less effective at pruning — they must explore more of the graph to find true nearest neighbors. (2) Query latency increases. (3) The distinction between "very similar" and "somewhat similar" collapses. Solutions: dimensionality reduction (PCA, Matryoshka embeddings), binary quantization (reduce 768 float32 to 768 bits), or product quantization (compress vectors while preserving approximate distances).

### Q12: How would you design search for a multi-tenant SaaS application where each tenant's data must be isolated?

Three approaches: (1) **Index-per-tenant** — each tenant gets `products_tenant_123`. Strong isolation, easy deletion, custom mappings per tenant. Problem: too many indices at scale (1000 tenants = 1000 indices × 5 shards = 5000 shards; Elasticsearch struggles above ~10K shards per cluster). (2) **Shard-per-tenant** — custom routing puts each tenant's documents on the same shard. Queries can target a single shard, reducing scatter-gather overhead. Problem: uneven shard sizes if tenants have very different data volumes. (3) **Shared index with tenant_id filter** — all tenants share indices, every query gets a mandatory `filter: { term: { tenant_id: "123" } }`. Simplest operationally, but requires correct filter on every query (security risk if missed), and one tenant's heavy query load affects others. Hybrid: large tenants get dedicated indices, small tenants share a multi-tenant index. Use document-level security (Elastic Security) to enforce tenant isolation at the index level.

### Q13: What is Reciprocal Rank Fusion and why is it used to combine lexical and vector search results?

BM25 scores and vector similarity scores are on incompatible scales. BM25 scores vary widely based on term frequency, IDF, and document length. Cosine similarity is always between 0 and 1. You can't simply add them. One approach: normalize both to [0,1] and combine. Problem: normalization depends on knowing the min/max scores, which requires seeing all results first. RRF (Reciprocal Rank Fusion): score each document based on its rank position in each result list, not its raw score. `RRF_score = Σ 1/(k + rank_i)` where k=60 is a constant. Document ranked #1 in BM25 gets 1/(60+1) ≈ 0.016. Document ranked #5 in vector gets 1/(60+5) ≈ 0.015. These scores ARE comparable and can be summed. RRF is robust because it's rank-based, not score-based. Elasticsearch 8.8+ supports RRF natively via `{ "retriever": { "rrf": { ... } } }`.

### Q14: How do you handle language detection and multilingual search in a global application?

Multiple strategies: (1) **Language-specific indices** — `products_en`, `products_fr`, `products_de`. Each uses the correct language analyzer (French stemmer handles "manger/mange/mangera" differently than English). Query routing based on user's locale. Problem: cross-language queries, documents in multiple languages. (2) **Language-specific fields** — single index with `description.en`, `description.fr`, etc., each with the correct analyzer. Document stores content in all languages, queries target the appropriate field. (3) **Language detection at index time** — use `langdetect` or `lingua` library in an ingest pipeline to detect language and route to the right field. (4) **ICU analyzer** — handles Unicode normalization, locale-aware character folding, works across many languages without explicit configuration. Best practice: always specify the analyzer explicitly in mappings; relying on dynamic mapping to choose the right analyzer almost never works correctly for non-English text.

### Q15: What is the `track_scores` issue with constant score queries and how does it affect sorting?

By default, Elasticsearch doesn't calculate scores for `filter` context queries (binary yes/no). If you sort by `_score` but your query is entirely in filter context, all documents get `_score: 0` and sort order is undefined. Worse, Elasticsearch has an optimization called `"track_scores": false` for non-score sorts — when you sort by `price`, scores aren't calculated at all. This is a performance optimization but means you can't display a relevance score alongside a price-sorted list without explicitly setting `"track_scores": true`. The subtlety: a query that looks like it should produce scores won't, because the optimizer determines scores are unused given the sort criteria. If you need scores for display or secondary sort, explicitly set `"track_scores": true` at a small performance cost.

### Q16: Explain how Elasticsearch handles time zone complexity in date range queries for global applications.

Dates stored without time zone are assumed UTC. `range` queries default to UTC. This creates issues: "orders from today" means different things in Tokyo vs. New York. Solutions: (1) Always store dates as UTC milliseconds since epoch (`long` type) and convert in the application layer. (2) Store as `date` type with explicit timezone: `"2024-01-15T09:30:00+05:30"`. (3) Use the `time_zone` parameter in range queries: `{ "range": { "order_date": { "gte": "now/d", "lte": "now/d", "time_zone": "+05:30" } } }`. The `now/d` rounding happens in the specified timezone. Critical for ILM and date-math expressions: `now-1d/d` means "start of yesterday in UTC" unless time_zone is specified. Failure to handle this correctly results in midnight-boundary bugs that only appear once a day.

### Q17: What are the trade-offs between `nested` documents and `parent-child` documents in Elasticsearch?

Both solve the problem of indexing arrays of objects while preserving per-object field correlations. Example: a product with multiple reviews (each with author + rating). If stored as a flat array, a query for "5-star review by author John" might incorrectly match a product where John gave 2 stars and someone else gave 5 stars.

| Feature | nested | parent-child |
|---|---|---|
| Storage | Same document | Separate documents |
| Query performance | Fast (same shard, same segment) | Slower (join across docs) |
| Update cost | Must reindex entire parent | Update child independently |
| Memory | Lower (no join structure) | Slightly higher |
| Routing | Same shard as parent | Must use same shard (explicit routing) |
| Max per document | ~10K nested objects (then slow) | No hard limit on children |

Use `nested` when children are small, don't change often, and are logically part of the parent. Use `parent-child` when children update frequently or can have many thousands of children per parent.

### Q18: How does the "phantom read" problem manifest in Elasticsearch and how do you handle it?

A phantom read occurs when a search returns results that include documents in a state that never existed as a consistent snapshot. In Elasticsearch: (1) User queries for products in price range $100-$200. (2) While the query is executing across 5 shards, an indexing operation updates a product from $150 to $250 on shard 3. (3) The query result may include or exclude this product inconsistently. Elasticsearch is not serializable. Its consistency model is "read your own writes at the shard level, but not across the cluster." For use cases requiring consistent snapshots (reports, exports), use the Point-in-Time (PIT) API: `POST /products/_pit?keep_alive=5m`. A PIT opens a consistent view of the index state at that moment. Subsequent searches using the PIT token always see the data as it was when the PIT was created, regardless of ongoing changes.

### Q19: What is index warming and why was it important in older Elasticsearch versions?

In older Lucene/ES versions (pre-5.0), when a shard is first opened or a new segment created, the first query against it was slow because the OS file cache was cold — data had to be read from disk. Index warming meant pre-running queries against a new shard before it received traffic, so by the time real queries arrived, the data was already in OS cache. Modern Elasticsearch (5.0+) largely solved this with: (1) Eager loading of fielddata (now doc_values — always on disk, no warming needed). (2) `index.store.preload` setting — forces Lucene to preload certain file extensions into OS cache at shard startup. (3) Searchable Snapshots with eager cache warming. For time-sensitive workloads (new hot shard for current-hour logs), still consider pre-warming by running a representative query after index creation but before the alias is switched over.

### Q20: How would you debug why a specific document isn't returned by a query that should match it?

Elasticsearch provides the `_explain` API: `GET /products/_explain/doc_id { "query": { ... } }`. This returns a detailed tree of why the document did or did not match: whether each clause matched, the score calculation, which analyzer produced which tokens. Common issues revealed by `_explain`: (1) Analyzer mismatch — query term is analyzed differently than the indexed term. Use `GET /products/_analyze { "analyzer": "product_analyzer", "text": "your query" }` to see what tokens are generated. (2) Stop word removal — your search term is a stop word and was removed. (3) Term mismatch — `term` query used on a `text` field — no match because text field stores analyzed tokens. (4) Filter cache — the document exists but was written after the filter cache was populated (rare, usually a timing issue in tests). (5) Routing — document routed to a different shard than queried.

### Q21: How does Elasticsearch handle aggregation accuracy vs. memory trade-offs?

`terms` aggregation (getting top-N values) is approximate when run across multiple shards. Each shard returns its local top-N candidates. The coordinating node merges them. But a term that's #11 on one shard and #11 on another might be #3 globally — and it was never returned by either shard. The `shard_size` parameter controls accuracy: each shard returns `shard_size` candidates instead of just `size`. Default: `shard_size = size × 1.5 + 10`. Increasing `shard_size` increases accuracy at the cost of memory and network. For exact results (100% accuracy), use `execution_hint: "global_ordinals"` with the `collect_mode: "depth_first"` — but this loads all unique values into memory (impractical for high-cardinality fields like user_id). For cardinality (count of unique values), the `cardinality` aggregation uses HyperLogLog++ — an approximate algorithm with tunable precision (default 3% error) using constant memory regardless of cardinality.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Question 1: "Design a search system for an e-commerce platform with 100 million products."

**Answer:**

Start by clarifying requirements: What are the expected QPS? What's the latency SLA? Do we need real-time or near-real-time indexing? What languages do we support?

**Data model:** Index each product as a single document with denormalized data — embed category path, brand details, average rating, review count directly in the product document. Never rely on joins. The schema includes `name` (text + keyword + completion for autocomplete), `description` (text), `price` (float), `category_path` (keyword array), `brand` (keyword), `rating` (float), `review_count` (integer), `in_stock` (boolean), `image_urls` (keyword, not indexed for search), `vector_embedding` (dense_vector, 768 dims for semantic search).

**Cluster sizing:** At 100M products with ~2KB per document average, total data ≈ 200GB. With 1 replica: 400GB storage. Target 40GB per shard: 10 primary shards. 3-node minimum, recommended 5-6 data nodes for this scale. Keep 2 dedicated master-eligible nodes.

**Query design:** Use a `bool` query with: `filter` clauses for hard constraints (in_stock=true, price range, category), `must` for the full-text match component (BM25 scored), `should` for brand boost / bestseller boost. Layer a `function_score` for business signals (conversion rate, sponsored status, freshness).

**Relevance pipeline:** Query → query understanding (NLP entity extraction) → keyword retrieval (BM25) + vector retrieval (ANN on embedding) → merge with RRF → ML reranker (LightGBM or BERT-based, trained on click/purchase data) → personalization layer → return top results + aggregations (category facets, brand facets, price histogram).

**Scaling:** Separate read and write paths. Writes go through an ingest pipeline. Use index aliases for zero-downtime deployments. ILM isn't needed (products aren't time-series), but use force-merge on indices that don't change to reduce segment count and improve read performance.

---

### Question 2: "Explain why BM25 is better than TF-IDF and when BM25 might still be insufficient."

**Answer:**

BM25 improves on TF-IDF in three concrete ways. First, **term frequency saturation**: TF-IDF assumes that a term appearing 100 times is 100x more relevant than one appearance. BM25 uses a saturation curve — the benefit of each additional occurrence diminishes. Going from 1 to 2 occurrences matters far more than going from 50 to 51. The k1 parameter controls how fast the curve saturates. Second, **better length normalization**: TF-IDF's length normalization is crude. BM25 uses the b parameter to compare a document's length to the average document length in the corpus, giving a more accurate penalty. Short, focused documents that mention a term once can outrank long, diluted documents that mention it 10 times. Third, **better IDF formulation**: BM25 uses `log((N - df + 0.5) / (df + 0.5))` with Laplace smoothing, which handles edge cases better than TF-IDF's basic `log(N/df)`.

However, BM25 still has fundamental limitations. It's purely lexical — it has no understanding of meaning. "I need something to write with" will not match "pen" unless the word "write" appears in a document about pens. It has no concept of query intent — the same words in different order or context can have different meanings but get the same score. It has no semantic understanding of synonyms unless you explicitly configure them. It treats all query terms as independent (no phrase coherence). For these reasons, modern production systems combine BM25 with dense vector search and learning-to-rank models that incorporate click and purchase signals.

---

### Question 3: "How would you implement autocomplete that handles misspellings and is fast enough for keystroke-level latency?"

**Answer:**

Autocomplete must respond in under 100ms (ideally under 20ms) per keystroke. This rules out complex query-time computation. The solution is to do the heavy work at index time and serve the cheapest possible queries at search time.

**Architecture:** A two-tier approach. Tier 1: Fast prefix lookup using the Elasticsearch completion suggester (backed by an in-memory FST). Responds in 1-5ms. Handles the common case: user types "iph" and gets "iPhone 15 Pro", "iPhone 15", "iPhone 14". Tier 2: For cases where the FST returns no results (misspelling or rare prefix), fall back to fuzzy edge-ngram matching. This is slightly slower (10-30ms) but handles typos.

**Misspelling handling:** Two approaches can be combined. Edge-ngrams handle typos mid-word by breaking input into n-gram overlaps. Fuzzy matching (Levenshtein distance) finds near-matches. The key insight: prefix misspellings (first few characters wrong) are rare — users usually get the start of a word right. Interior/trailing misspellings are common. So: `prefix_length: 2` in fuzzy queries means "first 2 characters must match exactly." This is both a correctness hint (users probably typed the start right) and a massive performance optimization (limits candidate expansion dramatically).

**Ranking:** Autocomplete suggestions should be ranked by: (1) Popularity signal — how often has this suggestion been clicked historically? (2) Inventory / recency — in-stock items rank higher. (3) Personalization — user's own history. The completion suggester's `weight` field handles static popularity. Dynamic signals require a Redis sorted set (popular completions) updated by click events, queried alongside the ES suggestion.

**Personalization:** Cache the user's recent searches and boost exact matches. At Google/Amazon scale, personalized autocomplete uses a separate model. For most applications, a simple Redis `ZADD` per user with recent searches + merge with global popularity is sufficient.

---

### Question 4: "Elasticsearch's inverted index is fast for lookups but what about analytical queries like 'show me count of products per category'? How are aggregations implemented?"

**Answer:**

This is a great question because it reveals a fundamental architectural tension in Elasticsearch. The inverted index is perfect for "which documents contain term X?" but not for "for all matching documents, count by field Y."

For aggregations, Elasticsearch relies on **doc_values** — a separate column-oriented data structure stored on disk alongside the inverted index. When you define a `keyword` or `numeric` field, Elasticsearch also writes doc_values: for each document, the value of that field, stored in column-major order. This is essentially the transpose of the inverted index.

For a `terms` aggregation on `category`:
1. The query phase identifies matching documents (using inverted index) → result: a set of doc IDs
2. The aggregation phase iterates doc_values for the `category` field, but only for doc IDs in the match set
3. For each doc ID, reads the category value from the column store in O(1)
4. Maintains a hash map: category → count
5. Returns top-N categories by count

Doc_values are stored sorted by doc ID, making sequential iteration very cache-friendly (the data is read in the order the CPU prefetcher expects). This is why aggregations on keyword/numeric fields are fast — they're column scan operations, not per-document lookups.

**Text fields cannot be aggregated.** They don't have doc_values by default because the tokenized terms aren't meaningful for aggregation (counting by "the" makes no sense). If you need to aggregate on a text field's raw value, you must add a `.keyword` sub-field.

**Fielddata** (the heap-based alternative to doc_values for text fields) was deprecated precisely because it consumed huge amounts of JVM heap and caused GC pressure. Doc_values moved this data to disk and OS cache, dramatically improving memory stability.

---

### Question 5: "Walk me through what happens from the moment a user types a search query to the moment they see results. Include every system component."

**Answer:**

This is a full systems design question disguised as a search question. A thorough answer covers the entire stack.

**1. Client/Browser layer:** User types in a search box. The frontend debounces keystrokes (typically 150-300ms) to avoid sending a request for every keystroke. The first character triggers an autocomplete request; the full query submission triggers a search request.

**2. CDN/Load Balancer layer:** The HTTP request hits a CDN or global load balancer. For search requests specifically, CDN caching is tricky — the same query from different users might need personalization. Common approach: CDN caches non-personalized responses, personalization is applied by the application layer before returning to the specific user.

**3. API Gateway:** Authentication (verify JWT token), rate limiting (100 searches/minute per user), request validation, request logging. Routes to the search service.

**4. Search Service (application layer):** This is where query understanding happens. Parse query text. Detect language. Extract entities (brands, categories, price constraints from natural language). Expand synonyms. Detect if the query is navigational (user searching for a specific product page) vs. informational vs. transactional. Construct the Elasticsearch query from the processed intent. Add user context (filters from active facet selections, personalization signals from user session).

**5. Elasticsearch Coordinating Node:** Receives the query. Determines which shards to query (all shards for a full-index search, or specific shards if using custom routing). Scatter phase: sends query to one copy of each shard (round-robin between primary and replicas). Each shard executes query locally against its Lucene index — inverted index lookup, BM25 scoring, filter evaluation. Returns top-K doc IDs and scores. Coordinating node: merges and re-ranks results from all shards, identifies the final top-N doc IDs. Gather phase: fetches full `_source` for only the final top-N documents. Assembles aggregation results from all shards.

**6. Reranking layer (optional):** A separate ML service (LambdaMART, BERT-based) takes the top-N candidates from Elasticsearch and reranks them using features that are expensive to compute at query time in ES (personalization, real-time inventory signals, click model predictions).

**7. Response assembly:** Search service receives ranked results + aggregations from ES + reranker. Assembles the response: product cards (from results), facet sidebar (from aggregations), result count, spelling suggestions. Applies business rules (don't show out-of-stock items first regardless of relevance score).

**8. Client rendering:** Response arrives at browser. Rendering can be server-side (SSR) for first-load performance, client-side for subsequent navigations. Product images are loaded lazily from CDN.

**Total latency budget:** CDN routing ~5ms, API gateway ~2ms, query understanding ~10ms, Elasticsearch query ~20-50ms (at p99), reranking ~15ms, response assembly ~5ms = ~60-85ms p99, well within the 200ms threshold where humans perceive search as "instant."

---

### Question 6: "How would you handle search in a system where data changes frequently (high write throughput) while maintaining low search latency?"

**Answer:**

High write throughput and low search latency are in fundamental tension in Elasticsearch. The 1-second refresh cycle means documents aren't searchable for up to 1 second. Segment creation and merging happen in the background but consume I/O bandwidth that competes with queries.

**Write optimization strategies:** First, increase `refresh_interval` to 5-10 seconds if your use case tolerates NRT lag. This reduces the frequency of new segment creation, reducing merge pressure. Second, set `number_of_replicas: 0` during bulk indexing, then increase after. (Never in production unless you're building from scratch.) Third, increase `index.translog.flush_threshold_size` and `index.translog.sync_interval` for async translog — trade durability for write speed. Fourth, use the Bulk API — batch 100-1000 documents per request instead of one at a time. HTTP overhead and per-request processing are real bottlenecks. Fifth, use `pipeline` at the Elasticsearch level for document enrichment rather than doing it in the application layer before each write.

**Architectural separation:** For very high write throughput, separate write and read paths. Writers → Kafka → Elasticsearch ingest nodes → data nodes. Readers → Elasticsearch coordinating nodes → data nodes. This prevents write storms from degrading search latency. The ingest pipeline (Logstash or ingest nodes) can buffer and batch writes, smoothing out write spikes.

**Routing for hot data:** If your search is primarily on recent data (logs, events, news), use time-based indices. Today's data is in `events-2024-01-15`. The hot shard tier serves reads on current data; writes never touch older cold shards. This completely isolates read and write pressure.

**If writes are faster than Elasticsearch can handle:** Buffer in Kafka. Elasticsearch consumers read from Kafka and batch-write. If ES is slow, Kafka provides back-pressure. Consumer lag is monitored; during ES slowdowns, recent data search may miss latest events, but the system doesn't fail.

---

### Question 7: "What is the difference between horizontal and vertical scaling for Elasticsearch, and what are the limits of each?"

**Answer:**

**Vertical scaling** (bigger nodes): Add more RAM to cache more Lucene segments in OS memory. Add faster SSDs to reduce I/O latency. More CPU cores to parallelize query execution. Vertical scaling is effective for Elasticsearch up to a point — more OS cache means fewer disk reads for hot data, which dramatically improves query latency. The JVM heap limit (~31GB effectively) creates a vertical scaling ceiling; above this, you're still constrained even with 256GB of RAM. Vertical scaling also creates single points of failure unless combined with replicas.

**Horizontal scaling** (more nodes): Add nodes to hold more shards. Increases total storage capacity, total OS cache, and total query parallelism. More nodes also increases fault tolerance — the cluster survives more node failures. However, horizontal scaling has its own limits. Cluster state management (master nodes) becomes more complex with more nodes. More shards mean more overhead per query (scatter phase hits more shards; shard management is more complex). At ~1000 nodes with ~10 shards each = 10,000 shards — Elasticsearch starts showing cluster management strain.

**The shard-count ceiling:** Each shard is a Lucene index with file handles, JVM thread overhead, and memory overhead (even empty shards consume ~10MB of heap for data structures). A cluster with 10,000 shards will have significant overhead even if most shards are small. The recommendation is to aim for shards that are 10-50GB in size — not too small (wasteful), not too large (slow recovery, slow queries).

**Network latency as a horizontal scaling limit:** The scatter-gather pattern means every query hits every shard. With 50 data nodes, a query touches all 50 nodes. At p99 latencies, you're waiting for the slowest node. More nodes = more chances for one node to be slow (GC pause, I/O spike, network blip). This is why coordinating nodes often set a `cancel_after_time_interval` — cancel shard requests that take too long and return partial results.

**Best practice:** Scale up (vertical) to your comfort level with your budget, then scale out (horizontal) when you genuinely need more storage or have proven that memory/CPU are the bottleneck, not query design.

---

### Question 8: "How does Elasticsearch handle the CAP theorem? Is it CP or AP?"

**Answer:**

This is a nuanced question. Elasticsearch is primarily a **CP** system for cluster state operations (it won't accept writes if it can't form a quorum of master-eligible nodes), but it behaves more like an **AP** system for read operations (reads can return from replicas that might be slightly stale).

**Cluster state decisions are CP:** Master election requires a quorum (`(master_eligible_nodes / 2) + 1` votes). If a network partition creates a minority group of master-eligible nodes, that group cannot elect a master and will stop accepting writes. This is the correct behavior — it prevents split-brain where two masters diverge the cluster state. In this sense, Elasticsearch chooses consistency over availability for the cluster-management plane.

**Data operations have nuance:** Writes go to the primary shard first, then replicate to replicas. With `wait_for_active_shards: 1` (the default), a write succeeds after the primary acknowledges it — before replicas confirm. This is AP behavior: you might lose a recently acknowledged write if the primary fails before replication completes. With `wait_for_active_shards: all`, a write requires all replicas to confirm — more CP, but slower and fails if any replica is unavailable.

**Reads are AP:** Elasticsearch reads can be served from any shard copy (primary or replica). A replica might be slightly behind the primary (replication lag). A just-indexed document might not be visible for up to 1 second (refresh cycle). Elasticsearch explicitly trades strong read consistency for availability and performance.

**The practical answer for interviews:** Elasticsearch is "eventually consistent" with tunable consistency knobs. For most search use cases, eventual consistency is perfectly acceptable — users don't notice if a just-added product doesn't appear for 1 second. For use cases requiring read-your-own-writes consistency, use `refresh=true` parameter on writes (forces a refresh before acknowledging the write) and route reads to the primary shard with `preference=_primary`.

---

### Question 9: "How would you implement search across multiple languages for a global platform?"

**Answer:**

Multilingual search is genuinely hard because each language has different grammar, morphology, and writing systems. There is no one-size-fits-all solution.

**Approach 1 — Language-specific analyzers per field:** Store the product name in all supported languages: `name_en`, `name_fr`, `name_de`, `name_ja`. Each field uses its language-specific analyzer (English snowball stemmer, French elision handling, German compound word splitting, Japanese kuromoji tokenizer). At query time, detect the user's locale and query the appropriate field. This is the most accurate approach but requires translated content for every product.

**Approach 2 — Language detection at index time:** A single `name` field with `dynamic_language_detection` in the ingest pipeline. The pipeline uses langdetect to identify the language, then routes the content to a language-specific sub-field. Indexing becomes: detect language → write to `name.{detected_language}`. Query uses the user's locale to target the right sub-field. Fallback: if user locale is `fr` but no French translation exists, fall back to `name.en`.

**Unicode considerations:** Always normalize to NFC (canonical decomposition, canonical composition) before indexing. `ñ` in NFD is two code points (n + combining tilde); in NFC it's one. Without normalization, `ñ` typed by a French keyboard might not match `ñ` typed by a Spanish keyboard. The ICU analysis plugin handles this correctly; the standard tokenizer on older ES versions does not.

**CJK challenges:** Chinese and Japanese have no spaces between words. "东京都" could be "東京" (Tokyo) + "都" (metropolis) or "東" (east) + "京都" (Kyoto). The kuromoji tokenizer for Japanese uses a dictionary to correctly segment words. Chinese uses similar approaches (IK Analyzer, Smart Chinese). These tokenizers must be installed as plugins.

**Right-to-left languages:** Arabic and Hebrew search. The Arabic analyzer handles alef normalization (4 different alef characters that are semantically equivalent) and light stemming. The direction itself is handled by the client (CSS direction: rtl), not the search engine.

**Cross-language semantic search:** The ultimate solution — multilingual embedding models (mBERT, multilingual-E5, LaBSE) produce vectors that place semantically equivalent content from different languages close together in vector space. A query in English can find products described only in French. This is still bleeding-edge for production but is the direction the field is moving.

---

### Question 10: "You're running Elasticsearch in production and search latency has suddenly spiked from 20ms to 500ms. Walk me through your debugging process."

**Answer:**

This is an incident response question. Structured approach:

**Step 1 — Establish the scope.** Is this all queries or specific query types? All indices or one? All nodes or specific ones? Time-correlated with a deployment? Check `GET /_cat/nodes?v` — are all nodes green? Check `GET /_cluster/health` — is cluster health yellow or red? Yellow means missing replicas (some queries hitting only primaries, or some queries partially failing). Red means missing primaries — data unavailable.

**Step 2 — Check for obvious causes.** `GET /_nodes/stats` — look at JVM heap usage. If heap > 75%, GC pressure is causing stop-the-world pauses. JVM GC pauses can add hundreds of milliseconds to query latency. Check `gc.old.collection_count` and `gc.old.collection_time` for Old Gen GC activity. Check `GET /_nodes/hot_threads` — this shows what the JVM is actually doing. A thread stuck in GC or in a specific query type will be visible here.

**Step 3 — Check indexing vs. query load.** `GET /_cat/indices?v` — check `indexing.index_current`. High concurrent indexing on the same data nodes serving queries is a common cause of latency spikes. Solution: force merge on older indices, consider dedicated ingest nodes, or move heavy write workloads to off-peak hours.

**Step 4 — Check for slow queries.** Enable the slow query log: `PUT /my_index/_settings { "index.search.slowlog.threshold.query.warn": "200ms" }`. Check the slow log for which specific queries are slow. A query with a leading wildcard (`{ "wildcard": { "name": "*phone" } }`) causes a full segment scan and can be extremely slow. A `script_score` with a complex script can also cause slowdowns.

**Step 5 — Check shard distribution.** `GET /_cat/shards?v` — are shards evenly distributed? If 80% of shards landed on 2 of 5 nodes due to a configuration error, those 2 nodes are under-resourced. Also check for "unassigned" shards — these indicate disk watermark breaches or allocation rules preventing placement.

**Step 6 — Check OS metrics.** CPU saturation? `iowait` high (disk I/O bottleneck)? Network saturation? For Elasticsearch, high iowait usually means Lucene is reading from disk because OS cache was evicted — check total memory used vs. available.

**Step 7 — Mitigation while debugging.** If a specific index is causing problems, route queries away from it. If specific nodes are degraded, exclude them from query routing: `PUT /_cluster/settings { "transient": { "cluster.routing.allocation.exclude._ip": "10.0.0.5" } }`. This moves shards off the problematic node while you investigate.

**Step 8 — Root cause and fix.** Most production Elasticsearch latency spikes fall into: (1) JVM GC pressure → reduce heap, tune GC settings, reduce fielddata usage. (2) Hot shard (one shard doing disproportionate work) → review routing key, consider index splitting. (3) Bad query pattern (wildcard, deep pagination, high `from`) → query audit, API gateway rate limits on expensive query patterns. (4) Insufficient OS cache → add RAM or reduce data on the node. (5) Background merge storm → `index.merge.scheduler.max_thread_count: 1` to limit merge threads competing with queries.

---

*End of Chapter 33*

---

**References and Further Reading:**
- Elasticsearch Official Documentation: https://www.elastic.co/guide/
- "Introduction to Information Retrieval" — Manning, Raghavan, Schütze (free online)
- "Relevant Search" — Turnbull & Berryman (Manning Publications)
- Okapi BM25 original paper — Robertson & Walker, 1994
- Lucene in Action — McCandless, Hatcher, Gospodnetic
- TREC (Text REtrieval Conference) papers — annual benchmark of search algorithms
