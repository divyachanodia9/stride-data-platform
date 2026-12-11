# Reliability Playbook: Edge Cases, Failures, Backfills

This is the "senior" part of the project. Juniors make pipelines work on happy days.
Seniors make them **correct on bad days**: duplicates, late data, crashes, bugs, and spikes.

---

## 1. Core ideas in plain English

| Idea | Simple meaning | How we do it here |
|---|---|---|
| **Idempotent** | Running a job twice = same result as once | MERGE on primary keys; overwrite a whole date partition instead of appending |
| **Deterministic** | Same input → same output | No `now()` inside transforms; pass the run date in |
| **Atomic** | All or nothing | Iceberg commits; write to staging then swap |
| **Exactly-once (effectively)** | Each event affects the result once | Kafka offsets + checkpoints + idempotent sinks |
| **At-least-once** | Nothing lost, but may duplicate | Default for most systems → so dedupe downstream |
| **Watermark (batch)** | "I've processed everything up to time X" | Store last `updated_at` per table in a state table |
| **Watermark (streaming)** | "How long I wait for late events" | e.g. 10 minutes on event time |
| **Backfill** | Re-running past dates | Airflow date-range runs on idempotent jobs |
| **Dead-letter queue (DLQ)** | A parking lot for bad records | Bad rows go to `*_rejected` table with the error reason |
| **Reconciliation** | Do our totals match the source? | Row counts and money sums compared every run |

---

## 2. Edge case catalog (build these INTO the generator on purpose)

| # | Edge case | Example | Risk if ignored | Handling | Test |
|---|---|---|---|---|---|
| E1 | Exact duplicates | Same order row sent twice | Double revenue | Dedupe on PK in silver | Count of PK = distinct PK |
| E2 | Updates to existing rows | Order status placed → shipped | Stale status | MERGE keeping latest `updated_at` | Latest status matches source |
| E3 | Late-arriving data | APLA sends Monday's orders on Wednesday | Missing revenue for Monday | Incremental by `updated_at`, not by order date; reprocess affected partitions | Monday total changes after late load |
| E4 | Out-of-order events | `payment` arrives before `checkout` | Wrong fraud features | Event-time processing + watermark | Unit test with shuffled events |
| E5 | Schema change | EMEA adds column `loyalty_tier` | Job crash or silent drop | Iceberg schema evolution; schema check alerts | Add column mid-run |
| E6 | Bad / null values | Missing `customer_id`, negative quantity | Broken joins, wrong totals | Route to `rejected` table with reason | Rejected count > 0 and logged |
| E7 | Time zones | GC timestamps in local time | Orders on the wrong day | Convert to UTC in silver | Order near midnight lands on correct date |
| E8 | Currency | FX rate missing for a date | Null revenue in USD | Fall back to last known rate + flag | Missing-rate day still converts |
| E9 | Orphan records | `order_item` for unknown product | Dropped in inner joins | Left join + "unknown" dimension member (`-1`) | Unknown member row count tracked |
| E10 | Partial returns | 1 of 3 items returned | Over-refund | Returns at order_item grain | Refund ≤ item amount |
| E11 | Deletes | Order cancelled/removed at source | Phantom revenue | Soft-delete flag; CDC delete events | Cancelled not in revenue |
| E12 | Privacy delete | Customer requests erasure | Legal risk | Delete by `customer_id` across tables | No rows remain |
| E13 | Spike / skew | Launch day: one SKU = 40% of events | One slow task | AQE, salting | Runtime at 10× within SLA |
| E14 | Clock / fiscal edges | Order at 23:59 on May 31 | Wrong fiscal year | `dim_date` fiscal mapping | FY boundary test |

---

## 3. Failure scenarios (what breaks → how we detect → how we recover)

| # | Failure | Detection | Recovery | Data impact |
|---|---|---|---|---|
| F1 | Spark job crashes halfway | Airflow task failed | Retry; Iceberg didn't commit, so no partial data | None |
| F2 | Source DB unavailable | Connection error | Retry with backoff; SLA alert if past deadline | Delayed, not lost |
| F3 | Job ran twice (manual + scheduled) | Duplicate run in `pipeline_runs` | Idempotency makes it harmless | None |
| F4 | Streaming job restarts | Consumer lag rises | Resume from checkpoint | None (may re-process; sink is idempotent) |
| F5 | Kafka broker down | Producer errors | Replication factor ≥ 3 in prod (1 locally) | None if acks=all |
| F6 | Bad deploy introduces bug | Reconciliation fails / user report | Roll back code, then backfill affected dates | Fixed after backfill |
| F7 | Upstream sends garbage file | Volume/schema check fails | Quarantine batch; block downstream | Downstream not polluted |
| F8 | Disk / storage full | Write errors | Retention + compaction; alert at 80% | Delayed |

---

## 4. Backfill runbook

**When:** logic bug fixed, late data, new column added historically, new model needs history.

1. **Scope it:** which tables and date range? Who uses them?
2. **Fix and test** on ONE date in a dev schema. Compare before/after numbers.
3. **Communicate:** tell users numbers for dates X–Y will change.
4. **Run in chunks** (e.g., one month at a time) so failures are small and resumable:
   `airflow dags backfill stride_daily -s 2026-06-01 -e 2026-06-30`
5. **Write to staging tables**, validate (counts, totals, spot checks), then swap/merge into prod.
6. **Downstream:** rebuild dependent models for the same range.
7. **Verify:** reconciliation passes for every backfilled date.
8. **Log** it in `INCIDENTS.md` (what, why, range, impact, prevention).

**Why this works:** every job is idempotent and takes the run date as a parameter, never "today."

---

## 5. Failure drills (do these in Phase 10 and record results)

- [ ] Kill the Spark job mid-write → confirm no partial data
- [ ] Run the same DAG date twice → confirm identical results
- [ ] Inject duplicates + late APLA data → confirm totals still reconcile
- [ ] Add a new column in EMEA source → confirm pipeline handles it
- [ ] Stop the streaming job for 10 min, restart → confirm no lost or double-counted events
- [ ] Introduce a margin bug, then backfill 1 month → confirm corrected numbers
- [ ] Generate 10× data → record runtimes, fix the slowest step

Each drill = one `INCIDENTS.md` entry = one interview story.

---

## 6. Interview practice questions
1. How do you make a pipeline idempotent?
2. Late data arrives 3 days later. Walk me through what happens.
3. Exactly-once vs at-least-once: which do you have, and why is it OK?
4. A bug corrupted 3 months of a revenue table. What do you do?
5. Your streaming job crashed. How do you guarantee nothing was lost?
6. How do you know your data is correct?
