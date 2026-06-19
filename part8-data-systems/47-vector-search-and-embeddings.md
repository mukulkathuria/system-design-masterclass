# Chapter 47: Vector Search and Embeddings

> **Series:** System Design Masterclass — Part 8: Data Systems
> **Audience:** Mid-to-senior engineers preparing for system design interviews or building ML-powered systems
> **Prerequisites:** Basic understanding of databases, REST APIs, and machine learning concepts

---

## Table of Contents

1. [What Is a Vector / Embedding?](#1-what-is-a-vector--embedding)
2. [How Models Create Embeddings](#2-how-models-create-embeddings)
3. [Why Keyword Search Fails Semantic Problems](#3-why-keyword-search-fails-semantic-problems)
4. [Approximate Nearest Neighbor (ANN)](#4-approximate-nearest-neighbor-ann)
5. [FAISS: Three Core Algorithms](#5-faiss-three-core-algorithms)
6. [Vector Database Landscape](#6-vector-database-landscape)
7. [How Vector DBs Work Internally](#7-how-vector-dbs-work-internally)
8. [RAG: Retrieval-Augmented Generation](#8-rag-retrieval-augmented-generation)
9. [Chunking Strategies](#9-chunking-strategies)
10. [Re-Ranking with Cross-Encoders](#10-re-ranking-with-cross-encoders)
11. [Real-World Case Studies](#11-real-world-case-studies)
12. [Embedding Drift: The Hidden Operational Challenge](#12-embedding-drift-the-hidden-operational-challenge)
13. [Agent Discussion](#-agent-discussion)
14. [Top 10 Interview Questions](#-top-10-interview-questions)

---

## 1. What Is a Vector / Embedding?

### The "Coordinates in Meaning Space" Analogy

Imagine you have a map of the world. Every city sits at a precise GPS coordinate — latitude and longitude. New York is at (40.71, -74.00). London is at (51.51, -0.13). The closer two coordinates are, the geographically closer the cities are.

Now replace "geography" with "meaning."

An **embedding** is a list of floating-point numbers — a coordinate in a high-dimensional space — where the position encodes *meaning* rather than physical location. Instead of 2 dimensions (lat, lon), embeddings typically live in 384, 768, or 1536 dimensions.

```
"king"   -> [0.82, -0.14,  0.61, ..., 0.03]   // 768 numbers
"queen"  -> [0.79, -0.11,  0.58, ..., 0.01]   // very close to "king"
"apple"  -> [-0.43, 0.88, -0.22, ..., 0.77]   // far away in meaning space
```

The magic property: **words/sentences/images with similar meanings end up geometrically close to each other.**

The famous demo from Word2Vec:

```
vector("king") - vector("man") + vector("woman") ≈ vector("queen")
```

This is not a coincidence. The model learned that "king" and "queen" differ along a "gender axis," so subtracting maleness and adding femaleness navigates you to the queen region of the space.

### What Can Be Embedded?

| Data Type       | Example                                   | Dimension Range |
|-----------------|-------------------------------------------|-----------------|
| Words           | "hospital", "physician"                   | 50 – 300        |
| Sentences       | "Book me a flight to Paris"               | 384 – 1024      |
| Documents       | A 10-page PDF                             | 768 – 1536      |
| Images          | A photo of a cat                          | 512 – 2048      |
| Audio clips     | 30 seconds of a song                      | 128 – 512       |
| User behavior   | "user clicked items A, B, C"              | 64 – 256        |
| Code            | A Python function                         | 768 – 1536      |

The embedding model is the component that does the translation from raw data to a vector.

---

## 2. How Models Create Embeddings

### Word2Vec (2013) — The Pioneer

Word2Vec trains a shallow neural network to predict context. Given the sentence "The doctor treated the patient," it trains the network to predict that "treated" appears near "doctor" and "patient." The hidden layer weights *become* the embeddings.

```
Training objective (Skip-Gram):
Given "doctor" -> predict context words: "treated", "hospital", "patient"

After training:
"doctor" and "physician" appear in similar contexts
-> their vectors end up close together in space
```

Limitation: Word2Vec produces one vector per word regardless of context. "Bank" (financial) and "bank" (river) get the same vector. This is called **polysemy blindness**.

### BERT (2018) — Context-Aware Embeddings

BERT (Bidirectional Encoder Representations from Transformers) reads the entire sentence simultaneously in both directions. It produces different embeddings for the same word depending on context.

```
"I went to the bank to deposit money."
        "bank" -> [0.12, -0.88, 0.43, ...]  (financial institution)

"She sat on the bank of the river."
        "bank" -> [0.67,  0.23, -0.15, ...]  (river bank)
```

BERT uses the [CLS] token embedding (the first token) as the sentence-level representation, or pools all token embeddings together.

### GPT-Style Models — Causal Embeddings

GPT models process text left-to-right (causal/autoregressive). Their embeddings are excellent for generation but less optimal for retrieval since they do not see future context during training. However, models like `text-embedding-ada-002` (OpenAI) are specifically fine-tuned on retrieval tasks and produce high-quality embeddings.

### Sentence Transformers (SBERT)

Standard BERT embeddings were not great for sentence similarity because the [CLS] token is not well-calibrated for this task. Sentence-BERT fine-tunes BERT with a siamese network architecture specifically for producing embeddings where cosine similarity reflects semantic similarity.

```
Siamese training:
Sentence A -> BERT -> vector_A
Sentence B -> BERT -> vector_B
Train so that cosine_similarity(vector_A, vector_B) = human_similarity_score
```

This is now the dominant architecture for embedding models used in vector search.

---

## 3. Why Keyword Search Fails Semantic Problems

### The Vocabulary Mismatch Problem

Traditional search (TF-IDF, BM25) works by matching *exact words* or close variants. It counts how often a term appears in a document vs. the whole corpus.

Consider this query:
```
User types: "heart doctor"
Document says: "cardiologist consultation available"
```

BM25 score = 0. Zero overlap. The document is invisible to the search engine even though it is exactly what the user wants.

Other vocabulary mismatch examples:

| Query               | Matching Document (Missed)                  |
|---------------------|---------------------------------------------|
| "buy a car"         | "purchase an automobile"                    |
| "fix stomach ache"  | "treat gastrointestinal discomfort"         |
| "cheap flights"     | "affordable airfare deals"                  |
| "lawyer advice"     | "attorney consultation"                     |

### Why Semantic Search Solves This

```
Vector similarity:
embed("heart doctor")     -> [0.23, 0.87, -0.12, ...]
embed("cardiologist")     -> [0.21, 0.85, -0.14, ...]   <- very close!

cosine_similarity = 0.97  <- nearly identical meaning
```

The model learned during training that "heart doctor" and "cardiologist" appear in the same contexts. Their vectors land close together in meaning space. No exact word overlap required.

### When to Use Each

| Scenario                               | Best Approach       |
|----------------------------------------|---------------------|
| Searching for exact product SKU        | Keyword (BM25)      |
| Legal doc search for specific statute  | Keyword (BM25)      |
| Customer support FAQ retrieval         | Semantic (vectors)  |
| Code search by description             | Semantic (vectors)  |
| Product search with synonyms           | Hybrid              |
| Medical record retrieval               | Hybrid              |

---

## 4. Approximate Nearest Neighbor (ANN)

### Why Exact Search Is Too Slow

Nearest neighbor search sounds simple: given a query vector, find the vector in my database that is most similar.

Brute force approach: compute the distance from the query vector to every stored vector.

```
1 million documents x 768 dimensions x 4 bytes = ~3 GB to scan
At 1ns per float multiply: 1M x 768 = 768M operations per query
At 1 GHz effective throughput: ~0.77 seconds per query
```

That is completely unacceptable for real-time search. At 100M documents, you are looking at 77 seconds. It scales linearly — O(N x D) — with both number of documents and dimensionality.

### The ANN Tradeoff

Approximate Nearest Neighbor (ANN) algorithms trade a small amount of accuracy for massive speed gains.

```
Exact search:  100% recall,    O(N x D) time  -- too slow
ANN search:    95-99% recall,  O(log N) time  -- production-ready
```

The "approximation" means you might occasionally miss the absolute closest vector, but you will find something nearly as good — and usually the near-miss is indistinguishable in quality for the end user.

### Distance Metrics

ANN algorithms work with a distance or similarity function:

```
Cosine Similarity (most common for text):
cos(theta) = (A . B) / (|A| x |B|)
Range: -1 to 1, higher = more similar

Euclidean Distance (L2, common for images):
d = sqrt(sum((a_i - b_i)^2))
Range: 0 to infinity, lower = more similar

Dot Product (used in dense retrieval):
A . B = sum(a_i x b_i)
Range: -inf to +inf, higher = more similar (when vectors are normalized, same as cosine)
```

---

## 5. FAISS: Three Core Algorithms

FAISS (Facebook AI Similarity Search) is the dominant open-source library for ANN search. It provides three main index types, each with different tradeoffs.

### 5.1 IVF — Inverted File Index (Cluster-Based)

**Intuition:** Divide the meaning space into clusters. When searching, only look inside the most relevant clusters.

```
Phase 1 -- Training (offline):
  1. Run k-means on your embeddings to create C clusters (e.g., C=1000)
  2. Assign each vector to its nearest cluster centroid
  3. Build an inverted list: cluster_id -> [vector_ids in this cluster]

Phase 2 -- Search (online):
  1. Find the top-k nearest cluster centroids to the query (e.g., k=10)
  2. Only search vectors inside those k clusters
  3. Return top results
```

```
ASCII: IVF Cluster-Based Search

        * * *             * * *
      *       *         *       *
    *  Cluster *       *  Cluster *
    *    #42   *       *    #7    *
      *       *         *       *
        * * *      Q->    * * *
                   ^
               Query vector
               finds top-5 nearest
               cluster centroids,
               only searches those
```

**Pros:** Fast for large datasets, memory-efficient
**Cons:** Requires training step, poor recall if query lands near a cluster boundary

**Parameter:** `nprobe` — how many clusters to search. Higher = better recall, slower search. Typical values: 10-100.

### 5.2 HNSW — Hierarchical Navigable Small World (Graph-Based)

HNSW is the algorithm that wins the accuracy/speed tradeoff for most production use cases. It is inspired by "small world" network theory — the idea that any two people on Earth are connected through ~6 degrees of separation.

**Intuition:** Build a multi-layer graph where each vector is a node. Upper layers have long-range "highway" connections; lower layers have dense local connections.

```
ASCII: HNSW Graph Structure

Layer 2 (sparse, long-range):
    [A]-----------------------------------[F]
     |                                     |
Layer 1 (medium):
    [A]------------[C]------------[E]-----[F]
     |               |               |
Layer 0 (dense, local):
    [A]--[B]--[C]--[D]--[E]--[F]--[G]

Search from query Q:
  1. Start at Layer 2: greedy walk toward Q
  2. Drop to Layer 1: greedy walk toward Q
  3. Drop to Layer 0: greedy walk, collect candidates
  4. Return top-k from candidates
```

**Search complexity:** O(log N) expected — dramatically better than O(N)

**Key Parameters:**
- `M` — number of connections per node (typically 16-64). Higher = better recall, more memory
- `ef_construction` — beam width during index building. Higher = better quality, slower build
- `ef_search` — beam width during query. Higher = better recall, slower query

**Pros:** Best recall/speed tradeoff, no training required, supports incremental adds
**Cons:** High memory usage (graph structure stored in RAM), slow index building for huge datasets

### 5.3 Product Quantization (PQ) — Memory Compression

PQ is not a search algorithm itself — it is a compression technique often combined with IVF or HNSW.

**Intuition:** Split each 768-dimensional vector into, say, 8 segments of 96 dimensions each. Quantize each segment to one of 256 codewords. Now store each vector as 8 bytes instead of 768 x 4 = 3072 bytes — a 384x compression.

```
Original vector (768 dims x 4 bytes = 3072 bytes):
[0.23, 0.87, -0.12, 0.44, 0.01, ... 768 values ...]

After PQ (8 subspaces x 1 byte each = 8 bytes):
[42, 17, 203, 88, 11, 97, 155, 6]
  ^ each byte is an index into a learned codebook
```

**Tradeoff table:**

| Index Type    | Memory     | Recall  | Speed   | Build Time | Use Case                     |
|---------------|------------|---------|---------|------------|------------------------------|
| Flat (exact)  | High       | 100%    | Slow    | None       | Small datasets < 100K        |
| IVF           | Medium     | 90-95%  | Fast    | Medium     | 1M-100M, memory constrained  |
| HNSW          | Very High  | 95-99%  | Fastest | Slow       | Production, best quality     |
| IVF + PQ      | Very Low   | 85-92%  | Fast    | Medium     | Billions of vectors          |
| HNSW + SQ     | High       | 97-99%  | Fast    | Medium     | Production + memory savings  |

---

## 6. Vector Database Landscape

A vector database is not just FAISS with a REST API. It adds persistence, metadata filtering, multi-tenancy, real-time updates, replication, and hybrid search. Here is how the major players compare:

### Comparison Table

| Database   | Index Types         | Hybrid Search | Cloud Native  | Open Source | Filtering      | Best For                              |
|------------|---------------------|---------------|---------------|-------------|----------------|---------------------------------------|
| Pinecone   | HNSW (managed)      | Yes           | Yes (SaaS)    | No          | Metadata       | Quickest production deployment        |
| Weaviate   | HNSW                | Yes           | Yes/Self-host | Yes         | GraphQL query  | Semantic search + rich schema         |
| Qdrant     | HNSW                | Yes           | Yes/Self-host | Yes         | JSON filter    | High performance, Rust-based          |
| Chroma     | HNSW                | Limited       | No (local)    | Yes         | Metadata       | Local dev, prototyping, LangChain     |
| pgvector   | IVF, HNSW           | Yes (SQL)     | Via RDS/etc   | Yes         | Full SQL       | Already on Postgres, small-medium     |
| Milvus     | IVF, HNSW, DiskANN  | Yes           | Yes/Self-host | Yes         | Scalar filter  | Billion-scale production              |

### When to Use Each

**Pinecone** — You want zero operational overhead. You are a startup that needs semantic search working in production this week. No Kubernetes clusters to manage. Pay-as-you-go. Tradeoff: expensive at scale, no self-hosting option.

**Weaviate** — You need rich schema definitions, GraphQL query interface, and multi-modal search (text + images in the same query). Good for knowledge graphs and enterprise search.

**Qdrant** — Written in Rust. Benchmarks show it is one of the fastest options. Good filtering performance. Strong choice if you need high throughput and are comfortable self-hosting.

**Chroma** — When you are hacking on a RAG prototype locally. Ships as a Python library. No server setup. Terrible for production scale.

**pgvector** — When your data is already in PostgreSQL and your dataset is under ~5M vectors. You get ACID transactions, SQL joins, and vector search in one system. Avoid for > 10M vectors where dedicated vector DBs outperform it.

**Milvus** — When you have billions of vectors and need enterprise-grade reliability. Used at companies like Zillow and Salesforce. Steep learning curve.

---

## 7. How Vector DBs Work Internally

### Phase 1: Index Phase (Write Path)

```
Incoming Document
        |
        v
+-------------------+
|  Embedding        |  Text -> Embedding Model -> float[768]
|  Model API        |  (OpenAI, Cohere, local SBERT, etc.)
+--------+----------+
         |
         v
+-------------------+
|  Metadata         |  {doc_id: "abc", source: "manual.pdf",
|  Attachment       |   page: 4, timestamp: "2024-01-15"}
+--------+----------+
         |
         v
+-------------------+
|  ANN Index        |  HNSW graph updated
|  Update           |  Vector inserted at correct position
+--------+----------+
         |
         v
+-------------------+
|  Persistence      |  Write-ahead log, then flush to disk
|  Layer            |
+-------------------+
```

### Phase 2: Query Phase (Read Path)

```
User Query: "What is the refund policy?"
        |
        v
+-------------------+
|  Embed Query      |  -> float[768]
+--------+----------+
         |
         v
+-------------------+
|  Pre-Filter       |  Apply metadata filters before ANN
|  (optional)       |  e.g., source = "policies.pdf"
+--------+----------+
         |
         v
+-------------------+
|  ANN Search       |  HNSW graph traversal
|                   |  Returns top-k candidates (e.g., k=20)
+--------+----------+
         |
         v
+-------------------+
|  Post-Filter      |  Apply any remaining metadata filters
|  (optional)       |  Discard candidates that do not match
+--------+----------+
         |
         v
+-------------------+
|  Return           |  Top-k results with similarity scores
|  Results          |  + original text chunks + metadata
+-------------------+
```

### Hybrid Search: Combining Keyword + Vector

Most production systems combine both:

```
Query: "refund policy 30 days"

BM25 Score:    doc_A=0.82, doc_B=0.31, doc_C=0.67
Vector Score:  doc_A=0.89, doc_B=0.91, doc_C=0.44

Reciprocal Rank Fusion (RRF):
  RRF(doc) = 1/(k + rank_bm25) + 1/(k + rank_vector)
  where k=60 is a constant

Final Ranking: doc_A, doc_B, doc_C
```

RRF is simple and works surprisingly well. Other fusion methods include weighted sum and learned fusion models.

---

## 8. RAG: Retrieval-Augmented Generation

RAG is the dominant architecture for building LLM applications that need access to private or up-to-date knowledge. Instead of baking all knowledge into model weights (expensive, stale), you retrieve relevant context at query time and hand it to the LLM.

### Full RAG Pipeline

```
===========================================================================
                         RAG PIPELINE
===========================================================================

INGESTION (runs once, or on update):

  Raw Documents (PDFs, web pages, DBs)
          |
          v
  +-------------------+
  |   CHUNKING        |  Split into ~512 token segments
  +--------+----------+
           |
           v
  +-------------------+
  |   EMBEDDING       |  Each chunk -> float[768]
  |   MODEL           |
  +--------+----------+
           |
           v
  +-------------------+
  |  VECTOR DB        |  Store (vector, chunk_text, metadata)
  +-------------------+

---------------------------------------------------------------------------

RETRIEVAL (runs on every user query):

  User Question: "What's our PTO policy?"
          |
          v
  +-------------------+
  |  EMBED QUERY      |  -> float[768]
  +--------+----------+
           |
           v
  +-------------------+
  |  ANN SEARCH       |  Top-k=20 similar chunks retrieved
  +--------+----------+
           |
           v
  +-------------------+
  |  RE-RANKING       |  Cross-encoder scores top 20
  |  (optional)       |  Returns top 5
  +--------+----------+

---------------------------------------------------------------------------

GENERATION:

  System Prompt + Retrieved Chunks + User Question
          |
          v
  +-------------------+
  |  LLM              |  GPT-4, Claude, Llama, etc.
  |  AUGMENTED        |
  +--------+----------+
           |
           v
  Grounded Answer with citations

===========================================================================
```

### Why RAG Over Fine-Tuning?

| Aspect             | RAG                          | Fine-Tuning                    |
|--------------------|------------------------------|--------------------------------|
| Knowledge updates  | Instant (update vector DB)   | Requires retraining            |
| Cost               | Low (inference only)         | High (training GPU costs)      |
| Hallucination risk | Lower (grounded in docs)     | Higher (memorized patterns)    |
| Latency            | Higher (retrieval step)      | Lower (single model call)      |
| Explainability     | High (can cite sources)      | Low (black box)                |
| Best for           | Dynamic, private knowledge   | Style/format adaptation        |

---

## 9. Chunking Strategies

Chunking is one of the highest-leverage decisions in a RAG pipeline. Bad chunking directly degrades retrieval quality.

### Strategy 1: Fixed-Size Chunking

Split every 512 tokens regardless of content boundaries.

```
Original text:
"The refund policy applies within 30 days. You must provide a receipt.
Our customer service team can be reached at support@company.com.
The warranty covers manufacturing defects for 12 months..."

Fixed 50-token chunks:
Chunk 1: "The refund policy applies within 30 days. You must provide"
Chunk 2: "a receipt. Our customer service team can be reached at support"  <- broken!
Chunk 3: "@company.com. The warranty covers manufacturing defects for 12"  <- broken!
```

Simple to implement. Often breaks sentences mid-thought. Overlap (e.g., 50-token overlap between chunks) mitigates this but wastes storage.

### Strategy 2: Sentence-Aware Chunking

Use a sentence boundary detector (spaCy, NLTK) to split at sentence boundaries, then group sentences until you hit a target size.

```
Better chunks:
Chunk 1: "The refund policy applies within 30 days. You must provide a receipt."
Chunk 2: "Our customer service team can be reached at support@company.com."
Chunk 3: "The warranty covers manufacturing defects for 12 months."
```

Much cleaner. Each chunk is a complete thought.

### Strategy 3: Semantic Chunking

Embed each sentence, then split at points where semantic similarity drops sharply between consecutive sentences. This creates chunks that are coherent topics rather than arbitrary size limits.

```
Sentences with cosine similarity to next sentence:
S1: "Our refund policy..."     sim(S1,S2) = 0.91  (same topic)
S2: "To return an item..."     sim(S2,S3) = 0.87  (same topic)
S3: "Refunds are processed..." sim(S3,S4) = 0.31  <- SPLIT HERE (topic change)
S4: "For warranty claims..."   sim(S4,S5) = 0.88  (same topic)
```

High quality but computationally expensive (you must embed every sentence).

### Chunking Strategy Comparison

| Strategy          | Quality  | Speed    | Implementation | Use Case                          |
|-------------------|----------|----------|----------------|-----------------------------------|
| Fixed-size        | Low      | Fast     | Trivial        | Quick prototypes                  |
| Sentence-aware    | Medium   | Fast     | Easy           | Most production systems           |
| Semantic          | High     | Slow     | Moderate       | High-quality retrieval required   |
| Hierarchical      | High     | Slow     | Complex        | Long documents with structure     |

### The Chunk Size Dilemma

```
Small chunks (128 tokens):
  + Precise retrieval, less noise
  - May miss context, sentence fragments

Large chunks (1024 tokens):
  + Full context preserved
  - More irrelevant content in each chunk, dilutes signal

Sweet spot: 256-512 tokens with sentence boundaries
```

---

## 10. Re-Ranking with Cross-Encoders

### The Problem with Bi-Encoders

ANN retrieval uses bi-encoders: encode the query independently, encode each document independently, then compare vectors. This is fast but not maximally accurate.

```
Bi-encoder:
  embed(query)  -> vector Q
  embed(doc)    -> vector D
  score = cosine(Q, D)

The vectors never "see" each other during encoding.
The model cannot reason about how the query and document relate.
```

### Cross-Encoders: The Accuracy Fix

A cross-encoder takes the query AND document as a joint input and produces a relevance score.

```
Cross-encoder:
  input = [CLS] query [SEP] document [SEP]
  -> BERT -> relevance score (0 to 1)

The query and document attend to each other via attention.
This is much more accurate but cannot be pre-computed.
```

### Two-Stage Retrieval Architecture

```
Stage 1: ANN with bi-encoder
  Query -> embed -> ANN search -> Top 100 candidates
  Speed: ~5ms

Stage 2: Cross-encoder re-ranking
  Score each of 100 candidates with cross-encoder
  Return top 5
  Speed: ~50ms (100 x 0.5ms per pair)

Total: ~55ms -- acceptable for most applications
```

Cross-encoders are 5-10x more accurate than bi-encoders but too slow to run against an entire corpus. The two-stage approach gets the best of both worlds.

---

## 11. Real-World Case Studies

### 11.1 Spotify: Song2Vec for Music Recommendations

Spotify adapted Word2Vec to music. Their insight: a playlist is like a sentence. Songs that appear together in playlists are "contextually related" the same way words that appear together in sentences are semantically related.

```
Training objective:
Given song S in the middle of a playlist,
predict the surrounding songs (Skip-gram).

Result:
embed("Mr. Brightside")  approx  embed("Don't Look Back in Anger")
(both 2000s British indie rock -- similar "meaning" in music space)

embed("Beethoven's 5th")  is far from  embed("Mr. Brightside")
```

Production system:
- 2 billion training pairs from user playlists
- 30-dimensional embeddings (low-dim because low training data relative to NLP)
- Used for: "Fans Also Like," "Radio," session-based recommendations
- Cold start solution: new songs get embeddings from audio features (convolutional net on mel spectrograms)

### 11.2 Pinterest: PinSage for Image Similarity

Pinterest could not use text alone — most pins are images with minimal text. They built PinSage, a graph neural network (GNN) that learns embeddings from both image features AND the pin graph (which pins users save together).

```
PinSage architecture:
  Image -> ResNet -> visual features
  Graph structure -> GNN aggregation -> social features
  Concatenate + MLP -> final pin embedding

Result:
  Similar images AND pins that users pin together
  both end up close in embedding space.
```

Scale: 3 billion pins, daily re-embedding updates, HNSW index refreshed nightly.

Used for: "More Like This," "Related Boards," email recommendations.

### 11.3 LinkedIn: Job Recommendations with Embeddings

LinkedIn faces a complex matching problem: match candidates (with skills, history, preferences) to jobs (with requirements, team culture, growth opportunities). Pure keyword matching missed nuance ("software engineer" vs "SWE" vs "developer").

```
LinkedIn's approach:
  Member embedding: derived from title, skills, connections, activity
  Job embedding: derived from description, required skills, seniority

  Both embeddings live in the same shared space.
  Distance between member and job = match quality.

Training signal: Did this member apply and get hired?
                 Did the member dismiss this job?
```

Two-tower model: one tower for members, one for jobs. Contrastive learning to push positive (hired) pairs together and negative (dismissed) pairs apart.

---

## 12. Embedding Drift: The Hidden Operational Challenge

### What Is Embedding Drift?

Your embedding model is a specific version: `text-embedding-ada-002`, or `sentence-transformers/all-MiniLM-L6-v2`. When this model is updated or replaced, the same text produces *different vectors*.

```
With model v1:
  embed("cardiac physician") -> [0.23, 0.87, -0.12, ...]

With model v2 (updated):
  embed("cardiac physician") -> [0.45, 0.12,  0.88, ...]
                                  ^ completely different numbers
```

The vectors from v1 and v2 are **not comparable**. If you update the query embedding model but not the index, search quality collapses.

### The Re-Indexing Challenge

When you update an embedding model, you must re-embed and re-index every document.

```
10 million documents x 1.5ms per embedding = 4.2 hours
+ HNSW rebuild for 10M vectors = 2+ hours
Total downtime risk: ~6 hours
```

For billion-scale systems, this can take days.

### Strategies to Handle Drift

**Strategy 1: Blue-Green Index**
Maintain two complete vector indexes. While users query the "blue" index (v1 model), asynchronously build the "green" index (v2 model). Cut over atomically when green is complete.

```
Blue index (v1 model)  -- serving traffic ---->
Green index (v2 model) -- building...    ----> ready ----> cutover
```

**Strategy 2: Dual-Query During Migration**
For a transition period, query both indexes and merge results. Old documents use v1 embeddings; new documents use v2. Not ideal but manageable.

**Strategy 3: Adapter Layers**
Train a small linear transformation layer that maps v1 vectors to the v2 space. Not perfect but avoids full re-embedding for less critical applications.

**Strategy 4: Stable Model Policy**
Treat your embedding model like a database schema migration. Pin to a specific model version. Only upgrade on a planned schedule. Document the re-indexing procedure.

### Monitoring for Drift

Track these metrics over time:
- Average cosine similarity of retrieved results to query (lower over time = drift)
- Click-through rate on search results (lower = degraded quality)
- Distribution of embedding norms (shift = model or data change)

---

## 🤖 AGENT DISCUSSION

*A junior engineer (Junior) and a senior engineer (Senior) are discussing vector search after a sprint planning session.*

---

**Junior:** I keep hearing "embeddings" and "vector search" in every ML design interview. But I honestly don't understand why we can't just use Elasticsearch for everything. It's battle-tested, we already run it.

**Senior:** Elastic is great for what it does — keyword matching with BM25. But imagine a user searches for "fix my stomach pain." Your healthcare docs say "treat gastrointestinal discomfort." BM25 returns zero results. The words don't match even though the meaning is identical. Vectors solve this.

**Junior:** OK I get the semantic argument. But how does the model know that "stomach pain" and "gastrointestinal discomfort" are the same thing? Did someone manually tell it?

**Senior:** No, it learned from context. During training on billions of web pages, those phrases appear in nearly identical contexts — in the same sentences, the same articles, the same Q&A forums. Word2Vec and its descendants learn that "words with similar contexts have similar meanings." The embeddings are just a compressed representation of that contextual knowledge.

**Junior:** So the embedding is just a fancy lookup table that groups similar words?

**Senior:** More like a map. Imagine a 768-dimensional globe where every concept has an address. Similar concepts live in the same neighborhood. The fascinating part is that arithmetic works: king minus man plus woman gives you approximately queen. That tells us the model learned actual geometric relationships between concepts, not just clusters.

**Junior:** Alright, I'm buying the embedding concept. Now explain why I can't just use numpy to find the closest vector. I can write that in ten lines.

**Senior:** You can, for a toy dataset. Try it on 100 million documents. At 768 dimensions, you're doing 76.8 billion floating point operations per query. That's 76-plus seconds per search. Users bounce after 3 seconds. HNSW gets you to sub-10ms by searching a hierarchical graph instead of every single vector.

**Junior:** So HNSW is basically like a phone tree? You start with the manager, who narrows it down, then you go to the team lead, then the specific person?

**Senior:** That's actually a perfect analogy. The upper layers of the HNSW graph are the "managers" — long-range connections that let you skip across the meaning space quickly. The bottom layer is the "ground floor" with dense local connections. You navigate top-down, greedy, getting closer to your query at each layer.

**Junior:** I hear FAISS and Pinecone and Weaviate thrown around interchangeably. Are they the same thing?

**Senior:** Not at all. FAISS is just an algorithm library — no persistence, no API, no metadata storage. It's what you'd import in Python to build an index in memory. Pinecone and Weaviate are full databases built on top of algorithms like HNSW. They add persistence, filtering, replication, a REST API, authentication. Think of FAISS as the B-tree algorithm vs. PostgreSQL being the database that uses B-trees.

**Junior:** OK so for a RAG system — should I even think about FAISS directly, or just pick Pinecone?

**Senior:** Depends on your team's operational capacity. Pinecone gets you to production fastest and you never touch a server. But you're paying per vector per month at scale. For a startup doing a proof of concept, Pinecone or Chroma locally. For a mid-size company with Kubernetes, Qdrant or Weaviate self-hosted. For data already in Postgres and a small dataset, just use pgvector — don't introduce another system.

**Junior:** You mentioned RAG in the design meeting. Walk me through the chunking decision. Why does it matter so much?

**Senior:** Picture you're building a RAG system over a 500-page employee handbook. If your chunks are 2000 tokens each, every retrieval returns huge walls of text. The LLM has to process all of it, the relevant sentence gets diluted, and you're burning tokens. If chunks are 50 tokens, you're cutting sentences mid-thought and the retrieved context is meaningless. The sweet spot is typically 256-512 tokens, aligned to sentence boundaries, with maybe 50 tokens of overlap so nothing falls through the cracks between chunks.

**Junior:** What about semantic chunking? I saw a paper about splitting based on embedding similarity drops.

**Senior:** It's superior in quality but you're embedding every sentence just to figure out where to split — that's expensive at scale. I'd use it for high-value corpora where retrieval quality really matters: legal documents, medical literature. For general enterprise knowledge bases, sentence-aware chunking at 400 tokens with 50-token overlap is usually good enough.

**Junior:** Let's talk about the re-ranking step. Why do we need it? Isn't the ANN already finding the most similar vectors?

**Senior:** ANN with bi-encoders is a blunt instrument. The query vector and document vector are encoded independently — they never "see" each other. A cross-encoder takes both as a single input and uses attention to understand their relationship. "What are the side effects of ibuprofen?" — the bi-encoder might retrieve docs about ibuprofen chemistry that score high on similarity. The cross-encoder understands that "side effects" is the focus, so it boosts documents that specifically discuss adverse reactions. Two-stage retrieval: get 100 candidates fast with ANN, then re-rank the 100 with a cross-encoder. Best of both worlds.

**Junior:** I'm nervous about embedding drift. We're using OpenAI's embedding model and they can change it anytime. What do I do when they deprecate ada-002?

**Senior:** This is a real operational concern that most people ignore until it burns them. You need a blue-green index strategy. While serving queries from your current index, you build a fresh index with the new model in parallel. Swap atomically when it's ready. For 10 million documents this might take 6 hours. You need to budget for this. Also: write your ingestion pipeline so re-embedding is a one-command operation, not a weekend of debugging.

**Junior:** If I were designing Spotify's recommendation system today, where would vectors fit in?

**Senior:** Same principle Spotify used with Song2Vec, but you'd push further. You'd build multi-modal embeddings: audio features from a CNN, lyrics embeddings from BERT, playlist co-occurrence from Word2Vec-style training, user interaction history from a session model. Then you'd combine these in a late-fusion architecture — each tower produces an embedding, you concatenate or attention-pool them into a final song representation. Your user embedding is built similarly from their history. Recommendation equals nearest neighbors in that unified space.

**Junior:** Why not just recommend songs the user has already heard that are similar? Isn't that the obvious answer?

**Senior:** That's the exploitation-only strategy — it optimizes for short-term satisfaction but creates filter bubbles. Users get stuck in a loop of the same few artists. Production recommendation systems balance exploration (find new things the user might love) and exploitation (give them more of what they like). Embeddings let you explore intelligently — similar to what you like but you haven't heard it.

**Junior:** One last one. Interview question territory. If someone asks me to design a semantic search system for a company's internal documentation with 10 million pages — what's the skeleton?

**Senior:** Here's the skeleton. First: chunking pipeline — split each page into 400-token chunks with sentence boundaries, 50-token overlap, store chunk text and source metadata in a document store (S3 or Postgres). Second: embedding pipeline — run each chunk through a sentence transformer model, store (vector, chunk_id) in a vector database like Qdrant or Milvus. Third: query pipeline — embed the user query, run ANN search (HNSW, top-k=50), apply any metadata filters, run a cross-encoder to re-rank to top 5, return results with source citations. Fourth: hybrid search — run BM25 in parallel and fuse with RRF for better keyword recall. Fifth: observability — log query vectors over time, track click-through rates, alert on distribution shift. That's a production-quality answer.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Q1: What is an embedding and why is it useful for search?**

An embedding is a dense vector of floating-point numbers (typically 128-1536 dimensions) that represents the semantic meaning of a piece of data. The key property is that items with similar meanings produce vectors that are geometrically close in the embedding space.

This enables semantic search: instead of requiring exact keyword matches, you can find relevant content by finding vectors that are close to the query vector. For example, "cardiac arrest treatment" and "heart attack therapy" would produce nearby vectors even with no word overlap. Embeddings capture meaning, not just surface form.

Embeddings are created by neural networks (BERT, GPT, SBERT) trained on massive text corpora. They are useful beyond text: images, audio, user behavior, and code can all be embedded into comparable spaces.

---

**Q2: Why is exact nearest neighbor search impractical at scale?**

Exact search (computing distance from the query to every stored vector) is O(N x D) — linear in both the number of vectors N and the dimensionality D.

Example: 100 million documents x 768 dimensions = 76.8 billion float operations per query. At realistic hardware throughput, this takes tens of seconds per query — completely unacceptable for real-time search.

Approximate Nearest Neighbor (ANN) algorithms (HNSW, IVF) reduce this to O(log N) by building index structures that allow smart navigation through the vector space. The tradeoff is a small recall penalty (you might miss the absolute closest vector 1-5% of the time), which is acceptable because near-misses are usually indistinguishable in quality.

---

**Q3: Explain HNSW and why it is preferred over IVF in most production systems.**

HNSW (Hierarchical Navigable Small World) builds a multi-layered graph where each vector is a node. Upper layers contain sparse long-range connections (like highway roads); lower layers contain dense local connections. Search starts at the top layer, greedily navigating toward the query, then "zooms in" at each lower layer.

IVF (Inverted File) partitions vectors into clusters via k-means. At query time, only the most relevant clusters are searched.

HNSW advantages over IVF:
- No training step required (IVF needs k-means training)
- Supports incremental inserts (IVF requires rebuild)
- Better recall/speed tradeoff (typically 95-99% recall vs 85-92%)
- No cluster boundary problem (IVF struggles when a query falls between clusters)

IVF advantages: lower memory footprint (no graph stored in RAM), better suited for billion-scale with Product Quantization compression.

---

**Q4: Design a RAG system for a company's internal knowledge base.**

Key components:

Ingestion pipeline: Extract text from PDFs/Confluence/Notion -> split into 400-token sentence-aligned chunks with 50-token overlap -> embed each chunk with SBERT or OpenAI text-embedding -> store (vector, chunk_text, metadata) in Qdrant/Pinecone -> store original documents in S3.

Query pipeline: Embed user question -> ANN search (top 50 candidates) -> apply metadata filters (department, date) -> cross-encoder re-ranking (top 5) -> construct prompt: [system instructions] + [top 5 chunks] + [user question] -> LLM generates grounded answer with citations.

Hybrid search: Run BM25 in parallel for exact keyword recall, fuse rankings with Reciprocal Rank Fusion.

Operational concerns: Version pin the embedding model. Implement blue-green index strategy for model updates. Monitor click-through rates and embedding distribution shift. Implement access control: only retrieve chunks the querying user has permission to see.

---

**Q5: What is the difference between a bi-encoder and a cross-encoder? When would you use each?**

Bi-encoder: Encodes the query and document independently into separate vectors. Similarity is computed as cosine distance between the two vectors. Fast because document vectors can be pre-computed and stored. Suitable for large-scale retrieval (ANN search).

Cross-encoder: Takes the query and document as a joint input (concatenated). A transformer (BERT) processes them together, allowing mutual attention. Outputs a single relevance score. Much more accurate because the model sees how the query relates to the document contextually. But it cannot be pre-computed and must run inference on every (query, document) pair at query time.

Production pattern — Two-stage retrieval:
- Stage 1: Bi-encoder + ANN retrieves top 50-100 candidates quickly (5-10ms)
- Stage 2: Cross-encoder re-ranks the 50-100 candidates (50-100ms)
- Result: Speed of bi-encoder, accuracy of cross-encoder

---

**Q6: How would you handle embedding model deprecation (embedding drift)?**

Embedding drift occurs when you update or change the embedding model. Old vectors in the index were computed with model v1; new queries use model v2. The two vector spaces are not compatible, so search quality degrades or collapses.

Solution — Blue-Green Index Migration:
1. Continue serving the "blue" index (v1 model) to all users
2. Start a background job to re-embed all documents with the v2 model
3. Build a new "green" HNSW index from v2 embeddings
4. Run parallel queries on both for validation
5. Atomically switch traffic from blue to green when quality is validated
6. Keep blue index for rollback for 48 hours

Prevention: Pin your embedding model to a specific versioned API endpoint. Treat embedding model upgrades like database schema migrations: planned, tested, rolled back cleanly. Write the re-indexing pipeline as a first-class production tool, not an afterthought.

Detection: Monitor the distribution of similarity scores on search queries over time. A sudden shift indicates a model change or data distribution change.

---

**Q7: Compare vector databases: Pinecone vs Qdrant vs pgvector. When would you choose each?**

**Pinecone:** Fully managed SaaS. No operational overhead — no clusters, no Kubernetes, no capacity planning. Ideal for startups and teams without ML infrastructure expertise who need production search quickly. Tradeoffs: expensive at scale (per-vector pricing), no self-hosting option, less control.

**Qdrant:** Open-source, written in Rust for high performance. Self-hosted on Kubernetes or their cloud. Excellent filtering performance — can combine vector similarity with arbitrary JSON filters efficiently. Good choice for teams with infrastructure capability who need high throughput and cost control at scale.

**pgvector:** PostgreSQL extension that adds vector search to an existing Postgres database. Ideal when your metadata and source documents already live in Postgres and your dataset is under ~5 million vectors. You get ACID transactions, SQL joins between vector search and relational data, and no new infrastructure. Degrades significantly above 5-10M vectors — dedicated vector DBs outperform it at scale.

Rule of thumb: pgvector for existing Postgres users with small-medium datasets; Qdrant/Weaviate for self-hosted production; Pinecone for fastest time-to-production with no infrastructure team.

---

**Q8: Explain how Spotify used embeddings for music recommendations.**

Spotify adapted Word2Vec's Skip-gram objective to music. The key insight: playlists are like sentences, and songs that co-occur in playlists are semantically related just as words that co-occur in sentences share meaning.

Training: Given a song in the center of a playlist, predict the surrounding songs. The model learns embeddings where songs that appear together frequently end up geometrically close.

Result: embed("Mr. Brightside") is close to embed("Don't Look Back in Anger") because they co-occur in millions of indie rock playlists. These songs are "semantically similar" in listening context even though they share no musical theory notation.

Dimensionality: Much lower than text (30-100 dims) because the training signal is sparser than web text.

Production use: The song embeddings feed nearest-neighbor lookup for "Fans Also Like," radio seeding, and Discover Weekly. New songs (cold start) are handled by audio embeddings from a convolutional network trained on raw audio waveforms, then projected into the same embedding space.

---

**Q9: What is hybrid search and when is it better than pure vector search?**

Hybrid search combines vector (semantic) search with keyword (BM25) search and merges the rankings.

Vector search excels at semantic similarity but can miss exact matches. If a user searches for "RFC-2119 MUST keyword," pure vector search might return loosely related documents. BM25 would nail the exact document containing "RFC-2119."

BM25 fails for vocabulary mismatch ("stomach ache" vs "gastrointestinal discomfort"). Vector search handles this naturally.

Hybrid search with Reciprocal Rank Fusion (RRF):

```
RRF_score(doc) = 1/(k + rank_bm25) + 1/(k + rank_vector)
```

This simple formula is surprisingly effective and has no learned parameters to tune.

Use hybrid search when: users mix technical terms and natural language, your corpus has product codes/names/IDs that need exact matching, or you have metadata filtering needs. Most production search systems benefit from hybrid. Pure vector search is often sufficient for pure question-answering over homogeneous text corpora.

---

**Q10: How would you evaluate the quality of a vector search system?**

**Offline metrics (before deployment):**
- Recall@K: Of the true relevant documents, what fraction appear in the top-K results? (Gold standard requires labeled datasets)
- Mean Reciprocal Rank (MRR): Average of 1/rank_of_first_relevant_result
- Normalized Discounted Cumulative Gain (NDCG): Measures ranking quality with graded relevance labels
- Mean Average Precision (MAP): Area under the precision-recall curve across queries

**Online metrics (production):**
- Click-Through Rate (CTR) on search results — did users find what they needed?
- Session success rate — did the user's session end without reformulation (success) or with multiple rephrasing attempts (failure)?
- Time-to-answer — proxy for whether top results were useful
- Zero-click rate — did users find the answer from the snippet (good) or get no results (bad)?

**Embedding health monitoring:**
- Distribution shift: Track the mean and variance of embedding norms over time. Sudden shifts indicate model changes or data distribution changes.
- Index staleness: Monitor the ratio of vectors in the index built with the current model version vs. old versions.
- Recall vs. latency tradeoff: Regularly benchmark with known query sets to verify ANN recall has not degraded as the index grows.

**A/B testing for system changes:** When updating the embedding model, chunking strategy, or re-ranking model, shadow-serve both variants and compare online metrics before full rollout.

---

*End of Chapter 47 — Vector Search and Embeddings*

---

> **Next Chapter:** Chapter 48 — Stream Processing at Scale: Kafka, Flink, and Real-Time Pipelines
> **Previous Chapter:** Chapter 46 — Search Engine Architecture: From Crawlers to Ranking
