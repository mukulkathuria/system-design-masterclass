# 37. Observability — Logs, Metrics, and Traces

> *"You can't manage what you can't measure. And in distributed systems, you can't measure what you can't observe."*

---

## Table of Contents

1. [What Is Observability?](#what-is-observability)
2. [The Three Pillars](#the-three-pillars)
3. [Logs — Deep Dive](#logs--deep-dive)
4. [ELK Stack](#elk-stack)
5. [Fluentd and Fluent Bit](#fluentd-and-fluent-bit)
6. [Metrics — Deep Dive](#metrics--deep-dive)
7. [Prometheus and Grafana](#prometheus-and-grafana)
8. [Distributed Tracing](#distributed-tracing)
9. [OpenTelemetry](#opentelemetry)
10. [Jaeger and Zipkin](#jaeger-and-zipkin)
11. [Trace Context Propagation](#trace-context-propagation)
12. [Sampling Strategies](#sampling-strategies)
13. [SLIs, SLOs, SLAs, and Error Budgets](#slis-slos-slas-and-error-budgets)
14. [Alerting and On-Call](#alerting-and-on-call)
15. [How Google Achieves 99.99% SLA](#how-google-achieves-9999-sla)
16. [Datadog vs New Relic vs Honeycomb](#datadog-vs-new-relic-vs-honeycomb)
17. [eBPF for Observability](#ebpf-for-observability)
18. [Unsolved Problems](#unsolved-problems)
19. [Agent Discussion](#-agent-discussion)
20. [Top 10 Interview Questions](#-top-10-interview-questions)

---

## What Is Observability?

### The Plain English Explanation

Imagine you're a doctor. A patient comes in and says "I feel bad." You can't just open them up and look — you have to **observe** them: check temperature, blood pressure, listen to their heart, run blood tests. Each test gives you a *different signal* about what's happening inside a system you can't directly see.

Observability in software is the same idea. Your distributed system — dozens of microservices, databases, queues, caches — is a black box at runtime. Observability is the discipline of **instrumenting that system** so you can answer any question about its internal state purely from the signals it emits externally.

The classic engineering definition comes from control theory:

> A system is **observable** if its current internal state can be determined from its external outputs.

### Monitoring vs. Observability

| Monitoring | Observability |
|-----------|---------------|
| "Is the system up?" | "Why is the system slow?" |
| Dashboard of known metrics | Ability to ask new questions |
| Reactive (alerts when bad) | Proactive (explore any state) |
| Predefined failure modes | Unknown unknowns |
| Good for stable systems | Essential for distributed systems |

**Monitoring** tells you when something is broken. **Observability** tells you *why* it's broken — including failures you've never seen before.

### Why It Matters More Now

In a monolith, a stack trace tells you everything. In a system with 500 microservices, a single user request touches 30+ services. When that request fails, which service caused it? Which database query was slow? Did a network partition occur between services 7 and 8?

Without observability, you're debugging in the dark.

---

## The Three Pillars

```
┌─────────────────────────────────────────────────────────────┐
│                  OBSERVABILITY TRINITY                       │
│                                                             │
│   ┌──────────────┐  ┌──────────────┐  ┌──────────────┐    │
│   │    LOGS      │  │   METRICS    │  │   TRACES     │    │
│   │              │  │              │  │              │    │
│   │ "What        │  │ "How much /  │  │ "Where did   │    │
│   │  happened?"  │  │  how often?" │  │  time go?"   │    │
│   │              │  │              │  │              │    │
│   │ Discrete     │  │ Aggregated   │  │ End-to-end   │    │
│   │ events       │  │ measurements │  │ request flow │    │
│   │              │  │              │  │              │    │
│   │ High detail, │  │ Low overhead,│  │ Context      │    │
│   │ high volume  │  │ queryable    │  │ across svcs  │    │
│   └──────────────┘  └──────────────┘  └──────────────┘    │
│                                                             │
│         Together they answer: "Is the system healthy        │
│         and where exactly is the problem?"                  │
└─────────────────────────────────────────────────────────────┘
```

### Signal Comparison

| Dimension | Logs | Metrics | Traces |
|-----------|------|---------|--------|
| **Cardinality** | Unbounded | Low (pre-aggregated) | High (per-request) |
| **Cost** | High storage | Low | Medium |
| **Latency** | Near-real-time | Real-time | Near-real-time |
| **Query style** | Full-text search | Time-series math | Graph traversal |
| **Best for** | Debugging specific events | Capacity planning, alerting | Request flow analysis |
| **Example tool** | Elasticsearch | Prometheus | Jaeger |

### The Golden Signals (Google SRE)

Google defines four "golden signals" — the minimum viable metrics for any service:

1. **Latency** — how long requests take (distinguish successful vs. error latency)
2. **Traffic** — how much demand (requests/sec, messages/sec)
3. **Errors** — rate of failed requests (explicit 5xx, implicit wrong results)
4. **Saturation** — how "full" the service is (CPU %, queue depth, thread pool)

When all four golden signals are healthy, the service is healthy. When any deviates, you investigate using logs and traces.

---

## Logs — Deep Dive

### What Is a Log?

A log is a **timestamped, immutable record of a discrete event** that occurred in your system.

```
2024-01-15T14:32:17.843Z INFO  [UserService] User login successful
  user_id=u_8472ab
  ip=192.168.1.100
  session_id=sess_9f2e3d
  duration_ms=47
  auth_method=oauth2
```

### Unstructured vs. Structured Logs

**Unstructured logs** (legacy) — human-readable free text:
```
Jan 15 14:32:17 webserver: User 8472ab logged in from 192.168.1.100 in 47ms
```

Problems:
- Regex parsing is fragile and expensive
- Fields vary between services
- Impossible to aggregate or filter efficiently at scale

**Structured logs** (modern) — machine-parseable key-value pairs, typically JSON:
```json
{
  "timestamp": "2024-01-15T14:32:17.843Z",
  "level": "INFO",
  "service": "user-service",
  "event": "user.login",
  "user_id": "u_8472ab",
  "ip": "192.168.1.100",
  "session_id": "sess_9f2e3d",
  "duration_ms": 47,
  "auth_method": "oauth2",
  "trace_id": "abc123def456",
  "span_id": "789xyz"
}
```

Benefits:
- Filter by any field: `level=ERROR AND service=payment-service`
- Aggregate: `AVG(duration_ms) GROUP BY auth_method`
- Join with traces via `trace_id`
- Parse once at ingestion, query many times

### Log Levels

```
TRACE  → Most granular. Method entry/exit. Never in production.
DEBUG  → Variable values, execution paths. Dev/staging only.
INFO   → Normal operations. Request received, job started.
WARN   → Unusual but recoverable. Retry attempt, cache miss.
ERROR  → Failed operation, but service continues. DB query failed.
FATAL  → Service cannot continue. Must page someone immediately.
```

**The level hierarchy matters:**

```
Production services should run at INFO level.
When debugging an incident, temporarily drop to DEBUG.
Never run TRACE or DEBUG in production at scale — it will:
  1. Flood your log aggregation pipeline
  2. Expose sensitive data in logs
  3. Blow your storage budget
```

### Log Architecture in a Microservices System

```
┌─────────────────────────────────────────────────────────────────┐
│                   CENTRALIZED LOGGING ARCHITECTURE              │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │Service A │  │Service B │  │Service C │  │Service D │      │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘      │
│       │              │              │              │            │
│       ▼              ▼              ▼              ▼            │
│  ┌──────────────────────────────────────────────────────┐      │
│  │              LOG COLLECTORS (Fluent Bit)              │      │
│  │         (one per node / sidecar per pod)              │      │
│  └──────────────────────────┬───────────────────────────┘      │
│                             │                                   │
│                    ┌────────▼────────┐                         │
│                    │   Message Queue  │                         │
│                    │ (Kafka / Kinesis)│                         │
│                    └────────┬────────┘                         │
│                             │                                   │
│                    ┌────────▼────────┐                         │
│                    │  Log Processor  │                         │
│                    │   (Logstash /   │                         │
│                    │    Fluentd)     │                         │
│                    └────────┬────────┘                         │
│                             │                                   │
│              ┌──────────────┴──────────────┐                   │
│              ▼                             ▼                   │
│    ┌──────────────────┐         ┌──────────────────┐          │
│    │   Elasticsearch  │         │  Cold Storage    │          │
│    │   (hot storage,  │         │  (S3 / GCS,      │          │
│    │    7-30 days)    │         │   90-365 days)   │          │
│    └─────────┬────────┘         └──────────────────┘          │
│              │                                                  │
│    ┌─────────▼────────┐                                        │
│    │     Kibana       │                                        │
│    │  (visualization) │                                        │
│    └──────────────────┘                                        │
└─────────────────────────────────────────────────────────────────┘
```

### Log Sampling

At massive scale, logging every event is cost-prohibitive. Strategies:

1. **Error-always sampling** — log 100% of errors, sample successes at 1%
2. **Adaptive sampling** — increase log rate when error rate rises
3. **Head-based sampling** — decide at request start whether to log
4. **Tail-based sampling** — buffer and decide after request completes (better but complex)

### Log Correlation

The most powerful pattern: embed the **trace ID** in every log line. Now you can:
- Start with a failing trace in Jaeger
- Jump to the exact log lines for that request
- See the full context of what the service was doing

```python
import logging
import uuid

def handle_request(request):
    trace_id = request.headers.get("X-Trace-ID", str(uuid.uuid4()))
    
    # Bind trace_id to all log calls in this context
    log = logging.getLogger(__name__).bind(
        trace_id=trace_id,
        user_id=request.user.id,
        endpoint=request.path
    )
    
    log.info("request.received", method=request.method)
    
    try:
        result = process(request)
        log.info("request.success", duration_ms=elapsed())
        return result
    except Exception as e:
        log.error("request.failed", error=str(e), exc_info=True)
        raise
```

---

## ELK Stack

### The Stack

**E**lasticsearch + **L**ogstash + **K**ibana — the classic open-source log pipeline.

```
┌──────────────────────────────────────────────────────────────┐
│                       ELK STACK                              │
│                                                              │
│  Raw Logs ──► Logstash ──► Elasticsearch ──► Kibana         │
│              (process)      (store/index)   (visualize)      │
│                                                              │
│  Modern: Beats (Filebeat) replaces Logstash for collection   │
│                                                              │
│  Filebeat ──► Logstash ──► Elasticsearch ──► Kibana         │
│  (ship)      (transform)    (store)          (dashboard)     │
└──────────────────────────────────────────────────────────────┘
```

### Elasticsearch

A distributed, RESTful search and analytics engine built on Apache Lucene.

**Key concepts:**
- **Index** — logical collection of documents (like a database table)
- **Shard** — physical partition of an index (enables horizontal scaling)
- **Replica** — copy of a shard for high availability
- **Document** — a JSON record (a single log line)
- **Mapping** — schema definition for an index

**Index strategy for logs:**
```
# Time-based index rotation (daily)
logs-app-2024.01.15
logs-app-2024.01.16
logs-app-2024.01.17

# Use index aliases to query across date ranges:
GET logs-app-*/_search
{
  "query": {
    "bool": {
      "must": [
        { "match": { "level": "ERROR" } },
        { "range": { "@timestamp": { "gte": "now-1h" } } }
      ]
    }
  }
}
```

**Why Elasticsearch is fast:**
- Inverted index — maps terms to documents (like a book's index)
- Segment-based writes — appends to immutable segments, merges asynchronously
- Fielddata / doc values — columnar storage for aggregations
- Near-real-time (NRT) — documents searchable within ~1 second

### Logstash

A data processing pipeline: collect → filter → output.

```ruby
# logstash.conf example

input {
  kafka {
    bootstrap_servers => "kafka:9092"
    topics => ["app-logs"]
    codec => json
  }
}

filter {
  # Parse timestamp
  date {
    match => ["timestamp", "ISO8601"]
    target => "@timestamp"
  }
  
  # Add geo info from IP
  geoip {
    source => "client_ip"
    target => "geo"
  }
  
  # Drop health check noise
  if [endpoint] == "/health" {
    drop {}
  }
  
  # Enrich with deployment info
  mutate {
    add_field => {
      "environment" => "${ENV:production}"
      "datacenter"  => "${DC:us-east-1}"
    }
  }
}

output {
  elasticsearch {
    hosts => ["https://elasticsearch:9200"]
    index => "logs-%{service}-%{+YYYY.MM.dd}"
    user => "logstash_writer"
    password => "${ES_PASSWORD}"
  }
}
```

### Kibana

The visualization layer. Key features:

- **Discover** — ad-hoc log search with full-text and field filters
- **Dashboard** — pin saved searches/visualizations into operational views
- **Lens** — drag-and-drop chart builder
- **Alerting** — trigger notifications from log patterns
- **APM** — application performance monitoring (integrates with traces)

### Scaling Elasticsearch

```
Challenges at scale:
┌────────────────────────────────────────┐
│ 100GB/day logs × 365 days = 36.5 TB   │
│ With 2x replication = 73 TB           │
│ With Logstash parsing overhead = 2-3x │
└────────────────────────────────────────┘

Solutions:
1. ILM (Index Lifecycle Management)
   Hot  (0-7 days)   → fast SSD nodes, fully searchable
   Warm (7-30 days)  → slower HDD nodes, read-only
   Cold (30-90 days) → frozen/compressed
   Delete (90+ days) → purge or archive to S3

2. Data tiers
   Coordinate nodes → route queries
   Data hot nodes   → ingest + recent queries  
   Data warm nodes  → historical queries
   
3. Frozen indices (Elastic 7.x+)
   Store on S3, mount on demand
   10x cheaper storage, 10-100x slower queries
```

---

## Fluentd and Fluent Bit

### Why Not Just Use Logstash?

Logstash runs on JVM — heavy (512MB+ RAM per instance). You need log collection on every node. Enter **Fluentd** (Ruby, ~40MB RAM) and **Fluent Bit** (C, ~1MB RAM).

```
Footprint comparison:
  Logstash:   ~512MB RAM, ~200ms startup
  Fluentd:    ~40MB RAM,  ~20ms startup
  Fluent Bit: ~1MB RAM,   ~5ms startup

Typical deployment:
  Fluent Bit  → runs as DaemonSet on every K8s node (sidecar)
  Fluentd     → runs as aggregator/processor in cluster
  Logstash    → heavy transformation (if needed)
```

### Fluent Bit Architecture

```
┌───────────────────────────────────────────────────┐
│                  FLUENT BIT PIPELINE               │
│                                                   │
│  INPUT          PARSER       FILTER       OUTPUT  │
│                                                   │
│  tail           json         grep         es      │
│  (read files)   (structure)  (drop noise) (send)  │
│                                                   │
│  forward        regex        modify        kafka  │
│  (receive)      (extract)    (add fields)         │
│                                                   │
│  systemd        logfmt       record_mod   stdout  │
│  (journald)                  (transform)          │
└───────────────────────────────────────────────────┘
```

```yaml
# fluent-bit.conf for Kubernetes
[SERVICE]
    Flush        5
    Log_Level    info
    Parsers_File parsers.conf

[INPUT]
    Name              tail
    Path              /var/log/containers/*.log
    Parser            docker
    Tag               kube.*
    Refresh_Interval  5
    Mem_Buf_Limit     50MB

[FILTER]
    Name                kubernetes
    Match               kube.*
    Kube_URL            https://kubernetes.default.svc:443
    Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
    Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
    Merge_Log           On
    Keep_Log            Off
    K8S-Logging.Parser  On

[FILTER]
    Name    grep
    Match   kube.*
    Exclude log /health|/ready|/metrics

[OUTPUT]
    Name            es
    Match           *
    Host            elasticsearch.logging.svc.cluster.local
    Port            9200
    Index           kube-logs
    Type            _doc
    Generate_ID     On
    Logstash_Format On
    Logstash_Prefix kube
    Time_Key        @timestamp
```

---

## Metrics — Deep Dive

### What Is a Metric?

A metric is a **numeric measurement captured over time** — a time series. Unlike logs (discrete events), metrics are continuously aggregated.

```
time        value
─────────────────
14:00:00    432
14:00:15    445
14:00:30    428
14:00:45    461
14:01:00    439
```

### The Four Metric Types

#### 1. Counter
Monotonically increasing value. Resets to zero on restart.

```python
# What it measures: total count of events since startup
http_requests_total{method="GET", status="200"} = 10482
http_requests_total{method="POST", status="500"} = 3

# Usage: compute rate over time window
# rate(http_requests_total[5m]) → requests per second
```

Best for: request count, error count, bytes sent.

#### 2. Gauge
Instantaneous value, can go up or down.

```python
# What it measures: current state right now
memory_used_bytes = 2147483648  # 2GB
active_connections = 847
queue_depth = 23
temperature_celsius = 72.4
```

Best for: memory usage, CPU%, active connections, queue depth.

#### 3. Histogram
Counts observations and buckets them by value range.

```python
# Measures distribution of values across predefined buckets
http_request_duration_seconds_bucket{le="0.005"} = 1234   # < 5ms
http_request_duration_seconds_bucket{le="0.01"}  = 2345   # < 10ms
http_request_duration_seconds_bucket{le="0.025"} = 5678   # < 25ms
http_request_duration_seconds_bucket{le="0.05"}  = 8901   # < 50ms
http_request_duration_seconds_bucket{le="0.1"}   = 10234  # < 100ms
http_request_duration_seconds_bucket{le="+Inf"}  = 10500  # all

http_request_duration_seconds_sum   = 1243.7   # total seconds spent
http_request_duration_seconds_count = 10500    # total observations

# Compute percentile: histogram_quantile(0.99, rate(http_request_duration_seconds_bucket[5m]))
```

Key insight: **Histograms are aggregatable across instances**. You can merge histograms from 100 servers to get a fleet-wide p99. Summaries cannot be merged.

#### 4. Summary
Pre-calculated quantiles on the client side.

```python
# Client computes percentiles from a sliding window
rpc_duration_seconds{quantile="0.5"}  = 0.012   # median
rpc_duration_seconds{quantile="0.9"}  = 0.048
rpc_duration_seconds{quantile="0.99"} = 0.234
rpc_duration_seconds_sum              = 4873.2
rpc_duration_seconds_count            = 98765
```

Limitation: cannot aggregate across instances. Use histograms instead for most cases.

### Cardinality Problem

**High cardinality** is the #1 scaling issue with metrics systems.

```
# BAD: user_id in a label = millions of time series
http_requests_total{user_id="u_8472ab", endpoint="/api/profile"} = 1

# GOOD: only low-cardinality dimensions as labels
http_requests_total{method="GET", endpoint="/api/profile", status="200"} = 18432
```

Prometheus stores each unique label combination as a separate time series.
With 1M users × 50 endpoints × 10 status codes = 500M time series → OOM crash.

Rule: **labels should have <100 distinct values**. Move high-cardinality data to logs or traces.

---

## Prometheus and Grafana

### Prometheus Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROMETHEUS ARCHITECTURE                       │
│                                                                 │
│   Target Services (expose /metrics endpoint)                    │
│   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│   │ Service A│  │ Service B│  │ Node     │  │ Postgres │     │
│   │:8080/    │  │:8080/    │  │ Exporter │  │ Exporter │     │
│   │ metrics  │  │ metrics  │  │:9100/    │  │:9187/    │     │
│   └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘     │
│        │              │              │              │           │
│        └──────────────┴──────────────┴──────────┬──┘           │
│                                                 │ SCRAPE       │
│                                       ┌─────────▼─────────┐   │
│                         ┌─────────────┤    PROMETHEUS     ├──►│
│                         │             │   (pull-based      │   │
│                         │             │    scraper)        │   │
│                  Service │             └─────────┬─────────┘   │
│                 Discovery│                       │             │
│                ┌─────────┘               ┌───────▼───────┐    │
│                │ (Kubernetes,            │  TSDB storage │    │
│                │  Consul,                │  (local disk) │    │
│                │  static config)         └───────┬───────┘    │
│                │                                 │            │
│                │                       ┌─────────▼─────────┐  │
│                │                       │  Alertmanager     │  │
│                │                       │  (route, dedupe,  │  │
│                │                       │   group, silence) │  │
│                │                       └─────────┬─────────┘  │
│                │                                 │            │
│                │                       ┌─────────▼─────────┐  │
│                │                       │  PagerDuty/Slack/ │  │
│                │                       │  Email/OpsGenie   │  │
│                │                       └───────────────────┘  │
│                │                                              │
│                │                       ┌───────────────────┐  │
│                └──────────────────────►│     GRAFANA       │  │
│                                        │  (dashboards,     │  │
│                                        │   PromQL queries) │  │
│                                        └───────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Pull vs. Push

Prometheus is **pull-based** (unusual): it scrapes endpoints on a schedule.

Advantages:
- Prometheus controls scrape rate (no thundering herd from targets)
- Easy to see when a target disappears (scrape fails = alert)
- No firewall rules needed from targets to Prometheus

Disadvantages:
- Short-lived jobs (batch scripts) die before being scraped → use **Pushgateway**
- Requires service discovery to find all targets
- Hard to push from behind NAT/firewall

### PromQL — The Query Language

```promql
# Requests per second over last 5 minutes
rate(http_requests_total[5m])

# Error rate (percentage)
rate(http_requests_total{status=~"5.."}[5m])
/ rate(http_requests_total[5m]) * 100

# 99th percentile latency
histogram_quantile(0.99,
  sum by (le, service) (
    rate(http_request_duration_seconds_bucket[5m])
  )
)

# CPU usage per pod
100 - (avg by (instance) (
  rate(node_cpu_seconds_total{mode="idle"}[5m])
) * 100)

# Alert: too many errors in last 5 min
ALERT HighErrorRate
  IF rate(http_requests_total{status=~"5.."}[5m]) > 0.05
  FOR 2m
  LABELS { severity="critical" }
  ANNOTATIONS {
    summary = "High error rate on {{ $labels.service }}"
    description = "Error rate is {{ $value | humanizePercentage }}"
  }
```

### Grafana

The de facto standard for metric dashboards, supporting 50+ data sources.

```
Key Grafana patterns:

1. USE Method (Utilization, Saturation, Errors)
   - One row per resource type (CPU, memory, network, disk)
   - Three panels per row: utilization %, saturation indicator, error rate

2. RED Method (Rate, Errors, Duration)
   - For services/APIs
   - Three panels: requests/sec, error %, latency percentiles

3. Four Golden Signals dashboard
   - Latency (p50, p95, p99)
   - Traffic (req/sec)
   - Errors (4xx rate, 5xx rate)
   - Saturation (CPU%, memory%, disk%)
```

### Thanos / Cortex — Long-Term Prometheus Storage

Prometheus's local TSDB has limits:
- Single machine storage (~15-30 days practical)
- No HA (two Prometheus instances means duplicate data)
- No global view across regions

Solutions:

```
THANOS:
  Sidecar runs next to each Prometheus
  Uploads blocks to S3/GCS every 2 hours
  Query layer merges results across all Prometheus instances
  Compact layer deduplicates and downsamples old data

CORTEX / MIMIR (Grafana):
  Fully distributed, multi-tenant Prometheus
  Microservices architecture (query frontend, ingester, compactor)
  Horizontally scalable: thousands of metrics/sec per instance
```

---

## Distributed Tracing

### The Problem with Just Logs and Metrics

In a microservices system, a user's checkout request might look like:

```
Client → API Gateway → Auth Service → Product Service → Inventory Service
       → Payment Service → Order Service → Notification Service → Email
```

If the checkout takes 4 seconds (expected: 200ms), which service is slow?

- Metrics tell you "payment-service p99 is 3.8s" — but was it slow for *this* user?
- Logs tell you *that* requests came in — but not *which* requests are correlated

**You need to see the entire request tree with timing for each node.**

### What Is a Trace?

A **trace** represents the complete journey of a single request through a distributed system.

```
TRACE: trace_id=abc123   (total: 4.2s)
│
├── SPAN: api-gateway         0ms → 12ms    (12ms)
│
├── SPAN: auth-service        12ms → 67ms   (55ms)
│   └── SPAN: redis-get       15ms → 20ms   (5ms)  [cache miss]
│
├── SPAN: product-service     67ms → 189ms  (122ms)
│   └── SPAN: postgres-query  70ms → 185ms  (115ms) [SLOW!]
│
├── SPAN: payment-service     189ms → 3891ms (3702ms) [ROOT CAUSE]
│   ├── SPAN: stripe-api      190ms → 3700ms (3510ms) [external slow]
│   └── SPAN: postgres-write  3700ms → 3890ms (190ms)
│
└── SPAN: order-service       3891ms → 4200ms (309ms)
    └── SPAN: kafka-publish   3895ms → 4190ms (295ms)
```

Immediately obvious: `payment-service → stripe-api` took 3.5 seconds. The Stripe API was slow.

### Anatomy of a Span

```json
{
  "trace_id": "abc123def456789",
  "span_id": "span_0042",
  "parent_span_id": "span_0001",
  "operation_name": "payment-service.charge",
  "service_name": "payment-service",
  "start_time": 1705329937189000,
  "duration_microseconds": 3702000,
  "status": "OK",
  "tags": {
    "http.method": "POST",
    "http.url": "https://api.stripe.com/v1/charges",
    "http.status_code": 200,
    "payment.amount_cents": 4999,
    "payment.currency": "USD"
  },
  "logs": [
    {
      "timestamp": 1705329937190000,
      "message": "Calling Stripe API",
      "fields": { "amount": 4999 }
    },
    {
      "timestamp": 1705329940699000,
      "message": "Stripe API returned",
      "fields": { "charge_id": "ch_abc123" }
    }
  ]
}
```

---

## OpenTelemetry

### Why OpenTelemetry?

Before OTel, every observability vendor had their own SDK:
- Datadog agent SDK
- New Relic agent SDK
- Jaeger client library
- Zipkin client library

You'd instrument your code with Vendor A's SDK. Switching to Vendor B meant **re-instrumenting everything**.

OpenTelemetry (OTel) — created by merging OpenCensus and OpenTracing — is a **vendor-neutral, open standard** for generating, collecting, and exporting telemetry.

```
With OpenTelemetry:

Your Code → [OTel SDK] → [OTel Collector] → Jaeger
                                          → Datadog
                                          → New Relic
                                          → Prometheus
                                          → Elasticsearch

Change vendor = change one config line, not all your code
```

### OTel Architecture

```
┌───────────────────────────────────────────────────────────────┐
│                  OPENTELEMETRY ARCHITECTURE                    │
│                                                               │
│  ┌─────────────────────────────────────────────────────┐     │
│  │  YOUR APPLICATION                                    │     │
│  │                                                     │     │
│  │  from opentelemetry import trace, metrics, logs     │     │
│  │                                                     │     │
│  │  tracer  = trace.get_tracer("my-service")           │     │
│  │  meter   = metrics.get_meter("my-service")          │     │
│  │  logger  = logs.get_logger("my-service")            │     │
│  │                                                     │     │
│  │  [OTel SDK]                                         │     │
│  │    ├── TraceProvider (BatchSpanProcessor)           │     │
│  │    ├── MeterProvider (PeriodicExportingReader)      │     │
│  │    └── LoggerProvider (BatchLogProcessor)           │     │
│  └──────────────────────┬──────────────────────────────┘     │
│                         │  OTLP (gRPC or HTTP)               │
│                         ▼                                     │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              OTEL COLLECTOR                           │    │
│  │                                                      │    │
│  │  Receivers → Processors → Exporters                  │    │
│  │                                                      │    │
│  │  otlp/grpc    batch          jaeger                  │    │
│  │  prometheus   memory_limiter prometheus              │    │
│  │  zipkin       tail_sampling  datadog                 │    │
│  │  filelog      k8sattributes  elasticsearch           │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                         │                                     │
│         ┌───────────────┼───────────────┐                    │
│         ▼               ▼               ▼                    │
│      Jaeger          Prometheus      Elasticsearch            │
│      (traces)        (metrics)       (logs)                  │
└───────────────────────────────────────────────────────────────┘
```

### OTel SDK — Code Example

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter
from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
from opentelemetry.instrumentation.httpx import HTTPXClientInstrumentor

# Setup (once at startup)
provider = TracerProvider(
    resource=Resource.create({
        "service.name": "payment-service",
        "service.version": "1.4.2",
        "deployment.environment": "production"
    })
)
provider.add_span_processor(
    BatchSpanProcessor(
        OTLPSpanExporter(endpoint="http://otel-collector:4317")
    )
)
trace.set_tracer_provider(provider)

# Auto-instrument frameworks (zero code change)
FastAPIInstrumentor.instrument()
HTTPXClientInstrumentor.instrument()

# Manual instrumentation for custom spans
tracer = trace.get_tracer("payment-service")

async def process_payment(order_id: str, amount_cents: int):
    with tracer.start_as_current_span("process_payment") as span:
        span.set_attribute("order.id", order_id)
        span.set_attribute("payment.amount_cents", amount_cents)
        
        try:
            with tracer.start_as_current_span("validate_card"):
                card = await validate_card(order_id)
            
            with tracer.start_as_current_span("charge_stripe") as charge_span:
                charge_span.set_attribute("stripe.amount", amount_cents)
                result = await stripe.charges.create(amount=amount_cents)
                charge_span.set_attribute("stripe.charge_id", result.id)
            
            span.set_status(trace.StatusCode.OK)
            return result
            
        except Exception as e:
            span.set_status(trace.StatusCode.ERROR, str(e))
            span.record_exception(e)
            raise
```

### OTel Collector Config

```yaml
# otel-collector.yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  
  prometheus:
    config:
      scrape_configs:
        - job_name: 'otel-collector'
          static_configs:
            - targets: ['localhost:8888']

processors:
  batch:
    timeout: 1s
    send_batch_size: 1024
  
  memory_limiter:
    limit_mib: 512
    spike_limit_mib: 128
    check_interval: 5s
  
  tail_sampling:
    decision_wait: 10s
    num_traces: 100000
    policies:
      - name: errors-policy
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow-policy
        type: latency
        latency: { threshold_ms: 1000 }
      - name: probabilistic-policy
        type: probabilistic
        probabilistic: { sampling_percentage: 10 }
  
  k8sattributes:
    auth_type: serviceAccount
    extract:
      metadata:
        - k8s.pod.name
        - k8s.namespace.name
        - k8s.deployment.name

exporters:
  jaeger:
    endpoint: jaeger-collector:14250
    tls:
      insecure: true
  
  prometheus:
    endpoint: "0.0.0.0:8889"
  
  elasticsearch:
    endpoints: ["https://elasticsearch:9200"]
    logs_index: otel-logs

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, tail_sampling, batch]
      exporters: [jaeger]
    
    metrics:
      receivers: [otlp, prometheus]
      processors: [memory_limiter, batch]
      exporters: [prometheus]
    
    logs:
      receivers: [otlp]
      processors: [memory_limiter, k8sattributes, batch]
      exporters: [elasticsearch]
```

---

## Jaeger and Zipkin

### Jaeger

Originally built by Uber, now a CNCF graduated project.

```
JAEGER ARCHITECTURE:

┌──────────────┐    UDP/HTTP    ┌─────────────────┐
│  Application │ ─────────────► │ Jaeger Agent    │
│  (OTel SDK)  │                │ (sidecar, local)│
└──────────────┘                └────────┬────────┘
                                         │ gRPC
                                ┌────────▼────────┐
                                │ Jaeger Collector│
                                │ (validates,     │
                                │  indexes spans) │
                                └────────┬────────┘
                                         │
                         ┌───────────────┼──────────────┐
                         ▼               ▼              ▼
                      Cassandra      Elasticsearch   Badger
                      (production)   (alternative)   (dev/test)
                         │
                ┌────────▼────────┐
                │  Jaeger Query   │
                │  (REST API)     │
                └────────┬────────┘
                         │
                ┌────────▼────────┐
                │  Jaeger UI      │
                │  (Gantt charts, │
                │   service maps) │
                └─────────────────┘
```

**Key Jaeger UI features:**
- Trace timeline (Gantt chart view)
- Service dependency graph (auto-generated from traces)
- Compare two traces side by side
- Search by service, operation, tags, duration, time range

### Zipkin

Simpler than Jaeger, originally from Twitter. Smaller footprint.

```
ZIPKIN vs JAEGER:

Feature          Zipkin        Jaeger
─────────────────────────────────────
Origin           Twitter       Uber
Language         Java          Go
Storage          MySQL/ES/     Cassandra/
                 Cassandra     ES/Badger
Adaptive sample  No            Yes
Service graph    Basic         Rich
OTel support     Via collector Native
UI complexity    Simple        Feature-rich
Best for         Simple setups Complex enterprise
```

---

## Trace Context Propagation

### The Core Problem

When Service A calls Service B over HTTP, how does Service B know it's part of trace `abc123`? The trace context must be propagated in the **request headers**.

```
┌─────────────┐     HTTP Request      ┌─────────────┐
│  Service A  │ ───────────────────► │  Service B  │
│             │  Headers:             │             │
│ span_id=001 │  traceparent:         │ Creates new │
│ trace_id=   │  00-abc123def456-     │ child span  │
│   abc123    │  001122334455-01      │ parent=001  │
└─────────────┘                       └─────────────┘
```

### W3C TraceContext Standard

The W3C standardized how to propagate trace context in HTTP headers:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             ^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^ ^^
             |  trace-id (128-bit hex)            parent-span-id  flags
             version                              (64-bit hex)    (01=sampled)

tracestate: vendor1=value1,vendor2=value2
(optional vendor-specific state)
```

### Propagation in Practice

```python
# Service A — Outgoing HTTP call
import httpx
from opentelemetry.propagate import inject

headers = {}
inject(headers)  # Automatically injects traceparent, tracestate

response = await httpx.AsyncClient().post(
    "http://payment-service/charge",
    headers=headers,
    json={"amount": 4999}
)

# Service B — Incoming HTTP call (FastAPI auto-instrumented)
from opentelemetry.propagate import extract

@app.post("/charge")
async def charge(request: Request):
    # OTel auto-instrumentation extracts context automatically
    # Span is automatically created as child of the incoming trace
    ctx = extract(dict(request.headers))
    # ... business logic
```

### Propagation for Message Queues

Propagation through async boundaries (Kafka, SQS) requires carrying context in message metadata:

```python
# Producer (Service A publishing to Kafka)
from opentelemetry.propagate import inject

message_headers = {}
inject(message_headers)  # Puts trace context in headers

kafka_producer.send(
    "payment-events",
    value={"order_id": "ord_123"},
    headers=[(k, v.encode()) for k, v in message_headers.items()]
)

# Consumer (Service B consuming from Kafka)
from opentelemetry.propagate import extract

for message in kafka_consumer:
    headers = {k: v.decode() for k, v in message.headers}
    ctx = extract(headers)
    
    with tracer.start_as_current_span(
        "process-payment-event",
        context=ctx,
        kind=SpanKind.CONSUMER
    ) as span:
        process(message.value)
```

---

## Sampling Strategies

### Why You Can't Trace 100% of Requests

At Google/Netflix/Amazon scale:
- 1 million requests/second
- Each request generates 10-30 spans
- Each span is ~2KB

**Full tracing = 20M spans/sec = 40 GB/sec = 3.5 PB/day**

Impossible. You must sample.

### Sampling Strategy Comparison

```
┌─────────────────────────────────────────────────────────────┐
│                  SAMPLING STRATEGIES                         │
├─────────────────┬──────────────────────────────────────────┤
│ Strategy        │ How it works                              │
├─────────────────┼──────────────────────────────────────────┤
│ HEAD-BASED      │ Decide at request start. Fast, simple.    │
│ (random 10%)    │ Miss rare slow/error requests.            │
│                 │                                           │
│ TAIL-BASED      │ Buffer spans. Decide after completion.    │
│                 │ Sample all errors + slow + random 1%.     │
│                 │ Expensive (need to hold all spans in RAM) │
│                 │                                           │
│ RATE LIMITING   │ Sample N traces/sec, regardless of load.  │
│                 │ Good for low-traffic + high-traffic.      │
│                 │                                           │
│ ADAPTIVE        │ Jaeger adjusts sample rate per operation  │
│                 │ targeting ~1 trace/sec/operation.         │
│                 │                                           │
│ PARENT-BASED    │ If parent was sampled, child is sampled.  │
│                 │ Ensures complete traces.                  │
└─────────────────┴──────────────────────────────────────────┘
```

### Tail-Based Sampling Implementation

```python
# Simplified tail-based sampler pseudocode

class TailBasedSampler:
    def __init__(self):
        self.buffer = {}           # trace_id → list of spans
        self.decision_window = 30  # seconds to wait for all spans
    
    def receive_span(self, span):
        trace_id = span.trace_id
        
        if trace_id not in self.buffer:
            self.buffer[trace_id] = {
                "spans": [],
                "received_at": time.now(),
                "has_error": False,
                "max_duration_ms": 0
            }
        
        trace = self.buffer[trace_id]
        trace["spans"].append(span)
        
        if span.status == ERROR:
            trace["has_error"] = True
        
        if span.duration_ms > trace["max_duration_ms"]:
            trace["max_duration_ms"] = span.duration_ms
    
    def flush_decisions(self):
        now = time.now()
        for trace_id, trace in list(self.buffer.items()):
            if now - trace["received_at"] > self.decision_window:
                if self.should_sample(trace):
                    self.export(trace["spans"])
                del self.buffer[trace_id]
    
    def should_sample(self, trace) -> bool:
        # Always sample errors
        if trace["has_error"]:
            return True
        
        # Always sample slow requests (p99 threshold)
        if trace["max_duration_ms"] > 1000:
            return True
        
        # Sample 5% of everything else
        return random.random() < 0.05
```

### The Sampling Consistency Problem

Critical: **every service in a trace must make the same sampling decision**.

If Service A samples 10% and Service B samples 10%, then a trace collected by A has only a 1% chance of also being collected by B. You'll have incomplete traces.

Solution: **propagate the sampling decision** in the `traceparent` flags bit (`-01` = sampled, `-00` = not sampled). Every downstream service respects the upstream decision.

---

## SLIs, SLOs, SLAs, and Error Budgets

### The Reliability Vocabulary

```
┌────────────────────────────────────────────────────────────┐
│                RELIABILITY HIERARCHY                        │
│                                                            │
│  SLA (Service Level Agreement)                             │
│  ├── External, contractual commitment                      │
│  ├── "We guarantee 99.9% availability"                     │
│  └── Breach → financial penalties, contract violation      │
│                                                            │
│  SLO (Service Level Objective)                             │
│  ├── Internal target, stricter than SLA                    │
│  ├── "We aim for 99.95% availability internally"          │
│  └── Breach → feature freeze, reliability work            │
│                                                            │
│  SLI (Service Level Indicator)                             │
│  ├── The actual measurement                                │
│  ├── "Availability = successful requests / total requests" │
│  └── The number you compare against SLO                    │
└────────────────────────────────────────────────────────────┘
```

### Defining Good SLIs

The SLI must be **meaningful to users**, not just easy to measure.

```
BAD SLI:  "CPU utilization < 80%"
          (Users don't care about CPU)

GOOD SLI: "Proportion of API requests returning success (2xx/3xx)
           within 300ms, as measured at the load balancer"

WHY GOOD:
- Measures what users experience (latency + success)
- Measured at the boundary users cross
- Quantifiable and queryable from existing metrics
```

### Common SLI Templates

| Service Type | SLI | Typical SLO |
|---|---|---|
| API | (successful requests) / (total requests) | 99.9% |
| API latency | (requests < 300ms) / (total requests) | 95% |
| Data pipeline | (records processed correctly) / (records ingested) | 99.99% |
| Storage | (successful reads + writes) / (all operations) | 99.99% |
| Batch job | (jobs completing within SLA window) / (jobs run) | 99.5% |

### Error Budgets

Google's core insight: **100% reliability is wrong**. It's too expensive and prevents you from shipping.

```
Error Budget = 1 - SLO

If SLO = 99.9%:
  Error Budget = 0.1% of requests can fail
  In a month (30 days):
    Total minutes = 43,200
    Allowed downtime = 43.2 minutes
    
  Once you've burned 43.2 minutes of downtime this month,
  you've exhausted your error budget.
```

**The error budget policy:**

```
Error budget remaining > 50%:
  → Ship features at normal pace
  → Reliability work can wait

Error budget remaining 10-50%:
  → Slow down releases
  → Prioritize reliability improvements

Error budget remaining 0-10%:
  → Feature freeze
  → All hands on reliability

Error budget exhausted:
  → No new releases until next period
  → Mandatory postmortems
  → SRE can block launches
```

### SLO Implementation in PromQL

```promql
# SLI: successful requests over 30-day rolling window
(
  sum(rate(http_requests_total{status!~"5.."}[30d]))
  /
  sum(rate(http_requests_total[30d]))
) * 100

# Error budget burn rate alert (Alertmanager rule)
# Alert when burning budget 14x faster than sustainable
ALERT ErrorBudgetBurnRateCritical
  IF (
    rate(http_requests_total{status=~"5.."}[1h])
    / rate(http_requests_total[1h])
  ) > (1 - 0.999) * 14
  FOR 5m
  LABELS { severity = "critical" }
  ANNOTATIONS {
    summary = "Error budget burning too fast"
    runbook = "https://wiki/runbooks/error-budget-burn"
  }
```

### Multi-Window Multi-Burn-Rate Alerts (Google SRE Workbook)

```
The problem with simple threshold alerts:
  Alert on >0.1% errors → too many false positives
  Alert on >1% errors → miss slow burns

Google's solution: alert on BURN RATE across multiple windows

Window    Burn Rate    Severity    % Budget Consumed
──────────────────────────────────────────────────────
1h + 5m   14x          critical    2% in 1 hour
6h + 30m  6x           critical    5% in 6 hours
1d + 2h   3x           warning     10% in 1 day
3d + 6h   1x           warning     10% in 3 days
```

---

## Alerting and On-Call

### Symptoms vs. Causes

**The #1 alerting mistake: alerting on causes instead of symptoms.**

```
BAD (cause-based):
  Alert: "CPU > 90%"
  Problem: CPU high might be a false alarm (batch job)
           CPU high might not affect users
           Doesn't tell you what users are experiencing

GOOD (symptom-based):
  Alert: "Error rate > 1% for 5 minutes"
  Alert: "p99 latency > 2s for 5 minutes"
  
  These directly measure user pain.
  CPU will naturally spike if these do.
```

### The Alerting Principles

1. **Every alert must be actionable.** If you can't describe what to do when it fires, don't alert.
2. **Every page wakes someone up.** If it's not worth waking someone for, make it a ticket.
3. **Alert on symptoms, graph causes.** Your dashboard shows CPU/memory/etc. — pages don't.
4. **Eliminate flapping.** Use `FOR 5m` to require sustained violation before paging.
5. **Batch related alerts.** Alertmanager groups similar alerts to prevent spam.

### Alert Fatigue

```
Alert fatigue cycle:
┌─────────────────────────────────────────────────────┐
│                                                     │
│  Too many alerts → engineers ignore alerts →        │
│  Real incidents missed → engineers dismiss all      │
│  alerts as noise → P0 outage goes undetected        │
│                                                     │
│  Metrics of healthy alerting:                       │
│  - >90% of pages require human action               │
│  - <1 page/shift during business hours              │
│  - <3 pages/shift on-call overnight                 │
│  - <5% false positive rate                          │
└─────────────────────────────────────────────────────┘
```

### Alertmanager Configuration

```yaml
# alertmanager.yaml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'cluster', 'service']
  group_wait: 30s        # Wait before firing first notification in group
  group_interval: 5m     # Wait between notifications for same group
  repeat_interval: 12h   # Re-notify if still firing after this long
  receiver: 'team-default'
  
  routes:
    - match:
        severity: critical
      receiver: 'pagerduty-critical'
      continue: true     # Also send to default receiver
    
    - match:
        severity: warning
      receiver: 'slack-warnings'
    
    - match_re:
        service: payment|checkout
      receiver: 'payments-team-pagerduty'

receivers:
  - name: 'pagerduty-critical'
    pagerduty_configs:
      - routing_key: '<PD_ROUTING_KEY>'
        severity: critical
        description: '{{ .GroupLabels.alertname }}: {{ .Annotations.summary }}'
        details:
          runbook: '{{ .Annotations.runbook }}'
  
  - name: 'slack-warnings'
    slack_configs:
      - api_url: '<SLACK_WEBHOOK>'
        channel: '#ops-warnings'
        title: '[{{ .Status | toUpper }}] {{ .GroupLabels.alertname }}'
        text: '{{ range .Alerts }}{{ .Annotations.description }}{{ end }}'

inhibit_rules:
  # If critical alert fires, suppress warnings for same service
  - source_match:
      severity: 'critical'
    target_match:
      severity: 'warning'
    equal: ['alertname', 'service']
```

### On-Call Runbooks

A runbook is a **step-by-step procedure for responding to a specific alert**.

```markdown
# Runbook: HighErrorRate — payment-service

## Alert Trigger
Error rate > 1% for 5 minutes on payment-service

## Severity
P1 if > 5% errors, P2 if 1-5%

## Impact
Users cannot complete purchases. ~$X revenue/minute at risk.

## Immediate Actions (0-5 min)
1. Check Grafana dashboard: https://grafana/d/payment-service
2. Is this a spike or sustained? (Check 1h window)
3. Check Slack #payments-incidents — is anyone already working on this?
4. Post in #payments-incidents: "Investigating HighErrorRate alert"

## Diagnosis Steps (5-15 min)

### Check downstream dependencies:
   - Stripe API status: https://status.stripe.com
   - Database health: `kubectl exec -it postgres-payment-0 -- psql -c "SELECT 1"`
   - Redis connectivity: `kubectl exec -it redis-0 -- redis-cli ping`

### Check recent deployments:
   `kubectl rollout history deployment/payment-service`
   If recent deploy: rollback with `kubectl rollout undo deployment/payment-service`

### Check logs for error patterns:
   Kibana query: `service:payment-service AND level:ERROR` last 30min
   Look for: timeout errors, connection refused, 4xx vs 5xx breakdown

## Escalation
- If not resolved in 15 min: page payments-team-lead
- If Stripe outage: notify customer-success team, update status page

## Resolution
- Document what you found and fixed in incident ticket
- Update this runbook if steps were wrong/missing
```

---

## How Google Achieves 99.99% SLA

### The Scale

Google Search handles ~8.5 billion queries/day — ~100,000 queries/second. At 99.99% availability, that's 8.5M failed queries allowed per year — roughly 8 minutes of downtime.

### The Architecture Principles

**1. Defense in Depth — Multiple Redundancy Layers**

```
Request → Global Load Balancer (Anycast)
       → Regional clusters (3+ regions)
       → Zone-level redundancy (3+ AZs per region)
       → Service-level redundancy (3+ replicas per service)
       → Cell-level architecture (isolated blast radius)
```

**2. Borgmon (now Monarch) — Purpose-Built Time Series**

Google doesn't use Prometheus — they built Monarch, a globally distributed time series system designed from scratch for their scale.

```
Monarch properties:
- Distributed across all Google datacenters globally
- Stores ~2 trillion time series
- Ingests ~2 billion data points per second
- Query results in milliseconds (not seconds)
- No single point of failure
```

**3. Global Chubby + Paxos for Coordination**

Critical decisions (primary election, config distribution) go through Chubby (distributed lock service backed by Paxos). Configuration changes are validated, tested in canary, and rolled out with automatic rollback triggers.

**4. Canarying + Gradual Rollouts**

```
Release process:
1% → 10% → 50% → 100%
     ↑
     Each stage monitored for 30-60 minutes
     Automatic rollback if SLO breach detected
     No human needed for rollback
```

**5. SRE Error Budget Enforcement**

When error budget is exhausted: no new feature launches. Period. This creates an organizational forcing function — product teams *want* reliability because it's the gate to shipping.

**6. Chaos Engineering (DiRT — Disaster Recovery Testing)**

Google routinely kills entire datacenters in production to verify failover. The assumption: datacenter failures *will* happen. Practice handling them.

**7. Load Shedding**

When overloaded, drop lowest-priority requests first rather than letting everything degrade.

```
Priority queue:
CRITICAL: Health checks, auth (never shed)
HIGH:     User-facing searches
MEDIUM:   Logged-in user features
LOW:      Batch indexing, analytics
BACKGROUND: Internal cronjobs (always shed first)
```

---

## Datadog vs New Relic vs Honeycomb

### Architecture Philosophy Differences

```
┌────────────────────────────────────────────────────────────────┐
│            OBSERVABILITY TOOL COMPARISON                        │
├──────────────────┬──────────────────┬──────────────────────────┤
│    Datadog       │   New Relic      │      Honeycomb           │
├──────────────────┼──────────────────┼──────────────────────────┤
│ Full-stack APM   │ All-in-one       │ High-cardinality tracing  │
│ agent-based      │ (One agent for   │ No pre-aggregation       │
│                  │  everything)     │                           │
│ Metrics +        │ NRQL query lang  │ BubbleUp (root cause     │
│ Traces + Logs    │ (SQL-like)       │  analysis)               │
│ unified          │                  │                           │
│                  │ Ingest-based     │ Column-oriented store:   │
│ Machine learning │ pricing (can be  │ every event stored raw   │
│ anomaly detection│ very expensive)  │ queryable at any field   │
│                  │                  │                           │
│ 600+ integrations│ APM + Browser +  │ "Structured events" not  │
│ out of the box   │ Mobile + Infra   │  "metrics + logs + traces"│
│                  │                  │                           │
│ Expensive at     │ Expensive at     │ Expensive but different: │
│ scale            │ scale            │ pay for events, not hosts│
│                  │                  │                           │
│ Best for: Large  │ Best for: .NET/  │ Best for: Orgs wanting   │
│ polyglot orgs    │ Java enterprises │ to debug novel failures  │
└──────────────────┴──────────────────┴──────────────────────────┘
```

### Honeycomb's Differentiator — High Cardinality

Traditional metrics systems pre-aggregate — they can't answer:

> "What is the p99 latency for users in Germany using Firefox on iOS 17 paying with Amex?"

Honeycomb stores **every event** as a raw row with every field. You can slice and dice by any combination of fields — including `user_id`, `region`, `browser`, `payment_method`, `customer_tier` — without pre-defining dimensions.

```
Traditional approach:
  Pre-aggregate at ingest time
  Fast queries on known dimensions
  Cannot query unknown dimensions retroactively

Honeycomb approach:
  Store raw event (every field)
  Column-oriented storage (fast aggregation)
  Query ANY field, ANY combination, ANY time
  Enables "unknown unknowns" debugging
```

This is philosophically different: Honeycomb argues metrics and traces are artificial constraints. A **structured event** with all relevant context is enough — you derive "metrics" by aggregating events, and "traces" by correlating events by trace_id.

---

## eBPF for Observability

### What Is eBPF?

**Extended Berkeley Packet Filter** (eBPF) is a revolutionary Linux kernel technology that lets you run sandboxed programs inside the kernel **without changing kernel source code or loading kernel modules**.

For observability: you can collect deep system telemetry — function calls, network packets, file I/O, CPU profiles — **without modifying application code**.

```
Traditional observability:
  App code → instrumentation libraries → telemetry data
  REQUIRES: Code changes, recompile, redeploy

eBPF observability:
  eBPF program → attaches to kernel hooks → telemetry data
  REQUIRES: Root access to the host (not the app)
  
  App developer changes: ZERO
```

### eBPF Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     eBPF ARCHITECTURE                        │
│                                                             │
│  User Space                                                 │
│  ┌──────────────────────────────────────────────────────┐  │
│  │  eBPF Program (C-like bytecode)                       │  │
│  │  "When syscall write() is called, record args"        │  │
│  └──────────────────────┬───────────────────────────────┘  │
│                         │ Load via bpf() syscall            │
│  ─────────────────────────────────────────────────────────  │
│  Kernel Space           │                                   │
│                ┌────────▼─────────────────────────┐        │
│                │     eBPF Verifier                  │        │
│                │  (safety check: no loops,          │        │
│                │   bounded memory access,           │        │
│                │   no system compromise)            │        │
│                └────────┬─────────────────────────┘        │
│                         │                                   │
│                ┌────────▼──────────────────────────┐       │
│                │    JIT Compiler                    │       │
│                │  (bytecode → native machine code)  │       │
│                └────────┬──────────────────────────┘       │
│                         │                                   │
│         ┌───────────────┼────────────────────────┐         │
│         ▼               ▼                        ▼         │
│    kprobes          tracepoints              XDP hooks      │
│    (function        (predefined              (network        │
│     entry/exit)      kernel events)           packet level) │
│                                                             │
│  eBPF Maps (shared memory between kernel and user space)    │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Hash maps, Ring buffers, Arrays → expose telemetry │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
```

### eBPF Observability Tools

**Pixie (CNCF):**
```
No instrumentation required
Auto-collects:
  - HTTP/gRPC requests (full headers + body)
  - Database queries (SQL, Redis, Cassandra)
  - System calls (file I/O, network)
  - CPU flame graphs (continuous profiling)
  - Memory allocation profiles
  
Works by: attaching eBPF probes to network stack
          and syscall table at the kernel level
```

**Cilium + Hubble:**
```
eBPF-based Kubernetes networking with built-in observability
  - Network flow logs (which pods talk to which)
  - L7 protocol visibility (HTTP, gRPC, DNS)
  - Service map auto-generated from real traffic
  - No sidecar proxy required (unlike Istio)
```

**Parca (continuous profiling):**
```
Attaches eBPF perf probes to running processes
Every 19 seconds: samples all goroutines/threads
Stores compressed stack traces
Flame graph UI: see exactly which functions consume CPU
Correlate CPU hotspots with traces and logs
```

### eBPF Observability Example — HTTP Tracing Without Code Changes

```c
// eBPF program (kernel space) — simplified
// Intercepts TLS_write() calls to read plaintext HTTP

#include <linux/ptrace.h>

struct http_event_t {
    u32 pid;
    u64 timestamp;
    u32 data_len;
    char data[256];
};

BPF_PERF_OUTPUT(http_events);

// Attach to SSL_write in libssl
int probe_ssl_write(struct pt_regs *ctx) {
    struct http_event_t event = {};
    
    event.pid = bpf_get_current_pid_tgid() >> 32;
    event.timestamp = bpf_ktime_get_ns();
    
    // Read the plaintext buffer before encryption
    void *buf = (void *)PT_REGS_PARM2(ctx);
    int len = (int)PT_REGS_PARM3(ctx);
    
    event.data_len = len < 256 ? len : 256;
    bpf_probe_read_user(event.data, event.data_len, buf);
    
    http_events.perf_submit(ctx, &event, sizeof(event));
    return 0;
}
```

### eBPF Limitations

- Linux kernel 4.18+ required (most features need 5.x+)
- Requires root / CAP_BPF capability
- Complex programs need careful verification
- Not available on Windows (eBPF for Windows is early stage)
- High-frequency hooks can add 5-15% CPU overhead
- Debugging eBPF programs is painful (limited tooling)

---

## Unsolved Problems

### 1. The Cardinality vs. Expressiveness Tradeoff
No perfect solution exists. High-cardinality systems (Honeycomb) are expensive. Pre-aggregated systems (Prometheus) can't answer novel questions. Current research: probabilistic data structures (count-min sketch, HyperLogLog) approximate high-cardinality data cheaply but with accuracy loss.

### 2. Sampling Ruins Tail Latency Visibility
If you sample 1% of requests, your rare-but-severe P99.9 latency events might appear 0 times in a sample window. You're flying blind on the worst user experiences. Tail-based sampling helps but is operationally complex.

### 3. Distributed Tracing Across Organizational Boundaries
You can't propagate trace context to Stripe's internal systems. External API calls appear as black boxes. OpenTelemetry is pushing for cross-organization trace propagation standards, but adoption is nascent.

### 4. Observability for AI/ML Systems
Traditional observability misses:
- Model drift (predictions degrading over weeks)
- Feature distribution shift
- Embedding space behavior
- Prompt injection attacks in LLM systems
Active research area with no consensus tooling.

### 5. Alert Correlation and Root Cause Analysis
When 100 services alert simultaneously during an incident, which alert is the root cause? Rule-based correlation (Alertmanager inhibition) is brittle. ML-based AIOps (Moogsoft, BigPanda) show promise but false positive rates remain high.

### 6. Continuous Profiling at Scale
CPU flame graphs from eBPF/pprof are powerful but storing profiles from 10,000 services × 60 seconds = enormous data. Parca/Pyroscope use columnar compression, but the tooling is immature.

### 7. Observability-Driven Development
The field doesn't have agreed practices for "observability as code" — defining SLIs, alerting rules, and runbooks in version control alongside application code, with automated validation that instrumentation is correct before deployment.

---

## 🤖 AGENT DISCUSSION

**Q1: If I have logs, metrics, AND traces, why do I still sometimes fail to diagnose incidents?**

A: The three pillars have gaps between them. Logs tell you what happened in each service in isolation. Metrics tell you aggregate behavior. Traces tell you how one request flowed. But they don't automatically correlate. You need:
- Trace ID embedded in logs (to jump from trace → log)
- Exemplars in Prometheus (specific trace IDs attached to metric data points)
- A unified query interface (Grafana 9+ supports this, Honeycomb natively)

Also: observability doesn't help if the *wrong things* are instrumented. If Service C has great traces but the bug is in an untraced background job, you're still blind.

---

**Q2: Why does Prometheus use a pull model when every other monitoring system pushes?**

A: Pull has properties that matter at scale:

1. **Failure detection is implicit** — if Prometheus can't scrape a target, the target is down. No heartbeat mechanism needed.
2. **Prometheus controls rate** — prevents thundering herd when 1000 services all start pushing simultaneously.
3. **Multi-tenancy is simpler** — multiple Prometheus instances can scrape the same target without any coordination at the target.
4. **Configuration centralized** — targets are configured in Prometheus, not in each service.

Downside: short-lived jobs die before being scraped. Solution: Pushgateway as an intermediary.

---

**Q3: How do I decide what SLO to set? 99.9% vs 99.99% vs 99.999%?**

A: The right SLO balances user experience against engineering cost:

- **99.9%** = 43.2 minutes downtime/month. Acceptable for B2B SaaS, internal tools.
- **99.99%** = 4.3 minutes downtime/month. Requires active-active multi-region. Typical for consumer apps.
- **99.999%** = 26 seconds downtime/month. Extremely difficult. Phone networks, payment rails.

Rule: set SLO tighter than SLA but not tighter than your architecture can deliver. If you're running in a single region, you *cannot* guarantee 99.99% — a single datacenter failure violates it.

Ask: "At what reliability level do users stop noticing?" For most web apps, users don't notice 99.9% vs 99.99% — but ops teams do. Don't over-engineer.

---

**Q4: How does Honeycomb's columnar storage enable high-cardinality queries that Prometheus can't do?**

A: Prometheus stores metrics as a compressed time series per label combination. The moment you write a new label combination (`user_id=u_8472ab`), it creates a new time series. With 1M users, that's 1M series per metric — untenable.

Honeycomb uses a columnar store (similar to Apache Parquet/Druid) where each column is stored separately. A query like `WHERE user_id='u_8472ab' AND p99_latency > 1000ms` reads only those two columns across all rows. Adding user_id doesn't multiply series count — it's just another column. Storage grows linearly with events × columns, not exponentially with label cardinality.

---

**Q5: What's the difference between a trace and a distributed profile?**

A: A trace follows a single request through the system — it's request-scoped, tells you which services/operations that request touched and how long each took.

A profile is a time-averaged sample of what the CPU is *executing* across all requests simultaneously. Profiles show you "function X consumes 30% of CPU across all executions" — they're fleet-averaged, not request-scoped.

Powerful together: a trace shows Payment service is slow, a profile shows *which function* in Payment service is hot (maybe a Base64 decode in a loop). Without both, you'd see the service is slow but not where to fix it.

---

**Q6: How do you handle observability when a request spans multiple organizations (e.g., your service calls a partner API)?**

A: Today, you can't — not fully. The W3C TraceContext standard allows propagating `traceparent` to third parties, but they need to:
1. Accept the header
2. Instrument their system with OTel
3. Expose traces back to you (privacy implications)

Current practical solution:
- Create an explicit span when calling external APIs: `stripe.charges.create` with duration and status
- Capture the external system's request ID (Stripe charge ID, etc.) as a span attribute
- Monitor that external call's latency histogram separately
- Correlate with the external system's status page for incident attribution

Future: emerging standards around "federated tracing" where organizations can share partial trace trees without exposing internal implementation details.

---

**Q7: How do you prevent log data from being a GDPR/PII liability?**

A: Defense in depth:

1. **Don't log PII in the first place** — code review + linting rules (e.g., never log `password`, `ssn`, `credit_card_number`)
2. **Structured logging + field-level masking** — a logging middleware that redacts known PII fields before emission
3. **Log tokenization** — replace real email/phone with a reversible token (decrypt only when necessary for debugging)
4. **Short retention** — hot logs kept 7-30 days, then deleted; compliance logs kept encrypted with strict access control
5. **Access logging** — log who accessed logs (meta-observability)
6. **Data residency** — logs from EU users stored in EU regions only

The tension: good debugging requires rich context, but PII must be protected. Solution: log user tokens/IDs, not actual PII. Separate user lookup tables (encrypted) that you can join for debugging when legally necessary.

---

**Q8: How do you handle observability in serverless / FaaS environments?**

A: Serverless (Lambda, Cloud Run, Cloud Functions) breaks traditional assumptions:

1. **No persistent agent** — Fluent Bit / Prometheus exporters can't run as sidecars. Use the platform's native log shipping (Lambda → CloudWatch → Kinesis → Elasticsearch).

2. **Cold starts corrupt timing** — Cold start initialization is instrumented differently from request processing. OTel has `FAAS_TRIGGER` attributes.

3. **No persistent metrics scrapers** — Use push-based metrics (StatsD, Datadog Lambda extension, OTel OTLP push). Lambda Extension API lets you run a sidecar-like process alongside your function.

4. **Trace correlation is hard** — Lambda invocations can be async (SQS triggers). Ensure SQS messages carry trace context in message attributes.

5. **Short-lived containers** — Spans must be exported before function exits. Use synchronous flush on function exit:
```python
def handler(event, context):
    try:
        result = process(event)
        return result
    finally:
        tracer_provider.force_flush(timeout_millis=3000)
```

---

**Q9: What is exemplar support in Prometheus and why does it matter?**

A: Exemplars are specific trace IDs attached to metric data points, enabling you to jump from a histogram bucket to the actual trace that caused that latency.

Example:
```
http_request_duration_seconds_bucket{le="1.0"} 83268 # {trace_id="abc123"} 0.987
```

Without exemplars: "My p99 is 987ms. Let me search Jaeger for slow requests… but which one? There are 10,000 slow requests this hour."

With exemplars: Click the 987ms data point in Grafana → automatically opens the specific trace that was sampled at that exact point. One click to root cause.

Exemplar support requires:
- Prometheus 2.26+ with `--enable-feature=exemplar-storage`
- OTel SDK to emit exemplars alongside metrics
- Grafana 7.4+ to render exemplar links

---

**Q10: How do you implement SLO tracking for async/event-driven systems?**

A: SLOs for async systems measure different things than synchronous APIs:

For synchronous: `(requests returning 2xx in < 300ms) / (total requests)`

For async event processing:
```
Processing SLI = (events processed within latency SLA) / (events received)
Freshness SLI  = (fraction of time where most recent event is < N minutes old)
Correctness SLI = (events processed without errors) / (events processed)
```

Implementation:
1. Emit a timestamp when event enters the queue (producer)
2. Emit a timestamp when event processing completes (consumer)
3. Compute processing latency = complete_time - enter_time
4. Store as a histogram: `event_processing_duration_seconds`
5. SLI: `histogram_quantile(0.99, event_processing_duration_seconds_bucket) < 60` (99% processed within 60s)

Key challenge: queue backlogs cause latency degradation before you see errors. Alert on queue depth growth rate AND processing latency, not just errors.

---

**Q11: What is the Aggregated Store Problem in distributed tracing?**

A: When you run multiple Jaeger Collector instances for scale, a single trace's spans arrive at different instances. Jaeger must store all spans for a trace on the same node (or query all nodes) to render a complete trace.

Cassandra's data model handles this: partition key is `trace_id`, so all spans for a trace hash to the same Cassandra node. But querying "all traces with errors in the last hour" requires a secondary index (slow) or maintaining a separate index (operational overhead).

Some systems (Tempo, Jaeger 2.0) use object storage (S3) as the backend — each trace stored as a parquet file at `s3://traces/YYYY/MM/DD/HH/trace_id.parquet`. Fast per-trace retrieval, poor cross-trace search (requires Athena/Trino-style scan). This is an active engineering tradeoff with no perfect answer.

---

**Q12: How do Netflix and Amazon decide what to alert on for a streaming/commerce platform?**

A: Both companies focus obsessively on business metrics as primary signals, not infrastructure metrics:

Netflix:
- **Stream starts per second** (drops = incident)
- **Rebuffer rate** (quality degradation)
- **Play attempts failing** (user-facing errors)

Amazon:
- **Add-to-cart rate** (drops = checkout flow broken)
- **Order completion rate**
- **Payment success rate**

Infrastructure metrics (CPU, memory) are secondary. They alert when business metrics degrade, then use infrastructure metrics to diagnose why.

This is the "black box monitoring" approach: if users are experiencing problems, alert regardless of which infrastructure component is the cause.

---

**Q13: How does error budget burning work in practice during a long-duration partial outage?**

A: Consider: SLO = 99.9% over 30 days. Error budget = 43.2 minutes of downtime.

A partial outage where 5% of requests fail for 3 hours:
- 5% of requests failing ≠ 100% downtime
- Burn rate = 50x normal (5% error rate vs 0.1% budget)
- Budget consumed = 3 hours × 50x burn rate = 150 hours of budget equivalent
- But budget is only 43.2 minutes...

This doesn't work linearly. The correct model:

```
Budget consumed = error_rate × duration
                = 0.05 × 3 hours
                = 9 minutes of "effective downtime"

(9 minutes / 43.2 minutes budget) = 20.8% budget consumed in 3 hours
```

If this happens early in the month, you still have 79.2% budget. If it happens when you're at 15% remaining, you breach SLO and trigger feature freeze.

The multi-window burn rate alerts detect this: 50x burn rate for even 5 minutes will trigger the 1h/5m critical alert (14x threshold).

---

**Q14: What's the difference between RED and USE method, and when do you use each?**

A: They're complementary, not competing:

**USE Method** (Brendan Gregg) — for **resources** (infrastructure):
- **Utilization**: % of time resource is busy (CPU 70%)
- **Saturation**: extra work queued because resource is maxed (run queue depth)
- **Errors**: error events (disk read errors)

Used when: diagnosing why infrastructure is struggling. CPU-bound? Memory pressure? Disk I/O saturation?

**RED Method** (Tom Wilkie) — for **services** (application):
- **Rate**: requests per second
- **Errors**: error rate
- **Duration**: latency distribution

Used when: measuring user experience from a service perspective.

Typical dashboard: RED for each microservice, USE for each host/node. Start with RED when users report slowness, drill into USE when you've identified which service and want to know why.

---

**Q15: How do you handle observability in multi-tenant SaaS without leaking one tenant's data to another?**

A: Multi-tenancy adds observability constraints:

1. **Metrics**: Include `tenant_id` as a label only if cardinality is bounded. For 1000 tenants, fine. For 1M tenants, use log-based metrics (aggregate from logs post-hoc) or store tenant metrics separately.

2. **Logs**: Tag every log with `tenant_id`. Apply log access controls — Tenant A's support team can only query `tenant_id=A`. Elasticsearch document-level security or Grafana Loki's per-tenant log streams handle this.

3. **Traces**: Tenant ID in span attributes. In Jaeger, implement authentication on the query API — users can only access traces with their tenant ID.

4. **Dashboards**: Use Grafana's variable-based filtering: dashboards parameterized by `tenant_id` with row-level access control preventing cross-tenant queries.

5. **Cross-tenant analytics** (internal only): Run aggregated queries that strip tenant_id for platform-wide metrics. Strict access control on who can run cross-tenant queries.

---

**Q16: What happens when your observability stack goes down during an incident?**

A: Murphy's Law: your observability is most likely to fail exactly when you need it most (high traffic incidents stress logging infrastructure).

Mitigation layers:
1. **Local metrics** — each service exposes `/metrics` directly, readable even if Prometheus is down
2. **Local log tailing** — `kubectl logs` / `journalctl` work even if Elasticsearch is down
3. **Circuit breaker on log shipping** — if Kafka/Logstash is overloaded, drop debug/info logs, keep errors. Never let logging affect application performance.
4. **Separate observability infrastructure** — don't run your metrics stack in the same cluster as your application. Separate AWS account / GCP project.
5. **Health check dashboards** — a simple HTML status page that queries `/health` endpoints directly, requiring no time-series infrastructure
6. **Out-of-band communication** — Slack/PagerDuty must never depend on your own infrastructure (use their cloud, not self-hosted)

"The map is not the territory" — your Grafana dashboard is not your system. Learn to read the system directly when dashboards fail.

---

**Q17: How does Continuous Profiling differ from traditional profiling?**

A: Traditional profiling: run the profiler manually when investigating a slow endpoint. Non-continuous, investigative.

Continuous profiling: eBPF-based profilers (Parca, Pyroscope, Google Cloud Profiler) sample CPU/memory constantly in production at very low overhead (~1-3% CPU).

Benefits:
- You have the profile from *before* the incident, not just after you noticed
- Correlate CPU hotspots with specific deployments ("function X became 30% slower after commit abc123")
- See which code paths are hot at 2 AM vs 2 PM

Implementation with eBPF (Linux perf_event):
```
Every 19ms: kernel interrupts all running threads
           Captures current stack trace
           Aggregates: how many times each function appears
After 60 seconds: upload compressed flamegraph
Storage: ~1MB/service/minute (highly compressed with LZ4)
```

The 19ms interval is chosen to avoid aliasing with common 10ms timer ticks.

---

**Q18: How do you handle trace context propagation in a polyglot microservices environment (Go, Python, Java, Node.js)?**

A: This is exactly why OpenTelemetry exists. Each language has an OTel SDK that implements the same W3C TraceContext propagation standard.

The critical requirements:
1. All services must read `traceparent` header from incoming requests
2. All services must write `traceparent` header to outgoing requests
3. All services must export spans to the same collector

OTel auto-instrumentation handles this for common frameworks:
- Go: `otelhttp`, `otelgrpc`
- Python: `opentelemetry-instrumentation-fastapi`, `opentelemetry-instrumentation-requests`
- Java: `opentelemetry-javaagent.jar` (zero code change, JVM agent)
- Node: `@opentelemetry/auto-instrumentations-node`

The Java agent is particularly powerful — attach it to any JVM: `-javaagent:opentelemetry-javaagent.jar` and it automatically instruments Spring Boot, Tomcat, JDBC, gRPC, etc. without a single line of code change.

---

**Q19: How does Google's Dapper (the precursor to all modern distributed tracing) actually work?**

A: Dapper (2010 paper) established the foundational concepts:

1. **Ubiquitous instrumentation** — Dapper instrumented RPC libraries at the platform level. Every RPC call in Google automatically creates a span. App developers don't need to add instrumentation.

2. **Low overhead** — designed for <0.01% overhead. Achieved through:
   - Asynchronous local logging (spans written to local disk, not sent inline)
   - Aggressive sampling (0.01% initially)
   - Separate collection infrastructure (not in critical path)

3. **Application-level transparency** — app code doesn't need to know about Dapper. Thread-local context carries the trace ID automatically through all RPC calls.

4. **Out-of-band collection** — Dapper daemons on each host collect local trace logs and ship to Bigtable. This decouples collection from the request path.

5. **Bigtable as backend** — Trace data stored in Bigtable with row key = trace_id, enabling O(1) trace retrieval.

Modern systems (Jaeger, OTel) implement these same principles. Dapper's key insight — "instrument the platform, not the applications" — is still the gold standard.

---

**Q20: When should you NOT add more observability?**

A: This is an underrated question. Observability has costs:

1. **Instrumentation code** increases complexity. More code = more bugs.
2. **Log volume** has direct cost: $0.50-2.00/GB in most managed services. 1TB/day = $500-2000/day.
3. **Metric cardinality** can OOM your Prometheus.
4. **Trace overhead** adds latency (serialization, network calls to collector).
5. **Alert fatigue** from too many dashboards and alerts reduces signal.

Don't observe:
- **Noise you won't act on**: health check hits, static asset requests, debug logs in production
- **Internal details without user impact**: if nobody looks at the dashboard, don't build it
- **High-frequency low-value events**: a lock acquired 1M times/second produces useless trace noise

Observe:
- Everything that crosses a service boundary
- All failures (100% sampling for errors)
- Anything that represents user experience (latency, success rate)
- Resource utilization (capacity planning)

The best observability is the minimum needed to answer the questions you'll actually ask during an incident.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

---

### Q1: "Explain the three pillars of observability. When would you use each one?"

**Answer:**

The three pillars — logs, metrics, and traces — each answer a different question about your system, and they're most powerful when used together.

**Logs** tell you *what happened* in discrete terms. When a user's payment failed, a log entry captures the exact error message, the stack trace, the user ID, the request body, and anything else you explicitly recorded at that moment. Logs are high-cardinality and high-detail — they're the closest thing to "ground truth" about individual events. Use logs when you need to understand the specifics of a failure: what was the exact SQL query that timed out? What was the customer's cart state when the error occurred?

**Metrics** tell you *how the system is behaving in aggregate* over time. They're pre-aggregated, time-series data: requests per second, error rate, CPU utilization, p99 latency. Metrics are cheap to query (you're reading a pre-computed number, not searching through billions of log lines) and they persist for long periods, making them excellent for capacity planning, trend analysis, and alerting. Use metrics to detect that something is wrong and to understand the scale of the problem — "error rate is 5%, 10x normal" — before drilling into the cause.

**Traces** tell you *how a request flowed through your system* — the causal chain from the user's action through every service that touched it, with timing for each step. In a monolith, a stack trace gives you this. In microservices with 30+ services, only distributed tracing gives you the full picture. Use traces when you know something is slow or failing but don't know which service in the chain is responsible.

The professional answer includes the workflow: metrics alert you (error rate spike), you open the trace to find which service is failing, you read that service's logs to see the exact error. Each pillar hands off to the next.

---

### Q2: "How would you design an observability system for a microservices platform handling 1 million requests per second?"

**Answer:**

At 1M RPS, observability becomes an engineering challenge in its own right. Let me walk through each layer.

**Metrics tier:** Prometheus vanilla can handle ~1M time series with reasonable scrape intervals. At this scale, I'd deploy Cortex or Grafana Mimir — distributed Prometheus backends — with ingesters sharded by metric name hash. Each ingester handles a shard. Queries fan out across all shards. This scales to tens of millions of series and thousands of requests/second to the metrics API. I'd run separate Prometheus instances per cluster, with Thanos Sidecar uploading to S3 and Thanos Query federating across all instances for global dashboards.

**Logging tier:** At 1M RPS with modest log verbosity (1 log line per request, 1KB average), that's 1GB/sec of logs. I'd run Fluent Bit as a DaemonSet (one per Kubernetes node) to collect and forward to Kafka. Kafka provides durability and backpressure — if Elasticsearch is slow, messages buffer in Kafka rather than causing backpressure to applications. Logstash/Fluentd consumers process from Kafka into Elasticsearch. I'd use ILM to tier data: hot (SSD, 7 days, fully indexed) → warm (HDD, 30 days, read-only) → cold (S3, 1 year, query via Athena). Total cost: ~$X/month in storage depending on retention and compression settings.

**Tracing tier:** 100% sampling at 1M RPS = 1M traces/sec = infeasible. I'd implement head-based sampling at 1% for normal traffic (10,000 traces/sec) with tail-based sampling overrides: always sample errors, always sample requests > 1s latency. The OTel Collector runs with the `tail_sampling` processor — it buffers spans for 30 seconds, then makes the sampling decision. Jaeger with Cassandra backend handles the storage, partitioned by trace_id for O(1) retrieval.

**Correlation:** Every request gets a trace ID at the API gateway. The trace ID propagates via W3C TraceContext headers. It's embedded in every log line. Prometheus exemplars link specific trace IDs to histogram samples. This means: Grafana alert → click exemplar → Jaeger trace → click service → Kibana logs. One-click root cause.

**Operational considerations:** The observability stack itself needs to be highly available. I'd run it in a separate cluster/account to prevent cascading failure. Circuit breakers in log shippers (Fluent Bit) drop debug logs if Kafka is backpressured — application performance must never be degraded by observability infrastructure.

---

### Q3: "What are SLOs and error budgets? How do they change engineering culture?"

**Answer:**

SLOs (Service Level Objectives) are internal reliability targets — the percentage of time your service must operate within defined parameters. They're different from SLAs (which are external contracts with financial penalties) and SLIs (which are the actual measurements).

An SLO might be: "99.9% of requests return 2xx/3xx within 300ms, measured over 30 rolling days." The error budget is the complement: 0.1% of requests are allowed to fail. In 30 days (43,200 minutes), you can have 43.2 minutes of equivalent downtime before you breach the SLO.

The cultural transformation is profound. Before error budgets, reliability and velocity were in constant tension — product teams wanted to ship features, SREs wanted to prevent changes. Error budgets give this debate an objective answer. When budget is full, ship fast. When budget is exhausted, stop shipping and fix reliability. Neither side needs to win arguments; the math decides.

Concretely: when an error budget is burned quickly (say, 80% in the first week), all teams agree to pause feature work and prioritize the systems causing failures. When budget is plentiful, SRE teams should not block feature releases for theoretical risks — the whole point is accepting calculated risk. This prevents both over-caution (SREs blocking everything) and under-caution (product teams ignoring reliability).

The implementation requires discipline. Error budget policies must be written down and enforced top-down: if VP of Engineering doesn't enforce feature freeze when budget exhausts, the system breaks. Also, budget calculations must be automated — human error in tracking 30-day rolling windows is unacceptable.

One subtle point for senior engineers: setting the wrong SLO is worse than no SLO. Set it too high (99.999%), and you're perpetually in feature freeze. Set it too low (99%), and you're setting low expectations. The right SLO should be achievable with current architecture but ambitious enough to require care. Start with historical data: "What was our actual availability last 6 months? Set SLO 10% better than our worst month."

---

### Q4: "How does distributed tracing actually work? How does a trace ID get from service A to service Z?"

**Answer:**

Distributed tracing works through a combination of instrumentation (adding timing/metadata to code) and propagation (passing context across service calls).

When a request enters your system at the API gateway, the tracing SDK generates a 128-bit random trace ID (e.g., `abc123def456789`). It also generates a 64-bit span ID for the gateway's own processing. These are stored in thread-local storage (or goroutine context in Go, AsyncLocal in .NET) — invisible to application code.

When the gateway makes an HTTP call to Service B, the tracing library automatically injects the trace context into the request headers using the W3C TraceContext format:
```
traceparent: 00-abc123def456789-00f067aa0ba902b7-01
```
The `00f067aa0ba902b7` is the gateway's span ID — it becomes the *parent* span ID for Service B's span. This creates the parent-child relationship that lets you render the trace as a tree.

Service B receives the request, extracts the `traceparent` header, and creates a new span with parent ID = gateway's span ID. Service B processes the request, makes its own calls to Service C (injecting its span ID as the new parent), and when done, sends its completed span to the trace collector.

The collector (Jaeger, OTel Collector) receives spans from all services. Because they all share the same trace ID, the collector can reconstruct the full tree. A single span contains: trace_id, span_id, parent_span_id, operation_name, start_time, duration, tags, and logs. By recursively resolving parent_span_id chains, you get the full trace tree.

The tricky parts: async communication (Kafka, SQS) requires embedding trace context in message metadata, not just headers. gRPC uses metadata instead of headers. DB queries have their own span kind. Database drivers need instrumentation to report query timing as child spans.

For the "how does this scale" follow-up: spans are typically batched (OTel BatchSpanProcessor sends every 5 seconds or 512 spans, whichever comes first) and exported asynchronously. The export path is off the critical path — if the collector is down, spans are dropped, not retried indefinitely (which would cause memory buildup).

---

### Q5: "What is eBPF and how does it enable zero-instrumentation observability?"

**Answer:**

eBPF (extended Berkeley Packet Filter) is a Linux kernel technology that allows you to run sandboxed programs inside the kernel without modifying kernel source code or loading kernel modules.

The key insight for observability: every interesting event in a system — a syscall being made, a network packet arriving, a function being called — passes through the Linux kernel. If you can attach a program to those kernel hooks, you can observe everything without changing application code.

The mechanism: you write a small eBPF program (C-like syntax), compile it to bytecode, and load it into the kernel via the `bpf()` syscall. The kernel's verifier statically analyzes it to ensure it's safe (no infinite loops, bounded memory access, no way to crash the kernel). If it passes, it's JIT-compiled to native machine code and attached to a kernel hook point — a kprobe (function entry/exit), a tracepoint (predefined instrumentation point), or an XDP hook (network packet level).

For observability specifically:

**HTTP monitoring without code changes:** Attach to `SSL_write()` in libssl to read HTTP request plaintext before encryption. You can log every HTTP request, response, headers, and body without touching application code.

**Database query tracing:** Attach to `postgres_exec()` — a PostgreSQL function — to capture every SQL query with its parameters and duration. Works for any app connecting to Postgres, regardless of language.

**CPU profiling:** Use `perf_event` hooks to sample running threads every 19ms, capturing stack traces. Aggregate into a flame graph. This is how Parca/Pyroscope implement continuous profiling.

**Network flow logging:** Cilium + Hubble attach to the network stack to log every TCP connection and HTTP transaction between pods, generating a real-time service dependency map from actual traffic.

The limitation: eBPF requires Linux 4.18+ (most production features need 5.x), requires root/CAP_BPF, and isn't available on Windows. The development experience is harder than user-space tooling — debugging eBPF programs is painful. But the zero-instrumentation property is genuinely revolutionary: you can add observability to code you don't control (third-party libraries, legacy systems, compiled binaries) with no modification and minimal overhead (typically 1-5% CPU).

---

### Q6: "How would you implement alerting that minimizes false positives and alert fatigue?"

**Answer:**

Alert fatigue is one of the most dangerous failure modes in operations. When engineers learn that most pages are false positives, they start ignoring alerts — and eventually miss a real P0. Fixing this requires discipline across several dimensions.

**Alert only on symptoms, not causes.** "CPU > 90%" is a cause alert. "Error rate > 1% for 5 minutes" is a symptom alert. Symptoms directly measure user experience; causes are indicators that might or might not matter. You will almost always have fewer symptom alerts, and they're almost always actionable.

**Require sustained violation with `FOR` clauses.** A spike to 5% errors for 30 seconds might be a noisy metric. Require the condition to be true for 2-5 minutes continuously before paging. This eliminates most transient spikes.

**Use multi-window multi-burn-rate alerts for SLO violations.** The Google SRE Workbook approach: alert when error budget is burning faster than sustainable, at multiple time scales. A 1h + 5m burn rate check catches fast burns; a 3d + 6h check catches slow burns that would exhaust the monthly budget. Each window × threshold combination is tuned to minimize false positives while catching real incidents.

**Build inhibition rules.** In Alertmanager: if a "service down" alert fires, suppress the child "high error rate" alert for the same service. The child alert is a consequence, not a separate incident. Reduces alert volume by 50-80% during incidents.

**Conduct quarterly alert reviews.** Pull the last 90 days of alert history. For every alert: How many times did it fire? What percentage required human action? What percentage auto-resolved? Any alert with >20% false positive rate gets modified or deleted. This keeps the alert catalog clean over time.

**Track and measure alert quality.** Page volume per engineer per week is a key SRE metric. Google targets <2 pages per 12-hour shift on average. If pages per shift exceed this, it's a "reliability debt" that blocks feature work, similar to error budget exhaustion.

**Toil tracking.** Every page generates a ticket. Weekly review: how many were actionable? Trends over time show whether you're making progress on reliability. Visible to leadership.

---

### Q7: "What's the difference between OpenTelemetry and Jaeger/Zipkin/Prometheus? Why do they coexist?"

**Answer:**

These are different layers of the observability stack that serve different purposes — they're complementary, not competing.

**OpenTelemetry** is an *instrumentation and collection standard*. It defines:
- How to add telemetry to application code (SDK)
- The wire format for sending telemetry (OTLP protocol)
- How to collect and process telemetry before sending to a backend (Collector)

OTel doesn't store data. It doesn't provide UI. It's the "language" that applications speak to emit telemetry.

**Jaeger and Zipkin** are *trace storage and visualization backends*. They receive spans (in their own format, or OTLP), store them in a database (Cassandra, Elasticsearch), and provide UIs for querying and visualizing trace trees. They're the backend that answers "show me the trace for request abc123."

**Prometheus** is a *metrics collection and storage backend*. It scrapes targets for metrics, stores them in a time-series database, and provides PromQL for querying.

**The relationship:** Before OTel, Jaeger had its own client libraries, Zipkin had its own client libraries. You'd pick one and be locked in. OTel unified instrumentation — you write OTel-instrumented code once, then the OTel Collector routes to Jaeger, Zipkin, Datadog, or any other backend via exporters. Switching backends requires a config change, not a code change.

The coexistence makes sense: OTel is unopinionated about storage and visualization. You choose Jaeger if you want open-source trace visualization. You choose Prometheus if you want open-source metrics storage. You choose Grafana as your unified dashboard. Or you choose Datadog and send everything there via OTel's Datadog exporter. OTel's power is that it works with all of them.

For a staff engineer, the implication: instrument all new code with OTel from day one. You'll never need to re-instrument when switching vendors. The observability vendor becomes a commodity — a config change away.

---

### Q8: "How does Google maintain 99.99% availability? What can you learn from it?"

**Answer:**

Google's 99.99% availability stems from a set of interlocking practices that reinforce each other. There's no single secret — it's a system.

**Architecture: no single points of failure, at every layer.** Google runs in multiple regions, multiple zones, multiple clusters. Every service runs with redundancy. The key is that redundancy is *tested* — not just present in theory. DiRT (Disaster Recovery Testing) is Google's practice of deliberately killing production infrastructure components to verify failover actually works. They've pulled entire datacenter power, corrupted Bigtable data, and taken down Colossus storage in production. This practice — which sounds terrifying — is how they know their redundancy actually works.

**SRE as organizational structure.** Google invented Site Reliability Engineering. SRE teams are software engineers focused on reliability. They have the authority to block launches when error budgets are exhausted — not just advisory authority, but actual enforcement authority. This is critical: without organizational teeth, error budget policies are suggestions.

**Canarying and gradual rollout as default.** Google's release pipeline routes 1% → 10% → 50% → 100% with automatic monitoring at each stage. If error rate exceeds SLO during a canary, the release rolls back automatically, with no human intervention required. This means the blast radius of any single bad deploy is bounded.

**Load shedding over total failure.** When a service is overloaded, it rejects low-priority requests rather than failing all requests. Priority queues ensure that the most important user actions (search queries) succeed even under load that would destroy a less sophisticated system.

**Monarch (metrics) at global scale.** Google's internal time-series system ingests billions of data points per second, globally distributed. Their SRE teams can query the health of any service globally in milliseconds. This makes incident diagnosis fast — you can correlate an anomaly in US-East with a config push in EU-West in real time.

**Lessons applicable without Google's resources:** gradual rollouts, automated rollbacks, chaos engineering on a smaller scale, error budget policies with organizational enforcement, and the SRE model of "reliability as software engineering" are all practices you can adopt at any organization with sufficient commitment.

---

### Q9: "What is tail-based sampling and when would you use it over head-based sampling?"

**Answer:**

Sampling determines which traces you keep from the full universe of requests. The choice of *when* you make the sampling decision creates two fundamentally different approaches.

**Head-based sampling** makes the decision at the *start* of a request. Service A generates a random number: if it's less than 0.01 (1%), this request will be traced. This decision propagates via the `traceparent` header — every downstream service respects it. Advantages: zero buffering required (no need to hold spans in memory), very low overhead, simple to implement. Disadvantage: the sampling decision is made before the request completes, so you can't preferentially keep slow or erroring requests — those are exactly the interesting ones you want to see.

**Tail-based sampling** makes the decision at the *end* of a request. All spans are buffered (in the OTel Collector, or a dedicated tail sampler service) until the request is complete. The sampler then evaluates the completed trace: does it have an error? Was it slow? If so, keep it. If it was a normal fast 200 OK, apply probabilistic sampling (1% kept).

This is powerful because: errors are rare and always interesting (keep 100%), slow requests are rare and always interesting (keep 100%), normal requests are common and boring (keep 1%). You get dramatically better signal about actual problems.

The cost: you must buffer spans for 30-60 seconds (waiting for all spans to arrive) across a distributed system. At 1M RPS, buffering spans for 30 seconds means holding 30M traces in memory simultaneously. This requires significant RAM (typically 32-128GB for a tail sampler cluster) and careful memory management. Spans from different services arrive out of order and with variable latency. The tail sampler must handle: what if spans arrive after the decision window? (Usually: late spans are dropped.) What if a service crashes and spans never arrive? (Use heuristics based on what arrived.)

My recommendation: use head-based sampling by default (simple, cheap). Add tail-based sampling for specific high-value traces — errors and high-latency. The OTel Collector's `tail_sampling` processor supports this composite approach.

---

### Q10: "You're on-call and an alert fires: 'Payment service error rate > 5%'. Walk me through your incident response."

**Answer:**

This is both a technical question and a process question. A good answer demonstrates systematic debugging and professional incident management.

**T+0 (alert fires):** I acknowledge the page immediately (stops repeat paging) and check if anyone else is already on it in the #incidents Slack channel. If not, I post: "Investigating: Payment service error rate 5%, paged at [time]. Will update in 10 minutes." This sets expectations and coordinates with the team.

**T+1-5 (triage):** I open the payment service Grafana dashboard. Key questions: Is this affecting 100% of requests or a subset? What's the error rate trend — is it rising, stable, or recovering? What's the error type — 5xx server errors, 4xx client errors, timeouts? When did it start — does it correlate with a recent deployment?

I check the deployment timeline: `kubectl rollout history deployment/payment-service`. If there was a deploy in the last 30 minutes, that's suspect #1. I'd check the diff.

**T+5-10 (diagnosis):** I look at the trace samples for erroring requests in Jaeger. Filter by `service=payment-service AND status=ERROR` in the last 15 minutes. Do the traces show a pattern? Are errors coming from one downstream dependency (Stripe, database)? Are they concentrated on one operation (`/api/v1/charge` vs. `/api/v1/refund`)?

Simultaneously, I check logs in Kibana: `service:payment-service AND level:ERROR` last 15 minutes. Scan for recurring error messages. "connection refused" suggests database/dependency down. "timeout" suggests latency issue. "invalid signature" suggests an API key rotation went wrong.

I check downstream dependencies: Stripe's status page, database health metrics, Redis connectivity. If Stripe is degraded, that's the root cause and I'm not fixing it — I notify customer success, update the status page, and set a check-in every 15 minutes.

**T+10 (if cause identified):** If it's a bad deployment, I rollback: `kubectl rollout undo deployment/payment-service`. Watch error rate in Grafana — should recover in 2-3 minutes as new pods start.

If it's a dependency issue I can mitigate (database connection pool exhaustion), I apply the mitigation (restart service, scale up database, increase connection pool size).

**T+X (resolution):** Once error rate returns to normal for 10 minutes, I resolve the incident in PagerDuty, post a final update in Slack with the root cause and resolution, and file the incident ticket with timeline. I schedule a postmortem for the next business day if the incident lasted more than 30 minutes or impacted significant revenue.

**Throughout:** Update Slack every 10-15 minutes even if there's no new information ("Still investigating. No root cause identified yet, error rate stable at 5%."). Silence during an incident is the second most stressful thing for stakeholders after the incident itself.

