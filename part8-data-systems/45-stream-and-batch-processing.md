# Part 8 — Chapter 45: Stream and Batch Processing

> **Level:** Senior Engineer  
> **Prerequisite reading:** Chapter 44 (Kafka), Chapter 40 (Databases at Scale)  
> **Time to read:** ~45 minutes

---

## The Core Question: Do You Process NOW or LATER?

Every data system faces the same fundamental trade-off: do you process data the moment it arrives, or do you collect it first and crunch it in bulk later?

Think about sorting your mail. You have two strategies:

1. **Batch processing** — let mail pile up all week, then sit down on Sunday evening and sort everything at once. Efficient, organized, but you won't know about that important letter until Sunday.
2. **Stream processing** — sort each piece of mail the moment it drops through the slot. You always know the current state, but you're constantly interrupted.

Neither is universally better. The right choice depends on what you need:

| Question | Batch | Stream |
|---|---|---|
| How fresh does the answer need to be? | Hours/days old is fine | Seconds or sub-second |
| How much data per run? | Terabytes to petabytes | Continuous flow |
| Can you reprocess if something goes wrong? | Easy to rerun | Harder to replay |
| Cost sensitivity? | Cheap — burst compute | More expensive — always-on |

Real systems almost always end up needing both. That tension is what this chapter is about.

---

## MapReduce: The Paradigm That Changed Everything

Before MapReduce (circa 2004), processing petabytes of data required exotic, expensive hardware. Google's insight was radical: use hundreds of cheap commodity machines and write software that tolerates their failures.

### The Library Analogy

Imagine you need to count how many times every word appears across 10 million books. You have 1,000 librarians available.

**Without MapReduce (naive approach):**  
One librarian reads all 10 million books. Takes decades.

**With MapReduce:**

1. **Distribute:** Give each librarian 10,000 books.
2. **Map phase:** Each librarian reads their books and writes index cards: one card per word found, showing `(word, 1)`.
3. **Shuffle/Sort:** Collect all cards, sort them alphabetically. Now all "apple" cards are together, all "banana" cards together.
4. **Reduce phase:** A different set of librarians takes each word's pile and counts the cards: `(apple, 47382)`, `(banana, 29104)`, etc.

That's MapReduce. Embarrassingly parallel, fault-tolerant, and it works on cheap hardware.

### Word Count in MapReduce (Pseudocode)

```
// Input: lines of text from millions of documents

// MAP FUNCTION — runs on every machine, for every line
function map(line):
    for each word in line.split():
        emit(word, 1)

// After map: intermediate pairs sorted and shuffled by key
// Machine 1 gets: [(apple, 1), (apple, 1), (apple, 1), ...]
// Machine 2 gets: [(banana, 1), (banana, 1), ...]

// REDUCE FUNCTION — runs once per unique key
function reduce(word, list_of_ones):
    emit(word, sum(list_of_ones))

// Output: [(apple, 47382), (banana, 29104), ...]
```

The genius: you never move data to computation. You move computation to where the data already lives.

---

## Apache Hadoop: The Open-Source Revolution

Hadoop (2006) was the open-source implementation of Google's MapReduce paper plus Google's GFS (Google File System). It democratized big data processing.

### The Three Pillars

```
+--------------------------------------------------+
|                  HADOOP ECOSYSTEM                |
|                                                  |
|  +---------------+    +------------------------+ |
|  |     HDFS      |    |         YARN           | |
|  | (Storage)     |    | (Resource Manager)     | |
|  |               |    |                        | |
|  | NameNode      |    | ResourceManager        | |
|  | (master)      |    | (master)               | |
|  |               |    |                        | |
|  | DataNode x N  |    | NodeManager x N        | |
|  | (workers)     |    | (workers)              | |
|  +---------------+    +------------------------+ |
|          |                      |                |
|          +----------+-----------+                |
|                     |                            |
|              +-------------+                     |
|              |  MapReduce  |                     |
|              | (Compute)   |                     |
|              +-------------+                     |
+--------------------------------------------------+
```

**HDFS (Hadoop Distributed File System):**
- Splits files into 128MB blocks
- Replicates each block 3 times across different machines
- NameNode tracks which blocks are where (the "table of contents")
- DataNodes store the actual bytes
- Designed for write-once, read-many workloads

**YARN (Yet Another Resource Negotiator):**
- The cluster's operating system
- Tracks how much CPU and memory each machine has
- Schedules jobs so resources are not over-committed
- Allows multiple computation frameworks (not just MapReduce) to share the cluster

**MapReduce on Hadoop:**
- Actual job execution
- Each Map and Reduce task is a separate JVM process
- Intermediate data spills to disk between Map and Reduce phases

### Why Hadoop Was Revolutionary

Before Hadoop, processing 1 TB of data required:
- Oracle Exadata: ~$500,000
- Teradata appliance: ~$1,000,000+

With Hadoop, the same job could run on:
- 10 commodity servers at ~$3,000 each = $30,000 total

That is a 30x cost reduction. Companies that could never afford to analyze their data suddenly could.

### Why Hadoop MapReduce Is Being Replaced

| Problem | Impact |
|---|---|
| Every step writes intermediate results to HDFS disk | Massive I/O overhead — a 10-step pipeline reads/writes disk 10 times |
| High latency — minimum job time ~60 seconds | Cannot support interactive queries or near-real-time use cases |
| Verbose Java API | Simple word count is 100+ lines of boilerplate |
| No in-memory caching between steps | Iterative algorithms (ML training) are brutally slow |
| HDFS is slow for small files | Millions of small files kills the NameNode |

The disk I/O problem is the fatal one. A typical MapReduce job with 5 chained steps reads and writes data to HDFS 5 times. Spark does the same job in memory, touching disk only at the start and end.

---

## Apache Spark: 100x Faster (and Why)

Spark was born in 2009 at UC Berkeley's AMPLab, created by Matei Zaharia as his PhD project. The core insight: **keep intermediate data in memory across computation steps**.

### Why Spark Is ~100x Faster Than MapReduce

```
MAPREDUCE (5-step pipeline):

  HDFS --> [Map1] --> HDFS --> [Reduce1] --> HDFS --> [Map2] --> HDFS --> [Reduce2] --> HDFS
             ^disk^              ^disk^                ^disk^              ^disk^

  Every arrow = disk write + disk read. Slow.

SPARK (same pipeline):

  HDFS --> [Transform1] --> [Transform2] --> [Transform3] --> [Transform4] --> HDFS
              ^RAM^              ^RAM^              ^RAM^              ^RAM^

  Data stays in memory. Only touch disk at start and end.
```

Memory is ~100-1000x faster than disk. That is where the "100x" claim comes from.

### The DAG (Directed Acyclic Graph)

Spark represents every computation as a DAG — a dependency graph of transformations.

```
Raw Logs (HDFS)
       |
       v
[Filter: only errors]          <-- Transformation
       |
       v
[Map: extract user_id]         <-- Transformation
       |
       v
[GroupBy: user_id]             <-- Transformation (causes a "shuffle")
       |
       v
[Count per group]              <-- Action (triggers actual execution)
       |
       v
Result (written to HDFS)
```

Spark's DAG scheduler figures out the most efficient execution plan, combining multiple transformations into a single pass over the data where possible (called "pipelining").

### RDDs: The Foundation

**RDD = Resilient Distributed Dataset**

An RDD is an immutable, fault-tolerant collection of elements partitioned across nodes.

- **Resilient:** If a partition is lost, Spark knows the lineage (the recipe to recreate it) and recomputes it automatically
- **Distributed:** Partitions live on different machines
- **Dataset:** Just a collection of items

```python
# Spark Python (PySpark) example -- word count
sc = SparkContext()

lines = sc.textFile("hdfs://data/books/*.txt")    # RDD of lines
words = lines.flatMap(lambda line: line.split())  # RDD of words
pairs = words.map(lambda word: (word, 1))         # RDD of (word, 1) tuples
counts = pairs.reduceByKey(lambda a, b: a + b)    # RDD of (word, count)

counts.saveAsTextFile("hdfs://output/wordcount")  # Triggers execution
```

### Lazy vs Eager Evaluation

This is one of Spark's most important design choices.

**Lazy evaluation:** Spark does not execute anything when you call `map()`, `filter()`, or `groupBy()`. It just records "I need to do this transformation." Nothing runs until you call an **action** like `collect()`, `count()`, or `saveAsTextFile()`.

**Why lazy?**
- Spark can optimize the entire pipeline before running anything
- It can detect if you filter early vs late and reorder for efficiency
- It can combine multiple `map()` operations into a single pass

```python
# None of these lines execute immediately:
data = sc.textFile("huge_file.txt")   # lazy
filtered = data.filter(is_error)       # lazy
mapped = filtered.map(extract_url)     # lazy

# THIS triggers execution of everything above:
result = mapped.count()                # action -- NOW Spark runs the whole thing
```

Contrast with **eager evaluation** (Python lists, pandas): every operation executes immediately. Good for debugging, bad for optimization.

### DataFrames and Spark SQL

Raw RDDs are low-level. Modern Spark code uses **DataFrames** — structured tables with named columns, similar to pandas or SQL tables.

```python
from pyspark.sql import SparkSession
from pyspark.sql.functions import col, count

spark = SparkSession.builder.appName("UserAnalysis").getOrCreate()

# Read structured data
df = spark.read.parquet("hdfs://data/events/")

# Use DataFrame API (looks like pandas)
result = (df
    .filter(col("event_type") == "purchase")
    .groupBy("user_id", "product_category")
    .agg(count("*").alias("purchase_count"))
    .orderBy("purchase_count", ascending=False)
)

result.show()

# Or use SQL directly
df.createOrReplaceTempView("events")
spark.sql("""
    SELECT user_id, product_category, COUNT(*) as purchase_count
    FROM events
    WHERE event_type = 'purchase'
    GROUP BY user_id, product_category
    ORDER BY purchase_count DESC
""").show()
```

Spark's **Catalyst optimizer** (for DataFrames/SQL) and **Tungsten** (memory management) make DataFrame operations dramatically faster than raw RDDs.

### How Netflix Uses Spark for Recommendations

Netflix processes ~500 billion events per day. Their recommendation engine uses Spark for:

1. **Offline training (nightly batch job):**
   - Read 30 days of viewing history from S3 (petabytes)
   - Run collaborative filtering (ALS algorithm) in Spark MLlib
   - Output: user-factor and item-factor matrices (model weights)
   - Write model back to distributed storage

2. **Feature computation (hourly):**
   - Compute "trending now" features: what is being watched right now vs. yesterday at this time
   - Compute per-user recent activity features: what has this user watched in the last 6 hours?

3. **Near-real-time scoring (Spark Streaming):**
   - When a user finishes watching something, immediately trigger a mini-pipeline to update their "Up Next" queue
   - Uses Spark Structured Streaming to process Kafka events

The full recommendation for a Netflix homepage is assembled from ~100 different models, most trained or updated using Spark jobs orchestrated by Airflow.

---

## Apache Flink: True Stream Processing

Spark started as a batch system that added streaming later (as micro-batches). Flink was built from day one as a **true streaming system** — every record is processed immediately as it arrives, not accumulated into micro-batches.

### Micro-batch (Spark) vs True Streaming (Flink)

```
SPARK STRUCTURED STREAMING (micro-batch):

  Events: --e1-e2-e3-e4-e5-e6-e7-e8-e9-->
          |--batch 1--|--batch 2--|batch 3|
               |            |        |
          process        process   process
          (every 1s)     (every 1s)  ...

  Latency: minimum ~1 second (batch interval)

FLINK (true streaming):

  Events: --e1-e2-e3-e4-e5-e6-e7-e8-e9-->
               |  |  |  |  |  |  |  |  |
           each event processed immediately

  Latency: ~milliseconds
```

For fraud detection (must decide before transaction clears) or real-time bidding (must respond in <10ms), micro-batch latency is unacceptable. Flink wins there.

### Event Time vs Processing Time

This is the subtlest and most important concept in stream processing.

**Processing time:** When the event arrives at your processing system.  
**Event time:** When the event actually happened in the real world (embedded in the event's timestamp field).

```
Real world:    e1(t=10:00:01)  e2(t=10:00:02)  e3(t=10:00:03)
                    |               |                |
Network/delays:  e1 arrives @10:00:02
                                 e3 arrives @10:00:03
                                                  e2 arrives @10:00:05 (LATE!)

Processing time order:  e1 -> e3 -> e2   (wrong order)
Event time order:       e1 -> e2 -> e3   (correct order, Flink reorders)
```

Why does order matter? Imagine calculating "revenue per minute." If e2 was a $100 purchase at 10:00:02 but arrived late, and you are doing 1-minute windows, you need to wait for late events before finalizing the window result.

### Watermarks: How Flink Handles Late Events

A **watermark** is Flink's estimate of "we have seen all events up to time T." It tells the system it is safe to close and emit a window result.

```
Event stream (by event time):

  t=10  t=12  t=11  t=15  t=14  t=17  t=13  ...
                           ^
                    watermark = current_max - 3 = 15 - 3 = 12
                    (allows up to 3 seconds of lateness)

When watermark passes t=12:
  - Flink closes the window [10,12) and emits its result
  - Event t=11 arrived out of order but watermark had not passed yet -> included
  - Event t=13 arriving after watermark for [10,12) has passed -> late element, handled separately
```

Watermarks are the mechanism that lets Flink give you **correct results** even when events arrive out of order.

### Window Types

```
TUMBLING WINDOWS (fixed, non-overlapping):

  Events: 1  2  3  4  5  6  7  8  9
          |---win1---|---win2---|win3-|
             (size=3)   (size=3)

  Use case: "Count purchases every 5 minutes."


SLIDING WINDOWS (overlapping):

  Events: 1  2  3  4  5  6  7  8  9
          |----w1----|
             |----w2----|
                |----w3----|
  (size=4, slide=2)

  Use case: "10-minute moving average of CPU, updated every 1 minute."


SESSION WINDOWS (gap-based):

  Events: 1  2  3  . . . (gap > 30 min) . . . 7  8  9
          |--session 1--|                       |--session 2--|

  Use case: "Group a user's activity into browsing sessions."
```

### Stateful Processing and Exactly-Once

Flink maintains **state** per key — meaning for every user ID, you can store running totals, counters, history, etc. across millions of events without losing data.

**Exactly-once semantics:** Every event is processed exactly once, even if the system crashes and restarts. Flink achieves this via Chandy-Lamport distributed snapshots — periodic checkpoints of all state written to durable storage. On restart, Flink rewinds to the last checkpoint and replays events from Kafka.

```
State backend options:
  HashMapStateBackend  -- fast, in-memory, not durable across full cluster loss
  RocksDB              -- on-disk, terabytes of state per machine, used by Uber/Lyft
```

### How Uber Uses Flink

Uber processes 1+ trillion events per day using Flink. Key use cases:

1. **Surge pricing:** Aggregate driver supply and rider demand in real time (per city, per hex grid cell, per minute). Flink stateful operators maintain per-cell counts. Pricing engine reads the latest state and adjusts multipliers.

2. **Fraud detection:** Flag suspicious payment patterns within seconds of a transaction. Flink checks the event against ML model outputs stored in a feature store, emitting fraud scores in real time.

3. **Driver ETAs:** Continuously refine arrival time estimates as GPS pings arrive from millions of drivers. Each ping updates the driver's location state; the ETA model is applied per-event.

4. **UberEats order tracking:** Push real-time status updates (restaurant accepted -> preparing -> picked up -> arriving) to the customer's app. Flink joins order events with courier GPS events to compute "10 minutes away."

---

## Lambda Architecture: The Classic Approach

When real-time streaming became possible but batch processing was still needed for correctness, Nathan Marz proposed **Lambda Architecture** around 2012.

```
+------------------------------------------------------------------+
|                     LAMBDA ARCHITECTURE                          |
|                                                                  |
|                        Raw Data                                  |
|                            |                                     |
|             +--------------+--------------+                      |
|             |                             |                      |
|             v                             v                      |
|      [Batch Layer]                 [Speed Layer]                 |
|      (Hadoop/Spark)                (Storm/Flink)                 |
|             |                             |                      |
|      Hours of latency              Seconds of latency            |
|      Accurate results              Approximate results           |
|             |                             |                      |
|             v                             v                      |
|      [Batch Views]              [Real-time Views]                |
|             |                             |                      |
|             +-------------+--------------+                      |
|                           |                                      |
|                           v                                      |
|                    [Serving Layer]                               |
|                  (Cassandra, HBase)                              |
|                           |                                      |
|                           v                                      |
|                        Queries                                   |
+------------------------------------------------------------------+

Query result = batch view (accurate, covers up to N hours ago)
             + real-time view (covers last N hours)
             merged at query time
```

**How it works:**
- **Batch layer:** Reprocesses all historical data periodically (e.g., every hour). Produces accurate views but with high latency.
- **Speed layer:** Processes only recent data in real time. Produces approximate/incremental views immediately.
- **Serving layer:** Merges batch views + real-time views to answer queries. The batch view "catches up" and the real-time layer covers the gap since the last batch run.

### Problems with Lambda Architecture

| Problem | Details |
|---|---|
| Two codebases | Same business logic implemented twice: once in Spark (batch), once in Flink/Storm (streaming). They drift apart. Bugs fixed in one are not fixed in the other. |
| Double operational burden | Two systems to monitor, tune, and upgrade |
| Merging complexity | Query-time merging of batch + real-time views is non-trivial |
| Testing is hard | You need to test two implementations of the same logic |

The "two codebases" problem kills teams. A bug in your batch job that you fix does not get fixed in the streaming job. You end up with subtle discrepancies that are nightmarish to debug.

---

## Kappa Architecture: Simplify Everything

Jay Kreps (co-creator of Kafka) proposed **Kappa Architecture** in 2014 as a simplification: treat everything as a stream.

```
+------------------------------------------------------------------+
|                     KAPPA ARCHITECTURE                           |
|                                                                  |
|                        Raw Data                                  |
|                            |                                     |
|                            v                                     |
|                         [Kafka]                                  |
|                  immutable log, retained                         |
|                  for days or weeks                               |
|                            |                                     |
|                            v                                     |
|            [Stream Processing Layer]                             |
|          (Flink / Spark Structured Streaming)                    |
|                                                                  |
|               One codebase. One system.                          |
|                            |                                     |
|                            v                                     |
|                    [Serving Layer]                               |
|             (Cassandra, Redis, Elasticsearch)                    |
|                            |                                     |
|                            v                                     |
|                         Queries                                  |
|                                                                  |
|  To "reprocess": reset consumer offset in Kafka, replay all     |
+------------------------------------------------------------------+
```

**The insight:** If Kafka retains your raw events for 30 days (or forever with tiered storage), you can "reprocess history" by simply resetting the consumer offset to the beginning and replaying events through your streaming job. You do not need a separate batch system.

### Lambda vs Kappa Comparison

| Dimension | Lambda | Kappa |
|---|---|---|
| Codebases | Two (batch + streaming) | One (streaming only) |
| Correctness | High (batch layer is reprocessing) | High (if streaming is correct) |
| Latency | Low (real-time layer) | Low (streaming) |
| Operational complexity | High | Lower |
| Historical reprocessing | Built-in (rerun batch) | Replay from Kafka |
| When to use | Different batch/stream logic needed | Same logic for batch/stream |

Kappa is becoming the dominant choice for new systems. Lambda persists where the batch and streaming logic are genuinely different, or where the batch layer uses SQL (easier) and streaming uses code.

---

## Data Pipelines: ETL vs ELT

A data pipeline moves data from source systems to destination systems, transforming it along the way.

### ETL (Extract, Transform, Load) — The Old Way

```
Source DB --> [Extract] --> [Transform (clean, enrich)] --> [Load into DW]
                                     ^
                           Done BEFORE loading.
                           Compute happens in pipeline.
```

- Transform before loading means your data warehouse only gets clean, processed data
- Works well when data warehouse compute is expensive (e.g., Oracle, Teradata)
- Problem: If transformation logic changes, you need to redo it — but the raw data may be gone

### ELT (Extract, Load, Transform) — The Modern Way

```
Source DB --> [Extract] --> [Load RAW into DW] --> [Transform INSIDE DW with SQL]
                                                             ^
                                                   Done AFTER loading.
                                                   Warehouse compute does the work.
```

- Load raw data first, transform later using warehouse SQL (BigQuery, Snowflake, Databricks)
- Raw data is always preserved — transformation logic can be changed and rerun
- Cloud warehouses have essentially infinite compute, making in-warehouse transformation cheap
- Tools like **dbt (data build tool)** make in-warehouse transformation clean and testable

### Apache Airflow: Orchestrating the Pipeline

Airflow (created at Airbnb, open-sourced 2015) is the most widely used pipeline orchestrator.

```
+----------------------------------------------------------+
|                AIRFLOW CORE CONCEPTS                     |
|                                                          |
|  DAG (Directed Acyclic Graph)                            |
|  A workflow definition. A collection of tasks.           |
|                                                          |
|  Task                                                    |
|  A single unit of work (run a SQL query, copy a file).   |
|                                                          |
|  Operator                                                |
|  The type of task:                                       |
|    BashOperator          run a shell command             |
|    PythonOperator        run a Python function           |
|    SparkSubmitOperator   submit a Spark job              |
|    SnowflakeOperator     run a SQL query on Snowflake    |
|    S3ToRedshiftOperator  copy S3 data to Redshift        |
|                                                          |
|  Scheduler                                               |
|  Triggers tasks based on dependencies and schedule.      |
|                                                          |
|  Executor                                                |
|  How tasks are actually run:                             |
|    LocalExecutor / CeleryExecutor / KubernetesExecutor   |
+----------------------------------------------------------+
```

A simple Airflow DAG:

```python
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.providers.apache.spark.operators.spark_submit import SparkSubmitOperator
from datetime import datetime, timedelta

with DAG(
    dag_id="daily_user_metrics",
    schedule_interval="0 2 * * *",  # Run at 2 AM daily
    start_date=datetime(2024, 1, 1),
    default_args={"retries": 2, "retry_delay": timedelta(minutes=5)},
) as dag:

    extract_events = SparkSubmitOperator(
        task_id="extract_raw_events",
        application="s3://jobs/extract_events.py",
        conn_id="spark_cluster",
    )

    compute_metrics = SparkSubmitOperator(
        task_id="compute_user_metrics",
        application="s3://jobs/user_metrics.py",
        conn_id="spark_cluster",
    )

    load_to_warehouse = PythonOperator(
        task_id="load_to_snowflake",
        python_callable=load_metrics_to_snowflake,
    )

    # Dependency chain: extract first, then compute, then load
    extract_events >> compute_metrics >> load_to_warehouse
```

### Prefect and Dagster: Modern Alternatives

Airflow has drawbacks: hard to test, complex deployment, dated UI. Newer tools address this:

| Tool | Key Differentiator |
|---|---|
| **Prefect** | Python-native, dynamic DAGs at runtime, better error handling, cloud-hosted option |
| **Dagster** | Asset-centric (you define data assets, not tasks), built-in lineage, type system for data |
| **Airflow 2.x** | TaskFlow API makes it more Pythonic, improved scheduler, still the most widely deployed |

---

## Real-World Case Studies

### How LinkedIn Processes Trillions of Activity Events

LinkedIn generates 7+ trillion events per day — profile views, connection requests, job applications, feed impressions, InMail opens, and more.

```
+---------------------------------------------------------------+
|             LINKEDIN DATA PLATFORM (simplified)               |
|                                                               |
|                      User Actions                             |
|                           |                                   |
|                           v                                   |
|                   [Kafka Brokers]                             |
|                  7 trillion events/day                        |
|                           |                                   |
|          +----------------+----------------+                  |
|          |                |                |                  |
|          v                v                v                  |
|     [Flink Jobs]    [Spark Batch]    [Espresso DB]           |
|   real-time feature  hourly rollups   fast key-value         |
|   computation        for ML models    lookup for serving     |
|          |                |                                   |
|          v                v                                   |
|       [Venice]      [HDFS/Iceberg]                           |
|     feature store     data lake                              |
|          |                |                                   |
|          v                v                                   |
|   [Ranking Models]  [Analytics/Reports]                      |
+---------------------------------------------------------------+
```

Key architectural decisions:
- **Kafka** is the backbone — every event flows through Kafka before going anywhere else
- **Flink** handles real-time feature computation (e.g., "how many times has this user viewed this profile in the last 10 minutes?")
- **Spark** handles larger batch computations that need full history
- **Venice** is LinkedIn's custom feature store — a key-value store that serves ML features with single-digit millisecond latency at massive scale
- **Apache Iceberg** replaced raw Parquet in HDFS, giving them table-level snapshots and schema evolution

### How Airbnb Orchestrates 10,000+ Data Pipeline DAGs

Airbnb runs one of the world's largest Airflow deployments, with over 10,000 DAGs and hundreds of engineers contributing pipelines.

Key learnings from Airbnb's scale:

1. **DAG-as-code governance:** They built tooling to lint DAGs before merging to prevent bad DAGs from taking down the scheduler.

2. **Data lineage tracking:** They built Dataportal to track which tables depend on which pipelines. If you break an upstream DAG, you immediately know which dashboards and models are affected.

3. **SLA monitoring:** Each DAG has an SLA. If the "daily bookings metrics" DAG does not finish by 6 AM, an alert fires to the owning team. Airflow's built-in SLA miss callbacks handle this.

4. **Standardized operators:** Custom operators for Spark, dbt, and data quality checks (Great Expectations integration) that enforce team-wide conventions.

5. **Environment parity:** Staging DAGs that run on a subset of data with the same code as production. Prevents "works in dev, broken in prod" surprises.

---

## ASCII Architecture Diagrams Reference

### Spark DAG Execution Plan

```
Source Data (HDFS / S3)
         |
         v
  [Stage 1: Narrow transformations — no shuffle]
  filter() --> map() --> flatMap()
  (all run in a single pass, pipelined in memory)
         |
         v
  [Shuffle Boundary]
  Data redistributed across nodes by key
         |
         v
  [Stage 2: Post-shuffle aggregation]
  groupBy() --> agg() --> orderBy()
         |
         v
  [Action: write / collect / count]
  Result written to sink (HDFS, S3, JDBC, etc.)
```

### Flink Windowing and Watermarks

```
Event Stream (event time on x-axis):

  t: 0    5   10   15   20   25   30
     |    |    |    |    |    |    |
  e1  e3 e2  e5 e4  e7  e6  e9  e8

  Watermark (lags 3s behind max seen event time):
     ^              ^              ^
  wm=2           wm=12          wm=22

  Tumbling window [0,10):
     When watermark crosses t=10, window closes.
     e1, e2, e3 are included (e2 arrived late but before close).

  Tumbling window [10,20):
     When watermark crosses t=20, window closes.
     e4, e5, e6, e7 included.
```

---

## Summary: When to Use What

| Scenario | Recommended Tool |
|---|---|
| Nightly batch ETL, TB-scale | Apache Spark on EMR or Databricks |
| Sub-second fraud detection | Apache Flink |
| Complex pipeline orchestration | Apache Airflow (or Dagster for asset-centric) |
| Real-time feature engineering | Flink with RocksDB state backend |
| Interactive SQL analytics | Spark SQL, Trino, or BigQuery |
| Simple event-driven pipelines | Kafka Streams (lighter than Flink) |
| New greenfield streaming project | Flink if <1s latency needed, Spark Streaming if 5-30s OK |

---

## 🤖 AGENT DISCUSSION

*A junior engineer (JR) and senior engineer (SR) walk through the concepts in a real team setting.*

---

**JR:** I keep hearing "Lambda vs Kappa" but honestly they both seem to involve Kafka and Spark. What is the actual difference in practice?

**SR:** Great question. Lambda has *two separate code paths* — a batch job that reprocesses history and a streaming job that handles recent data. Kappa has *one*. The real pain of Lambda is not the architecture on paper, it is what happens when you fix a bug. You fix it in the Spark batch job. Two weeks later, someone notices the streaming numbers are still wrong. Because you forgot to fix it in the Flink job too. I have personally seen teams spend weeks debugging discrepancies that traced back to exactly this issue. Two codebases means two places for bugs to live and diverge.

---

**JR:** So why did anyone use Lambda in the first place if Kappa is simpler?

**SR:** Historically, stream processing systems could not handle complex aggregations over large historical windows reliably. Flink's stateful processing and exactly-once guarantees were not mature until around 2016-2017. Before that, you *needed* batch to get correctness. Lambda was the pragmatic solution to "streaming is fast but wrong, batch is slow but right." Kappa works today because modern streaming systems are now both fast *and* correct. The technology caught up to the simpler architecture.

---

**JR:** What is this "shuffle" I keep seeing mentioned in Spark documentation? It sounds like something to avoid.

**SR:** It *is* something to minimize. A shuffle is when Spark needs to redistribute data across machines — happens during `groupBy`, `join`, `distinct`, and `repartition`. Records with the same key need to end up on the same machine so they can be aggregated. With 100 machines and 1 TB of data, you might be moving 100 GB across the network per machine. That is expensive in both time and bandwidth. Shuffles are the number one cause of slow Spark jobs. Rule of thumb: filter and reduce data *before* you shuffle, not after. Push your `filter()` and `select()` calls as early as possible in the pipeline.

---

**JR:** What is a partition in Spark and how many should I have?

**SR:** A partition is a chunk of your data that Spark processes on one executor core. Too few partitions and you waste parallelism — 4 partitions on a 100-core cluster means 96 cores sit idle. Too many and you have scheduling overhead, plus lots of small tasks that take longer to schedule than to run. The general rule: aim for 2 to 4 partitions per CPU core, keeping each partition between 100MB and 1GB in size. For a 100-core cluster with 1 TB of data, that means roughly 200 to 400 partitions of 2-5 GB each. Use `repartition()` to increase partitions and `coalesce()` to decrease them without a full shuffle. Also set `spark.sql.shuffle.partitions` to control how many partitions are created after a shuffle — it defaults to 200, which is wrong for almost every job.

---

**JR:** I have heard Flink uses "checkpoints." Why can it not just replay from Kafka every time?

**SR:** It *does* replay from Kafka — but checkpoints tell it *where to replay from*. Without checkpoints, every crash would require replaying from the very beginning of Kafka's retention, which could be days or weeks of data. With checkpoints every 30 seconds, you only replay 30 seconds of events after a crash. But more importantly, checkpoints save the *state* — all your running counts, aggregations, session data. Without that saved state, you would have to replay everything to rebuild it from scratch. On a job with terabytes of state, like Uber's driver location tracking system, rebuilding from scratch could take hours. Checkpoints make recovery practical.

---

**JR:** What is the difference between event time and processing time, and when do I actually care?

**SR:** You care when events can arrive late or out of order. Mobile apps are the classic example. Imagine a user is on a flight with no internet. They use your app offline, generating events. They land, connect to wifi, and those events flood your servers — perhaps 4 hours after they happened. If you are computing "active users per hour" using processing time, those events go into the wrong hour. Using event time puts them in the correct hour based on the timestamp embedded in the event itself. The cost is complexity: you need watermarks to decide when to close a window, and you need a policy for events that arrive after the window has already been emitted. The tradeoff is correctness vs simplicity.

---

**JR:** MapReduce sounds completely obsolete. Does anyone actually still use it?

**SR:** Hadoop MapReduce specifically? Almost nobody writing new code today. But the *paradigm* is everywhere — Spark's shuffle and sort-merge join are direct descendants of MapReduce. Hive historically generated MapReduce under the hood, though modern Hive uses Tez or Spark. Some organizations with decade-old pipelines still run raw MapReduce jobs because rewriting working code is expensive and risky when it has been generating correct results for years. If you are starting a new big data project today, you would use Spark or Flink. MapReduce is history, but important history — understanding it deeply makes every subsequent system much easier to reason about.

---

**JR:** What is the point of Airflow if I can just put everything in a cron job? Cron is simple.

**SR:** Cron breaks the moment you have dependencies between jobs. Say job B depends on job A finishing successfully. With cron, you set job B to start at 3 AM and hope job A finishes by then. Sometimes job A takes longer than expected. You end up with job B reading incomplete data and silently producing wrong output. Airflow gives you explicit dependency graphs, retry logic with configurable backoff, alerting on failure, backfilling (rerunning a range of historical dates), and a UI to see what is running, what failed, and why. When you have 50 interdependent jobs, cron becomes a nightmare to manage. Airflow's dependency management alone is worth the operational overhead. The moment you have job A -> job B -> job C, Airflow is the right tool.

---

**JR:** How does Netflix actually serve movie recommendations in milliseconds if the ML model training takes hours?

**SR:** The model is trained offline (once a night or once a week), but *serving* is completely separate from training. They store the trained model's output — precomputed ranked lists of top 100 recommended movies for every user — in a fast key-value cache like EVCache (Netflix's Memcached-based system). When you open Netflix, the serving layer does a sub-millisecond lookup: "give me user 12345's precomputed recommendations." Real-time signals like what you just finished watching 5 minutes ago are factored in via a real-time re-ranking step that blends the precomputed list with fresh context signals. The expensive computation is all offline. Serving is cache lookups plus a fast re-ranking pass. Separate the training problem from the serving problem and both become tractable.

---

**JR:** Should I choose Spark or Flink for a new streaming project at my company?

**SR:** It depends on two things: latency requirements and team familiarity. If you need millisecond-level latency for things like fraud detection, real-time bidding, or live dashboards, Flink is the right choice — true streaming is the only way to get there. If latency of 5 to 30 seconds is acceptable and your team already knows Spark, Spark Structured Streaming is excellent with much lower operational overhead. Flink has more operational complexity — tuning checkpoints, choosing and managing state backends, understanding watermark configuration — it requires deeper expertise to operate well. Many mature companies run both: Flink for ultra-low-latency critical paths, Spark for batch and near-real-time analytical workloads. Start with whichever your team knows, and move to Flink only when you genuinely need sub-second latency.

---

**JR:** What does "exactly-once" actually mean in Flink? Is it truly possible or is it marketing speak?

**SR:** It is genuinely achievable, but with caveats. Exactly-once means each event affects the output state exactly once, even if the event is delivered multiple times due to retries or replays. Flink achieves this through distributed snapshots. It periodically injects lightweight "checkpoint barriers" into the event stream. When a barrier passes through every operator, Flink takes a consistent snapshot of all operator states to durable storage. If a crash occurs, it rolls back to the last complete snapshot and replays events from Kafka from the recorded offset. The replayed events produce the same state transitions as if they had been processed once, because the state was rolled back too. The caveat: this is exactly-once *within* Flink's state. For end-to-end exactly-once including your sink (the database you write to), that sink must support either idempotent writes or transactions. Kafka supports both. Cassandra supports idempotent writes. Many relational databases support transactions. Some sinks do not support it, which limits you to at-least-once.

---

**JR:** What is Apache Iceberg and why is everyone talking about it now?

**SR:** Iceberg is a table format for large analytic tables stored in object storage like S3. Traditional approaches just put Parquet files in S3 folders. This creates problems: no atomicity when writing (readers can see partial writes), listing millions of files to find the ones relevant to your query is slow, schema evolution breaks readers, and there is no way to delete or update individual rows. Iceberg wraps your Parquet files with a metadata layer that tracks exactly which files make up the current table snapshot, supports ACID transactions, time travel queries (what did this table look like yesterday?), row-level deletes and updates, and efficient partition pruning without listing every file. Spark, Flink, Trino, and Snowflake all speak Iceberg natively. It turns S3 into something that behaves like a transactional database table. That is why LinkedIn, Netflix, Apple, and Airbnb have all migrated their data lakes to Iceberg.

---

**JR:** At what scale should I actually start worrying about Kafka and stream processing? My startup has 10,000 users.

**SR:** With 10,000 users? Do not touch Kafka or Flink yet. A single Postgres database, some background jobs with Celery or Sidekiq, and a nightly cron job for reports will serve you fine into the hundreds of thousands of users. I have seen startups adopt Kafka at 1,000 users and spend 70% of engineering effort on infrastructure instead of product. The operational overhead of Kafka plus a stream processor plus a data lake requires dedicated data engineering expertise. Start with the simplest possible thing: write to Postgres, export to Google Sheets or Metabase for analytics. When your nightly Postgres export is taking 2 hours and impacting production query performance, then it is time to think about a proper data pipeline. Premature optimization of data infrastructure is a startup killer. Complexity is expensive.

---

**JR:** What is the hardest part of debugging a Flink job in production?

**SR:** State corruption is the worst scenario. If your Flink job has been running for weeks and you discover the state was computed incorrectly due to a logic bug, you are in serious trouble. Unlike batch jobs where you just fix the code and rerun the job, stateful streaming jobs carry forward months of accumulated state. Your options are: clear the state and lose all historical context, write a state migration that transforms the old state into the correct shape (very hard), or bootstrap from scratch by replaying all historical events from Kafka from the beginning (can take hours or days for large states). This is precisely why you must unit test stateful logic thoroughly before deploying, do staged rollouts with shadow mode testing, and keep your checkpoint frequency appropriate. Prevention is dramatically cheaper than recovery.

---

**JR:** What is the difference between a data pipeline and something I keep hearing about called a "data mesh"?

**SR:** A data pipeline is a technical artifact — code that moves and transforms data. A data mesh is an organizational and architectural philosophy. In a traditional setup, a central data engineering team owns all pipelines and is a bottleneck for every team that needs data. In a data mesh, each business domain — payments team, recommendations team, user growth team — owns and publishes their own data as "data products." These are well-defined, documented, SLA-backed datasets that other teams can consume without going through a central team. The central platform team provides infrastructure (Kafka, the data lake, the orchestrator) but not the pipelines themselves. It is microservices architecture applied to data ownership. It works well at large organizations like Zalando and Netflix where teams are autonomous. It struggles when teams lack data engineering skills or when cross-domain data quality enforcement is needed. It is an organizational solution, not a technology choice.

---

**JR:** One last thing — why do people keep saying "the data is the new oil"? What does that mean practically in system design?

**SR:** It means raw data alone has no value — only processed, analyzed data does. Oil has to be refined before it is useful; data has to be transformed, modeled, and served. Practically in system design, it means the architecture of your data pipelines is as strategically important as your product architecture. Companies that can process their data faster, more accurately, and at lower cost than competitors have a genuine advantage. The ML model that recommends the right product, the pricing algorithm that maximizes revenue, the fraud detector that saves millions — all of these are only as good as the data pipelines feeding them. When you design a data system, you are not just doing infrastructure work. You are building the refinery. That is why this chapter matters.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

**Q1: Explain the difference between stream processing and batch processing, and give an example of when you would choose each.**

**Answer:**

Batch processing collects data over a period of time and processes it in one large computation run. Stream processing processes each event as it arrives. The key distinction is latency tolerance.

Choose **batch processing** when: data freshness of hours or days is acceptable, the computation is expensive and requires scanning large historical datasets, or you need complex multi-pass algorithms such as certain ML training procedures. Example: computing total sales per product per region for the past quarter for a weekly executive report. The data can be a day old. The computation touches terabytes of data. A batch job is perfect.

Choose **stream processing** when: low latency is critical (seconds or milliseconds), the decision must happen before the window of opportunity closes, or the continuous data volume is too high to buffer before processing. Example: detecting a fraudulent credit card transaction. You must flag it before the merchant approves the charge, which means you have roughly 100-500 milliseconds. Only stream processing can meet that constraint.

Many production systems use both: batch for accurate historical analysis and reporting, stream for real-time operational decisions. The challenge is keeping both in sync.

---

**Q2: Explain how MapReduce works and why it was considered revolutionary when introduced.**

**Answer:**

MapReduce splits large computations into two phases. The **Map** phase applies a function to each input record independently, emitting key-value pairs. The **Shuffle and Sort** phase redistributes these pairs across machines, grouping all values for the same key together on the same machine. The **Reduce** phase aggregates each key's grouped values into a final result.

Word count example: Map emits `(word, 1)` for every word in every document. Shuffle groups all `(apple, 1)` pairs to the same machine. Reduce sums the counts: `(apple, 47382)`.

It was revolutionary for three reasons. First, it automatically parallelized computation across hundreds of commodity machines with no manual coordination. Second, it handled machine failures transparently by rerunning failed map or reduce tasks on other machines — the developer wrote no fault-tolerance code. Third, it ran on commodity hardware costing 30x less than the enterprise data warehouses that preceded it. Before MapReduce, processing petabytes required seven-figure Oracle appliances. After, the same work ran on tens of thousands of dollars of hardware.

---

**Q3: Why is Apache Spark approximately 100x faster than Hadoop MapReduce for certain workloads?**

**Answer:**

Three complementary reasons account for the speedup.

**In-memory computation** is the primary factor. Spark keeps intermediate data in RAM between pipeline stages. MapReduce writes intermediate results to HDFS disk between every Map phase and Reduce phase. A 10-stage pipeline in MapReduce reads and writes disk 10 times. Spark touches disk only at the start (reading input) and end (writing output). Since RAM is 100 to 1000 times faster than disk, this alone explains most of the speedup.

**DAG-based optimization** is the second factor. Spark builds a directed acyclic graph of all transformations before executing anything, then optimizes the entire plan. It can push filters earlier, combine multiple map operations into a single pass, and choose optimal join strategies. MapReduce is just two phases with no cross-step optimization capability.

**Lazy evaluation with pipelining** is the third factor. Spark's scheduler pipelines multiple consecutive narrow transformations (filter, map, flatMap) into a single physical pass over each partition without any intermediate materialization. MapReduce has no equivalent mechanism.

The 100x figure applies most strongly to iterative algorithms like ML training that loop over the same data many times. For single-pass jobs, the speedup is real but more modest, typically 5 to 10x.

---

**Q4: What is the difference between event time and processing time in stream processing, and when does it matter?**

**Answer:**

Processing time is when an event arrives at your processing system. Event time is the timestamp embedded in the event itself — when the event actually occurred in the real world.

They diverge because events can be delayed: mobile apps buffer events during offline periods and send them in bulk when connectivity is restored, network congestion delays delivery, and distributed systems have varying propagation latency.

It matters whenever you compute time-based aggregations. Consider computing "page views per hour" for a business dashboard. If a user's mobile events were generated at 10:00 AM but arrived at the server at 2:00 PM (the user was offline), processing time puts them in the 2 PM bucket, which is wrong. Event time puts them in the 10 AM bucket, which is correct.

Processing time is simpler and has lower latency because you never need to wait for late events. Event time produces correct results but requires watermarks to decide when to close a window, and requires a policy for handling events that arrive after their window has been emitted.

Use event time when correctness matters more than simplicity. Use processing time when you need the lowest possible latency and small inaccuracies from late events are acceptable.

---

**Q5: Describe Lambda Architecture, its purpose, and its key drawbacks.**

**Answer:**

Lambda Architecture (proposed by Nathan Marz, ~2012) splits data processing into three layers to provide both low latency and high accuracy.

The **batch layer** periodically reprocesses all historical data (e.g., with Spark, running hourly) to produce accurate, comprehensive views. Latency is high — hours — but results are correct.

The **speed layer** processes only the most recent data in real time (e.g., with Flink) to produce approximate incremental views. Latency is low — seconds — but coverage is only since the last batch run.

The **serving layer** merges batch views and real-time views to answer queries. The query result combines accurate historical data with fresh but approximate recent data.

Lambda was designed to answer: "What if we need both correctness and low latency?" The batch layer handles correctness for history; the speed layer handles freshness for recent data.

**Key drawbacks:**

The most damaging problem is two codebases for the same logic. The same business rules are implemented once in the batch system and once in the streaming system. When a bug is found or logic changes, both must be updated. They inevitably drift apart, causing subtle discrepancies between historical and recent numbers. Teams spend significant time debugging these inconsistencies.

Additional problems: double the operational burden (two systems to monitor and scale), complex query-time merging of batch and real-time views, and difficulty in testing two implementations of the same logic comprehensively.

---

**Q6: What is Kappa Architecture and when would you choose it over Lambda?**

**Answer:**

Kappa Architecture (proposed by Jay Kreps, 2014) eliminates the batch layer entirely. All data flows through a single stream processing layer (Flink or Spark Structured Streaming). Raw events are stored in a durable log (Kafka) with long retention. For historical reprocessing, you reset the Kafka consumer offset to the beginning and replay all events through the same streaming job that handles real-time data.

One codebase. One system. No merging complexity.

**Choose Kappa when:**
- The same transformation logic applies to both historical and real-time data (true for most business logic)
- You want to minimize operational complexity and team cognitive overhead
- Your stream processing system can handle the required scale and provides the correctness guarantees you need
- Kafka retains enough history for your reprocessing needs

**Stick with Lambda when:**
- Batch and streaming logic genuinely differ (e.g., batch needs full multi-year historical context that exceeds what streaming state can hold)
- The team is significantly more comfortable with SQL-based batch processing than streaming code
- Reprocessing requirements exceed Kafka's practical retention period (you need more than 30-60 days of history regularly)
- Your batch system provides capabilities (complex SQL joins across multiple large tables) that your streaming system cannot match efficiently

Kappa is the dominant choice for new systems built today.

---

**Q7: How does Apache Flink achieve exactly-once processing, and what are the requirements for end-to-end exactly-once?**

**Answer:**

Flink uses **distributed snapshots** based on the Chandy-Lamport algorithm. Periodically, the job manager injects lightweight **checkpoint barriers** into every Kafka partition simultaneously. These barriers flow through the topology alongside data events.

When an operator receives a checkpoint barrier from all its input streams, it: (1) snapshots its current state to durable storage (S3 or HDFS), and (2) forwards the barrier to all downstream operators. When barriers have passed through every operator in the entire topology, a globally consistent checkpoint is complete.

On failure, Flink: (1) rolls back all operator states to the last complete checkpoint, (2) resets all Kafka consumer offsets to the positions recorded in that checkpoint, and (3) resumes processing. Events replayed produce identical state transitions because the state was rolled back to before those events were originally processed.

**For end-to-end exactly-once** (including the output sink), the sink must support either:
- **Idempotent writes:** Writing the same record multiple times has the same effect as writing it once. Cassandra with a deterministic primary key supports this.
- **Two-phase commit transactions:** Flink's TwoPhaseCommitSinkFunction protocol allows Flink to commit sink writes atomically with checkpoint completion. Kafka sinks and many relational databases support this.

Sinks that support neither constraint limit you to at-least-once semantics even if Flink's internal processing is exactly-once.

---

**Q8: Design a real-time system to detect fraudulent credit card transactions. Walk through the architecture.**

**Answer:**

**Requirements:** Flag fraudulent transactions within 200ms, process millions of transactions per second, and operate with 99.99% uptime.

**Architecture:**

**Ingestion:** Transactions flow from payment processors via Kafka. Each transaction event contains: transaction ID, card number, merchant ID, amount, location, timestamp. Partition Kafka by card number so all events for the same card go to the same Flink operator instance.

**Stream processing (Flink):** Each Flink operator instance maintains per-card state (using RocksDB state backend for durability): transaction history for the last 24 hours, velocity counts (transactions per minute, per hour), typical merchant categories, typical geographic radius. When a new transaction arrives, the operator: fetches the card's current state, applies ML model feature computation (velocity, geography delta, amount anomaly), calls a pre-loaded fraud scoring model (or queries a feature store), emits a fraud score within ~50ms of receiving the event.

**Model serving:** The ML fraud model is trained offline on historical fraud labels (batch job, runs nightly). The trained model is serialized and broadcast to all Flink task managers periodically. No external model server call is needed per transaction — the model runs inside the Flink operator.

**Decision and response:** If fraud score exceeds threshold, emit to a "fraud alerts" Kafka topic. A downstream consumer writes the decision to a decisions database and calls the card network's decline API synchronously. The entire path from transaction arriving to decline decision must complete within 200ms.

**Reliability:** Flink checkpoints every 10 seconds to S3 for exactly-once guarantees and fast recovery. RocksDB state backend handles terabytes of card state. Kafka provides the replay buffer for recovery.

---

**Q9: What is Apache Airflow, and how do you handle a situation where one team's DAG depends on another team's DAG completing successfully?**

**Answer:**

Airflow is a workflow orchestration platform where pipelines are defined as directed acyclic graphs (DAGs) in Python code. It provides dependency management between tasks, scheduling (cron-based or data-driven), retry logic with backoff, alerting on SLA misses or failures, backfilling for historical reprocessing, and a web UI for monitoring.

For cross-DAG and cross-team dependencies, there are three approaches with different tradeoffs:

**Option 1: ExternalTaskSensor** — DAG B contains a sensor task that polls for DAG A's completion before starting its own work. Easy to set up but holds an Airflow worker slot while polling, which can exhaust worker capacity if many DAGs are waiting simultaneously.

**Option 2: TriggerDagRunOperator** — The final task in DAG A explicitly triggers DAG B. Cleaner resource usage but creates tight coupling between teams. If DAG A changes its final task name, DAG B breaks.

**Option 3: Dataset-based scheduling (Airflow 2.4+)** — DAG A declares that it produces a "dataset" (a logical data asset). DAG B declares that it is triggered when that dataset is updated. Airflow handles the dependency automatically. This is the most loosely coupled approach and the recommended modern pattern. Teams agree on a dataset name as their contract, not on internal DAG implementation details.

For team-level SLA governance, the DAG A owner publishes an SLA (e.g., "will complete by 6 AM"). DAG B owner builds their pipeline assuming that SLA is met and monitors via Airflow's SLA miss callbacks. This creates an explicit, documented dependency contract between teams.

---

**Q10: LinkedIn processes 7 trillion events per day. Walk through how you would architect their data platform if building it from scratch today.**

**Answer:**

I would build this in four layers with clear boundaries.

**Ingestion layer (Kafka):**
50+ broker Kafka cluster across multiple data centers, with tiered storage (Kafka KIP-405) to retain events cheaply in S3 for 30-90 days. Partitioning strategy varies by topic: user activity events partitioned by user_id (enabling per-user aggregations without shuffles), content impression events partitioned by content_id (for content analytics). Confluent Schema Registry enforces Avro schemas and enables safe evolution. This layer is the single source of truth for all raw events.

**Real-time processing layer (Flink):**
Flink jobs consuming from Kafka, maintaining per-user and per-content state (RocksDB backend for terabytes of state). Use cases: real-time ML feature computation ("how many profile views has this user received in the last hour?"), feed ranking signal aggregation, connection recommendation signals, spam and fraud detection. Checkpoints every 30 seconds to S3. Output to Venice (feature store) for online serving and to the data lake for analytical access.

**Batch and analytical layer (Spark + Apache Iceberg on S3):**
Flink writes raw events to Iceberg tables on S3 in near-real-time (micro-batches every 5 minutes). Spark jobs read Iceberg tables for: complex historical aggregations, weekly model training (collaborative filtering for "People You May Know," job recommendations), compliance and regulatory reporting, and data quality validation. Apache Airflow orchestrates job scheduling and dependency management. Iceberg provides ACID guarantees, time travel for debugging, and efficient file pruning.

**Serving layer:**
Venice (LinkedIn's custom feature store) serves ML features at single-digit millisecond P99 latency. Apache Pinot (also created at LinkedIn) serves sub-second OLAP queries on recent event data for ads pacing and analytics dashboards. Espresso (LinkedIn's distributed document store) for member profile reads. Redis for caching frequently accessed aggregations.

**Key architectural principles:** Kafka as the central nervous system for all event flows, strict separation between real-time and batch paths with a shared data lake as the integration point, Iceberg as the table format to enable both Spark batch and Flink streaming to read/write the same tables consistently, and the feature store as the bridge between offline model training and online inference.

---

*End of Chapter 45 — Stream and Batch Processing*

*Next: Chapter 46 — Data Warehouses and OLAP Systems (Snowflake, BigQuery, Redshift)*
