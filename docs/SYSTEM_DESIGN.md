# System Design: Stride Athletics Data Platform

> **How to use this document:** each section has *guiding questions* (delete them when done),
> a short *example* to show the level of detail, and an *interview note*.
> Write in simple sentences. If you can't explain a choice in one or two lines, you don't fully understand it yet.

**Author:** Divya Chanodia · **Status:** Draft · **Last updated:** YYYY-MM-DD

---

## 1. Context

**Guiding questions:** What does the company do? Who uses the data? What pain exists today?

**Example:**
Stride Athletics is a fictional global sportswear brand selling online (web, app) and in
physical stores across four regions: North America (NA), Europe/Middle East/Africa (EMEA),
Greater China (GC), and Asia Pacific/Latin America (APLA). Each region runs its own order
system with different formats. Finance, planning, marketing, and risk teams need one trusted,
timely view of sales, customers, profit, and fraud.

---

## 2. Requirements

### 2.1 Functional requirements (what the system must do)
| # | Requirement | Users |
|---|---|---|
| F1 | Consolidate orders, customers, products from 4 regions into one model | Finance, Planning |
| F2 | Generate invoices and credit notes; never double-bill | Finance |
| F3 | Profit by product / region / channel, in actual and constant currency | Finance, Leadership |
| F4 | Customer behavior: sessions, funnel, RFM, cohorts | Marketing |
| F5 | Score checkouts for fraud in near real time | Risk |
| F6 | Product recommendations refreshed daily | Product |
| F7 | ML-ready feature tables | Data Science |

### 2.2 Non-functional requirements (how well it must do it)
**These numbers are what make a design "senior."** Pick realistic values and defend them.

| Quality | Target (example; adjust) | Why |
|---|---|---|
| **Freshness** (batch) | Gold tables ready by 06:00 local time daily | Finance reviews numbers each morning |
| **Latency** (fraud) | Decision in < 2 s from checkout event (p99) | Checkout must not feel slow |
| **Correctness** | Invoices reconcile to payments 100%; revenue matches source within 0.01% | Money must be exact |
| **Availability** | Fraud scoring 99.9%; batch may retry for 2 h | Fraud is customer-facing; batch is not |
| **Durability** | No event lost once accepted by Kafka | Lost payment events = lost money |
| **Reprocessing** | Any day in the last 2 years can be rebuilt (backfill) | Bugs and restatements happen |
| **Scalability** | Handle 10× normal volume on launch days | Sneaker drops create spikes |
| **Security** | Customer personal data masked outside finance/risk | Privacy laws (GDPR etc.) |
| **Cost** | Explain the main cost drivers and how to reduce them | Seniors own cost |

**Interview note:** always ask about non-functional requirements before drawing boxes.
"How fresh? How accurate? How big? What happens if it's down?"

---

## 3. Capacity estimation (back-of-envelope)

**Guiding questions:** How many rows/events per day? How many bytes? What is the peak?

**Example (fill in your own assumptions):**
| Item | Assumption | Per day | Size/day |
|---|---|---|---|
| Customers | 2 M total, 2 K new/day | 2 K | tiny |
| Orders | 50 K/day | 50 K | ~25 MB |
| Order items | 2.5 per order | 125 K | ~40 MB |
| Payments | ~1.1 per order (retries) | 55 K | ~20 MB |
| Clickstream events | 100 per session, 50 K sessions | 5 M | ~5 GB (1 KB each) |
| **Peak (launch day)** | 10–20× clickstream for 1 hour | | |

**Takeaways to write:** clickstream is ~99% of volume, so it drives storage, partitioning,
and streaming design. Orders are small but must be **exact**.

**Interview note:** round numbers aggressively. The goal is the order of magnitude, not precision.

---

## 4. High-level architecture

```mermaid
flowchart LR
  subgraph Sources
    PG[(Regional order DBs<br/>Postgres)]
    APP[Web/App events]
    REF[Reference files<br/>FX, tax, budget]
  end
  subgraph Ingestion
    CDC[Batch incremental / CDC]
    K[[Kafka topics]]
  end
  subgraph Lakehouse[Lakehouse: Iceberg on object storage]
    B[Bronze: raw]
    S[Silver: clean, conformed]
    G[Gold: star schema, marts]
  end
  subgraph Processing
    SP[Spark batch]
    SS[Spark Structured Streaming]
    DBT[dbt models + tests]
  end
  subgraph Serving
    TR[Trino SQL]
    MB[Metabase dashboards]
    FR[Fraud decisions]
    RC[Recommendation tables]
    FS[Feature tables]
  end
  AF{{Airflow orchestration}}

  PG --> CDC --> B
  REF --> B
  APP --> K --> SS
  K --> B
  B --> SP --> S --> DBT --> G
  SS --> FR
  G --> TR --> MB
  G --> RC
  G --> FS
  AF -.schedules.-> SP
  AF -.schedules.-> DBT
```

**Write 1–2 lines for each box:** what it does and why it exists.

---

## 5. Component choices and trade-offs

For each choice: **what we chose, the alternatives, why, and when we'd change our mind.**

| Decision | Chosen | Alternatives | Why | Would change if… |
|---|---|---|---|---|
| Storage format | Apache Iceberg | Delta Lake, plain Parquet, warehouse-only | Open, many engines, ACID, time travel | Company is all-in on Databricks → Delta |
| Batch engine | Spark | dbt-only SQL, Pandas | Scales out; standard | Data fits one machine → DuckDB/SQL |
| Transform layer | dbt | Spark code, stored procedures | Tested, versioned SQL | Logic too complex for SQL |
| Orchestrator | Airflow | Dagster, Prefect, cron | Industry standard | Asset-centric team → Dagster |
| Event bus | Kafka (Redpanda locally) | Pub/Sub, Kinesis | Replay, partitions, ecosystem | Fully on GCP → Pub/Sub |
| Stream engine | Spark Structured Streaming | Flink | One engine for batch + stream | Need sub-second, complex state → Flink |
| Query engine | Trino | Spark SQL, warehouse | Fast interactive SQL on Iceberg | Using Snowflake/BigQuery |

Copy the detailed reasoning for each into `docs/DECISIONS.md` as you make them.

---

## 6. Data flow (one example end-to-end)

**Guiding question:** follow ONE order from creation to the profit dashboard. What happens at each step?

**Example:**
1. Customer buys 2 items in EMEA app → row in EMEA `orders` + 2 rows in `order_items`.
2. Nightly incremental job reads rows with `updated_at` > last watermark → appends to bronze.
3. Silver job renames `cust_no` → `customer_id`, converts `DD/MM/YYYY` → date, timestamp → UTC, dedupes on `order_id` keeping latest `updated_at`.
4. dbt builds `fct_order_lines`, joins FX rate for order date, computes margin.
5. Invoice model creates `INV-EMEA-…` once (idempotent).
6. Reconciliation test: silver revenue == gold revenue for the day.
7. Dashboard shows the order in yesterday's EMEA revenue.

---

## 7. Storage layout and partitioning

**Guiding questions:** How are tables partitioned? Why that column? How big are files?

**Example:**
- `silver.orders`: partitioned by `days(order_ts)`. Most queries filter by date.
- `bronze.clickstream`: partitioned by `hours(event_ts)`. High volume, queried by time window.
- Avoid partitioning by `customer_id` (millions of tiny partitions = "small files problem").
- Nightly compaction job merges small files to ~128–512 MB.

**Interview note:** explain the *small files problem* and *partition pruning* in one sentence each.

---

## 8. Reliability and fault tolerance

See `docs/RELIABILITY_PLAYBOOK.md` for the full edge-case catalog and failure drills. Summarize here:
- **Idempotency:** every job can be re-run for the same date with the same result (MERGE on keys, overwrite partitions).
- **Retries:** Airflow retries 3× with exponential backoff; alerts after the final failure.
- **Checkpoints:** streaming jobs checkpoint offsets + state; restart resumes where they stopped.
- **Dead-letter queue:** malformed events go to a separate topic/table instead of crashing the job.
- **Atomic commits:** Iceberg commits are all-or-nothing, so readers never see half-written data.
- **Reconciliation:** totals compared with sources every run; mismatch = failed run.

---

## 9. Scalability

**Guiding question:** what breaks first at 10× and 100×, and what do we do?

| Load | First bottleneck | Fix |
|---|---|---|
| 10× clickstream | Kafka partitions / stream consumers | More partitions + consumers (scale horizontally) |
| 10× orders | Full-table scans in silver | Incremental processing, partition pruning |
| Skewed keys (one huge customer/SKU on launch day) | One slow Spark task | Salting, adaptive query execution (AQE) |
| Many small files | Slow queries | Compaction, right partition granularity |
| Many dashboard users | Query engine | Pre-aggregated gold tables, caching |

---

## 10. Backfills and reprocessing

**Guiding questions:** a bug in the margin logic is found today and has been wrong for 3 months. What do you do?

**Summary (details in playbook):** fix code → test on one day → backfill in date chunks →
write to a staging table → validate counts and totals → swap → notify users → log incident.

---

## 11. Data quality and observability
- Checks: freshness, volume (row counts ± X%), schema, nulls, uniqueness, referential integrity, reconciliation.
- Metadata: `pipeline_runs` table with run id, dataset, rows in/out, start/end, status.
- Alerts: failed checks block downstream models (fail loudly, not silently).

---

## 12. Security and privacy
- Personal data (email, phone, address) masked or hashed in silver; raw only in restricted bronze.
- Right-to-be-forgotten: delete by `customer_id` across tables (Iceberg supports row deletes).
- Secrets in `.env` (never committed); `.env.example` committed with fake values.

---

## 13. Cost
- Biggest drivers: clickstream storage, always-on streaming compute, frequent full rebuilds.
- Levers: incremental models, data retention (e.g., raw clickstream 90 days), compaction, auto-suspend compute.

---

## 14. Risks, open questions, future work
- What if a region switches systems mid-year?
- When should fraud move from Spark to Flink?
- Should regions publish data contracts (data mesh style)?
