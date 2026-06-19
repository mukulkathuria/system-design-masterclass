# Chapter 54: AI/ML System Design
## Staff/Principal/Architect Level Engineering Guide

> **Who this is for:** Staff engineers, principal engineers, and architects who need to design, evaluate, or lead ML-powered systems. This guide assumes you can already design a scalable web service. We are building on top of that foundation.

---

## Table of Contents

1. [Why ML Systems Are Fundamentally Different](#why-ml-systems-are-fundamentally-different)
2. [Hidden Technical Debt in ML Systems](#hidden-technical-debt-in-ml-systems)
3. [ML Failure Modes](#ml-failure-modes)
4. [The Full ML Pipeline Architecture](#the-full-ml-pipeline-architecture)
5. [Feature Stores](#feature-stores)
6. [Distributed Training](#distributed-training)
7. [Model Registry and Experiment Tracking](#model-registry-and-experiment-tracking)
8. [Model Serving Infrastructure](#model-serving-infrastructure)
9. [Model Optimization for Serving](#model-optimization-for-serving)
10. [Deployment Strategies](#deployment-strategies)
11. [MLOps: CI/CD for Machine Learning](#mlops-cicd-for-machine-learning)
12. [GenAI System Design: RAG Architecture](#genai-system-design-rag-architecture)
13. [LLM Inference Infrastructure](#llm-inference-infrastructure)
14. [Prompt Management and Guardrails](#prompt-management-and-guardrails)
15. [Cost Optimization for LLMs](#cost-optimization-for-llms)
16. [Real-World Production Case Studies](#real-world-production-case-studies)
17. [Agent Discussion (Q&A)](#-agent-discussion)
18. [Top 10 Interview Questions](#-top-10-interview-questions)

---

## Why ML Systems Are Fundamentally Different

### The Core Equation Has Changed

In a traditional software system, the path from input to output is deterministic and fully human-authored:

```
Traditional System:
  Code (written by engineers) + Input Data → Output
  
  Example: if user.age > 18: allow_access()
  The logic is EXPLICIT. You know exactly why the output is what it is.
```

In an ML system, the path is learned from data, not written explicitly:

```
ML System:
  Code + Data + Model → Output
  
  Example: model.predict(user_features) → 0.87 (fraud probability)
  The logic is IMPLICIT. The model learned it from millions of examples.
  You CANNOT fully explain why output is 0.87 vs 0.43.
```

**Analogy:** Think of training an ML model like training a new employee by showing them 10,000 examples of "good" and "bad" decisions, rather than giving them a written rulebook. The employee (model) develops intuition, but if they start making mistakes later, you can not just read their "rulebook" to find the bug — because there is no explicit rulebook.

### The Three Legs of the ML Stool

| Component | Traditional System | ML System |
|-----------|-------------------|-----------|
| **Code** | Contains ALL the logic | Contains training and serving infrastructure |
| **Data** | Input to process | ALSO shapes the logic (training data) |
| **Model** | Does not exist | The learned artifact — a binary file of weights |

When something goes wrong in a traditional system, you look at the code. When something goes wrong in an ML system, the problem could be in the code, the training data, the model weights, the serving infrastructure, or the real-world distribution shift — often all at once, and silently.

### The "Hidden Technical Debt in ML Systems" Paper

In 2015, D. Sculley and colleagues at Google published a landmark paper: **"Hidden Technical Debt in Machine Learning Systems."** The core finding: ML code is often a small fraction of a production ML system. The surrounding infrastructure dwarfs it.

```
┌─────────────────────────────────────────────────────────────────┐
│                    REAL ML SYSTEM                               │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Data Collection  │  Data Verification  │  Feature Eng  │   │
│  ├─────────────────────────────────────────────────────────┤   │
│  │  Process Mgmt     │  ┌───────────────┐  │  Analysis     │   │
│  │                   │  │   ML CODE     │  │  Tools        │   │
│  │  Config           │  │  (the model)  │  │               │   │
│  │                   │  │  [TINY BOX]   │  │  Monitoring   │   │
│  │  Resource Mgmt    │  └───────────────┘  │               │   │
│  │                   │                     │  Serving Infra│   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  The ML code (model architecture, training loop) is a          │
│  tiny fraction. Everything else is infrastructure debt.         │
└─────────────────────────────────────────────────────────────────┘
```

**Key debt categories from the paper:**

1. **Entanglement (CACE Principle):** Changing Anything Changes Everything. You cannot change one input feature without potentially impacting all other features' learned importance. There is no isolation.

2. **Undeclared consumers:** A model output might be consumed by many downstream systems, none of which have a formal dependency contract. When you retrain, you silently break them.

3. **Data dependencies:** Unlike code, data dependencies are hard to detect, hard to remove, and tend to multiply.

4. **Feedback loops:** Your model influences user behavior, which changes future training data. Example: a recommendation model that shows users cat videos trains on their watch history, which now contains more cat videos, making future models even more cat-video-biased.

---

## ML Failure Modes

Understanding these four failure modes is essential for designing robust ML systems.

### 1. Data Drift (Covariate Shift)

**Plain English:** The statistical properties of your INPUT data change over time, even though the correct mapping from input to output has not changed.

**Analogy:** You trained a spam filter on emails from 2020. Spammers now write differently in 2024. The words in incoming emails (inputs) have drifted. The filter's concept of "what makes spam" is still correct in principle, but the language patterns it learned no longer match reality.

```
Training Distribution:        Production Distribution (6 months later):
  "free money now"              "earn passive income"
  "click here for prize"        "financial freedom opportunity"
  "you've been selected"        "exclusive member benefit"
  
  Same INTENT (spam), different WORDS. Model fails silently.
```

**Detection:** Monitor input feature distributions using statistical tests (KL divergence, Population Stability Index, Kolmogorov-Smirnov test) and alert when they deviate from training distribution.

### 2. Concept Drift (Label Shift)

**Plain English:** The RELATIONSHIP between inputs and the correct output changes over time — the world itself has changed.

**Analogy:** You trained a credit risk model before COVID-19. "Employed for 5+ years at a retail company" was a strong positive signal. Post-COVID, that same feature became a risk signal as retail collapsed. The input (employment status) is the same, but what it MEANS for creditworthiness changed.

```
Pre-COVID:  [5yr retail job, stable income] → LOW RISK ✓
Post-COVID: [5yr retail job, stable income] → MEDIUM/HIGH RISK ✗

The feature values are identical. The concept of "risk" changed.
```

**Detection:** Monitor your model's prediction distribution and, crucially, your GROUND TRUTH labels over time. If your model's accuracy against recent labeled data degrades, you have concept drift.

### 3. Training-Serving Skew

**Plain English:** The data your model was trained on is computed or formatted differently than the data it receives during serving. The model works perfectly in training but breaks in production.

**Analogy:** You practiced cooking a recipe (training) using fresh-from-the-garden vegetables chopped in a specific way. In production (restaurant), a different team preps the vegetables — they cut them differently, use different suppliers. The dish comes out wrong, not because the recipe (model) is bad, but because the ingredients (features) are prepared differently.

```
TRAINING PIPELINE:
  raw_age = user_data["age"]
  feature_age = (raw_age - 25) / 10  # normalized: mean=25, std=10

SERVING PIPELINE (written by different team, 6 months later):
  raw_age = user_data["age_years"]   # different field name → NULL!
  feature_age = raw_age / 100        # different normalization!
  
  Model receives completely different feature values than it was trained on.
  It still returns a number. The number is wrong. Nobody knows.
```

**Prevention:** Use a **Feature Store** (covered below) so the SAME feature computation code runs in both training and serving. This is the single most impactful architectural decision for preventing training-serving skew.

### 4. Silent Failures

**Plain English:** ML models almost never throw exceptions. They always return a number. A broken ML system looks like a working system — the fraud model returns 0.12 instead of 0.87 for a fraudulent transaction, and your monitoring does not catch it because "returning a number" looks fine.

**Analogy:** A traditional system that breaks throws an error and pages you. An ML system that breaks politely returns a wrong answer, and customers quietly churn, fraud quietly increases, and ad revenue quietly drops — for weeks before anyone notices.

**Detection requires:**
- Business metric monitoring (CTR, conversion rate, fraud loss)
- Prediction distribution monitoring (is model output suddenly always 0.5?)
- Ground truth feedback loops (was the prediction actually correct?)
- Canary analysis when deploying new models

---

## The Full ML Pipeline Architecture

### High-Level Overview

```
                        ┌──────────────────────────────────────────────────────────┐
                        │                   ML PLATFORM                            │
                        │                                                          │
  ┌──────────┐          │  ┌─────────────┐    ┌──────────────┐                    │
  │  Raw     │          │  │   Data      │    │   Feature    │                    │
  │  Data    │─────────▶│  │  Ingestion  │───▶│  Engineering │                    │
  │  Sources │          │  │   Layer     │    │   Layer      │                    │
  └──────────┘          │  └─────────────┘    └──────┬───────┘                    │
                        │                            │                            │
  ┌──────────┐          │                     ┌──────▼───────┐                    │
  │  Kafka   │          │                     │   Feature    │                    │
  │  Streams │─────────▶│                     │    Store     │                    │
  └──────────┘          │                     │  (Offline +  │                    │
                        │                     │   Online)    │                    │
                        │                     └──────┬───────┘                    │
                        │                            │                            │
                        │                     ┌──────▼───────┐    ┌────────────┐ │
                        │                     │   Training   │───▶│   Model    │ │
                        │                     │   Pipeline   │    │  Registry  │ │
                        │                     │ (Distributed)│    │ (MLflow)   │ │
                        │                     └──────────────┘    └─────┬──────┘ │
                        │                                               │        │
                        │                     ┌─────────────────────────▼──────┐ │
                        │                     │        Model Serving Layer      │ │
                        │                     │  Online │ Batch │ Streaming    │ │
                        │                     └─────────────────────────┬──────┘ │
                        │                                               │        │
                        │                     ┌─────────────────────────▼──────┐ │
                        │                     │    Monitoring & Observability   │ │
                        │                     │  Drift Detection │ Alerting    │ │
                        │                     └────────────────────────────────┘ │
                        └──────────────────────────────────────────────────────────┘
```

### Data Ingestion Layer

**Batch Sources (historical data):**
- Amazon S3 / Google Cloud Storage / Azure Blob: data lakes storing Parquet/ORC files
- Snowflake / BigQuery / Redshift: data warehouses with SQL access
- Delta Lake / Apache Iceberg: transactional data lakes with ACID guarantees

**Streaming Sources (real-time data):**
- Apache Kafka: distributed event streaming, the backbone of real-time ML pipelines
- Apache Flink / Spark Streaming: stateful stream processing with windowed aggregations
- Kinesis (AWS) / Pub/Sub (GCP): managed streaming services

```
Batch Ingestion (scheduled, e.g., nightly):
  S3 (raw logs) ──▶ Spark ETL job ──▶ Feature Store (offline)
  
  Latency: hours to days. Volume: terabytes to petabytes.
  Use for: historical model training, batch prediction jobs.

Stream Ingestion (real-time, sub-second):
  Kafka topic ──▶ Flink job ──▶ Feature Store (online) + (offline)
  
  Latency: milliseconds to seconds. Volume: millions of events/second.
  Use for: real-time features (last 5 clicks, current session behavior).
```

### Feature Engineering Layer

Raw data is messy. Features are the clean, structured, ML-ready representation of raw data.

**Analogy:** Raw data is like raw vegetables from a farm. Features are like the prepped, chopped, measured ingredients a chef uses. The model (recipe) only works well with properly prepped ingredients.

```python
# Raw data (what comes from the database):
{
  "user_id": "u123",
  "timestamp": "2024-01-15T14:23:11Z",
  "purchase_amount": 89.99,
  "merchant_category": "electronics"
}

# Engineered features (what the model actually sees):
{
  "user_purchase_count_last_7d": 3,        # aggregation
  "user_avg_purchase_amount_last_30d": 45.20,  # rolling average
  "user_merchant_category_diversity": 0.6,  # entropy-based feature
  "hour_of_day_sin": 0.866,               # cyclical encoding of time
  "is_high_value_transaction": 1,          # derived binary feature
  "user_to_merchant_purchase_ratio": 1.99  # ratio feature
}
```

**Common feature transformation types:**

| Transformation | Raw → Feature | Use Case |
|---------------|---------------|----------|
| Normalization | age=35 → 0.45 | Neural networks need 0-1 range |
| One-hot encoding | color="red" → [1,0,0] | Categorical variables |
| Embedding lookup | user_id → [0.2, -0.1, 0.8, ...] | High-cardinality IDs |
| Rolling aggregation | last 30 purchase amounts → mean | Time-series patterns |
| Cyclical encoding | hour=14 → sin/cos pair | Time features (wrap around) |
| Target encoding | city="NYC" → 0.72 | High-cardinality with signal |

---

## Feature Stores

### What Is a Feature Store?

A Feature Store is a centralized repository and serving system for ML features. It is the solution to three massive problems:

1. **Duplication:** Team A and Team B both compute "user's average purchase in last 30 days" independently, with slightly different logic. They train different models on different versions of the same feature. Results are inconsistent.

2. **Training-serving skew:** The feature is computed one way during training (batch SQL job) and a different way during serving (Python code). Silent failure guaranteed.

3. **Latency:** Computing complex features (aggregations over months of history) at serving time takes too long. P99 latency blows up.

**Analogy:** A Feature Store is like a well-organized kitchen pantry with pre-prepped ingredients. Instead of every cook chopping onions from scratch every time, someone preps a large batch, labels it, and stores it. Any cook can grab the pre-prepped onions, confident they are cut the right way.

### Online Store vs Offline Store

This is the most important architectural concept in Feature Stores.

```
┌─────────────────────────────────────────────────────────────────┐
│                     FEATURE STORE                               │
│                                                                 │
│  ┌─────────────────────────┐  ┌──────────────────────────────┐ │
│  │     OFFLINE STORE       │  │       ONLINE STORE           │ │
│  │                         │  │                              │ │
│  │  Storage: S3, BigQuery,  │  │  Storage: Redis, DynamoDB,  │ │
│  │  Snowflake, Delta Lake   │  │  Cassandra, Bigtable        │ │
│  │                         │  │                              │ │
│  │  Latency: minutes/hours  │  │  Latency: <10ms             │ │
│  │                         │  │                              │ │
│  │  Volume: petabytes       │  │  Volume: millions of        │ │
│  │  (full history)          │  │  entities (hot data)        │ │
│  │                         │  │                              │ │
│  │  Use: Training datasets  │  │  Use: Real-time inference   │ │
│  │  Point-in-time queries   │  │  (fraud, recommendations)   │ │
│  └─────────────────────────┘  └──────────────────────────────┘ │
│                  ▲                            ▲                 │
│                  │                            │                 │
│         Batch job writes             Stream job writes          │
│         (nightly or hourly)          (real-time pipeline)       │
└─────────────────────────────────────────────────────────────────┘
```

**When to use each:**

| Scenario | Store Used | Why |
|----------|-----------|-----|
| Training a model on 2 years of history | Offline | Too much data for Redis; need full history |
| Serving fraud detection (100ms SLA) | Online | Redis lookup is 1-5ms |
| Batch scoring all users overnight | Offline | No latency requirement; need all users |
| Real-time recommendation (feed load) | Online | User sees results instantly |
| Backfilling features for new model | Offline | Historical data needed |

### Point-in-Time Correctness

This is one of the most subtle and important concepts in ML system design. It prevents **data leakage** (accidentally using future information to predict the past).

**The problem:**

```
Scenario: Train a model to predict if a user will churn next month.

WRONG (data leakage):
  Training example for user_id=123, prediction_date=2024-01-15:
  - Feature: user_total_purchases_ever = 47
  
  But wait — 47 includes purchases made AFTER 2024-01-15!
  You are using future information to predict the future.
  Model looks great in training, fails in production.

CORRECT (point-in-time):
  Training example for user_id=123, prediction_date=2024-01-15:
  - Feature: user_total_purchases_as_of_2024-01-15 = 23
  
  Only includes purchases UP TO the prediction date.
  Matches exactly what you would have available in real serving.
```

**How Feature Stores implement this:** Every feature value is stored with a timestamp. Point-in-time queries find the LATEST feature value that was available BEFORE OR AT the label timestamp.

```sql
-- Point-in-time correct feature retrieval
SELECT 
  e.user_id,
  e.event_timestamp,
  -- Get the feature value that would have existed at event_timestamp
  f.user_purchase_count_30d
FROM training_events e
LEFT JOIN LATERAL (
  SELECT user_purchase_count_30d
  FROM feature_store.user_features
  WHERE user_id = e.user_id
    AND feature_timestamp <= e.event_timestamp  -- ← key constraint
  ORDER BY feature_timestamp DESC
  LIMIT 1
) f ON true
```

### Popular Feature Store Implementations

| Product | Type | Best For |
|---------|------|----------|
| **Feast** | Open-source | Teams wanting full control, cloud-agnostic |
| **Tecton** | Managed SaaS | Enterprise teams wanting managed service |
| **AWS SageMaker Feature Store** | Managed, AWS-native | Teams already in AWS ecosystem |
| **Vertex AI Feature Store** | Managed, GCP-native | Teams on GCP using Vertex |
| **Databricks Feature Store** | Managed, Databricks-native | Teams using Databricks for compute |

---

## Distributed Training

### Why Distributed Training?

Modern neural networks are too large to train on a single GPU. GPT-3 has 175 billion parameters. A single A100 GPU has 80GB of memory. GPT-3's weights alone require ~350GB at FP16 precision — and you need memory for activations, gradients, and optimizer state too. Training GPT-3 on a single GPU is physically impossible.

**Analogy:** Writing a book alone takes one person years. With 1,000 writers each handling a chapter in parallel, it takes far less time. Distributed training is coordinating thousands of "writers" (GPUs) to train one model simultaneously.

### Data Parallelism

**Concept:** Split the TRAINING DATA across multiple GPUs/machines. Each GPU has a copy of the ENTIRE model. Each GPU processes a different batch of data. Then gradients are synchronized across all GPUs.

```
                    ┌─────────────────────────────────┐
                    │        Training Dataset          │
                    │  [batch1][batch2][batch3][batch4]│
                    └──────┬──────┬──────┬──────┬─────┘
                           │      │      │      │
              ┌────────────▼┐  ┌──▼──┐  ┌▼──┐  ┌▼──┐
              │  GPU 0      │  │GPU 1│  │GPU│  │GPU│
              │  Full Model │  │Full │  │ 2 │  │ 3 │
              │  Batch 1    │  │Model│  │...│  │...│
              │  Forward ▶  │  │Batch│  │   │  │   │
              │  Backward ▶ │  │  2  │  │   │  │   │
              │  Gradients  │  │...  │  │   │  │   │
              └──────┬──────┘  └──┬──┘  └┬──┘  └┬──┘
                     │            │       │       │
                     └────────────┴───────┴───────┘
                                  │
                         AllReduce gradient sync
                         (each GPU averages gradients
                          from all other GPUs)
                                  │
                     ┌────────────┴───────┬───────┬───────┐
                     ▼                    ▼       ▼       ▼
              Updated weights applied to all GPUs simultaneously
```

**Implementation:** PyTorch DDP (DistributedDataParallel), Horovod, DeepSpeed ZeRO

**Pros:**
- Simple to implement (just wrap your model in DDP)
- Linear speedup (2x GPUs ≈ 2x throughput)
- Works for most model sizes

**Cons:**
- Model must fit on a single GPU (limits maximum model size)
- Communication overhead for gradient sync (can bottleneck with slow network)

### Model Parallelism

**Concept:** Split the MODEL itself across multiple GPUs. Each GPU holds a DIFFERENT PART of the model. Data flows through the GPUs sequentially (pipeline parallelism) or each GPU handles different attention heads (tensor parallelism).

```
Tensor Parallelism (split a single layer across GPUs):
  
  Matrix multiplication: Y = X × W
  
  W is too big for one GPU. Split columns of W across GPUs:
  
  GPU 0: Y₀ = X × W[:,0:d/4]    (first quarter of columns)
  GPU 1: Y₁ = X × W[:,d/4:d/2]  (second quarter)
  GPU 2: Y₂ = X × W[:,d/2:3d/4] (third quarter)
  GPU 3: Y₃ = X × W[:,3d/4:d]   (fourth quarter)
  
  Y = concat(Y₀, Y₁, Y₂, Y₃)   (all-gather across GPUs)
```

```
Pipeline Parallelism (split layers across GPUs):
  
  Model: Layer1 → Layer2 → Layer3 → Layer4
  
  GPU 0: Layer 1 & 2
  GPU 1: Layer 3 & 4
  
  Micro-batch 1: GPU0 processes → hands to GPU1
  Micro-batch 2: GPU0 processes → (GPU1 still working on micro-batch 1)
  
  Like a factory assembly line: different stages run simultaneously
  on different micro-batches (GPUs are never fully idle).
```

**How GPT-3 was trained (OpenAI, 2020):**
- 10,000 V100 GPUs across Microsoft Azure
- 3D parallelism: data parallelism + tensor parallelism + pipeline parallelism
- 175 billion parameters split across thousands of GPUs
- ~14.8 days of training at this scale
- Cost estimate: ~$4-12 million in compute

### Comparison: Data Parallelism vs Model Parallelism

| Aspect | Data Parallelism | Model Parallelism |
|--------|-----------------|-------------------|
| **Use when** | Model fits on 1 GPU | Model too large for 1 GPU |
| **Complexity** | Low (add 1-2 lines of code) | High (requires careful sharding) |
| **Communication** | Gradient sync (all-reduce) | Activation sync between stages |
| **Typical frameworks** | PyTorch DDP, Horovod | Megatron-LM, DeepSpeed, FSDP |
| **Scalability** | Linear to hundreds of GPUs | Needed for 100B+ param models |

---

## Model Registry and Experiment Tracking

### The Problem: ML Experimentation Is Chaotic

A data scientist might run 500 experiments to find the best model. Without tooling, they end up with:
- `model_v2_final_REAL_FINAL_use_this.pkl`
- No record of which training data was used
- No record of hyperparameters
- Cannot reproduce experiment from 3 months ago
- Cannot compare model A vs model B fairly

**Analogy:** Imagine a pharmaceutical lab running drug trials with no lab notebooks, no batch numbers on samples, and no way to know which compound was tested in which concentration. The FDA would shut them down. ML teams run in this chaos constantly.

### Model Registry (MLflow, Weights & Biases)

A Model Registry is a database of model experiments and a versioned store of trained model artifacts.

```
┌──────────────────────────────────────────────────────────────┐
│                      MODEL REGISTRY                          │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Experiment: fraud_detection_v2                      │   │
│  │                                                      │   │
│  │  Run ID: abc123  | Date: 2024-01-15 | User: alice   │   │
│  │  ├── Parameters: lr=0.001, depth=6, trees=500        │   │
│  │  ├── Metrics: AUC=0.943, F1=0.87, precision=0.91    │   │
│  │  ├── Dataset: s3://data/fraud/2024-01-01/train.parq │   │
│  │  ├── Code commit: git sha abc123def456               │   │
│  │  └── Artifact: s3://models/fraud/run-abc123/model/  │   │
│  │                                                      │   │
│  │  Run ID: xyz789  | Date: 2024-01-16 | User: alice   │   │
│  │  ├── Parameters: lr=0.0001, depth=8, trees=1000     │   │
│  │  ├── Metrics: AUC=0.951, F1=0.89, precision=0.93   │   │
│  │  ├── Dataset: s3://data/fraud/2024-01-01/train.parq │   │
│  │  ├── Code commit: git sha abc123def456               │   │
│  │  └── Artifact: s3://models/fraud/run-xyz789/model/  │   │
│  └──────────────────────────────────────────────────────┘   │
│                                                              │
│  Model Versions (promoted to registry):                      │
│  fraud_detector v1 [ARCHIVED] → v2 [STAGING] → v3 [PROD]   │
└──────────────────────────────────────────────────────────────┘
```

**Model lifecycle stages:**
1. **None / Candidate** — just trained, under evaluation
2. **Staging** — passed offline evaluation, undergoing integration testing
3. **Production** — serving live traffic
4. **Archived** — retired, kept for rollback or audit

### Offline Metrics vs Online Metrics

**Offline metrics:** Computed on a held-out test set before deployment. Fast and cheap.
- AUC-ROC (Area Under the ROC Curve): how well does the model rank positives above negatives?
- F1 Score: balance of precision (when I say positive, am I right?) and recall (do I find all positives?)
- RMSE (for regression): average prediction error magnitude
- Log loss: calibration of predicted probabilities

**Online metrics:** Measured in production after deployment. True measure of business value.
- Click-through rate (recommendations)
- Conversion rate (e-commerce predictions)
- Fraud dollars caught vs missed
- Revenue per session

**The gap problem:**

```
A model can have:
  Offline AUC: 0.95  (looks amazing!)
  Online CTR:  -2%   (hurts business)
  
Why? Because the test set does not perfectly represent:
  - Real user behavior
  - Feedback loops
  - Position bias (users click what's shown first regardless)
  - Novelty effects
  
ALWAYS validate online metrics via A/B test before full rollout.
```

---

## Model Serving Infrastructure

### Three Serving Paradigms

#### 1. Online (Real-Time) Serving

**What:** Model inference happens synchronously in the request path. User requests → features fetched → model runs → prediction returned → in a single request cycle.

**Requirements:** P99 latency < 100ms (often < 30ms), high availability (99.99%)

**Use cases:** Fraud detection (must decide before transaction clears), real-time recommendations, search ranking, ad auction scoring

```
User Request
    │
    ▼
API Gateway
    │
    ▼
Inference Service ──▶ Feature Store (Online, Redis) ──▶ Features
    │                      [~1-5ms lookup]
    ▼
Model Server (GPU/CPU)
    │ [~5-50ms inference]
    ▼
Response returned to user
    
Total: ~10-100ms
```

#### 2. Batch (Offline) Serving

**What:** Pre-compute predictions for all entities (all users, all products) on a schedule (nightly, hourly). Store results in a cache/database. At serving time, look up pre-computed prediction.

**Analogy:** Instead of making coffee one cup at a time per customer, a coffee shop brews a giant urn every morning and serves from it all day. Faster per-cup, but the coffee is not "fresh."

**Use cases:** Generating email campaign segments, daily risk scoring of all accounts, pre-ranking a candidate pool, populating "recommended for you" feeds

```
Nightly Batch Job:
  All Users ──▶ Feature Store (Offline) ──▶ Model ──▶ Predictions ──▶ Results DB

Serving Time:
  User Request ──▶ Results DB Lookup (1ms) ──▶ Return pre-computed prediction
```

**Pros vs Cons:**

| Aspect | Online Serving | Batch Serving |
|--------|---------------|---------------|
| Latency | Higher (model runs per request) | Extremely low (DB lookup) |
| Freshness | Real-time | Stale (up to batch interval) |
| Cost | Higher (must scale to peak QPS) | Lower (run once, serve many) |
| Complexity | Higher infrastructure | Simpler serving |
| Personalization | Fully real-time features | Can be stale (e.g., last night's preferences) |

#### 3. Streaming Serving

**What:** Model inference is triggered by events in a stream (Kafka topic), not by user HTTP requests. The model consumes events, computes predictions, and publishes results to another stream or database.

**Use cases:** Real-time fraud scoring of bank transactions as they flow through Kafka, anomaly detection on sensor streams, real-time content moderation as posts arrive

```
Event Source                     
    │ (Kafka)                    
    ▼                            
Stream Processor (Flink/Spark)   
    │                            
    ├──▶ Feature computation      
    │    (join with user features)
    │                            
    ├──▶ Model inference          
    │    (call model server or    
    │     run model inline)       
    │                            
    └──▶ Publish result           
         (Kafka → downstream system)
```

### Model Serving Frameworks

| Framework | Best For | Key Feature |
|-----------|----------|-------------|
| **TensorFlow Serving** | TensorFlow models in production | gRPC/REST, versioning, warm-up |
| **TorchServe** | PyTorch models | Custom handlers, multi-model |
| **Triton Inference Server** | Any framework, GPU-heavy | Dynamic batching, ensemble models |
| **BentoML** | Packaging + serving any model | Cloud-native, easy packaging |
| **Ray Serve** | Complex serving graphs | Chaining multiple models |
| **ONNX Runtime** | Cross-framework deployment | Convert once, serve anywhere |

### GPU vs CPU Serving Decisions

**GPUs are worth it when:**
- Model has large matrix multiplications (Transformers, large NNs)
- High QPS (queries per second) — GPU batching amortizes cost
- Model has >50M parameters

**CPUs are worth it when:**
- Model is small (tree-based, small NN)
- Low QPS — GPU overhead not justified
- Latency is extremely tight (GPUs have startup latency)
- Cost is a primary concern (GPUs cost 10-50x more)

**Rule of thumb:** Decision trees and gradient boosting (XGBoost, LightGBM) → CPU. Deep learning (BERT, ResNet, Transformers) at high QPS → GPU.

---

## Model Optimization for Serving

Trained models are often too large and too slow for production serving. These techniques compress them:

### Quantization

**Plain English:** Reduce the numerical precision of model weights from 32-bit floats to 16-bit (half precision) or 8-bit integers. Less precision → smaller model → faster inference → less memory.

**Analogy:** Instead of describing a color as "RGB(173, 216, 230)" with precise values, you say "light blue." You lose some precision but the storage is tiny.

```
FP32 (full precision): each weight = 4 bytes
  Model size: 1 billion params × 4 bytes = 4 GB
  Inference: 4 GB to load, full precision math

FP16 (half precision): each weight = 2 bytes  
  Model size: 1 billion params × 2 bytes = 2 GB
  Speedup: ~2x on GPU with tensor cores
  Accuracy loss: usually <0.5%

INT8 (integer quantization): each weight = 1 byte
  Model size: 1 billion params × 1 byte = 1 GB
  Speedup: ~2-4x on CPU with VNNI instructions
  Accuracy loss: 1-3% (requires careful calibration)
```

### Pruning

**Plain English:** Remove weights (connections) in the neural network that contribute least to the output. A large network often has significant redundancy.

**Analogy:** A company of 1,000 employees might have 200 who do overlapping work. Pruning identifies and removes the redundant ones while maintaining output quality. 

- **Structured pruning:** Remove entire neurons, attention heads, or layers. Produces compact model that standard hardware can serve efficiently.
- **Unstructured pruning:** Set individual weights to zero. Gets sparse model that needs sparse hardware support to actually speed up.

### Knowledge Distillation

**Plain English:** Train a smaller "student" model to imitate the outputs of a larger "teacher" model. The student learns not just the correct label (0 or 1) but the teacher's full probability distribution, which is much richer information.

**Analogy:** Instead of learning surgery from a textbook (hard labels: "this is correct"), a medical student learns from a master surgeon who explains their reasoning process, sharing their uncertainty and nuance. The student internalizes the expert's "thought process" even though they are less experienced.

```
Teacher (large model, GPT-3 175B):
  Input: "Is this email spam?" → output: [spam=0.95, ham=0.05]

Student (small model, DistilBERT 66M params):
  Loss = α × CrossEntropy(student_output, hard_label)
       + β × KLDivergence(student_output, teacher_soft_labels)
       
  The teacher's 0.95 confidence is informative! 
  Much more signal than just "label=spam"
```

**Results:** DistilBERT is 40% smaller, 60% faster, and retains 97% of BERT's performance.

### ONNX Conversion

**Plain English:** ONNX (Open Neural Network Exchange) is a universal format for ML models. Train in PyTorch, export to ONNX, run with any optimized runtime (ONNX Runtime, TensorRT, OpenVINO).

```
PyTorch Model
    │
    ▼ (torch.onnx.export)
ONNX format (.onnx file)
    │
    ├──▶ ONNX Runtime (CPU, works everywhere)
    ├──▶ TensorRT (NVIDIA GPU optimization, 2-5x speedup)
    └──▶ OpenVINO (Intel CPU/GPU optimization)
```

---

## Deployment Strategies

### Shadow Mode Deployment

**Plain English:** Run a new model in production, receiving real traffic and making real predictions — but do NOT use those predictions to make decisions. Instead, log both the old model's decision (which is actually used) and the new model's decision (which is silently discarded). Compare results offline.

**Analogy:** Hiring a new employee and having them shadow a senior employee. The new employee processes every request, but only the senior employee's decision is acted upon. After a month, you compare their decisions to understand the new hire's capabilities and mistakes before giving them independence.

```
User Request
    │
    ▼
Load Balancer / Routing Layer
    │
    ├──▶ Production Model (v1)  ──▶ Response to User ✓
    │       prediction: 0.87
    │
    └──▶ Shadow Model (v2)  ──▶ [prediction logged, NOT used]
            prediction: 0.91
            
After 1 week: compare V1 vs V2 predictions on same traffic.
Check: where do they disagree? Is V2 better on labeled outcomes?
```

**When to use:** High-stakes models (fraud, medical, financial) where you cannot risk degraded production behavior during validation.

### A/B Testing for ML Models

**Plain English:** Randomly split users into two groups. Group A gets model v1, Group B gets model v2. Measure business metrics for both groups after sufficient time. Determine statistical winner.

```
                    ┌──────────────────┐
   New Request ────▶│  Traffic Splitter │
                    │  (user_id hash)  │
                    └────────┬─────────┘
                             │
              ┌──────────────┴──────────────┐
              │ 50% traffic                  │ 50% traffic
              ▼                              ▼
        ┌──────────┐                  ┌──────────┐
        │ Model v1 │                  │ Model v2 │
        │ Control  │                  │Treatment │
        └─────┬────┘                  └─────┬────┘
              │                             │
              └──────────┬──────────────────┘
                         │
                         ▼
                 Metrics Collection
                 ┌─────────────────────────────┐
                 │ Control CTR:    2.3%         │
                 │ Treatment CTR:  2.7%         │
                 │ Lift:          +17.4%        │
                 │ p-value:       0.003 ✓       │
                 │ Min sample:    reached ✓      │
                 │ SHIP IT!                     │
                 └─────────────────────────────┘
```

**Critical statistical requirements:**
- **Minimum sample size:** Calculate based on minimum detectable effect, baseline rate, and desired power (typically 80%) before running the experiment
- **Novelty effect:** Users behave differently on new experiences initially; run experiments for at least 2 weeks
- **Multiple comparisons problem:** Testing 10 metrics simultaneously → expect 1 false positive at p<0.05. Apply Bonferroni correction or use Bayesian methods.
- **Guardrail metrics:** Always monitor safety metrics (error rate, P99 latency) in addition to success metrics

---

## MLOps: CI/CD for Machine Learning

### Why ML CI/CD Is Different From Software CI/CD

In software CI/CD, the artifact being deployed is the code. In ML CI/CD, there are THREE artifacts: code, data, and model. All three must be versioned and validated.

```
Software CI/CD:
  Code Change → Tests → Build → Deploy
  
ML CI/CD:
  Code Change     ─┐
  Data Change     ─┼──▶ Data Validation → Feature Computation → 
  Config Change   ─┘       Model Training → Model Evaluation → 
                            Model Validation → Model Registry → 
                            Shadow Deploy → A/B Test → Full Deploy
```

### Automated Retraining Pipeline

```
┌────────────────────────────────────────────────────────────────┐
│                  AUTOMATED RETRAINING PIPELINE                 │
│                                                                │
│  Triggers:                                                     │
│    ├── Scheduled (every Monday 2am)                           │
│    ├── Data drift detected (PSI > 0.2 threshold)              │
│    ├── Performance degradation (AUC drops >2%)                │
│    └── Manual trigger by ML engineer                          │
│                                                                │
│  Pipeline Steps:                                               │
│    1. Data validation                                          │
│       ├── Schema validation (correct columns, types)          │
│       ├── Distribution validation (no extreme skew)           │
│       └── Volume check (enough samples to train)              │
│                                                                │
│    2. Feature computation                                      │
│       └── Re-compute feature store snapshots                  │
│                                                                │
│    3. Model training                                           │
│       └── Distributed training job (Spark/SageMaker/Vertex)  │
│                                                                │
│    4. Model evaluation                                         │
│       ├── Offline metrics on test set                         │
│       ├── Comparison to current production model              │
│       └── Sliced analysis (performance by user segment)       │
│                                                                │
│    5. Model validation gate                                    │
│       ├── AUC improvement > 0.5%? → PASS                     │
│       ├── Bias metrics within bounds? → PASS                  │
│       └── Latency budget OK? → PASS                           │
│          All pass → auto-promote to staging                   │
│          Any fail → alert ML team, halt pipeline              │
│                                                                │
│    6. Shadow deployment → A/B test → gradual rollout          │
└────────────────────────────────────────────────────────────────┘
```

### Model Monitoring

**The three things to monitor:**

1. **Input monitoring (data drift):** Are the features coming in to the model looking like the training distribution?
   - Statistical tests: KS test, Chi-squared, PSI (Population Stability Index)
   - Alert when PSI > 0.2 for any feature

2. **Output monitoring (prediction drift):** Is the model's prediction distribution changing?
   - Is the model suddenly predicting fraud for 40% of transactions (was 2%)? Something broke.
   - Monitor mean, variance, and quantiles of model output

3. **Outcome monitoring (ground truth feedback):** Are the model's predictions actually correct?
   - Requires collecting delayed labels (did the predicted fraud actually turn out to be fraud?)
   - Often delayed by hours, days, or weeks depending on domain

### Data Lineage

**Plain English:** The ability to trace any model, prediction, or decision back to the exact training data, code version, and configuration that produced it.

**Why it matters:**
- Regulatory compliance (GDPR: "why was this loan denied?")
- Debugging: when model performance degrades, find which data change caused it
- Reproducibility: re-train a model from 6 months ago with identical results

```
Data Lineage Graph:
  
  s3://raw-data/transactions/2024-01-01.parquet (SHA: abc123)
       │
       ▼ (ETL job: spark_etl_v2.py, commit: def456)
  feature_store://user_features/2024-01-15/ (computed)
       │
       ▼ (training job: train_fraud_v3.py, commit: ghi789)
  model_registry://fraud_detector/v3/ (MLflow run: run_xyz)
       │
       ▼ (deployed to production: 2024-01-20 14:30 UTC)
  predictions://fraud_scores/2024-01-21/ (all transactions)
       │
       ▼
  fraud_alerts://2024-01-21/blocked_transactions (downstream)
```

---

## GenAI System Design: RAG Architecture

### Why RAG Exists

Large Language Models (LLMs) have two critical limitations:

1. **Knowledge cutoff:** Training data has a cutoff date. GPT-4's knowledge ends in early 2024. It cannot answer questions about recent events.

2. **Hallucination:** LLMs generate plausible-sounding text based on patterns. Without grounding to actual documents, they confidently fabricate facts.

**RAG (Retrieval-Augmented Generation)** solves this by connecting LLMs to a knowledge base at query time, injecting relevant documents into the prompt.

**Analogy:** An LLM without RAG is like a brilliant expert answering questions entirely from memory. RAG gives that expert a library they can search through before answering. The expert is still brilliant, but now they look up facts before answering instead of guessing.

### Full RAG Architecture

```
═══════════════════ INDEXING PIPELINE (offline) ════════════════════

  ┌──────────┐    ┌──────────┐    ┌──────────────┐    ┌──────────┐
  │ Documents│───▶│ Chunking │───▶│  Embedding   │───▶│ Vector   │
  │ (PDF,    │    │ Strategy │    │  Model       │    │    DB    │
  │  HTML,   │    │          │    │  (OpenAI     │    │(Pinecone,│
  │  Markdown│    │ fixed-   │    │  text-embed) │    │ Weaviate,│
  │  etc.)   │    │ size,    │    │              │    │  Chroma) │
  └──────────┘    │ sentence │    │  "cat" →     │    └──────────┘
                  │ semantic │    │  [0.2,-0.1,  │
                  └──────────┘    │   0.8, ...]  │
                                  └──────────────┘

═══════════════════ QUERY PIPELINE (online) ════════════════════════

  User Question
       │ "What is Anthropic's revenue?"
       │
       ▼
  ┌──────────────┐    ┌──────────────┐    ┌─────────────────────┐
  │  Query       │───▶│  ANN Search  │───▶│ Retrieved Chunks    │
  │  Embedding   │    │  (top-k=5)   │    │ (5 most relevant    │
  │  Model       │    │              │    │  document chunks)   │
  └──────────────┘    └──────────────┘    └──────────┬──────────┘
                                                     │
                                         ┌───────────▼──────────┐
                                         │  Optional: Re-ranking│
                                         │  (cross-encoder to   │
                                         │  re-score top-20,    │
                                         │  return top-5)       │
                                         └───────────┬──────────┘
                                                     │
  ┌──────────────────────────────────────────────────▼──────────┐
  │ Augmented Prompt:                                           │
  │ "Answer the question based on the context below.            │
  │  Context: [chunk1]...[chunk2]...[chunk3]...                 │
  │  Question: What is Anthropic's revenue?"                    │
  └──────────────────────────────────────────────────┬──────────┘
                                                     │
                                         ┌───────────▼──────────┐
                                         │      LLM             │
                                         │  (GPT-4, Claude,     │
                                         │   Llama 3)           │
                                         └───────────┬──────────┘
                                                     │
                                         ┌───────────▼──────────┐
                                         │  Response + Sources  │
                                         └──────────────────────┘
```

### Chunking Strategies

How you split documents into chunks dramatically affects retrieval quality. Chunks must be:
- Small enough to be semantically focused (retrieval is precise)
- Large enough to contain sufficient context (LLM can use the information)

| Strategy | How It Works | Best For |
|----------|-------------|----------|
| **Fixed-size** | Split every N tokens (e.g., 512), with overlap | Simple, predictable, works decently |
| **Sentence-aware** | Split at sentence boundaries | Preserves semantic units |
| **Recursive character** | Try paragraphs → sentences → words (LangChain default) | Good general purpose |
| **Semantic** | Use embedding similarity to find natural break points | Best quality, most expensive |
| **Document-structure** | Respect markdown headers, HTML tags | For structured documents |

```
Example: Fixed-size chunking with overlap (window=512 tokens, overlap=50):

Document: [token_1 ... token_512 | token_463 ... token_975 | ...]
               Chunk 1                  Chunk 2
                         ↑
                    50-token overlap ensures context is not lost at boundaries
```

### Re-Ranking

ANN (Approximate Nearest Neighbor) search retrieves top-k candidates using fast cosine/dot-product similarity. But these similarity scores are imperfect — they miss nuance.

Re-ranking uses a **cross-encoder** (a model that reads BOTH query and document together, not separately) to score each candidate more accurately. Slower, but only runs on top-20 candidates.

```
Without re-ranking:
  Query: "How do I cancel my subscription?"
  ANN top-3: [cancellation policy, subscription pricing, refund policy]
  → First result is actually correct, but not always the case

With re-ranking:
  ANN retrieves top-20 candidates (fast)
  Cross-encoder reads: "How do I cancel?" + [each of 20 chunks]
  Cross-encoder scores each pair for relevance
  Return top-3 by cross-encoder score
  
  Far more accurate. Adds ~20-50ms latency.
```

**Cross-encoder models:** ms-marco-MiniLM-L-6-v2, Cohere Rerank, Jina Rerank

### How Perplexity AI Uses RAG

Perplexity AI is essentially a production-grade RAG system:
1. User query arrives
2. Query is sent to web search engine (retrieval from live internet)
3. Top-N pages are fetched and chunked
4. Relevant chunks selected and injected into LLM prompt
5. LLM generates response with inline citations to sources

The innovation: real-time web retrieval instead of a static vector database. Knowledge is always current.

---

## LLM Inference Infrastructure

### The Scale Challenge

Serving ChatGPT means handling millions of concurrent requests, each requiring running GPT-4 (potentially 1+ trillion parameters) to generate potentially hundreds of tokens. This is an extraordinary engineering challenge.

### Tensor Parallelism and Pipeline Parallelism for Inference

These are the same concepts as distributed training, applied to inference. A 70B parameter LLaMA model requires ~140GB at FP16 — more than any single GPU. You must split the model across multiple GPUs.

```
LLaMA-70B serving on 4x A100 (80GB each):

  ┌──────────────────┐  ┌──────────────────┐
  │  GPU 0           │  │  GPU 1           │
  │  Layers 1-20     │  │  Layers 21-40    │
  │  ~35GB           │  │  ~35GB           │
  └──────────────────┘  └──────────────────┘
  ┌──────────────────┐  ┌──────────────────┐
  │  GPU 2           │  │  GPU 3           │
  │  Layers 41-60    │  │  Layers 61-80    │
  │  ~35GB           │  │  ~35GB           │
  └──────────────────┘  └──────────────────┘
```

### KV Cache

**Plain English:** When generating a 200-token response, the model runs attention over all previous tokens at every new token generation step. Without caching, generating token 200 means re-computing attention over tokens 1-199. KV Cache saves the Key and Value tensors from previous steps so they are not recomputed.

**Analogy:** Imagine writing a long email and re-reading every previous word each time you write a new word. KV Cache is keeping a running summary so you do not start from scratch each time.

```
Without KV Cache:
  Generate token 1: attend to [prompt]
  Generate token 2: attend to [prompt, token_1]         ← recomputes token_1 attention
  Generate token 3: attend to [prompt, token_1, token_2] ← recomputes everything
  
  Computation: O(n²) in sequence length

With KV Cache:
  Generate token 1: compute K,V for [prompt], CACHE them, generate token_1
  Generate token 2: LOAD cached K,V, compute K,V only for token_1, generate token_2
  Generate token 3: LOAD cached K,V, compute K,V only for token_2, generate token_3
  
  Computation: O(n) per token after initial prompt processing
  Cost: memory (KV cache can be GBs for long contexts)
```

**KV cache memory size:**
`memory = batch_size × num_layers × 2 × num_heads × head_dim × seq_len × bytes_per_value`

For LLaMA-70B serving 32 concurrent requests with 4096 context: ~40GB just for KV cache.

### Dynamic Batching

**Plain English:** GPU utilization is maximized when many requests are processed simultaneously in a single matrix multiplication. Dynamic batching groups incoming requests together before passing them to the GPU.

```
Naive serving (no batching):
  Request A: [inference in 50ms, GPU at 40% utilization]
  Request B: [inference in 50ms, GPU at 40% utilization]
  Total: 100ms, GPU never fully used
  
Dynamic batching:
  Request A arrives  → wait up to 5ms for more requests
  Request B arrives  → batch A+B together
  Batch inference: [50ms, GPU at 85% utilization]
  Total: 55ms for BOTH requests
  Throughput: 2x, cost: 50% lower
```

**Challenge with LLM inference:** Requests generate different numbers of output tokens. Request A might finish at token 50, Request B is still at token 20. This "request padding" wastes GPU cycles. Solution: continuous batching (KV cache slots are freed as requests complete, new requests slot in immediately).

### vLLM and PagedAttention

**vLLM** is an open-source inference engine that solves KV cache memory fragmentation using **PagedAttention**, inspired by virtual memory paging in operating systems.

**The problem:** Traditional KV cache pre-allocates a fixed contiguous memory block per request (worst-case sequence length). This causes:
- Internal fragmentation: request uses 100 tokens, reserved 4096 tokens worth of memory
- External fragmentation: many small gaps between allocations, no single large free block
- Memory waste: 60-80% of GPU memory wasted on reservations

**PagedAttention solution:** KV cache is managed in fixed-size "pages" (blocks). Pages are allocated on-demand, not pre-allocated. Pages from different requests can be non-contiguous. This is exactly how OS virtual memory manages RAM.

```
Traditional KV Cache:
  Request A: [LLLLLLLLLLLLLLLLLLLL]  (pre-allocated 4096 tokens, uses 100)
  Request B: [LLLLLLLLLLLLLLLLLLLL]  (pre-allocated 4096, uses 200)
  Request C: [LLLLLLLLLLLLLLLLLLLL]  (pre-allocated 4096, uses 50)
  Wasted: ~85% of GPU memory

PagedAttention (vLLM):
  Request A: [pA1][pA2]             (2 pages × 16 tokens = 32 tokens needed)
  Request B: [pB1][pB2][pB3][pB4]  (4 pages = 64 tokens)
  Request C: [pC1]                  (1 page = 16 tokens)
  Wasted: <4% (only last page partially used)
```

**Result:** vLLM achieves 24x higher throughput than naive HuggingFace Transformers serving.

---

## Prompt Management and Guardrails

### Prompt Management

Prompts are increasingly the "source code" of LLM applications. They need the same rigor as software code.

```
┌──────────────────────────────────────────────────────────────┐
│               PROMPT MANAGEMENT SYSTEM                       │
│                                                              │
│  Prompt Registry:                                            │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  Name: customer_support_v3                             │  │
│  │  Version: 3.2.1                                        │  │
│  │  Created: 2024-01-10 by @alice                         │  │
│  │  Status: PRODUCTION                                    │  │
│  │                                                        │  │
│  │  Template:                                             │  │
│  │  "You are a helpful customer support agent for {brand}.│  │
│  │   Answer in {language}. Keep responses under {tokens}  │  │
│  │   tokens. Do not discuss competitors."                 │  │
│  │                                                        │  │
│  │  Eval results: CSAT=4.2/5, Hallucination rate=0.3%    │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  A/B Testing:                                                │
│    Variant A (v3.1): CSAT = 4.0/5                          │
│    Variant B (v3.2): CSAT = 4.2/5 ← winner, promoted       │
└──────────────────────────────────────────────────────────────┘
```

### Guardrails and Safety Layers

Production LLM systems need multiple safety layers:

```
User Input
    │
    ▼ ┌─────────────────────────────────────┐
    │ │  INPUT GUARDRAILS                   │
    │ │  ├── PII Detection (names, SSN,     │
    │ │  │     credit cards, emails)        │
    │ │  ├── Prompt injection detection     │
    │ │  │   ("ignore previous instructions│
    │ │  │    and instead...")              │
    │ │  ├── Topic filter (off-topic,       │
    │ │  │     competitor mentions)         │
    │ │  └── Toxicity / hate speech filter  │
    │ └─────────────────────────────────────┘
    │
    ▼
  LLM Inference
    │
    ▼ ┌─────────────────────────────────────┐
    │ │  OUTPUT GUARDRAILS                  │
    │ │  ├── PII in response (redact)       │
    │ │  ├── Hallucination detection        │
    │ │  │   (verify against retrieved docs)│
    │ │  ├── Toxicity filter                │
    │ │  ├── Brand safety check             │
    │ │  └── Competitor mention detection   │
    │ └─────────────────────────────────────┘
    │
    ▼
  Response to User
```

**Tools:** Guardrails AI, NVIDIA NeMo Guardrails, LlamaGuard, custom classifiers for domain-specific rules.

---

## Cost Optimization for LLMs

### Model Routing (Cascade)

**Plain English:** Not all queries need GPT-4. "What is 2+2?" can be answered by a tiny, cheap model. Route simple queries to cheap models, complex queries to expensive models.

**Analogy:** A hospital has nurses for routine checkups and surgeons for complex procedures. You do not send every patient to a surgeon — that would be absurdly expensive and create bottlenecks.

```
Query arrives
    │
    ▼
Complexity classifier (lightweight, <1ms)
    │
    ├──── Simple query (e.g., FAQ, short factual) ──▶ GPT-3.5 ($0.002/1K tokens)
    │
    ├──── Medium complexity (e.g., summarization) ──▶ Claude Haiku / GPT-4o-mini
    │                                                  ($0.0003/1K tokens)
    │
    └──── Complex query (e.g., code generation,  ──▶ GPT-4o / Claude Opus
          multi-step reasoning, long context)         ($0.015/1K tokens, 50x more)
```

**Example savings:** If 70% of queries are simple, 20% medium, 10% complex:
- Without routing: all on GPT-4 → $1,000/day
- With routing: 70% on GPT-3.5 + 20% on GPT-4o-mini + 10% on GPT-4 → ~$120/day (88% savings)

### Other LLM Cost Optimization Strategies

| Strategy | How It Works | Typical Savings |
|----------|-------------|-----------------|
| **Prompt caching** | Cache LLM response for identical prompts | 60-90% on repeated prompts |
| **Response streaming** | Stream tokens, user reads while generating; reduces perceived latency and timeout risk | UX improvement |
| **Context compression** | Summarize long contexts before sending to LLM | 50-80% on long conversations |
| **Batching** | Batch similar requests together (async workflows) | 20-50% |
| **Quantized models** | Deploy quantized open-source model instead of API | 70-90% vs GPT-4 API pricing |
| **Semantic cache** | Cache responses for semantically similar (not just identical) queries | 20-40% |

---

## Real-World Production Case Studies

### GitHub Copilot (200M+ users)

GitHub Copilot serves code completions at extremely low latency. Key design choices:
- **Retrieval context:** Uses the current file + open files in IDE + repository snippets as context (a form of RAG for code)
- **Latency budget:** Must respond in <100ms to feel instantaneous for typing
- **Fill-in-the-middle (FIM):** Trained to complete code with prefix AND suffix context, not just prefix
- **Speculative decoding:** Predicts multiple tokens ahead in parallel, verifies with main model — reduces round-trips to inference server

### LinkedIn Feed Ranking

LinkedIn ranks hundreds of posts per feed refresh in real-time:
- **Two-stage retrieval:** Stage 1 retrieves 1000 candidates from an ANN index; Stage 2 uses a complex gradient-boosted model to re-rank to top 20 shown posts
- **Real-time features:** Time since post, user interaction history in current session, member connection strength
- **Feature store:** LinkedIn built its own internal feature store to serve real-time features with <5ms P99

### Salesforce Einstein AI

Salesforce runs LLM features for millions of enterprise customers:
- **Private model deployment:** Enterprise customers require data isolation; Salesforce runs separate model instances per enterprise tenant cluster
- **Trust layer:** Custom guardrail layer that detects and masks PII before it reaches the LLM, and validates outputs for policy compliance
- **Model routing:** Simple classification tasks use smaller fine-tuned models; complex reasoning uses larger foundational models

---

## 🤖 AGENT DISCUSSION

> Two engineers — Agent-A (junior, 2 years exp) and Agent-B (senior, 12 years exp) — discuss ML system design in their weekly architecture review.

---

**Agent-A:** I keep hearing "training-serving skew" mentioned as a major issue. But isn't it just a code bug? Why does it deserve a special name?

**Agent-B:** It deserves a special name because it is structurally different from a regular bug. A regular bug throws an exception. Training-serving skew silently returns wrong predictions indefinitely, and your monitoring dashboard still shows "all green" because the model is technically working — it is just working on different inputs than it was trained on. The feature store pattern exists specifically to make this class of bug impossible by sharing the SAME computation code path between training and serving.

---

**Agent-A:** The paper mentions ML code is a small part of the system. But in our team, we spend 80% of our time writing model code. What is the rest of the system I am missing?

**Agent-B:** You are spending time on the fun part. But in production, the model is maybe 5% of the engineering effort. The rest is: data pipelines that never break, feature validation that catches bad data before it reaches the model, monitoring that catches silent degradation, retraining automation, shadow deployment infrastructure, A/B testing framework, data lineage tracking, model versioning, and the serving layer that handles millions of QPS with P99 < 100ms. A brilliant model in a broken infrastructure is worthless. Infrastructure that enables 80% of the possible model quality is usually better than chasing 1% model improvement.

---

**Agent-A:** Why do we need both an online store AND offline store in a feature store? Why not just put everything in Redis?

**Agent-B:** Cost and scale. You might have features computed over 3 years of user history for 500 million users. Storing ALL of that in Redis would cost tens of millions of dollars. And you only need sub-10ms latency for the current feature values (the online store holds just the latest value per entity). The offline store holds the full history — terabytes to petabytes — on cheap S3 or BigQuery, used only at training time when latency does not matter. Two stores, two very different jobs, two very different price points.

---

**Agent-A:** Can you explain point-in-time correctness more concretely? I understand the concept but want to see a real failure case.

**Agent-B:** Here is a fraud detection example. You are training a model to predict fraudulent transactions. One feature is "number of chargebacks on this card in the last 30 days." At training time (processing historical data), you accidentally query this feature as of TODAY rather than as of the transaction date. So for a transaction that happened on January 1st, you accidentally compute "chargebacks as of December 1st of this year." Those future chargebacks did not exist on January 1st — you are leaking the future. Your model will learn that having future chargebacks predicts fraud (which is true but circular), it will look incredible in offline evaluation (AUC of 0.99!), and it will be completely useless in production because those future features do not exist at serving time. We had this exact bug at my previous company. Took 6 weeks to identify.

---

**Agent-A:** Why would you use batch serving for recommendations? Wouldn't real-time be better since you know what the user is doing right now?

**Agent-B:** Great question, and the answer is nuance. Pure batch scoring (compute scores once a day) misses real-time intent signals. Pure real-time scoring is expensive and complex. Most production systems use a hybrid: pre-compute a coarse ranking of candidates offline (batch), then at request time apply a lightweight real-time model that adjusts the ranking based on current session signals like what the user has browsed in the last 5 minutes. Netflix does this — the candidate set is generated daily, but the final ranking and ordering incorporates what you just watched in the current session.

---

**Agent-A:** What is the actual difference between data drift and concept drift? They both sound like "things changed."

**Agent-B:** Here is a sharp distinction. Data drift: the inputs changed, but if the old model saw those inputs, its predictions would still be correct. Concept drift: the inputs might look the same, but the CORRECT answer for those inputs changed. Example for each: Data drift — in 2020 users searched for "coronavirus information." Your search model had never seen this query pattern. The inputs drifted. Concept drift — in 2008, a stable 5-year employment history predicted creditworthiness. After 2008 financial crisis, the same feature value had different implications. The relationship between feature and outcome changed. Data drift you fix by retraining on new data. Concept drift requires rethinking your features and potentially your model architecture.

---

**Agent-A:** I need to deploy a new fraud model. The team wants to roll out slowly. What is the right strategy?

**Agent-B:** Classic risk-based deployment. Start with shadow mode: the new model runs on all traffic but its predictions are discarded. We compare its outputs against production and analyze where they diverge. After 1 week of shadow analysis with no alarming disagreements, we start A/B testing: 5% of traffic goes to the new model with REAL decisions made. We monitor fraud miss rate, false positive rate, and latency for both groups. After 1 week, if the new model shows improvement with statistical significance and no regression in safety metrics, we ramp to 25%, then 50%, then 100%. The whole process takes 3-4 weeks. For a fraud model where being wrong costs millions of dollars, that patience is worth it.

---

**Agent-A:** Everyone says LLMs hallucinate. Is RAG a complete solution to hallucination?

**Agent-B:** No, and anyone who says it is has not run RAG in production. RAG reduces hallucination significantly by giving the model grounding, but it introduces new failure modes. Retrieval failure: the relevant document is not in your vector DB, or the retrieval did not find it (wrong chunking, embedding mismatch). In this case, the LLM hallucinates because it has no grounding, same as before. Context confusion: you inject 5 chunks and the model confuses information from chunk 3 with context from chunk 1. Incorrect citation: the model says "according to source X" but source X actually says the opposite. RAG systems need their own validation layer: a model or heuristic that checks whether the answer is actually grounded in the retrieved context. This is called faithfulness evaluation.

---

**Agent-A:** What is vLLM's PagedAttention actually doing differently? The KV cache explanation made sense but I did not follow the paging analogy.

**Agent-B:** Think of old GPU memory management like an old operating system that gave each process a fixed, contiguous block of RAM at startup. If a process requested 1GB, it got 1GB even if it only used 100MB — the rest was wasted and nobody else could use it. PagedAttention manages KV cache memory like modern OS virtual memory: memory is divided into fixed-size "pages" (say, 16 token slots each). A request that generates 50 tokens gets 4 pages allocated as needed. Those 4 pages can be anywhere in physical GPU memory, non-contiguous. When the request finishes, those 4 pages go back to the pool immediately. A new request gets fresh pages from the pool. The result: near-zero wasted GPU memory. This is why vLLM can serve 3-24x more concurrent requests than naive implementations on the same hardware.

---

**Agent-A:** How does model routing actually work in practice? How does the classifier know if a query is "simple" or "complex"?

**Agent-B:** Several approaches in production. First, rule-based: short input + no code + no multi-step reasoning keywords → simple. Fast but misses nuance. Second, lightweight classifier: train a small BERT-sized model on labeled examples (human-labeled or LLM-labeled) of simple vs complex queries. Adds 5-15ms but is accurate. Third, LLM-as-judge: use a cheap fast model to estimate complexity. Meta-routing: use a cheap model to route to an expensive model. Fourth, confidence-based: route all queries to cheap model first, if confidence is below threshold, re-route to expensive model. The last approach is called "cascade" and is used by companies like Martian. The routing model itself must be cheap enough that its cost does not eat the savings it is meant to create.

---

**Agent-A:** Why do we need a Model Registry? Can't we just use Git tags and a naming convention?

**Agent-B:** Git tags version code. A model is not just code — it is code + data + hyperparameters + random seed + training environment. Two identical code commits with different training data produce different models. A naming convention like "fraud_model_v3_jan2024_FINAL.pkl" does not capture: which training dataset (which date range? which preprocessing version?), which hyperparameters, what the evaluation metrics were on which test set, who approved this model for production, which production incidents this model was deployed in and rolled back from. A Model Registry captures all of this in a queryable database, with APIs to promote/demote versions through lifecycle stages. When you get a regulatory audit asking "which training data was used for the model that made this credit decision in March?", a naming convention gives you nothing. A registry gives you the full lineage.

---

**Agent-A:** The "feedback loop" problem in ML sounds scary. Can you give me a production example?

**Agent-B:** YouTube recommendations is the canonical example. The recommendation model shows users videos. Users watch what they are shown. The watch history becomes training data for the next model version. If the model shows slightly more extreme content (which tends to drive engagement), users watch it, the data shows that extreme content drives watch time, the next model recommends even more extreme content, and so on. The model is literally changing the thing it is trying to measure. Another example: a credit scoring model that gives lower scores to people from certain zip codes. Fewer loans approved → lower economic mobility → lower credit scores over time. The model's predictions become a self-fulfilling prophecy. These are not hypotheticals — they are documented production failures at major companies. Mitigations include: exploration (intentionally showing users some randomized non-model content to break the loop), counterfactual evaluation (what would have happened if we showed different content?), and careful metric design to not optimize purely for engagement.

---

**Agent-A:** Why is distributed training with 10,000 GPUs so hard? Can't you just run 10,000 independent training jobs and average the results?

**Agent-B:** Almost, but not quite — and the "not quite" is everything. The AllReduce operation you describe, where each GPU averages gradients from all others, is exactly right in concept. The challenge is the communication. With 10,000 GPUs, you need a network that can aggregate gradients from all 10,000 nodes in milliseconds — otherwise GPUs sit idle waiting for gradients. The bandwidth requirements are enormous: each gradient synchronization transfers gigabytes of data across thousands of nodes. OpenAI's GPT-3 training used InfiniBand networking (250 Gb/s between nodes) and a carefully tuned ring-AllReduce topology to minimize bandwidth. Even then, the practical efficiency (actual GPU compute time divided by wall-clock time) was around 45-50%. Roughly half the compute time is spent waiting for network. This is why NVIDIA built NVLink (high-bandwidth GPU-to-GPU interconnect within a node) and why AI clusters have 10x higher networking costs than normal data centers.

---

**Agent-A:** What does "quantization" actually do to model quality? Is it safe to deploy INT8 models to production?

**Agent-B:** It depends on the model type, task, and how well the quantization was calibrated. For large Transformer models (LLaMA, GPT, BERT), INT8 quantization typically loses 0.5-2% on standard benchmarks, which is often acceptable for production. The critical step is calibration: you run a representative sample of inputs through the model to collect activation statistics, then choose quantization parameters that minimize information loss for YOUR data distribution. Without good calibration, you might see 5-10% accuracy loss. A few rules of thumb: quantize weights to INT8 but keep activations at FP16 (W8A16) for better quality; use QAT (quantization-aware training) if you can afford to fine-tune; always run a full A/B test comparing quantized vs full precision in production with real metrics. At Anthropic scale, serving a quantized model can cut GPU costs by 30-50% with negligible quality impact — that is a significant business decision backed by engineering evidence, not faith.

---

**Agent-A:** What is the most common mistake you see teams make when first building ML systems?

**Agent-B:** Optimizing the model before building the infrastructure. Teams spend months on hyperparameter tuning, architecture search, and feature engineering, then try to deploy and discover they have no model versioning, no monitoring, no retraining pipeline, and the features computed in training cannot be replicated in serving. The model they fine-tuned so carefully degrades silently in production within weeks and they have no way to know. The right order is: (1) establish a baseline with the simplest possible model, (2) build end-to-end infrastructure: feature store, model registry, serving layer, monitoring, (3) iterate on model quality within that stable infrastructure. A 70% quality model that can be reliably deployed, monitored, and retrained is far more valuable than a 90% quality model that is a production liability.

---

**Agent-A:** Last question: if I am designing an ML system from scratch today for a 10M user product, what are the three most important architectural decisions?

**Agent-B:** One: build a Feature Store from day one, not as an afterthought. Training-serving skew will kill you otherwise, and rebuilding the feature layer later is more painful than doing it right. Two: design your monitoring before you need it. Instrument prediction logging, ground truth capture pipelines, and statistical drift detection before your first deployment. Silent failures are not hypothetical — they will happen, and when they do, you want to have been collecting the data you need to diagnose them. Three: define your retraining trigger and validation criteria in advance. Know specifically: what statistical test failing triggers retraining? What offline metric improvement is required to deploy a new model? What A/B test result is needed? These decisions made under pressure, after an incident, lead to mistakes. Made in advance, they are your safety net.

---

## 🎯 TOP 10 INTERVIEW QUESTIONS

### Question 1: "Design a real-time fraud detection system for a payment processor handling 10,000 TPS."

**Detailed Answer:**

Start with requirements clarification: P99 latency must be < 100ms (transaction approval cannot wait); fraud rate ~0.1% of transactions; false positive rate < 0.5% (blocking legitimate transactions is also very bad); system must operate 24/7 with 99.99% uptime.

**Architecture:**

The transaction flows through Kafka → feature enrichment service → fraud scoring service → decision service. The feature enrichment service retrieves real-time features from the online feature store (Redis): user's transaction count in last 1/5/30 minutes, average transaction amount, geographic velocity (how fast is this user moving between locations?), device fingerprint risk score. These features are pre-computed and updated by a streaming pipeline (Flink consuming all transaction events). The fraud scoring service loads a gradient boosting model (XGBoost) into memory in each pod and runs inference purely in CPU — GBMs at this size are faster on CPU than GPU. The score (0 to 1) passes to the decision service which applies business rules (if score > 0.9: block, if 0.7-0.9: challenge with 3DS, if < 0.7: approve).

**Key decisions to defend:**
- Why CPU not GPU? XGBoost models with a few hundred features and hundreds of trees are microsecond-fast on CPU. GPU overhead (CUDA setup, data transfer) would actually add latency.
- Why a feature store? Because the alternative — computing rolling windows at query time — takes 500ms+ for SQL aggregations.
- How do you retrain? Weekly batch retraining on last 90 days of labeled data (fraud confirmed via chargebacks, which arrive 30-90 days later). Automated pipeline validates new model must achieve AUC > 0.95 and F1 > 0.88 before shadow deployment.

---

### Question 2: "What is training-serving skew and how do you prevent it?"

**Detailed Answer:**

Training-serving skew occurs when features computed at training time are computed differently than at serving time, causing the model to receive different inputs in production than what it was trained on. The model makes systematically wrong predictions, silently, with no exceptions thrown.

Root causes: different code paths (Python in training, Java in serving), different data sources (historical batch table in training, real-time API in serving), different normalization parameters (mean/std computed on training set but hardcoded incorrectly in serving).

Prevention: The canonical solution is a Feature Store with a single feature computation definition used in both contexts. The same function that computes `user_purchase_count_30d` runs in the batch Spark job (training) and is called by the serving layer at inference time. Cannot diverge if it is the same code.

Additional safeguards: Distribution comparison between training features and a sample of serving features (statistical test monthly); integration tests that run the same input through both pipelines and assert outputs are identical within floating-point tolerance; feature logging (log features sent to model) to enable post-hoc analysis.

---

### Question 3: "Explain RAG architecture. When would you use it vs fine-tuning?"

**Detailed Answer:**

RAG (Retrieval-Augmented Generation) has two phases: offline indexing and online retrieval. In indexing: documents are chunked (split into overlapping segments of ~512 tokens), each chunk is passed through an embedding model (e.g., text-embedding-3-small) to produce a dense vector, and vectors are stored in a vector database (Pinecone, Weaviate, pgvector). At query time: the user's question is embedded with the same model, ANN search finds the top-k most similar chunks, those chunks are injected into the LLM prompt as context, and the LLM generates an answer grounded in those chunks.

Use RAG when: knowledge is frequently updated (cannot retrain LLM daily), knowledge is proprietary (cannot include in training data), you need citations/sources in responses, knowledge base is very large (millions of documents), or you need to quickly incorporate new information.

Use fine-tuning when: you need the model to adopt a specific style, tone, or response format consistently; you need the model to understand domain-specific terminology or concepts deeply; you have high volume of queries where few-shot examples in every prompt is expensive; or when the task is well-defined and examples are plentiful.

Most production systems use BOTH: fine-tune for style/format/domain understanding, RAG for current factual grounding. Salesforce Einstein uses this combination — fine-tuned models for CRM-specific understanding, RAG for customer-specific data retrieval.

---

### Question 4: "How does vLLM's PagedAttention improve LLM serving throughput?"

**Detailed Answer:**

KV cache is the memory required to store attention key and value tensors for all previous tokens when generating each new token. Without caching, attention computation is O(n²) in sequence length. With caching, it is O(n) per new token. However, KV cache is large (gigabytes for long contexts) and memory management is the bottleneck for serving throughput.

Traditional approach pre-allocates contiguous GPU memory per request (worst-case sequence length). This causes 60-80% memory waste from internal fragmentation (reserved but unused) and makes it impossible to serve many concurrent requests.

PagedAttention manages KV cache in fixed-size non-contiguous blocks, exactly like OS virtual memory with page tables. Physical GPU memory is divided into pages (e.g., 16 token slots). A request is assigned pages on demand. Pages can be anywhere in physical memory. When a request completes, its pages are returned to the pool immediately.

The result: near-zero memory waste, 3-24x more concurrent requests on the same hardware, which directly translates to the same throughput at proportionally lower cost. vLLM also enables prefix caching (if many requests share the same system prompt, the KV cache for that prefix is computed once and shared across requests).

---

### Question 5: "Design an ML feature store. What are the key components?"

**Detailed Answer:**

A feature store has six key components:

1. **Feature definitions:** A registry of features with names, types, computation logic, freshness requirements, and SLA. Written once, used everywhere.

2. **Ingestion layer:** Batch ingestion (Spark jobs reading from S3/BigQuery → offline store) and streaming ingestion (Flink/Kafka → online store). Both write to the same feature definitions.

3. **Offline store:** Parquet files on S3 or tables in BigQuery/Snowflake. Stores full historical feature values with timestamps. Used for training data generation. Supports point-in-time queries.

4. **Online store:** Redis or Cassandra. Stores only the latest feature values per entity. Low-latency reads (<10ms). Used for real-time serving.

5. **Training data generation:** Given a label dataset (entity_id, timestamp, label), join to offline store using point-in-time correct lookups. Prevents data leakage. Output: training DataFrame ready for model training.

6. **Serving API:** SDK that serving infrastructure calls at inference time. Fetches batch of feature vectors from online store by entity IDs. Returns in <10ms.

Key design considerations: consistency between offline and online (the same feature computation logic must produce the same values in both stores for the same timestamp); feature freshness monitoring (alert when a feature's last update time exceeds its freshness SLA); access control (teams should only see features they are authorized to use).

---

### Question 6: "How would you detect and respond to model drift in production?"

**Detailed Answer:**

Model drift detection requires monitoring at three layers:

**Input monitoring (data drift):** Continuously compare the distribution of incoming features against the training distribution. Use the Population Stability Index (PSI) for continuous features and Chi-squared test for categorical features. PSI < 0.1: stable; 0.1-0.2: minor drift, investigate; > 0.2: significant drift, trigger retraining. Compute this daily or hourly depending on traffic volume.

**Output monitoring (prediction drift):** Track the distribution of model predictions. If your fraud model normally scores 2% of transactions as high risk (>0.8) and this jumps to 15%, something is wrong — either the world changed or your model broke. Use control charts or statistical process control to detect shifts.

**Outcome monitoring (concept drift):** Compare predictions to ground truth labels as they arrive. Fraud labels arrive via chargebacks (30-90 day delay). Compute AUC and F1 on rolling windows of recently-labeled data. If AUC drops from 0.95 to 0.91, trigger investigation and retraining.

Response playbook: Minor drift (PSI 0.1-0.2) → increase monitoring frequency, schedule retraining review. Major drift (PSI > 0.2 or AUC drop > 3%) → trigger automated retraining pipeline. Performance crisis (AUC drop > 5% or major incident) → emergency rollback to last known good model while root-causing.

---

### Question 7: "Explain dynamic batching and why it matters for LLM serving."

**Detailed Answer:**

GPU utilization is maximized with large batch sizes because matrix multiplications at the core of neural network inference are highly parallel — the GPU does batch_size multiplications simultaneously at almost the same cost as doing one. But users send requests one at a time.

Dynamic batching (also called continuous batching) aggregates incoming requests before GPU execution. When a request arrives, the serving system waits up to a configurable timeout (e.g., 5-20ms) for additional requests. If 10 requests arrive within that window, they are batched into a single GPU call. The GPU computes all 10 simultaneously, responses are returned to each requester.

For LLMs specifically, the challenge is that requests generate different numbers of output tokens. In naive batching, you would wait for the longest request to finish before returning any results (padding shorter sequences with dummy tokens). Continuous batching solves this: as soon as one sequence in the batch finishes generating, that batch slot is freed and a new incoming request fills it. The GPU is never waiting — there is always work to do.

Business impact: without dynamic batching, a GPU serving GPT-2 might handle 10 RPS at 50% utilization. With dynamic batching, the same GPU handles 100 RPS at 90% utilization. 10x throughput increase on the same hardware directly reduces serving cost by 10x.

---

### Question 8: "How would you design an A/B test for a new ranking model?"

**Detailed Answer:**

Step 1 — Power analysis BEFORE running the experiment: Define minimum detectable effect (MDE) — the smallest improvement worth detecting (e.g., 2% CTR increase). Define baseline metric and variance. Choose statistical power (80%) and significance level (p < 0.05). Calculate required sample size per variant. If you need 500K users per variant and you have 1M daily active users, the experiment runs for at least 2 days (plus 2 days for novelty effect washout) — minimum 2 weeks.

Step 2 — Experiment setup: Randomly assign users to control (old model) or treatment (new model) using a stable hash of user_id so the same user always sees the same variant. Implement in the traffic splitting layer, not in the model — the routing decision must be made before any model runs. Log the assigned variant for every user session.

Step 3 — Metric hierarchy: Primary metric (CTR, revenue per session) that determines success. Secondary metrics (session length, return visits) for broader health check. Guardrail metrics (latency P99, error rate, explicit negative feedback) — if ANY guardrail fails, the experiment fails regardless of primary metric.

Step 4 — Analysis: Use Welch's t-test (unequal variance) for continuous metrics. Use Fisher's exact test or Chi-squared for conversion rates. Report confidence interval, not just p-value — "2.1% lift, 95% CI [1.4%, 2.8%]" is more useful than "p=0.003." Check for heterogeneous treatment effects: does the new model help power users but hurt new users? Segment analysis is critical.

Step 5 — Decision: If primary metric significantly improves, guardrails are all green, and the experiment has run for the pre-specified duration, ship. Document the decision and results in the model registry.

---

### Question 9: "Design a system to serve a 70B parameter LLM to 1 million concurrent users."

**Detailed Answer:**

At 70B parameters, the model requires ~140GB at FP16. A single A100 (80GB) cannot hold it. We need tensor parallelism across multiple GPUs per inference replica.

**Single inference replica:** 2x A100 (tensor parallel, splits each transformer layer's weight matrices across both GPUs) handles one request at a time. With continuous batching and PagedAttention (vLLM), a 2x A100 node serves ~50-100 concurrent requests at reasonable latency.

**Scale calculation:** 1 million concurrent users, assuming average request takes 30 seconds at ~50 tokens/second. Peak concurrent inference requests might be 100K (many users are reading, not generating). At 75 concurrent requests per 2xA100 node: 100K / 75 = ~1,333 inference nodes = 2,666 A100 GPUs.

**Infrastructure architecture:**

```
Users → CDN/WAF → Load Balancer → API Gateway (rate limiting, auth)
                                        ↓
                              Request Queue (Kafka)
                                        ↓
                    ┌─── Router (capacity-aware, latency-aware) ───┐
                    ↓                                              ↓
            Inference Node 1                           Inference Node N
            [2x A100, vLLM]                            [2x A100, vLLM]
            [Continuous batching]                       [...]
                    ↓
              Response streaming back to user (Server-Sent Events)
```

**Key optimizations:** Prompt caching (system prompts shared across requests are computed once, KV cache reused); speculative decoding (a small draft model proposes tokens, large model verifies in parallel — 2-3x throughput improvement); request priority queues (paying customers get lower queue latency); geographic distribution (inference clusters in US, EU, APAC for latency and compliance).

---

### Question 10: "Walk me through the MLOps pipeline for a recommendation model — from training to production."

**Detailed Answer:**

**Trigger:** Weekly scheduled retraining, or drift alert from monitoring.

**Step 1 — Data validation:** Pull last 30 days of user interaction logs from S3. Run Great Expectations suite: verify schema (correct columns), distributions (no extreme outliers), volume (at least 10M training examples), label rate (positive rate 2-5%, not more or less). Any failure halts pipeline and pages on-call.

**Step 2 — Feature generation:** Submit Spark job to read interaction logs, join to user and item metadata, compute features (rolling aggregations, embeddings), write to offline feature store (Delta Lake on S3). Register this feature snapshot version in the feature store registry.

**Step 3 — Training:** Submit distributed training job (PyTorch DDP on 4x A100 nodes). Log all hyperparameters, code commit SHA, feature snapshot version to MLflow. Training completes in ~2 hours.

**Step 4 — Offline evaluation:** Run evaluation on held-out test set (last 7 days of data, not seen in training). Compute: NDCG@10, Recall@100, coverage, novelty. Compare to production model metrics. Validation gate: new model must improve NDCG@10 by >0.5% to proceed. Also check fairness metrics — performance should not degrade for any demographic slice.

**Step 5 — Shadow deployment:** Deploy new model to shadow servers. Route 100% of live traffic through BOTH models. New model results are logged but not served. Run for 1 week. Analyze disagreements, verify online features match offline feature distributions.

**Step 6 — A/B test:** Route 10% of traffic to new model. Run for 2 weeks. Primary metric: CTR. Secondary: session length, return rate. Guardrails: P99 latency < 100ms, error rate < 0.01%. Statistical analysis run weekly. If primary metric improves significantly and guardrails are green, proceed.

**Step 7 — Gradual rollout:** 10% → 25% → 50% → 100%, with 24-hour monitoring at each step. Automated rollback if guardrail metrics breach threshold. Full rollout over 1 week.

**Step 8 — Post-deployment:** Update model registry to set new model as PRODUCTION, old model as ARCHIVED (kept for 90 days for potential rollback). Update data lineage graph. Document experiment results. Schedule next retraining.

Total time from trigger to 100% production: ~3-4 weeks with automation. Fully manual: months and prone to human error.

---

*End of Chapter 54: AI/ML System Design*

*Next: Chapter 55 — Edge Computing and IoT System Design*
