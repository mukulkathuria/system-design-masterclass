# Time Series Databases: A Deep Dive for Staff/Principal Engineers

## Table of Contents
1. [What is Time Series Data?](#what-is-time-series-data)
2. [Why Regular Databases Struggle](#why-regular-databases-struggle)
3. [Time Series Data Characteristics](#time-series-data-characteristics)
4. [InfluxDB and TSM Storage Engine](#influxdb-and-tsm-storage-engine)
5. [Prometheus Architecture](#prometheus-architecture)
6. [TimescaleDB](#timescaledb)
7. [Apache Druid](#apache-druid)
8. [ClickHouse](#clickhouse)
9. [Data Compression Techniques](#data-compression-techniques)
10. [Downsampling and Retention Policies](#downsampling-and-retention-policies)
11. [Cardinality Explosion](#cardinality-explosion)
12. [How Datadog Handles Billions of Metrics](#how-datadog-handles-billions-of-metrics)
13. [How Netflix Monitors at Scale](#how-netflix-monitors-at-scale)
14. [Querying Time Series](#querying-time-series)
15. [Agent Discussion](#-agent-discussion)
16. [Top 10 Interview Questions](#-top-10-interview-questions)

---

## What is Time Series Data?

Imagine you're a doctor monitoring a patient's heart rate. You don't care what the heart rate *was* last Tuesday at 3pm in isolation — you care about the **trend**: is it rising? Was there a spike at midnight? What's the average over the last hour? Time series data is fundamentally about **measurements over time**, where the temporal dimension is a first-class citizen.

Time series data is everywhere:

### Metrics (Infrastructure Monitoring)
```
cpu.usage{host=web-01, region=us-east} 87.3  1719792000
cpu.usage{host=web-01, region=us-east} 85.1  1719792010
cpu.usage{host=web-01, region=us-east} 91.2  1719792020
```
Every 10 seconds, thousands of servers report CPU, memory, disk, network. At 10,000 servers × 100 metrics × 6 samples/min = **6 million data points per minute**.

### IoT Sensor Data
```
temperature{sensor=HVAC-42, floor=3, building=HQ} 68.4°F  t=1719792000
temperature{sensor=HVAC-42, floor=3, building=HQ} 68.6°F  t=1719792030
```
Smart factories have thousands of sensors reporting vibration, temperature, pressure, flow rate. A modern factory floor can generate **terabytes per day**.

### Financial Tick Data
```
AAPL bid=189.42 ask=189.43 last=189.42 vol=1200  t=1719792000.123456
AAPL bid=189.41 ask=189.43 last=189.41 vol=800   t=1719792000.234891
```
Stock exchanges generate millions of ticks per second. Microsecond timestamps matter — HFT firms need sub-millisecond precision. The NYSE alone generates ~1TB of tick data per trading day.

### Application Logs (Structured)
```
{level=ERROR, service=auth, host=pod-77} count=3  t=1719792000
{level=INFO,  service=auth, host=pod-77} count=842 t=1719792000
```
When aggregated into counts/rates by severity and service, logs become time series.

### The Core Mental Model

Think of time series data as a **sequence of (timestamp, value, labels) tuples** where:
- **Timestamp** is always present and usually the primary key dimension
- **Value** is a numeric measurement (float64 typically)
- **Labels/Tags** are metadata that identify *what* was measured (host, region, service)

```
┌─────────────────────────────────────────────────────────┐
│              TIME SERIES DATA ANATOMY                    │
│                                                         │
│  Metric Name   Labels/Tags           Value   Timestamp  │
│  ───────────   ───────────           ─────   ─────────  │
│  cpu_usage  {host=web-01,dc=us}  →   87.3    t=1000    │
│  cpu_usage  {host=web-01,dc=us}  →   85.1    t=1010    │
│  cpu_usage  {host=web-02,dc=us}  →   62.4    t=1000    │
│  cpu_usage  {host=web-02,dc=eu}  →   71.1    t=1000    │
│                                                         │
│  Each unique combination of (metric + labels) = 1 SERIES│
└─────────────────────────────────────────────────────────┘
```

---

## Why Regular Databases Struggle

### The Postgres Problem: A Thought Experiment

Imagine storing 10,000 server metrics at 10-second intervals in Postgres:
- 10,000 metrics × 6 samples/min × 60 min × 24 hr = **864 million rows/day**
- Each row: timestamp(8B) + metric_name(~30B) + host(~20B) + value(8B) + overhead(~50B) ≈ **116 bytes/row**
- Daily storage: 864M × 116B = **~100 GB/day raw**
- After 1 year: **~36 TB**

But storage is just the beginning. Here's what really kills relational databases:

### Problem 1: Write Amplification

Postgres uses a B-tree index for every indexed column. When you insert a new row:
1. Write the row to the heap (the actual table data)
2. Update the B-tree index page (likely in the middle of the tree)
3. Write to the Write-Ahead Log (WAL) for durability
4. If the index page splits, write additional pages

For **sequential time series writes**, the B-tree index is the worst possible structure. Time series data arrives in roughly timestamp order, but the B-tree must maintain sorted order across all dimensions — causing random I/O even on SSDs.

```
B-TREE INSERT AMPLIFICATION
───────────────────────────

New row arrives (t=1719792000, host=web-99):
  Step 1: Find correct B-tree leaf page → random read
  Step 2: Insert into leaf page
  Step 3: If page full → split → write 2 pages + update parent
  Step 4: WAL write (durability)
  Step 5: Heap write

Effective writes per logical write: 4-8x amplification
At 1M inserts/sec: 4-8M actual disk writes/sec
```

### Problem 2: Storage Bloat

A relational database stores metadata (column names, types) per-row or incurs join overhead:

```
Postgres row for metrics table:
┌──────────┬─────────────┬──────────┬────────────┬────────┐
│timestamp │ metric_name │ host_tag │ region_tag │ value  │
│  8 bytes │  32 bytes   │ 20 bytes │  10 bytes  │8 bytes │
└──────────┴─────────────┴──────────┴────────────┴────────┘
Total: 78 bytes + row overhead (~30 bytes) = ~108 bytes per data point

A TSDB stores the same data:
┌──────────┬───────────────────┐
│ delta_ts │ delta-of-delta_val│  ← compressed
│  1 byte  │     1-2 bytes     │
└──────────┴───────────────────┘
Total: ~1.37 bytes per data point (Gorilla compression)

Savings: 80x compression ratio
```

### Problem 3: Query Patterns Don't Fit Relational Model

Time series queries look like:
- "Average CPU per host over last hour, grouped by 5-minute buckets"
- "P99 latency for all /api endpoints in the last 24 hours"
- "Detect anomalies where value exceeds 2 standard deviations from rolling mean"

These queries hit **all rows in a time range** for **specific label combinations**. The relational query planner is optimized for point lookups and joins — not range scans with aggregations across millions of rows.

### Problem 4: Delete and Update Anti-Patterns

Time series data is almost never updated. Yet relational databases pay overhead for:
- MVCC (Multi-Version Concurrency Control) — Postgres keeps old row versions for concurrent reads
- Dead tuple accumulation — deleted/updated rows become "dead tuples" requiring VACUUM
- Lock contention on hot pages

```
Postgres MVCC overhead for time series:
INSERT only workload → still generates dead tuples in index pages
VACUUM must periodically scan entire table → competes with reads/writes
At 1M rows/sec, VACUUM can't keep up → table bloat → performance collapse
```

---

## Time Series Data Characteristics

Understanding these properties is what enables specialized TSDBs to outperform general-purpose databases:

### 1. Append-Only Nature

New data always has a timestamp ≥ all existing timestamps (with small out-of-order windows). This means:
- **No random writes** — always append to the end
- **No updates** — measurements are immutable facts
- **Efficient sequential I/O** — can use log-structured storage

### 2. Time-Ordered Data

Data arrives roughly in timestamp order (allowing for network jitter and clock skew):

```
Arrival order (with jitter):
t=1000 ✓
t=1010 ✓
t=1005 ← out-of-order by 5s (network delay)
t=1020 ✓
t=1030 ✓

TSDB strategy: Accept late data within a configurable window (e.g., 1 hour)
Data older than window → rejected or written to separate "late data" path
```

### 3. Aggregation-Heavy Reads

Unlike OLTP (read specific row by primary key), TSDB queries aggregate:
- **Range aggregates**: SUM, AVG, MAX over time windows
- **Downsampled reads**: "Give me hourly averages, not raw seconds"
- **Cross-series math**: `error_rate = errors / (errors + successes)`

### 4. High Write Throughput, Lower Read Frequency

The write-to-read ratio is extreme:
- **Write**: Millions of data points per second (continuous, from all sources)
- **Read**: Humans looking at dashboards (much less frequent, often cached)

This inverts the OLTP assumption (reads >> writes) and justifies optimizing storage for writes.

### 5. Recent Data is Hot, Old Data is Cold

```
Data temperature profile:
┌─────────────────────────────────────────────────────┐
│ Last 1 hour   → HOT  (dashboards, alerts)  → RAM   │
│ Last 24 hours → WARM (recent analysis)     → SSD   │
│ Last 30 days  → COOL (trend analysis)      → HDD   │
│ Last 1 year   → COLD (compliance, ML)      → S3    │
│ > 1 year      → FROZEN (downsampled only)  → Glacier│
└─────────────────────────────────────────────────────┘
```

---

## InfluxDB and TSM Storage Engine

### Overview

InfluxDB is purpose-built for time series data. Version 1.x uses the **TSM (Time Structured Merge tree)** engine. Version 2.x+  uses the **IOx (InfluxDB IOx)** engine built on Apache Arrow/Parquet, but TSM is foundational to understanding TSDBs.

### InfluxDB Data Model

```
Measurement: cpu_usage
Tags (indexed strings): host=web-01, region=us-east
Fields (values, not indexed): value=87.3, idle=12.7
Timestamp: 1719792000000000000 (nanoseconds)

Line Protocol (wire format):
cpu_usage,host=web-01,region=us-east value=87.3,idle=12.7 1719792000000000000
│          │                          │                    │
│          └─ tags (key=value pairs)  └─ fields            └─ timestamp (ns)
└─ measurement name
```

Key distinction: **Tags are indexed** (used for filtering), **Fields are not** (used for values). This is critical for performance — cardinality comes from tag combinations, not field values.

### TSM Storage Engine Deep Dive

TSM is inspired by LSM-trees (Log-Structured Merge trees) but optimized for time series.

```
TSM WRITE PATH
──────────────

Incoming writes
     │
     ▼
┌─────────────┐
│   WAL       │  Write-Ahead Log: append-only file for durability
│  (on disk)  │  Each write goes here first (fsync optional)
└─────────────┘
     │
     ▼
┌─────────────┐
│  Cache      │  In-memory write buffer (default 25MB per shard)
│  (in RAM)   │  Serves reads for recent data
└─────────────┘
     │ (when cache full or on timer)
     ▼
┌─────────────┐
│ TSM Files   │  Immutable sorted files on disk
│  (on disk)  │  One file per "series key" within time range
└─────────────┘
     │ (background compaction)
     ▼
┌─────────────┐
│  Compacted  │  Merged, compressed, indexed TSM files
│  TSM Files  │
└─────────────┘
```

### TSM File Structure

```
TSM FILE LAYOUT
───────────────

┌───────────────────────────────────────────┐
│  Header (4 bytes magic + 1 byte version)  │
├───────────────────────────────────────────┤
│  Blocks (variable length)                 │
│  ┌─────────────────────────────────────┐  │
│  │ Block: series_key="cpu,host=web-01" │  │
│  │  CRC32 | Length | Type | Data       │  │
│  │  Data = compressed timestamps +     │  │
│  │         compressed values           │  │
│  └─────────────────────────────────────┘  │
│  ┌─────────────────────────────────────┐  │
│  │ Block: series_key="cpu,host=web-02" │  │
│  └─────────────────────────────────────┘  │
│  ... (thousands of series blocks)         │
├───────────────────────────────────────────┤
│  Index (at end of file)                   │
│  ┌─────────────────────────────────────┐  │
│  │ series_key → [(min_t, max_t, offset)]│  │
│  │ Sorted by series_key for binary     │  │
│  │ search                              │  │
│  └─────────────────────────────────────┘  │
├───────────────────────────────────────────┤
│  Footer (8 bytes: index offset)           │
└───────────────────────────────────────────┘
```

### Sharding Strategy

InfluxDB divides data into **shards** — each shard covers a time range:

```
Shard Group Duration (based on retention policy):
  Retention ≤ 2 days   → 1-hour shards
  Retention ≤ 6 months → 1-day shards
  Retention > 6 months → 7-day shards

Why shards? Enables:
1. Parallel writes to different shards
2. Efficient deletes (drop entire shard when expired)
3. Compaction scoped to shard (smaller working set)

Shard layout on disk:
/data/mydb/autogen/
  ├── 1/    ← shard id 1: t=[2024-01-01, 2024-01-02)
  │   ├── 000000001-000000001.tsm
  │   └── 000000002-000000001.tsm
  └── 2/    ← shard id 2: t=[2024-01-02, 2024-01-03)
      └── 000000001-000000001.tsm
```

### TSM Compaction

Compaction merges multiple TSM files to improve read performance and compression:

```
COMPACTION LEVELS
─────────────────

Level 0 (Cold):  New TSM files from cache flush
                 Many small files, low compression

Level 1-3:       Background compaction
                 Merges files, improves compression
                 Removes deleted data

Level 4 (Optimize): Full compaction
                    Maximum compression
                    Single file per shard (or minimal files)

Compaction Pseudocode:
─────────────────────
function compact(tsm_files):
    # Open iterators for each file, sorted by series key + timestamp
    iterators = [TSMIterator(f) for f in tsm_files]
    heap = MinHeap(iterators, key=lambda i: (i.series_key, i.timestamp))
    
    output = TSMWriter()
    current_series = None
    timestamps = []
    values = []
    
    while heap not empty:
        iter = heap.pop_min()
        
        if iter.series_key != current_series:
            if current_series:
                output.write_block(current_series, timestamps, values)
                timestamps, values = [], []
            current_series = iter.series_key
        
        timestamps.append(iter.timestamp)
        values.append(iter.value)
        
        if len(timestamps) >= BLOCK_SIZE:  # ~1000 points
            output.write_block(current_series, timestamps, values)
            timestamps, values = [], []
        
        iter.advance()
        if not iter.done:
            heap.push(iter)
    
    # Write remaining
    if timestamps:
        output.write_block(current_series, timestamps, values)
    
    output.finalize()  # Write index + footer
```

### InfluxDB Query: InfluxQL

```sql
-- Average CPU per host, 5-minute intervals, last hour
SELECT mean("value")
FROM "cpu_usage"
WHERE time >= now() - 1h
  AND "host" =~ /web-0[1-3]/
GROUP BY time(5m), "host"
FILL(null)

-- Continuous query for downsampling (runs automatically)
CREATE CONTINUOUS QUERY "cq_cpu_hourly"
ON "mydb"
BEGIN
  SELECT mean("value") AS "mean_value"
  INTO "mydb"."one_year"."cpu_usage_hourly"
  FROM "cpu_usage"
  GROUP BY time(1h), *
END
```

---

## Prometheus Architecture

### The Pull Model Philosophy

Prometheus takes a fundamentally different approach from push-based systems: **it scrapes targets**. Instead of servers pushing metrics to a central system, Prometheus pulls metrics from HTTP endpoints.

```
PROMETHEUS PULL MODEL
──────────────────────

┌─────────────┐         HTTP GET /metrics
│  Prometheus │ ─────────────────────────► ┌──────────────┐
│   Server    │ ◄───────────────────────── │  Target App  │
└─────────────┘    text/plain metrics      │  :8080/metrics│
                                           └──────────────┘

Why pull? 
- Prometheus controls scrape interval (not targets)
- Easy to detect down targets (scrape fails = target down)
- No firewall rules for targets to push outward
- Service discovery: Prometheus finds targets dynamically

Why push (Pushgateway)?
- Short-lived jobs (batch jobs that die before scrape)
- Behind firewalls where pull is impossible
```

### Prometheus Data Model

Every time series is uniquely identified by its **metric name + label set**:

```
http_requests_total{method="GET", handler="/api", status="200"} 1234 1719792000000
│                   │                                           │    │
│                   └─ labels (key=value pairs)                 │    └─ timestamp (ms)
│                                                               └─ value
└─ metric name (snake_case, describes what's measured)

Metric types:
  Counter   - monotonically increasing (requests, errors, bytes)
  Gauge     - can go up or down (current connections, memory usage)
  Histogram - samples observations into buckets (request durations)
  Summary   - similar to histogram, calculates quantiles client-side
```

### Prometheus Architecture: Full Picture

```
PROMETHEUS ECOSYSTEM
────────────────────

                    ┌─────────────────────────────────────────────────┐
                    │              SERVICE DISCOVERY                   │
                    │  Kubernetes API / Consul / EC2 / Static Config  │
                    └─────────────────────┬───────────────────────────┘
                                          │ target list
                                          ▼
┌──────────────────────────────────────────────────────────────────────┐
│                        PROMETHEUS SERVER                              │
│                                                                      │
│  ┌─────────────┐    ┌──────────────┐    ┌─────────────────────────┐ │
│  │  Retrieval  │    │     TSDB     │    │    HTTP API Server       │ │
│  │  (Scraper)  │───►│   Storage    │◄───│   /api/v1/query         │ │
│  │             │    │              │    │   /api/v1/query_range    │ │
│  │  Scrape     │    │  WAL + Chunks│    │   /api/v1/series        │ │
│  │  every 15s  │    │  (on disk)   │    └─────────────────────────┘ │
│  └─────────────┘    └──────────────┘                                │
│          ▲                 ▲                ┌──────────────────────┐ │
│          │                 │                │   Rules Engine       │ │
│          │                 └────────────────│   Recording Rules    │ │
│          │                                  │   Alerting Rules     │ │
│  targets from                               └──────────┬───────────┘ │
│  service discovery                                     │             │
└──────────────────────────────────────────────────────┼─────────────┘
                                                        │ fire alerts
                  ┌─────────────────────────────────────▼──────────┐
                  │                ALERTMANAGER                     │
                  │  Deduplication + Grouping + Silencing           │
                  │  → PagerDuty / Slack / Email / OpsGenie        │
                  └─────────────────────────────────────────────────┘

                  ┌─────────────────────────────────────────────────┐
                  │                  GRAFANA                        │
                  │  Dashboards → queries Prometheus HTTP API       │
                  │  Visualizes PromQL results as graphs/heatmaps   │
                  └─────────────────────────────────────────────────┘
```

### Prometheus TSDB Storage (v2+)

Prometheus v2 rewrote storage with a custom TSDB engine significantly better than v1:

```
PROMETHEUS TSDB INTERNALS
──────────────────────────

Time is divided into 2-hour blocks:
┌────────────────────────────────────────────────────────────┐
│  Head Block (in memory, mutable)                           │
│  ├── WAL (Write-Ahead Log) for durability                  │
│  └── Memory-mapped chunks (recent 2 hours)                 │
├────────────────────────────────────────────────────────────┤
│  Block t=[t0, t0+2h) (immutable, on disk)                  │
│  ├── chunks/  (compressed data files)                      │
│  ├── index    (series labels → chunk locations)            │
│  ├── meta.json                                             │
│  └── tombstones (for deletions)                            │
├────────────────────────────────────────────────────────────┤
│  Block t=[t0+2h, t0+4h) ...                                │
│  ...                                                       │
└────────────────────────────────────────────────────────────┘

Index structure per block:
  Symbol Table: string interning (all label names/values)
  Series: label_set → chunk_references[]
  Label Index: label_name → all values (for matchers)
  Postings: (label_name, label_value) → series_ids[]
             e.g., ("host", "web-01") → [series_id_42, series_id_43, ...]

Query: http_requests_total{host="web-01", status="200"}
  Step 1: Look up postings for ("host","web-01") → [42,43,87,...]
  Step 2: Look up postings for ("status","200") → [42,51,87,...]
  Step 3: Intersect → [42, 87]
  Step 4: Fetch chunks for series [42,87] in time range
  Step 5: Decompress and return
```

### PromQL: The Query Language

PromQL is a functional query language for time series:

```promql
# Instant vector: current value of all matching series
http_requests_total{job="api", status=~"5.."}

# Range vector: last 5 minutes of samples for each series
http_requests_total[5m]

# Rate: per-second rate of increase (handles counter resets)
rate(http_requests_total[5m])

# Aggregation: sum across all instances, keep method label
sum by (method) (rate(http_requests_total[5m]))

# P99 latency from histogram
histogram_quantile(0.99, 
  sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
)

# Error rate as percentage
sum(rate(http_requests_total{status=~"5.."}[5m]))
/ sum(rate(http_requests_total[5m])) * 100

# Predict disk full (linear extrapolation)
predict_linear(node_filesystem_free_bytes[1h], 4 * 3600) < 0
# → Alert if disk predicted to be full in 4 hours

# Topk: top 5 highest CPU hosts
topk(5, 
  avg by (host) (rate(cpu_usage_seconds_total[5m]))
)
```

### Prometheus Scrape Interval and Staleness

```
Scrape interval: 15s (default)
Scrape timeout: 10s (default)

Staleness handling:
  If a series disappears (pod deleted), Prometheus injects
  a "stale marker" at the last scrape timestamp.
  PromQL range queries see the gap and handle it correctly.

Out-of-order samples: rejected by default
  (Thanos and Cortex add out-of-order support for federated setups)

Clock skew:
  Prometheus adjusts scrape timestamps to its own clock
  → consistent timestamps even if targets have clock drift
```

---

## TimescaleDB

### Postgres for Time Series — The Philosophy

TimescaleDB asks: "What if instead of a new database, we make Postgres amazing at time series?" This approach gives you full SQL compatibility, existing tooling (psql, pgAdmin, ORMs), and ACID guarantees — while adding time series superpowers via a Postgres extension.

### Hypertables and Chunks

The core abstraction is the **hypertable** — a Postgres table that's automatically partitioned into **chunks**:

```
HYPERTABLE CONCEPT
──────────────────

CREATE TABLE metrics (
  time        TIMESTAMPTZ NOT NULL,
  host        TEXT,
  region      TEXT,
  cpu_usage   DOUBLE PRECISION,
  mem_usage   DOUBLE PRECISION
);

SELECT create_hypertable('metrics', 'time', chunk_time_interval => INTERVAL '1 day');

Internally, TimescaleDB creates chunks:
  metrics  (the hypertable — visible to users as a single table)
  ├── _timescaledb_internal._hyper_1_1_chunk  (Jan 1-2, all hosts)
  ├── _timescaledb_internal._hyper_1_2_chunk  (Jan 2-3, all hosts)
  ├── _timescaledb_internal._hyper_1_3_chunk  (Jan 3-4, all hosts)
  └── ...

2D Partitioning (time + space):
SELECT create_hypertable('metrics', 'time',
  partitioning_column => 'host',
  number_partitions => 4,
  chunk_time_interval => INTERVAL '1 day'
);
  → 4 hash partitions × 1 day = 4 chunks per day
  → Parallel queries across partitions
  → Efficient deletion of old data (drop entire chunk)
```

### Why Chunks Win

```
Chunk advantages:
┌──────────────────────────────────────────────────────────────┐
│ 1. Recent data locality: Recent chunk fits in RAM/cache      │
│    Old chunks stay cold on disk                              │
│                                                              │
│ 2. Efficient retention: DROP TABLE chunk (instant delete)    │
│    vs DELETE FROM big table (slow, bloats table)             │
│                                                              │
│ 3. Parallel query: Each chunk is a separate Postgres table   │
│    → Parallel sequential scans across workers                │
│                                                              │
│ 4. Compression per chunk: Older chunks compressed            │
│    (15-20x compression vs uncompressed)                      │
│                                                              │
│ 5. Index size: B-tree index on chunk only covers that chunk  │
│    → Small, fits in cache, fast range queries                │
└──────────────────────────────────────────────────────────────┘
```

### TimescaleDB Compression

```sql
-- Enable compression on a hypertable
ALTER TABLE metrics SET (
  timescaledb.compress,
  timescaledb.compress_segmentby = 'host, region',
  timescaledb.compress_orderby = 'time DESC'
);

-- Compress chunks older than 7 days
SELECT add_compression_policy('metrics', INTERVAL '7 days');

-- Compression internals:
-- Segments: Groups rows by (host, region) — columnar within group
-- Each column stored as array → delta-of-delta compression for time
--                             → dictionary/RLE compression for strings
--                             → XOR compression for floats
-- Result: 15-20x compression ratio vs uncompressed Postgres
```

### Continuous Aggregates

```sql
-- Define a materialized view that auto-updates
CREATE MATERIALIZED VIEW cpu_hourly
WITH (timescaledb.continuous) AS
SELECT
  time_bucket('1 hour', time) AS bucket,
  host,
  AVG(cpu_usage)  AS avg_cpu,
  MAX(cpu_usage)  AS max_cpu,
  MIN(cpu_usage)  AS min_cpu
FROM metrics
GROUP BY bucket, host
WITH NO DATA;

-- Policy to auto-refresh every hour, covering last 2 hours
SELECT add_continuous_aggregate_policy('cpu_hourly',
  start_offset => INTERVAL '2 hours',
  end_offset   => INTERVAL '1 hour',
  schedule_interval => INTERVAL '1 hour'
);

-- Query the aggregate (automatically used by planner for appropriate ranges)
SELECT bucket, host, avg_cpu
FROM cpu_hourly
WHERE bucket >= NOW() - INTERVAL '7 days'
ORDER BY bucket DESC;
```

### TimescaleDB vs InfluxDB vs Raw Postgres

| Feature | TimescaleDB | InfluxDB | Raw Postgres |
|---|---|---|---|
| SQL Support | Full SQL | InfluxQL/Flux | Full SQL |
| Compression | 15-20x | 10-45x | 1x (none) |
| Write speed | ~High | ~Very High | Medium |
| Cardinality | High (any column) | Tag-limited | Unlimited |
| Joins | Yes (SQL) | Limited | Yes |
| Existing tooling | All Postgres tools | InfluxDB-specific | All Postgres tools |
| ACID | Yes | Partial | Yes |
| Use case | SQL-native teams | Metrics/IoT focused | Already on Postgres |

---

## Apache Druid

### Real-Time Analytics TSDB

Druid is designed for **sub-second OLAP queries on large datasets**, combining real-time ingestion with historical data serving. Think of it as a system for "I want to answer any analytics question about my event data instantly."

```
DRUID ARCHITECTURE
──────────────────

                    ┌────────────────────┐
                    │   Data Sources     │
                    │  Kafka / S3 / HDFS │
                    └─────────┬──────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
              ▼               ▼               ▼
     ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
     │   Overlord   │ │  Coordinator │ │    Router    │
     │  (indexing   │ │  (segment    │ │  (query      │
     │   tasks)     │ │   mgmt)      │ │   routing)   │
     └──────┬───────┘ └──────┬───────┘ └──────┬───────┘
            │                │                │
            ▼                ▼                │
     ┌──────────────┐ ┌──────────────┐       │
     │  MiddleManager│ │  Historical  │       │
     │  (real-time  │ │  (serves old │◄──────┘
     │   ingestion) │ │   segments)  │  query
     └──────┬───────┘ └──────────────┘
            │                ▲
            └────────────────┘
              segments handed off after
              real-time window closes
     
     ┌──────────────┐
     │   Broker     │  Query fan-out to Historical + MiddleManager
     │              │  Merges results, returns to Router
     └──────────────┘

     ┌──────────────┐
     │  Zookeeper   │  Cluster coordination, segment assignment
     │  / Metadata  │
     └──────────────┘
```

### Druid Segments and Roll-Up

Druid's killer feature is **roll-up** — aggregating data at ingestion time:

```
PRE-AGGREGATION (ROLL-UP)
──────────────────────────

Raw events arriving:
  t=10:00:01, country=US, browser=Chrome, impressions=1, clicks=0
  t=10:00:02, country=US, browser=Chrome, impressions=1, clicks=1
  t=10:00:03, country=US, browser=Firefox, impressions=1, clicks=0
  t=10:00:45, country=US, browser=Chrome, impressions=1, clicks=0
  t=10:01:12, country=EU, browser=Chrome, impressions=1, clicks=1

After roll-up at 1-minute granularity:
  t=10:00, country=US, browser=Chrome,  impressions=3, clicks=1, count=3
  t=10:00, country=US, browser=Firefox, impressions=1, clicks=0, count=1
  t=10:01, country=EU, browser=Chrome,  impressions=1, clicks=1, count=1

Result: 5 rows → 3 rows (40% reduction in this example)
In practice: 100:1 to 1000:1 reduction for high-cardinality event streams

Tradeoff: You MUST pre-decide aggregation granularity
  Can't go back to per-second if you rolled up to per-minute
  Solution: Keep raw data in S3, Druid holds rolled-up segments
```

### Druid Segment Internals

```
DRUID SEGMENT STRUCTURE
────────────────────────

Each segment covers a time interval (e.g., 1 hour):
┌────────────────────────────────────────────────┐
│  Segment: datasource=ads, interval=10:00-11:00  │
│                                                 │
│  Timestamp column: sorted, compressed           │
│                                                 │
│  Dimension columns (for grouping/filtering):    │
│   country: dictionary-encoded + bitmap index    │
│     dictionary: {US:0, EU:1, JP:2}              │
│     bitmaps: US→[1,1,0,1,...], EU→[0,0,1,0,...] │
│                                                 │
│  Metric columns (for aggregation):              │
│   impressions: LZ4-compressed int array         │
│   clicks: LZ4-compressed int array              │
│                                                 │
│  Bitmap indexes enable instant filtering:       │
│   "country=US AND browser=Chrome"               │
│   → AND(bitmap_US, bitmap_Chrome)               │
│   → [1,0,0,1,...] (matching rows)               │
│   → O(n/64) with 64-bit SIMD bitwise ops        │
└────────────────────────────────────────────────┘
```

---

## ClickHouse

### Columnar OLAP for Extreme Scale

ClickHouse is an open-source columnar database built by Yandex, now widely used for analytics at extreme scale. Cloudflare processes over **1 trillion events per day** using ClickHouse.

### Why Columnar Storage Wins for Analytics

```
ROW vs COLUMN STORAGE
──────────────────────

Row storage (Postgres, MySQL):
┌────────────────────────────────────────────────────────┐
│ [t=1000][host=web-01][region=us][cpu=87][mem=62][disk=45]│
│ [t=1010][host=web-01][region=us][cpu=85][mem=63][disk=45]│
│ [t=1020][host=web-02][region=eu][cpu=71][mem=55][disk=38]│
└────────────────────────────────────────────────────────┘
Query: SELECT avg(cpu) FROM metrics WHERE time > 1000
Must read EVERY byte of every row, even fields not needed.

Column storage (ClickHouse):
┌──────────────────────────────────────────────────────────┐
│ timestamps: [1000, 1010, 1020, ...]   ← read only this   │
│ hosts:      [web-01, web-01, web-02, ...]                 │
│ regions:    [us, us, eu, ...]                             │
│ cpu:        [87, 85, 71, ...]         ← and this         │
│ memory:     [62, 63, 55, ...]         ← not this         │
│ disk:       [45, 45, 38, ...]         ← not this         │
└──────────────────────────────────────────────────────────┘
Read only the columns you need → 10-100x less I/O for selective queries

Additional benefit: Same data type in column → much better compression
  [87, 85, 71, 88, 90, 87, 83] vs mixed-type rows
  Delta encoding: [87, -2, -14, +17, +2, -3, -4]
  → Smaller values → better LZ4/ZSTD compression
```

### ClickHouse MergeTree Engine

```
MERGETREE INTERNALS
────────────────────

Table creation:
CREATE TABLE metrics (
  time     DateTime,
  host     LowCardinality(String),
  region   LowCardinality(String),
  cpu      Float32,
  memory   Float32
) ENGINE = MergeTree()
  PARTITION BY toYYYYMM(time)
  ORDER BY (host, time)
  TTL time + INTERVAL 90 DAY;

Data Parts (analogous to Druid segments):
  Each INSERT creates a new "part" (sorted by ORDER BY key)
  Background merges combine parts → fewer, larger parts
  Similar to LSM-tree compaction

┌──────────────────────────────────────────────────┐
│  Part 1: [web-01,t=1000]..[web-02,t=1020]        │
│  Part 2: [web-01,t=1030]..[web-03,t=1050]        │
│       ↓ (background merge)                       │
│  Part 3: [web-01,t=1000]..[web-03,t=1050]        │
│          (sorted, compressed, indexed)            │
└──────────────────────────────────────────────────┘

Primary key (sparse index):
  Stores every 8192nd row's key value (not every row)
  → 1 billion rows → ~122K index entries (fits in RAM)
  → Binary search → read ~8192 rows → find exact rows

Skipping indexes:
  CREATE INDEX cpu_minmax ON metrics TYPE minmax GRANULARITY 4;
  → Stores min/max cpu per 4 granules (4×8192 = 32768 rows)
  → Query "WHERE cpu > 95" → skip entire granules below 95
```

### How Cloudflare Uses ClickHouse at 1T Events/Day

Cloudflare handles ~1 trillion HTTP requests per day, logging each one for analytics:

```
CLOUDFLARE CLICKHOUSE ARCHITECTURE
────────────────────────────────────

Edge nodes (200+ PoPs globally)
     │
     │ Logpush (batched, compressed)
     ▼
┌─────────────────────┐
│   Kafka Cluster     │  Buffer for ingestion spikes
│  (~1TB/sec at peak) │
└──────────┬──────────┘
           │
    ┌──────┴──────┐
    │             │
    ▼             ▼
┌────────┐  ┌────────┐
│ CH     │  │ CH     │  ClickHouse shards
│ Shard 1│  │ Shard 2│  Each shard = replica set
│ Replica│  │ Replica│
└────────┘  └────────┘
    ... 100s of shards ...

Key design decisions:
1. ReplicatedMergeTree: synchronous replication via ZooKeeper
2. Distributed table: routes queries across shards
3. Materialized views: pre-aggregate for common queries
4. TTL: auto-delete data older than 30 days
5. Tiered storage: SSD for recent 7 days, HDD for older data

Query example (1T rows):
SELECT
  toStartOfHour(time) AS hour,
  edge_colo,
  countIf(status >= 500) AS errors,
  count() AS total,
  errors / total AS error_rate
FROM http_logs
WHERE time >= now() - INTERVAL 24 HOUR
GROUP BY hour, edge_colo
ORDER BY hour DESC

Execution: Parallel across all shards, each shard scans
its columnar data, results merged at coordinator
→ Sub-second response on 24 hours of 1T daily events
```

### ClickHouse vs Druid vs TimescaleDB

| Dimension | ClickHouse | Apache Druid | TimescaleDB |
|---|---|---|---|
| Query language | SQL | SQL (Druid SQL) | Full PostgreSQL SQL |
| Ingestion model | Batch/streaming | Real-time + batch | Any (via Postgres) |
| Pre-aggregation | Materialized views | Roll-up at ingest | Cont. aggregates |
| Typical use case | Analytics, logs | Real-time OLAP | Metrics, DevOps |
| Joins | Yes (large table joins) | Limited | Full SQL joins |
| Operational complexity | Medium | High | Low (Postgres ext.) |
| Compression | 5-10x | 3-5x (rolled up) | 15-20x |
| Max query scale | Petabytes | Hundreds of TB | Tens of TB |

---

## Data Compression Techniques

### Why Compression Matters Enormously

At 1M data points/second × 8 bytes/point = 8 MB/sec = 480 MB/min = ~700 GB/day. Good compression reduces this by 10-100x, turning a $100K/month storage bill into $1K/month.

### Delta Encoding

Timestamps in time series increment by the same value repeatedly:

```
RAW TIMESTAMPS (int64, 8 bytes each)
─────────────────────────────────────
1719792000
1719792010
1719792020
1719792030
1719792040

DELTA ENCODING (first-order differences)
──────────────────────────────────────────
Base: 1719792000 (store once, 8 bytes)
Deltas: [10, 10, 10, 10]  ← all same!

With run-length encoding: (10, count=4) → 2 values instead of 4
With varint encoding: 10 fits in 1 byte vs 8 bytes raw

For values with jitter:
[10, 11, 9, 10, 10, 12, 9]
Delta-of-delta (second order):
  [11-10, 9-11, 10-9, 10-10, 12-10, 9-12]
= [1, -2, 1, 0, 2, -3]
These small values need very few bits (zigzag varint: 2-3 bits each!)
```

### Gorilla Compression (Facebook, 2015)

Facebook's Gorilla paper revolutionized float time series compression. The key insight: consecutive float values in a metric rarely change dramatically — neighboring values share many bits.

```
GORILLA XOR COMPRESSION
─────────────────────────

Two consecutive float64 values (IEEE 754):
  v1 = 87.3  = 0 10000000101 0101110011001100110011001100110011001101
  v2 = 85.1  = 0 10000000101 0101010001100110011001100110011001100110

XOR(v1, v2)  = 0 00000000000 0000100010111110110110110110110110110111
               └──────────┘ └─────────────────────────────────────┘
               leading zeros     meaningful bits      trailing zeros
               (28 bits)         (28 bits)            (8 bits)

Gorilla encoding:
  If XOR == 0: write 1 bit "0" (value unchanged)
  Else:
    Write 1 bit "1" (value changed)
    If leading/trailing zeros same as prev block:
      Write 1 bit "0" + just the meaningful bits
    Else:
      Write 1 bit "1" + 5 bits leading zeros + 6 bits length + meaningful bits

Real-world compression: 1.37 bytes per (timestamp, value) pair
  vs 16 bytes raw = 11.7x compression

Pseudocode:
─────────────
function gorilla_compress(values):
    output = BitWriter()
    prev_xor = 0
    prev_leading = 0
    prev_trailing = 0
    
    output.write_bits(values[0], 64)  # First value stored raw
    
    for i in range(1, len(values)):
        xor = float_to_bits(values[i]) XOR float_to_bits(values[i-1])
        
        if xor == 0:
            output.write_bit(0)  # Same as previous
        else:
            output.write_bit(1)
            leading  = count_leading_zeros(xor)
            trailing = count_trailing_zeros(xor)
            meaningful_bits = 64 - leading - trailing
            
            if leading >= prev_leading and trailing >= prev_trailing:
                output.write_bit(0)  # Reuse block structure
                # Write only meaningful bits
                output.write_bits(xor >> trailing, prev_meaningful_bits)
            else:
                output.write_bit(1)
                output.write_bits(leading, 5)
                output.write_bits(meaningful_bits, 6)
                output.write_bits(xor >> trailing, meaningful_bits)
                prev_leading = leading
                prev_trailing = trailing
    
    return output.finalize()
```

### Dictionary Encoding for Labels

String labels (host names, regions, service names) repeat endlessly:

```
Raw tag storage:
  "host=web-01"  × 1,000,000 occurrences = 11 bytes × 1M = 11 MB
  "host=web-02"  × 1,000,000 occurrences = 11 bytes × 1M = 11 MB

Dictionary encoding:
  Dictionary: {"web-01": 0, "web-02": 1, ...}
  Stored values: [0, 0, 0, ..., 1, 1, 1, ...]
  
  With 100 unique hosts, 16M occurrences:
  Dictionary: 100 × 8 bytes = 800 bytes
  Values: 16M × 1 byte (fits in uint8) = 16 MB
  → Negligible overhead vs 176 MB raw
  → Further RLE compressible: run of same host value
```

### Run-Length Encoding (RLE)

```
Repeated label values benefit enormously from RLE:

Unsorted raw:
  [web-01, web-02, web-01, web-02, ...] → hard to compress

Sorted by (host, time) — as ClickHouse/Druid do:
  [web-01×1000000, web-02×1000000, web-03×1000000]
  → RLE: [(web-01, 1M), (web-02, 1M), (web-03, 1M)]
  → 3 entries instead of 3 million
  → This is why column ordering in MergeTree matters so much
```

### Compression Stack in Practice

```
COMPRESSION LAYERS IN CLICKHOUSE
──────────────────────────────────

Raw data: 1TB
  │
  ▼ Dictionary encoding for strings
0.1TB (strings mostly repeated, 10x reduction)
  │
  ▼ Delta/delta-of-delta for timestamps + int values
0.02TB (timestamps highly predictable, 5x reduction)
  │
  ▼ Gorilla XOR for float values
0.01TB (floats change slowly, 2x reduction)
  │
  ▼ LZ4 / ZSTD block compression (final pass)
0.005TB (catch any remaining patterns)
  │
  ▼
Final: 0.005TB → 200x compression ratio total
```

---

## Downsampling and Retention Policies

### The Core Problem

You can't keep raw 10-second samples forever. At 1M metrics × 6 samples/min = 6M data points/min = 8.64B data points/day. Storing 1 year of raw data = 3.15 **trillion** data points. At 2 bytes each (compressed), that's 6.3 TB — but at 1M metrics, likely 50TB+.

### Retention Policy Strategy

```
DATA LIFECYCLE (typical production setup)
──────────────────────────────────────────

Time                  Resolution      Storage Tier    Retention
────────────────────────────────────────────────────────────────
Last 1 hour    →    Raw (10s)         RAM (head)      1 hour
Last 24 hours  →    Raw (10s)         SSD/NVMe        24 hours
Last 7 days    →    Raw (10s)         HDD             7 days
7-30 days      →    5-min averages    HDD             30 days
30d - 6 months →    1-hour averages   HDD/S3          6 months
6m - 2 years   →    1-day averages    S3              2 years
> 2 years      →    Weekly averages   S3 Glacier      Forever

Total storage: ≈ 1/50th of storing everything at raw resolution
```

### Downsampling Algorithms

```
DOWNSAMPLING OPTIONS
─────────────────────

1. Mean (most common for smooth metrics):
   [87, 85, 91, 88, 89, 90] → mean = 88.3
   Problem: Hides spikes! A 1-second spike at 100% averaged over 5min = ~1.3% increase

2. Max (for capacity planning — keeps spike information):
   [87, 85, 91, 88, 89, 90] → max = 91

3. Min (for SLA tracking — worst-case low values):
   [87, 85, 91, 88, 89, 90] → min = 85

4. Last (for gauge metrics):
   [87, 85, 91, 88, 89, 90] → last = 90

5. Sum (for counters — total requests in window):
   [100, 150, 120, 200, 180, 90] → sum = 840

6. Percentiles (for latency):
   Can't compute exact P99 from aggregated data without all values!
   Workaround: HDR Histogram or t-digest structures at ingestion time

LTTB (Largest Triangle Three Buckets) for visualization:
  When rendering 1000 data points on a 500px chart,
  LTTB downsamples while preserving visual shape
  Better than naive averaging for display purposes
```

### InfluxDB Retention Policies and Continuous Queries

```sql
-- Create a retention policy (keeps data for 7 days, replicated 1x)
CREATE RETENTION POLICY "one_week" ON "mydb" 
  DURATION 7d REPLICATION 1 DEFAULT;

-- Create a longer RP for aggregated data
CREATE RETENTION POLICY "one_year" ON "mydb"
  DURATION 52w REPLICATION 1;

-- Continuous Query: automatically downsamples every hour
CREATE CONTINUOUS QUERY "downsample_cpu_hourly" ON "mydb"
RESAMPLE EVERY 1h FOR 2h
BEGIN
  SELECT
    mean(value) AS mean,
    max(value)  AS max,
    min(value)  AS min
  INTO "mydb"."one_year"."cpu_hourly"
  FROM "mydb"."one_week"."cpu_usage"
  GROUP BY time(1h), host, region
END;
```

### Prometheus Recording Rules for Downsampling

```yaml
# prometheus/rules/recording.yml
groups:
  - name: downsampling
    interval: 1m
    rules:
      # Pre-compute 5-minute rate (expensive to compute at query time)
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
      
      # Pre-compute hourly CPU average per host
      - record: instance:cpu_usage:avg1h
        expr: avg_over_time(cpu_usage_percent[1h])
```

### Thanos for Long-Term Prometheus Storage

```
THANOS ARCHITECTURE (Prometheus + Long-term Storage)
──────────────────────────────────────────────────────

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ Prometheus 1│    │ Prometheus 2│    │ Prometheus 3│
│  (region A) │    │  (region B) │    │  (region C) │
└──────┬──────┘    └──────┬──────┘    └──────┬──────┘
       │  Thanos Sidecar  │                  │
       ▼                  ▼                  ▼
┌─────────────────────────────────────────────────┐
│              Object Store (S3/GCS)              │
│         2-hour blocks uploaded continuously     │
└─────────────────────────────────────────────────┘
       ▲                  ▲
       │   Thanos Store   │ (reads from object store)
       │                  │
┌─────────────────────────────────────────────────┐
│              Thanos Querier                     │
│   Fan-out queries to Prometheus + Store nodes   │
│   Deduplicates results (same metric, 2 sources) │
└─────────────────────────────────────────────────┘
       │
       ▼ PromQL queries (years of history)
┌─────────────────┐
│    Grafana      │
└─────────────────┘

Thanos Compactor: Runs downsampling on object store
  raw → 5m resolution (after 40h)
  5m  → 1h resolution (after 10d)
```

---

## Cardinality Explosion

### The Problem That Kills Prometheus

Cardinality is the number of unique time series. In Prometheus, each unique combination of (metric_name + all label values) is one series:

```
http_requests_total{method="GET", status="200", handler="/api/users"}
http_requests_total{method="GET", status="404", handler="/api/users"}
http_requests_total{method="POST", status="200", handler="/api/orders"}
...

Total series = |methods| × |status_codes| × |handlers|
            = 5 × 10 × 100 = 5,000 series  ← manageable

But add user_id label:
= 5 × 10 × 100 × 1,000,000_users = 5 BILLION series ← system collapse
```

### Why Cardinality Kills Prometheus

```
CARDINALITY IMPACT
───────────────────

Prometheus head block keeps all active series in RAM:
  Each series in memory ≈ 700 bytes (labels + chunk head)
  1M series:   700 MB RAM  ← OK
  10M series:  7 GB RAM    ← Getting expensive
  100M series: 70 GB RAM   ← Dedicated server
  1B series:   700 GB RAM  ← Impossible on single node

Index operations O(n) with cardinality:
  Posting list intersection for query
  Series lookup for scrape label hash
  → At 10M series, scrape cycle takes minutes vs seconds

Chunk creation overhead:
  Each new series creates new in-memory chunk
  High churn (pod restarts create new series) → GC pressure

Metric: prometheus_tsdb_head_series
  Healthy: < 1M
  Warning: 1M-10M
  Critical: > 10M
```

### Common Cardinality Anti-Patterns

```
ANTI-PATTERN 1: User/Session IDs as Labels
───────────────────────────────────────────
# BAD - unbounded cardinality
http_requests_total{user_id="u_12345678", session="sess_abc"}

# GOOD - aggregate at instrumentation layer
http_requests_total{user_type="premium", endpoint="/checkout"}


ANTI-PATTERN 2: Request IDs / Trace IDs
─────────────────────────────────────────
# BAD - every request creates new series
http_duration_seconds{trace_id="abc123def456"}

# GOOD - use distributed tracing (Jaeger/Zipkin) for this, not metrics


ANTI-PATTERN 3: Unbounded Error Messages
──────────────────────────────────────────
# BAD - SQL queries, error messages, URLs as labels
db_errors_total{query="SELECT * FROM users WHERE id=12345"}

# GOOD - categorize errors
db_errors_total{error_type="constraint_violation", table="users"}


ANTI-PATTERN 4: Kubernetes Pod Names (with hash suffixes)
───────────────────────────────────────────────────────────
# BAD - pod names change on every deploy
cpu_usage{pod="nginx-deployment-7d9f8b5c4-xk9p2"}

# GOOD - Prometheus relabeling to drop pod suffix
# pod="nginx-deployment-7d9f8b5c4-xk9p2" → deployment="nginx-deployment"
```

### Cardinality Limiting Strategies

```yaml
# Prometheus: Limit samples per scrape
scrape_configs:
  - job_name: 'my-app'
    sample_limit: 10000   # Drop scrape if > 10K samples

# Prometheus: Label drop via relabeling
relabel_configs:
  - source_labels: [__name__]
    regex: 'go_.*'        # Drop all Go runtime metrics
    action: drop
  
  - source_labels: [pod]
    regex: '(.*)-[a-z0-9]{5}-[a-z0-9]{5}'
    target_label: deployment
    replacement: '$1'     # Extract deployment name from pod name
    
  - action: labeldrop
    regex: 'pod'          # Remove raw pod label after extraction

# InfluxDB: Series cardinality limit
[data]
  max-series-per-database = 1000000
  max-values-per-tag = 100000
```

---

## How Datadog Handles Billions of Metrics

### Scale Context

Datadog ingests hundreds of billions of metrics per day from millions of hosts across thousands of customers. This is multi-tenant, requires customer isolation, and must support queries with SLAs.

### Datadog's Architecture (Inferred from Public Talks)

```
DATADOG METRICS INGESTION PIPELINE
────────────────────────────────────

Agent (on customer host)
  │  Aggregates locally (10s intervals)
  │  Reports via dogstatsd UDP
  ▼
┌──────────────────────┐
│  Intake API Layer    │  Nginx + Go services
│  (globally load bal.)│  Rate limiting, auth, validation
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│    Kafka             │  Durable buffer, fan-out
│  (per-region)        │  Decouples intake from storage
└──────────┬───────────┘
           │
     ┌─────┼─────┐
     │     │     │
     ▼     ▼     ▼
┌────────────────────┐
│  Metric Workers    │  Partition by metric_key hash
│  (aggregators)     │  Merge partial samples from agents
└────────┬───────────┘
         │
         ▼
┌────────────────────┐
│  Writes to TSDB    │
│  (Cassandra based) │  Custom storage built on Cassandra
│  + Redis cache     │  Recent data in Redis for fast access
└────────────────────┘
         │
         ▼
┌────────────────────┐
│  Query Service     │  Customer dashboard queries
│  + Caching layer   │  Materialized rollups per customer
└────────────────────┘
```

### Datadog's Key Design Decisions

```
1. Custom TSDB on Cassandra:
   - Cassandra's wide rows map well to time series
   - Row key: (metric_name + tags + time_bucket)
   - Column key: timestamp offset within bucket  
   - Value: compressed float
   - Enables horizontal sharding by metric key
   - Cassandra's eventual consistency is OK for metrics

2. Agent-side aggregation:
   - Agent collects at 100ms intervals
   - Reports aggregated (avg, max, min, sum, count) at 10s
   - Reduces network traffic 100x before hitting intake
   - Local buffer survives brief network outages

3. Multi-tenancy isolation:
   - Separate Kafka partitions per customer tier
   - Storage namespaced by org_id
   - Query quotas enforced per org

4. DogStatsD protocol:
   metric_name:value|type|@sample_rate|#tag1:val1,tag2:val2
   gauge:    cpu.usage:87.3|g|#host:web-01
   counter:  requests.count:1|c|#method:GET
   histogram:request.duration:0.042|h|#endpoint:/api

5. Downsampling:
   Raw: 1 second (agent)
   Stored: 10 seconds (default rollup)
   Pre-computed: 1min, 5min, 1hr, 4hr, 1day
   Per-customer continuous aggregation jobs
```

---

## How Netflix Monitors at Scale

### Netflix Atlas — 2.5 Billion Data Points Per Minute

Netflix built **Atlas** because Graphite couldn't handle their scale. Atlas is an in-memory time series database:

```
NETFLIX ATLAS ARCHITECTURE
───────────────────────────

200M+ Netflix members × multiple devices + infrastructure
= 2.5 billion data points per minute

┌─────────────────────────────────────────────────────────┐
│            ATLAS ARCHITECTURE                            │
│                                                         │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐            │
│  │  App     │   │  App     │   │  App     │            │
│  │  Nodes   │   │  Nodes   │   │  Nodes   │            │
│  └────┬─────┘   └────┬─────┘   └────┬─────┘            │
│       │              │              │                   │
│       └──────────────┼──────────────┘                   │
│                      │ push (Spectator client library)  │
│                      ▼                                  │
│  ┌─────────────────────────────────────────────────┐   │
│  │         Atlas Aggregation Layer                 │   │
│  │  Partitioned by metric hash                     │   │
│  │  Aggregates across instances of same service    │   │
│  └──────────────────┬──────────────────────────────┘   │
│                     │                                   │
│                     ▼                                   │
│  ┌─────────────────────────────────────────────────┐   │
│  │         Atlas Storage (In-Memory + S3)          │   │
│  │  Hot: 6 hours in RAM (fast queries)             │   │
│  │  Warm: 30 days on SSD                           │   │
│  │  Cold: 1 year on S3                             │   │
│  └──────────────────┬──────────────────────────────┘   │
│                     │                                   │
│                     ▼                                   │
│  ┌─────────────────────────────────────────────────┐   │
│  │         Atlas Query API (Atlas QL)              │   │
│  │  Grafana + custom dashboards                    │   │
│  └─────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────┘
```

### Netflix Atlas Key Innovations

```
1. Tag-based Dimensional Model:
   Every metric has a "name" tag + arbitrary other tags
   No separate concept of metric name vs labels (unlike Prometheus)
   name=cpu,host=web-01,region=us-east,cluster=api

2. Automatic Rollups at Ingest:
   Atlas aggregates at ingest across all instances:
   Instead of storing per-instance, store:
   - Individual series (for drill-down)
   - Pre-aggregated cluster-level stats
   
3. Step Alignment:
   Atlas forces all metrics to align to 60-second steps
   (vs Prometheus's per-scrape timestamps)
   Makes aggregation across services consistent
   "What's the request rate at exactly 10:00:00?" always answerable

4. Memory-First Architecture:
   Most queries are for recent data (last few hours)
   Keeping recent data in memory → sub-millisecond queries
   At 2.5B points/min × 6 hours × 2 bytes = ~1.8 TB RAM per cluster
   Netflix runs multiple Atlas clusters, ~200 nodes each

5. Spectator Client Library:
   Netflix OSS library for all languages
   Handles local aggregation before sending
   Reports to Atlas aggregation layer, not directly to storage
   → Reduces fan-in from millions of app instances
```

---

## Querying Time Series

### PromQL Deep Dive

```promql
# 1. Selectors
metric_name                              # All series with this name
metric_name{label="value"}              # Exact match
metric_name{label=~"val.*"}            # Regex match
metric_name{label!="value"}            # Negative match
metric_name{label!~"val.*"}            # Negative regex

# 2. Range vectors (window of samples)
http_requests_total[5m]                 # Last 5 min samples
http_requests_total[5m] offset 1h      # 5 min samples, starting 1h ago

# 3. Functions
rate(counter[5m])         # Per-second rate (handles resets)
irate(counter[5m])        # Instant rate (last 2 samples only, spiky)
increase(counter[1h])     # Total increase over 1h
delta(gauge[1h])          # Difference between first and last
avg_over_time(gauge[1h])  # Average of gauge values over window
changes(gauge[1h])        # Number of times value changed

# 4. Aggregation operators
sum(metric)                             # Sum across all series
avg(metric)                             # Average
max(metric)                             # Maximum
min(metric)                             # Minimum
count(metric)                           # Number of series
topk(5, metric)                         # Top 5 series
bottomk(3, metric)                      # Bottom 3 series
quantile(0.95, metric)                  # 95th percentile across series

# 5. Grouping
sum by (job, instance) (metric)        # Group by labels
sum without (pod) (metric)             # Group by all except pod

# 6. Binary operations
metric_a / metric_b                     # Division (element-wise)
metric_a + on(label) metric_b          # Join on specific label
metric_a * ignoring(label) metric_b    # Ignore label in matching

# 7. Practical alerting queries
# Alert if error rate > 5% for 5 minutes
sum(rate(errors[5m])) / sum(rate(requests[5m])) > 0.05

# Alert if P99 latency > 500ms
histogram_quantile(0.99, rate(request_duration_bucket[5m])) > 0.5

# Alert if predicted disk full in 4 hours
predict_linear(node_filesystem_free_bytes[1h], 4*3600) < 0

# Week-over-week comparison (detect anomalies)
rate(requests[5m]) / rate(requests[5m] offset 7d) > 1.5  # 50% spike vs last week
```

### InfluxQL vs Flux

```sql
-- InfluxQL (v1.x, SQL-like)
SELECT mean("cpu") AS "avg_cpu"
FROM "system"."autogen"."cpu"
WHERE time >= '2024-01-01' AND time < '2024-01-02'
  AND "host" = 'web-01'
GROUP BY time(5m), "host"
FILL(0)

-- Flux (v2.x, functional pipeline language)
from(bucket: "mydb/autogen")
  |> range(start: -1h)
  |> filter(fn: (r) => r._measurement == "cpu")
  |> filter(fn: (r) => r.host == "web-01")
  |> aggregateWindow(every: 5m, fn: mean)
  |> yield(name: "mean_cpu")

-- Flux join (not possible in InfluxQL)
cpu = from(bucket: "mydb") |> range(start: -1h) |> filter(fn: r => r._measurement == "cpu")
mem = from(bucket: "mydb") |> range(start: -1h) |> filter(fn: r => r._measurement == "mem")
join(tables: {cpu: cpu, mem: mem}, on: ["_time", "host"])
```

### TimescaleDB SQL for Time Series

```sql
-- 5-minute averages with gap filling
SELECT
  time_bucket_gapfill('5 minutes', time) AS bucket,
  host,
  interpolate(avg(cpu_usage)) AS avg_cpu
FROM metrics
WHERE time >= NOW() - INTERVAL '1 day'
  AND host = 'web-01'
GROUP BY bucket, host
ORDER BY bucket;

-- Moving average (7-day rolling window)
SELECT
  time,
  host,
  cpu_usage,
  avg(cpu_usage) OVER (
    PARTITION BY host
    ORDER BY time
    RANGE BETWEEN INTERVAL '7 days' PRECEDING AND CURRENT ROW
  ) AS rolling_7d_avg
FROM metrics
ORDER BY host, time;

-- Find top 10 busiest hours this week
SELECT
  time_bucket('1 hour', time) AS hour,
  sum(http_requests) AS total_requests
FROM app_metrics
WHERE time >= date_trunc('week', NOW())
GROUP BY hour
ORDER BY total_requests DESC
LIMIT 10;

-- Anomaly detection: values more than 2 stddev from mean
WITH stats AS (
  SELECT
    host,
    avg(cpu_usage) AS mean_cpu,
    stddev(cpu_usage) AS stddev_cpu
  FROM metrics
  WHERE time >= NOW() - INTERVAL '1 day'
  GROUP BY host
)
SELECT m.time, m.host, m.cpu_usage
FROM metrics m
JOIN stats s ON m.host = s.host
WHERE m.time >= NOW() - INTERVAL '1 hour'
  AND ABS(m.cpu_usage - s.mean_cpu) > 2 * s.stddev_cpu;
```

### Comparison: Query Languages

| Feature | PromQL | InfluxQL | Flux | TimescaleDB SQL |
|---|---|---|---|---|
| Joins | No (vector matching only) | No | Yes | Full SQL joins |
| Window functions | Limited | No | Yes | Full SQL windows |
| Learning curve | Medium | Low (SQL-like) | High | Low (standard SQL) |
| Streaming/alerts | Native (Alertmanager) | CQ | Tasks | External tools |
| Math on series | Yes (operators) | Limited | Yes | Yes (SQL math) |
| Cross-measurement | Via recording rules | Limited | Yes (join) | Yes (JOIN) |

---

## 🤖 AGENT DISCUSSION

**Q1: Why does InfluxDB separate "tags" from "fields" when both are metadata attached to a data point?**

A: Tags are **indexed** (stored in the inverted index for fast filtering) while fields are **not indexed** (stored only in the data blocks). This is a fundamental performance trade-off. If every piece of metadata were indexed, cardinality explodes and index maintenance becomes the bottleneck. In practice: use tags for things you filter or group by (host, region, service); use fields for the actual measurements (cpu=87.3, free_mem=4096). A common mistake is putting high-cardinality data like request IDs in tags — this will crash InfluxDB's index. The TSM engine can handle unlimited tag values as fields, but indexed tags must stay manageable (ideally < 100K unique values per tag key).

**Q2: Prometheus uses a pull model, but at massive scale (10K targets), how does scraping itself not become the bottleneck?**

A: Several mitigation strategies exist. First, **sharding**: Prometheus federation or Thanos sidecar means multiple Prometheus instances each scrape a subset of targets. With 10K targets at 15s intervals, a single Prometheus needs to complete ~667 scrapes/second — typically fine with goroutine-per-scrape concurrency. Second, **horizontal scaling**: In large deployments (Cortex, Thanos, VictoriaMetrics), scraping is distributed across multiple Prometheus agents (Prometheus agent mode) that write remotely to a centralized store. Third, **scrape interval tuning**: Not every metric needs 15s resolution. Infrastructure metrics can be 60s, while SLI metrics might need 5s. The goroutine pool for scraping scales to thousands of concurrent scrapes efficiently.

**Q3: What happens in Prometheus when a counter resets (pod restart)?**

A: Counters are monotonically increasing. When a pod restarts, the counter resets to 0. The `rate()` function in PromQL detects this: if `current_value < previous_value`, it assumes a reset occurred and adds `previous_value` to `current_value` before computing the rate. This means `rate()` always returns a non-negative value. However, `irate()` (which only looks at the last two samples) can return 0 or appear to "miss" the traffic during the restart gap. For alerting, always use `rate()` over a window larger than the scrape interval. The staleness mechanism (stale marker injected after a scrape disappears) also ensures old series don't "bleed" into new pod series.

**Q4: ClickHouse has a concept of "granules" with a sparse primary index. Walk through how this enables efficient querying on a 1-trillion-row table.**

A: ClickHouse's primary index stores the first key value of every 8,192 rows (one "granule"). For a table `ORDER BY (host, time)` with 1 trillion rows, the primary index has ~122 million entries — likely 5-10 GB, fitting in RAM. For query `WHERE host='web-01' AND time BETWEEN t1 AND t2`: Step 1, binary search the index for `host='web-01'` boundaries → identifies a range of granules. Step 2, within that range, binary search for `time BETWEEN t1 AND t2` → narrows to specific granules. Step 3, read only those granules (8,192 rows each) from disk. Step 4, within each granule, filter rows. If web-01 has 10 million rows matching the time range, ClickHouse reads only those ~1,222 granules (10M/8192) out of ~122M total granules — 0.001% of data. Additional skipping indexes (minmax, bloom filter) can eliminate even more granules before reading.

**Q5: TimescaleDB claims 15-20x compression. How does this compare to InfluxDB's claimed 45x compression, and what explains the difference?**

A: The difference is in what's being compared. TimescaleDB compresses vs uncompressed Postgres row storage (which has significant overhead: MVCC headers, alignment padding, null bitmaps). InfluxDB compares against raw binary representation. If you compare both against the same raw data, the gap narrows significantly. TimescaleDB uses columnar compression (delta-of-delta + Simple-8b for timestamps, Gorilla XOR for floats, dictionary + RLE for strings) achieving 10-50x depending on data characteristics. InfluxDB TSM uses similar algorithms. The actual comparison depends heavily on data: high-cardinality data with many unique series benefits less from compression (more distinct values = harder to compress), while regular/periodic metrics with few unique hosts compress extremely well. In practice, both systems achieve 10-30x for typical production workloads.

**Q6: What is the "out-of-order write" problem, and how do different TSDBs handle it?**

A: Out-of-order writes occur when data arrives with timestamps earlier than recently written data — due to network delays, buffering, agent restarts, or distributed clock skew. Prometheus v2 TSDB originally rejected all out-of-order samples. Prometheus v2.39+ (2022) added experimental out-of-order support with a configurable "out-of-order time window" (default 30 minutes). InfluxDB uses a write cache that accepts data within its "write-ahead" window and sorts on flush. TimescaleDB uses Postgres's standard insertion, which accepts data in any order (indexes handle ordering). ClickHouse accepts data in any order but the MergeTree background merge sorts it by the ORDER BY key, making out-of-order inserts slightly less efficient but still functional. The key insight: systems that use LSM-tree-inspired approaches (InfluxDB TSM, Prometheus TSDB) have more complexity handling out-of-order because their write path assumes temporal ordering.

**Q7: How does Gorilla compression handle float values that change dramatically between samples (like stock prices during a crash)?**

A: When floats change significantly, XOR produces large values with many meaningful bits — the compression ratio degrades toward raw storage. In the worst case (all bits different), Gorilla adds ~2 bits of overhead per sample (control bits) — slightly worse than raw. For stock tick data with large jumps, Gorilla typically achieves only 2-4x compression instead of 10-12x for smooth metrics. Production systems address this with: (1) **Chimp compression** (2022 paper) — improves on Gorilla for financial data by using leading zero count from previous XOR rather than absolute position, achieving better compression on volatile data. (2) **Application-level quantization** — round floats to 2 decimal places before storage. (3) **Separate encoding paths** — detect high-volatility series and use different compression. Facebook's original Gorilla paper acknowledged this limitation and noted their production data (server metrics) happened to be very smooth.

**Q8: At what cardinality does Prometheus become unmanageable, and what's the migration path?**

A: Prometheus begins struggling above 10M active series and becomes essentially unmanageable above 50M on a single node. The migration paths: (1) **Thanos**: Deploy Prometheus replicas that each handle a subset of targets, use Thanos Querier for global view. Scales to ~100M series across cluster. (2) **Cortex/Mimir**: Fully sharded, multi-tenant Prometheus-compatible system. Splits ingestion, storage, and querying into separate horizontally scalable components. Scales to billions of series. (3) **VictoriaMetrics**: Single-node handles 50M+ series (more efficient than Prometheus); cluster version scales further. Drop-in PromQL-compatible replacement. (4) **Grafana Mimir**: Grafana Labs' Cortex fork, what Grafana Cloud uses internally. Supports 1B+ series across cluster. Migration involves changing `remote_write` endpoint from Prometheus to the new system and gradually shifting storage.

**Q9: How does Apache Druid's "historical node" vs "middle manager" architecture enable real-time queries without sacrificing historical query speed?**

A: Druid separates ingestion and serving concerns. Middle Managers run real-time ingestion tasks — they consume from Kafka, aggregate into in-memory segments, and serve queries for recent data (last few hours). Historical Nodes serve immutable "published" segments stored in deep storage (S3). When a real-time segment is complete (e.g., 1 hour window closed), the Middle Manager publishes it to S3 and Zookeeper announces it. Historical Nodes download and load the segment. The Broker fans out any query to: (a) the relevant Historical Nodes for historical ranges and (b) Middle Managers for the real-time range. Results are merged. The key insight: Historical Nodes can serve queries with high parallelism and caching because their data never changes. Middle Managers handle the hot path but have smaller, partially-indexed segments. This dual-path architecture is why Druid excels at "query this morning's events AND all of 2023 with sub-second response."

**Q10: What is the "tombstone" mechanism in Prometheus, and why can't Prometheus actually delete individual data points efficiently?**

A: Prometheus's immutable block architecture means data in closed blocks can't be modified. When you call the delete API (`/api/v1/admin/tsdb/delete_series`), Prometheus writes a "tombstone file" in the block directory that records deleted time ranges. Queries check tombstones and skip matching data — a kind of "soft delete." The actual data is only removed during the next compaction cycle when the compactor creates new blocks excluding tombstoned data. This has several implications: (1) deleted data still consumes disk space until compaction; (2) compaction is expensive (reads all data, rewrites it); (3) GDPR deletion requests are difficult to fulfill immediately. For regulatory compliance, some organizations store sensitive metrics in separate blocks with shorter retention, or use Thanos Compact which can efficiently rewrite blocks with tombstones applied.

**Q11: How does Facebook's Gorilla system handle node failures for a purely in-memory TSDB?**

A: Gorilla uses several durability mechanisms despite being in-memory. First, each time series is written to a **checkpoint** in Flash/SSD periodically. Second, all writes go to a **streaming log** (similar to WAL) on disk. On recovery, the checkpoint provides a baseline and the log replays from that point. Third, **replication**: each shard is stored on two Gorilla hosts. When a primary fails, the secondary takes over. Since the entire dataset fits in RAM (2 hours of data at Facebook scale), recovery from replica or checkpoint is fast (minutes, not hours). The system accepts some data loss risk (few minutes if both primary and secondary fail simultaneously) because the use case (operational monitoring) can tolerate occasional gaps — better than paying for full durability overhead. This is a deliberate trade-off: durability guarantees appropriate for operational data, not financial ledgers.

**Q12: How does ClickHouse achieve column compression ratios beyond what standard algorithms like LZ4 provide?**

A: ClickHouse uses a codec pipeline that applies domain-specific transformations before general-purpose compression. For a column of timestamps: (1) `Delta` codec computes differences between consecutive values. (2) `DoubleDelta` computes delta-of-delta (for non-uniform timestamps). (3) `Gorilla` applies XOR compression for floats. (4) `T64` transposes 64 64-bit values into 64-bit slices and strips leading zeros. After these transformations, the output is fed into `LZ4` or `ZSTD`, which finds much more regularity to compress. Example: a timestamp column of Unix epochs at 1-second intervals is highly compressible after Delta (all deltas = 1), LZ4 then compresses a run of identical bytes to near zero. The codec is specified per-column: `time DateTime CODEC(DoubleDelta, ZSTD(1))`, `cpu Float32 CODEC(Gorilla, LZ4)`.

**Q13: In Prometheus's histogram metric type, why can't you compute exact percentiles, and what are the alternatives?**

A: Prometheus histograms pre-aggregate into user-defined buckets at instrumentation time: `le="0.1"` means "requests completing in ≤ 0.1 seconds." The `histogram_quantile()` function interpolates within the bucket containing the percentile. If P99 falls in bucket `[0.5, 1.0)`, the function assumes uniform distribution within that bucket — which introduces error. The error magnitude depends on bucket width and actual distribution. Alternatives: (1) **More granular buckets** — add `le="0.6", le="0.7", le="0.8"` etc., but this increases time series count (each bucket = one series). (2) **Summary metric type** — computes exact quantiles on the client side before reporting. Drawback: can't aggregate summaries across instances (can't add client-side percentiles together). (3) **DDSketch** — VictoriaMetrics and newer systems support logarithmically-spaced buckets with configurable relative error. (4) **Histogram Native** — Prometheus v2.40+ "native histograms" use an automatic sparse bucketing scheme with higher resolution, enabling more accurate quantile estimation without manual bucket configuration.

**Q14: What's the difference between Prometheus's `rate()` and `irate()`, and when should each be used?**

A: `rate(counter[5m])` computes the per-second average rate of increase over the entire 5-minute window. It uses linear regression across all samples in the window, making it robust against individual outlier samples. `irate(counter[5m])` looks only at the **last two samples** in the window and computes instantaneous rate between them, but uses the `[5m]` window only to find samples that are still relevant (not stale). Use `rate()` for: alerting (stable, avoids false alarms from transient spikes), dashboards showing trends, long-term aggregations. Use `irate()` for: detecting sudden traffic spikes that `rate()` would smooth over, debugging real-time incidents where you need the latest reading. In practice, `rate()` over a sensible window (2-4× scrape interval) is almost always preferred. `irate()` is effectively the "instantaneous" view but can be very noisy.

**Q15: How do you design a TSDB schema for log analytics where you want both full-text search and time series aggregations?**

A: This is a hybrid problem — pure TSDBs handle aggregations but not full-text search. Common architectures: (1) **Separate systems**: Send logs to Elasticsearch (full-text search) AND parse metrics from logs into Prometheus (aggregations). Common in ELK stacks. (2) **ClickHouse**: Handles both — store structured log fields as columns (for aggregation) and use `LIKE` / `match()` with bloom filter indexes for text search. Less capable than ES for fuzzy search, but much more efficient for aggregations. (3) **Loki (Grafana)**: Log aggregation system inspired by Prometheus. Indexes only labels (not full text), stores compressed log lines. LogQL can aggregate log patterns over time (convert logs to metrics). Full-text search via grep-like scanning within matching label sets — fast for narrow time ranges, slow for broad searches. (4) **Datadog Logs**: Hybrid approach with configurable parsing — extract fields at ingest for fast aggregation, keep raw logs for search. The key insight: full-text search and time series aggregation have opposite performance characteristics (search benefits from inverted index; aggregation benefits from columnar storage), so pure solutions always compromise one.

**Q16: How does TimescaleDB's continuous aggregate "real-time" feature work, and what's its consistency model?**

A: TimescaleDB continuous aggregates maintain a materialized view that covers data up to some watermark (the `end_offset`). Data in the materialized range is pre-computed and fast. However, queries for data more recent than the end_offset would return stale results. "Real-time" continuous aggregates (enabled with `WITH (timescaledb.materialized_only = false)`) transparently union the materialized result with a live query on raw data for the unmaterialized time range. This provides correct, up-to-date results at the cost of some extra work for very recent data. The consistency model: materialized data is consistent to the refresh timestamp; real-time addition queries the live table, which has Postgres's standard ACID consistency. The end_offset (e.g., 1 hour) creates a deliberate lag because partially-completed time windows would produce incorrect aggregates — you want hourly buckets to be complete before materializing them.

**Q17: What's the "series churn" problem, and how does it differ from cardinality explosion?**

A: Cardinality explosion is about the **peak number of active series** at any moment. Series churn is about the **rate at which series are created and destroyed** over time. In Kubernetes environments, pods are constantly created (new pod names with random suffixes) and destroyed. Each new pod creates new series; old pod series become stale. If you have 10,000 active pods and they restart daily, you get 10,000 new series per day even if peak cardinality stays at 10,000. The problem: every new series requires creating new memory structures in Prometheus's head block. High churn means: frequent WAL writes for new series, index rebuilding overhead, and large WAL replay times on restart (all "active" series in the past few hours must be replayed). Solution: relabeling to strip pod-specific suffixes, extracting deployment/daemonset/statefulset names and dropping the full pod name. Cardinality ceiling stays the same, churn drops to near zero.

**Q18: How does VictoriaMetrics achieve higher efficiency than Prometheus for the same workload?**

A: VictoriaMetrics (VM) diverges from Prometheus's storage format in several key ways. (1) **Custom compression**: VM uses a proprietary time series compression that achieves 10-30% better ratios than Prometheus TSDB by using more sophisticated variable-length encoding and larger block sizes. (2) **Merged index**: VM merges the inverted index (label → series mapping) with storage more tightly, reducing the separate index overhead that Prometheus maintains. (3) **Better out-of-order handling**: VM was designed for out-of-order inserts from the start, with a dedicated "rawRows" buffer. (4) **No WAL per-series**: Prometheus maintains per-series state in the head block; VM batches and flushes differently. (5) **Faster query execution**: VM's query engine is rewritten in pure Go with better memory allocation patterns, cache-friendly data structures. Single-node VM typically handles 5-10x more series per unit of RAM than Prometheus. The tradeoff: VM uses a custom (non-TSDB) storage format, so migrating data requires tooling, and some PromQL edge cases behave differently.

**Q19: What are "recording rules" in Prometheus and when do they become essential for system health?**

A: Recording rules pre-compute expensive PromQL expressions and store results as new time series. They run periodically (typically every 1 minute) and write the result back into Prometheus storage. They become essential when: (1) **Dashboard performance**: Complex aggregations (`sum(rate(counter[5m]))` across 10K series) take seconds to compute on-demand. Recording rule computes once per minute; dashboards query the pre-computed series instantly. (2) **Reducing cardinality for alerting**: Alert rules can query pre-aggregated series rather than raw high-cardinality series. (3) **Cross-cluster aggregation**: In federated setups, recording rules compute local aggregates that get scraped by a parent Prometheus. (4) **Complex multi-step calculations**: Some calculations require multiple steps that are hard to express in a single PromQL expression or are expensive when repeated. The risk: recording rules add storage overhead (new series) and can drift from the underlying data if the rule interval doesn't align with the data scrape interval. Always use `rate()` windows at least 4× the recording rule interval to avoid gaps.

**Q20: How would you design a multi-tenant time series database where tenants have wildly different cardinalities (one tenant has 1K series, another has 100M)?**

A: Multi-tenancy with heterogeneous tenants is one of the hardest problems in TSDB design. A production-grade approach: (1) **Routing by tenant tier**: Small tenants share infrastructure (shared Prometheus, shared ClickHouse cluster with tenant_id column). Large tenants get dedicated infrastructure. Automate tier assignment based on observed cardinality. (2) **Per-tenant cardinality limits at ingestion**: Reject or drop series beyond per-tenant limits. Emit a metric `tsdb_tenant_series_limit_exceeded` to alert tenant admins. (3) **Compute isolation**: In Cortex/Mimir, per-tenant query limits prevent one tenant's expensive query from starving others. CPU/memory limits per query. (4) **Storage isolation**: Use object storage (S3) with per-tenant prefixes. Cost accounting is trivial; access control via IAM. (5) **Index sharding**: The inverted index is most sensitive to cardinality. Cortex shards the index by tenant — a 100M-series tenant has a dedicated index shard. (6) **Query caching**: Large tenants generate more repeated queries (dashboards). Per-tenant query result cache prevents recomputation. Key monitoring: `tsdb_ingester_active_series{tenant="big_corp"}` to detect cardinality creep before it becomes a crisis.

**Q21: Explain how delta-of-delta encoding works for irregular timestamps (e.g., IoT sensors that wake up sporadically).**

A: Standard delta encoding assumes regular intervals. For irregular timestamps: first delta might be [10, 10, 10, 10] (regular = great). For irregular: [10, 15, 8, 23, 10]. Delta-of-delta: [15-10, 8-15, 23-8, 10-23] = [5, -7, 15, -13] — large values, not great compression. Gorilla-style timestamp encoding handles this by: (1) storing the header as an absolute timestamp + first delta, (2) encoding subsequent deltas as delta-of-delta with a variable-length scheme where values near zero use fewer bits. For truly irregular data, alternative approaches work better: (a) **Floating-point timestamps with XOR** — treat the timestamp like any float value and Gorilla-compress it; effective when adjacent timestamps share high-order bits. (b) **Separate index + sparse storage** — store timestamp + value pairs in a sorted structure without assuming regularity. (c) **Quantization** — round timestamps to a coarser granularity (nearest second instead of millisecond) to increase regularity. InfluxDB specifically optimizes for both regular and irregular cases in its timestamp encoder, detecting which mode to use per block.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

### Q1: Design a metrics monitoring system for a company with 50,000 servers, each reporting 200 metrics every 10 seconds. Walk through your full design.

**Answer:**

First, establish the math: 50,000 servers × 200 metrics × 6 samples/minute = **60 million data points per minute** = **1 million data points per second**. At ~2 bytes/point compressed, that's ~2 MB/sec of metric data — very manageable for modern systems.

**Ingestion Layer**: Deploy Prometheus in federation mode. Assign ~2,500 servers per Prometheus instance (20 total). Each Prometheus scrapes its 2,500 servers at 15-second intervals. At 200 metrics × 2,500 servers = 500,000 active series per Prometheus — well within single-node capacity (typically comfortable to 2-3M series). Each Prometheus instance handles ~333 scrapes/second, easily handled with goroutine-per-scrape.

**Storage Architecture**: Each Prometheus stores local data for 24-48 hours (fast local SSD). Deploy **Thanos Sidecar** on each Prometheus to upload 2-hour blocks to S3 as they close. This gives indefinite retention without growing Prometheus's local storage. The Thanos Store nodes serve historical queries from S3. Thanos Querier fans out queries to all Prometheus instances (for recent data) and Store nodes (for historical). Total active series: 20 × 500K = 10M — manageable across the fleet.

**Downsampling**: Thanos Compactor runs on S3 data and applies downsampling: raw data for 15 days, 5-minute aggregates for 90 days, 1-hour aggregates for 2 years. Storage cost: raw (2 bytes × 1M × 86400 × 15) ≈ 2.6 TB; aggregated history adds ~10% on top.

**Alerting**: Each Prometheus evaluates alerting rules locally against its subset of servers. Global alerts (cross-server) use Thanos Ruler, which queries the global Thanos Querier. Alertmanager handles deduplication, grouping, and routing.

**Dashboards**: Grafana queries Thanos Querier for all dashboards. Grafana's query caching and recording rules pre-compute expensive fleet-wide aggregations.

**Failure modes**: Single Prometheus failure → 2,500 servers temporarily unmonitored. Mitigation: run 2 Prometheus per shard (same targets, deduplicated by Thanos). S3 unavailability → historical queries fail, recent data still served from local Prometheus. Local Prometheus OOM → pod restart, WAL replay (takes minutes). Alert on `prometheus_tsdb_head_series`, `prometheus_rule_evaluation_duration_seconds`.

---

### Q2: What is cardinality in a TSDB and how does it cause system failure? Give a real-world scenario and explain how to fix it.

**Answer:**

Cardinality in a TSDB is the count of unique time series — each unique combination of metric name and all label values is one series. In Prometheus, each series requires in-memory state (~700 bytes for the label set + current chunk head). Cardinality causes failure through RAM exhaustion, index lookup degradation, and scrape cycle slowdown.

**Real-World Scenario — Kubernetes Namespace Label**: An engineer adds `{namespace="", pod=""}` labels to all application metrics. In a cluster with 500 namespaces × 1,000 pods each × 50 metrics = **25 billion potential series**. Even with only 10% of pods active at any time, that's 2.5 billion active series × 700 bytes = **1.75 petabytes of RAM** — impossible. In practice the Prometheus pod crashes with OOM long before this.

The failure sequence: (1) New pods deploy with new names → new series created each restart. (2) Memory grows continuously. (3) GC pressure increases as old series become stale but GC hasn't reclaimed them. (4) Scrape cycles take longer as index operations slow. (5) Prometheus falls behind on scrapes. (6) OOM kill. (7) WAL replay on restart takes hours due to enormous WAL size. (8) System never recovers.

**Fixes**: (1) **Relabeling at scrape time** — strip the pod hash suffix, extract deployment name: `source_labels: [pod], regex: "(.*)-[a-z0-9]{5}-[a-z0-9]{5}", target_label: deployment, replacement: "$1"`. Then `labeldrop: pod`. (2) **Metric cardinality analysis** — run `topk(10, count by (__name__)({__name__=~".+"}))` to find which metrics have highest series counts. (3) **Series limits** — set `sample_limit: 50000` per scrape job. (4) **Cardinality monitoring** — alert on `prometheus_tsdb_head_series > 5000000`. (5) **Label audit** — review every new label addition in code review: "does this label have bounded cardinality?" User IDs, request IDs, trace IDs, raw error messages, full URLs — all are red flags.

Long-term: migrate to Cortex/Mimir/VictoriaMetrics for horizontal scaling beyond single-node Prometheus cardinality limits.

---

### Q3: Compare InfluxDB, Prometheus, and TimescaleDB — when would you choose each?

**Answer:**

The choice depends on query language familiarity, operational constraints, data model, and required integrations.

**Choose Prometheus when**: You're in a cloud-native/Kubernetes environment. Your primary use case is infrastructure and application metrics. You want the standard ecosystem (Grafana, Alertmanager, exporters for everything from Redis to PostgreSQL to hardware). Your team knows PromQL or is willing to learn it. You need powerful alerting with deduplication and routing built in. Pull model fits your security model (targets expose /metrics endpoint). Cardinality stays manageable (< 10M active series per cluster without Thanos).

**Choose InfluxDB when**: You need high-throughput time series ingestion specifically (IoT sensors, financial tick data). You want a single product that handles ingestion + storage + querying + alerting + dashboards (InfluxDB 2.x with Flux). Your data model has non-metric data (events, logs mixed with metrics). You need nanosecond precision (Prometheus is millisecond). You want a purpose-built TSDB without the Kubernetes ecosystem dependency. The line protocol is simple to implement in any client.

**Choose TimescaleDB when**: Your team is already using PostgreSQL and wants to keep a single database. You need full SQL including joins, window functions, CTEs, and arbitrary aggregations. You're mixing time series with relational data (join metrics with your users table or products table). You need ACID guarantees and care about data consistency (financial time series, audit logs). You have complex analytical queries that PromQL or InfluxQL can't express. You want to use existing Postgres tooling (pg_dump, logical replication, connection poolers, ORMs).

**The real answer in practice**: Large organizations often run multiple: Prometheus for operational monitoring (fast, pull-based, Kubernetes-native), ClickHouse or Apache Druid for business analytics and long-term event data (billions of rows, complex SQL analytics), and possibly TimescaleDB for systems that bridge operational and business data.

---

### Q4: Explain how Facebook's Gorilla compression works and why it achieves such high compression for time series data.

**Answer:**

Gorilla compression, described in the 2015 Facebook paper "Gorilla: A Fast, Scalable, In-Memory Time Series Database," achieves ~1.37 bytes per (timestamp, value) pair versus 16 bytes raw — a 12x ratio — by exploiting two properties of time series data: **timestamps are highly regular** and **consecutive float values share most bits**.

**Timestamp compression** uses a delta-of-delta scheme. Store the first timestamp (T0) as a full 64-bit value. Store the second as a delta (D1 = T1 - T0). Subsequent timestamps store delta-of-delta (D_n - D_{n-1}). For regular time series (fixed 10-second intervals), all deltas are 10 and all delta-of-deltas are 0 — encoded as a single `0` bit per timestamp. For timestamps with small jitter (± a few seconds), the delta-of-delta is small and encoded in 7-14 bits. The encoding is: `0` if delta-of-delta is 0 (1 bit), `10` + 7-bit value for range [-64,64], `110` + 9-bit value for larger ranges, `1110` + 12-bit value, `1111` + 32-bit full value. In practice, most timestamps fall in the first two buckets.

**Float value compression** uses XOR between consecutive values. The key insight from IEEE 754: numbers that are "close" in value share many leading and trailing bits. CPU metric 87.3 and 85.1 have nearly identical sign and exponent bits — their XOR has many leading zeros. Gorilla encodes the XOR as: control bit `0` if XOR is zero (identical value), `10` + copy previous block structure + meaningful bits if block boundaries unchanged, `11` + 5-bit leading zero count + 6-bit length + meaningful bits otherwise. The "block structure" reuse is crucial: if consecutive XOR values have similar structure (same leading/trailing zero counts), the block description is omitted.

**Limitation**: Volatile data (stock prices during a crash, CPU usage spikes from 2% to 100%) produces high-entropy XOR values with few leading zeros. Compression degrades toward raw. Systems dealing with highly volatile data use Chimp (2022) or quantization (round to 2 decimal places) as alternatives.

---

### Q5: How does Prometheus handle multi-datacenter monitoring, and what are the limitations?

**Answer:**

Prometheus is fundamentally single-datacenter — it scrapes targets directly, so network latency and reliability between DCs matters. Multi-datacenter requires a federation or remote storage architecture.

**Approach 1: Hierarchical Federation**. Each DC has a local Prometheus that scrapes all local targets. A global Prometheus scrapes the local Prometheuses via `/federate` endpoint, pulling only pre-aggregated recording rules (not all raw metrics — that would blow up cardinality). The global Prometheus has a cross-DC view of aggregated metrics for global alerts and dashboards. Limitation: global Prometheus is a single point of failure for global visibility; you can't query raw per-instance metrics globally.

**Approach 2: Thanos (recommended for production scale)**. Each DC runs Prometheus + Thanos Sidecar. Sidecar uploads completed 2-hour blocks to a shared object store (S3 with cross-region replication). Thanos Store nodes in any DC can serve historical queries from S3. Thanos Querier fans out to all Prometheus instances (for recent data) and Store nodes (for historical), merging and deduplicating results. This gives a true global view of all DCs from any query point. Limitation: Thanos Querier introduces latency for queries that must fan out to Prometheuses in distant DCs (100-200ms cross-continental round trips). Recent data (last few hours) requires live queries to all DCs.

**Approach 3: Remote Write to Centralized Store** (Cortex/Mimir/VictoriaMetrics). Each DC's Prometheus remote_writes all samples to a centralized (globally replicated) store. Query any DC's metrics from anywhere with low latency (data already centralized). Limitation: doubles network bandwidth (data stays in DC storage AND is remote-written to center). Must handle remote write backpressure if the central store is slow.

**Key limitation across all approaches**: Prometheus's scrape-based model means you can't easily scrape targets in another DC (firewall, latency). You typically need a Prometheus agent in each DC with remote write. The global query path always has some latency overhead vs local-only monitoring. In practice, alert on DC-specific issues locally, use global view only for cross-DC analysis and capacity planning.

---

### Q6: What is downsampling and why is it critical for long-term time series storage? Design a downsampling strategy for 5 years of data from 10,000 servers.

**Answer:**

Downsampling is the process of reducing time series resolution by replacing many raw samples with fewer aggregated samples over the same time range. It is critical because: (1) Storage costs grow linearly with retention at raw resolution — economically untenable. (2) Users querying "last year's CPU trend" don't need per-second data — they need hourly or daily averages. (3) Rendering 1-year charts is faster with pre-aggregated data.

**Strategy Design for 10K servers, 5-year retention**:

Start with the math. 10,000 servers × 200 metrics × 6 samples/min = 12 billion raw samples/day. At 2 bytes compressed: 24 GB/day raw. Over 5 years: ~43 TB raw. Clearly need downsampling.

**Tier 1 (0-7 days): Raw 10-second data**. Keep everything. Needed for debugging incidents, anomaly detection, SLA measurement. Storage: 24 GB/day × 7 = ~170 GB. Keep on SSD for fast access.

**Tier 2 (7 days - 60 days): 1-minute aggregates** (mean, max, min, sum, count). Downsample factor: 6×. Storage: 170 GB / 6 × 8.6 (ratio of 53 days to 7 days) = ~245 GB. Keep on HDD.

**Tier 3 (60 days - 1 year): 5-minute aggregates**. Downsample factor: 30× from raw. Storage: 24 GB/day / 30 × 305 days = ~244 GB. Keep on HDD or S3.

**Tier 4 (1 year - 5 years): 1-hour aggregates**. Downsample factor: 360× from raw. Storage: 24 GB/day / 360 × 1460 days = ~97 GB. Keep on S3.

Total: ~760 GB for 5 years vs 43 TB raw. ~56x storage reduction.

**Implementation**: Thanos Compactor with downsampling enabled (native feature). For InfluxDB, Continuous Queries write to retention policies with longer durations. For TimescaleDB, Continuous Aggregates + compression policies + retention policies on the chunks.

**Important nuance**: Track MAX and MIN alongside MEAN even in downsampled tiers. A 1-second spike to 100% CPU averaged over an hour looks like 3% increase — you'd never know there was an issue. Storing the max over each hour preserves spike knowledge indefinitely at negligible extra cost (double the storage for each tier's aggregates).

---

### Q7: A Prometheus instance is using 64 GB RAM and crashing weekly. Walk through your debugging and remediation process.

**Answer:**

This is a cardinality or churn crisis. Here's the systematic approach:

**Step 1: Establish Baseline Metrics** (before it crashes next time, add these metrics to a separate lightweight Prometheus or push them out-of-band):
```
prometheus_tsdb_head_series              # Active series count
prometheus_tsdb_head_series_created_total # Series creation rate
prometheus_tsdb_head_series_removed_total # Series removal rate (churn)
prometheus_tsdb_head_chunks              # Memory-mapped chunk count
process_resident_memory_bytes            # Actual RAM used
prometheus_tsdb_compaction_duration_seconds # Compaction health
```

**Step 2: Identify Top Cardinality Contributors**. Query the Prometheus HTTP API:
```
GET /api/v1/query?query=topk(20, count by (__name__)({__name__=~".+"}))
```
This shows which metrics have the most series. Also check:
```
count by (job)({__name__=~".+"})  # Which scrape job contributes most
```

**Step 3: Identify Churn**. High `head_series_created_total` rate indicates churn:
```
rate(prometheus_tsdb_head_series_created_total[1h]) > 1000
```
1000 new series per hour = 24,000 per day. With 2-hour head block retention, if pods restart faster than this, series pile up.

**Step 4: Common Culprits**:
- Kubernetes pod label with random suffix → relabeling fix
- HTTP handler label with full URL including query params → normalize URLs
- Error message label → categorize errors
- New microservice added recently → trace via `head_series_created_total` spike time

**Step 5: Immediate Mitigation**:
```yaml
# Add sample_limit to problematic jobs
scrape_configs:
  - job_name: 'bad-job'
    sample_limit: 10000  # Drop scrape if > 10K samples

# Drop entire metric families
metric_relabel_configs:
  - source_labels: [__name__]
    regex: 'unnecessary_metric_.*'
    action: drop
```

**Step 6: Structural Fix**. Apply relabeling to strip offending labels. Test in staging, verify cardinality drop, deploy. Set up alerting: `prometheus_tsdb_head_series > 5000000` → PagerDuty.

**Step 7: If Scale Requires It**. If cardinality is legitimately high (real data, not mistakes), migrate to VictoriaMetrics (handles 3-5× more series per GB RAM) or Cortex/Mimir (horizontal scaling). Don't just add RAM — that only buys time.

---

### Q8: Explain how ClickHouse MergeTree works under concurrent writes and reads. How does it maintain query performance during heavy ingestion?

**Answer:**

ClickHouse MergeTree is inspired by LSM trees but with critical differences that make it efficient for both analytics and moderate write concurrency.

**Write Path**: Each INSERT batch (ClickHouse discourages single-row inserts) creates a new "data part" — a self-contained directory with one file per column, compressed and sorted by the ORDER BY key. The INSERT is considered complete once the part is written to disk (no separate WAL for the data itself, though there is a replication log). Multiple concurrent INSERTs create multiple parts.

**Background Merge**: ClickHouse continuously merges small parts into larger parts in the background (analogous to LSM compaction). The merge reads the column files from source parts, merges them (like a merge sort, preserving ORDER BY sort order), writes new combined column files, and atomically replaces the source parts. The "merge" in MergeTree is both the mechanism and the name.

**Read Path During Heavy Ingestion**: Reads query all currently existing parts (small and large) and merge the results on the fly. With many small parts (fast ingestion pace), queries must open hundreds of files — this is why ClickHouse's "Too many parts" error (default limit: 300 parts per partition) is a serious warning. If inserts outpace merges, parts accumulate, reads slow, and eventually inserts are throttled.

**Performance Maintenance Strategies**:

(1) **Buffer Table**: Inserts go to an in-memory Buffer table that periodically flushes to the MergeTree. Smooths bursty ingestion: `ENGINE = Buffer(mydb, metrics, 16, 10, 60, 10000, 1000000, 10000000, 100000000)`. 16 buffer blocks, flush every 10-60 seconds or when thresholds exceeded.

(2) **Batch Size**: Send large INSERT batches (10K-100K rows per INSERT). Each batch = one part. 1000 inserts of 1 row = 1000 parts. One insert of 1000 rows = 1 part. Dramatic difference.

(3) **Asynchronous Inserts**: ClickHouse 22.x+ supports `async_insert=1` — multiple clients send small inserts, ClickHouse buffers and flushes them as a single part automatically.

(4) **Partition Strategy**: Parts are only merged within the same partition. Narrow partitions (PARTITION BY toYYYYMMDD(time)) mean fewer parts per partition. Overly narrow partitions (PARTITION BY toYYYYMMDDHH) can create thousands of partitions for historical data, causing overhead for queries spanning many partitions.

The read/write isolation comes from atomicity: parts are either fully present or not. Reads always see a consistent snapshot of complete parts. New parts being written are invisible until the write is complete. This is fundamentally different from Postgres's MVCC approach.

---

### Q9: How would you implement anomaly detection on top of a time series database? What are the algorithmic approaches and practical considerations?

**Answer:**

Anomaly detection on time series data is a rich area with approaches ranging from simple threshold rules to ML models. In practice, most production systems use a layered approach.

**Layer 1: Static Thresholds (Simplest)**. Alert if CPU > 90% or if error rate > 5%. Implemented directly in Prometheus alerting rules or InfluxDB tasks. Pros: predictable, easy to tune, no false positives from seasonal patterns. Cons: misses gradual drift, generates false alarms during legitimate traffic spikes (Black Friday), requires manual tuning per metric.

**Layer 2: Dynamic Thresholds (Seasonal Baselines)**. Compare current value to historical baseline at the same time of day/week. PromQL: `rate(requests[5m]) > 1.5 * rate(requests[5m] offset 7d)` — alert if 50% higher than same time last week. More sophisticated: use `avg_over_time(metric[4w:1h])` as the seasonal average and alert on deviation. TimescaleDB makes this easy with window functions that can look back arbitrary periods.

**Layer 3: Statistical Methods**. Z-score: `(current - mean) / stddev`. If z-score > 3, anomaly. Requires computing rolling mean and stddev: `avg_over_time(metric[1h])` and `stddev_over_time(metric[1h])`. Limitation: assumes normal distribution (most metrics aren't normally distributed). For better fit: Median Absolute Deviation (MAD) is more robust to outliers.

**Layer 4: CUSUM (Cumulative Sum)**. Detects sustained small shifts that Z-score misses. Keeps running sum of deviations. When sum exceeds threshold, triggers alert. Useful for detecting gradual memory leaks, slowly increasing error rates. Implementable as a PromQL recording rule chain or as a TimescaleDB function.

**Layer 5: ML-Based (Isolation Forest, LSTM, Prophet)**. For complex seasonality (hourly + daily + weekly + holiday effects), Facebook Prophet fits decomposed models. Run periodically against historical TSDB data, publish predicted baseline and confidence intervals back as time series metrics. Alert when actual deviates from confidence interval. Infrastructure: Spark/Python job queries TSDB, runs model, writes predictions back as new metrics. Prometheus then alerts on `actual > predicted_upper_bound`.

**Practical Challenges**:
- **Cold start**: New services have no history. Start with static thresholds, switch to dynamic after 2 weeks.
- **Planned events**: Deployments, load tests, maintenance windows cause legitimate anomalies. Need an event API to suppress anomaly detection during known events.
- **Alert fatigue**: ML models with many false positives get disabled. Start conservative (2σ) and tune.
- **Explainability**: ML says "anomaly" — ops engineer asks "why?" Statistical approaches are more explainable.

Most mature observability platforms (Datadog, New Relic) use ensemble approaches: multiple detectors voting, with feedback from user-resolved vs user-closed alerts to tune sensitivity per metric.

---

### Q10: How does a TSDB handle the "thundering herd" problem during query time when thousands of dashboards reload simultaneously?

**Answer:**

The thundering herd in TSDB context occurs when many dashboard panels simultaneously fire expensive queries — common at the top of every minute/hour when cron-like dashboard refresh timers align.

**The Problem at Scale**: 500 engineers each have Grafana dashboards with 20 panels, each executing a PromQL query. At 9 AM when everyone starts work, or on the hour when 5-minute refresh timers synchronize, 10,000 queries hit Prometheus simultaneously. Each query may involve scanning millions of series, decompressing chunks, and computing rates/aggregations. Prometheus query engine is single-threaded per query — 10,000 concurrent queries queue up, timeouts cascade, dashboards show "no data."

**Solution 1: Query Result Caching**. Grafana has a built-in query cache. Identical queries within a time window return cached results. Same-step alignment means two dashboards querying `avg(cpu)[now-1h:5m]` at 10:01 and 10:01:30 can share the cached result. Reduces thundering herd dramatically for popular dashboards. Limitation: stale results up to cache TTL.

**Solution 2: Recording Rules for Popular Queries**. Pre-compute expensive aggregations every 1 minute as recording rules. Dashboard queries hit cheap, pre-aggregated series instead of computing from scratch. `fleet:cpu:avg5m` = `avg(rate(cpu_total[5m]))`. Query time drops from seconds to milliseconds.

**Solution 3: Step Alignment and Request Coalescing**. Grafana (and Thanos Query Frontend, Cortex Query Frontend) align time range boundaries to step multiples. Two requests for `[now-1h to now, step=5m]` at slightly different times result in the same aligned time range → cacheable. The Query Frontend detects identical requests within a small time window and returns the same cached response without hitting storage.

**Solution 4: Horizontal Query Scaling**. Cortex/Mimir's Query Frontend shards large queries across multiple Querier instances. A query spanning 1 week is split into 7 sub-queries (1 day each), executed in parallel, results merged. A single expensive query that would overwhelm one node now distributes across the query fleet.

**Solution 5: Jitter on Dashboard Refresh**. Add random jitter to dashboard refresh intervals. Instead of all dashboards refreshing exactly on the minute, they refresh at minute + random(0-30) seconds. Spreads load by 50%. Simple to implement in Grafana's dashboard settings.

**Solution 6: Priority Queues**. Thanos/Cortex Query Frontends support query priority based on headers. Alerting rule queries get high priority (latency-sensitive for firing alerts). Exploratory dashboard queries get low priority. Under load, exploratory queries queue while alerts continue to evaluate.

**Production war story pattern**: Systems with this problem often have a "cold start" issue — after Prometheus restarts, it replays the WAL, taking minutes before it can serve queries. During that window, dashboards show gaps, triggering engineer panic and manual interventions that further increase load. Mitigation: pre-warm caches after restart, use alertmanager silences during maintenance windows, deploy Prometheus behind a query frontend that can serve from cache while backend is recovering.

---

*End of Time Series Databases Deep Dive*

*Part of the System Design Masterclass Series — Part 6: Advanced Topics*
