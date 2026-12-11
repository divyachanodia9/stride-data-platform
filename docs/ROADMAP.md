# Stride Athletics Data Platform: End-to-End Roadmap

This is the master plan. Every phase has four parts:
**Learn** (concepts) → **Build** (code) → **Document** (design docs) → **Ship** (Git branch + pull request).

Tick boxes as you go. Each phase ends with a merged pull request and a version tag, so your GitHub history shows steady, professional progress.

---

## Phase 0: Setup ✅
- [x] Repo created, SSH remote, personal Git identity
- [x] Folder structure, README, CLAUDE.md
- [x] First incident logged (`docs/INCIDENTS.md`)

---

## Phase 1: Requirements and capacity (1 day)
**Learn:** functional vs non-functional requirements, SLAs, back-of-envelope sizing.
- [ ] Fill in sections 1–3 of `docs/SYSTEM_DESIGN.md` (context, requirements, capacity)
- [ ] Write down numbers: rows/day, GB/day, peak multiplier, freshness targets
- **Ship:** branch `docs/requirements` → PR → tag `v0.1`

**Interview payoff:** "How would you size this system?"

---

## Phase 2: Data model (2 days)
**Learn:** entity, PK/FK, grain, normalization, star schema, SCD Type 2, surrogate keys.
- [ ] Fill in `docs/DATA_MODEL.md`: source (OLTP) tables
- [ ] Fill in `docs/DATA_MODEL.md`: analytics (star schema) tables
- [ ] Draw the ER diagram (Mermaid inside the doc; GitHub renders it)
- **Ship:** branch `docs/data-model` → PR → tag `v0.2`

**Interview payoff:** "Design the data model for an e-commerce company."

---

## Phase 3: Data generator with built-in edge cases (3 days)
**Learn:** synthetic data, seeds (reproducibility), configuration files.
- [ ] `generator/` writes customers, products, orders, items, payments, returns into Postgres
- [ ] Regional messiness (column names, date formats, currencies, product codes)
- [ ] Edge cases ON PURPOSE: duplicates, late rows, nulls, schema change, fraud patterns
      (see `docs/RELIABILITY_PLAYBOOK.md` → Edge case catalog)
- [ ] Unit tests with `pytest`
- **Ship:** branch `feat/generator` → PR → tag `v0.3`

---

## Phase 4: Local platform + batch ingestion (4 days)
**Learn:** Docker Compose, object storage, Iceberg, catalog, Spark, bronze/silver.
- [ ] `infra/docker-compose.yml`: Postgres, MinIO, Iceberg REST catalog, Spark, Trino
- [ ] Spark job: Postgres → **bronze** (raw, append-only, with load metadata)
- [ ] Spark job: bronze → **silver** (dedupe, standardize, UTC, currency codes)
- [ ] **Incremental** loads using `updated_at` watermark; **idempotent** MERGE
- **Ship:** branch `feat/batch-ingestion` → PR → tag `v0.4`

---

## Phase 5: Transformations with dbt (5 days)
**Learn:** ELT, dbt models, tests, incremental models, snapshots (SCD2).
- [ ] Gold star schema: `fct_order_lines`, `dim_customer`, `dim_product`, `dim_date` (fiscal)
- [ ] Project 1: customer behavior (sessions, funnel, RFM, cohorts)
- [ ] Project 2: billing (invoices, credit notes, reconciliation)
- [ ] Project 3: profit (margins, constant currency, budget vs actual)
- [ ] dbt tests on every model; docs generated
- **Ship:** one branch + PR per project → tags `v0.5`, `v0.6`, `v0.7`

---

## Phase 6: Orchestration, retries and backfills (3 days)
**Learn:** DAGs, retries, SLAs, sensors, catchup, backfill, alerting.
- [ ] Airflow DAG: ingest → silver → dbt build → dbt test → reconciliation
- [ ] Retries with backoff, failure alerts, data-freshness SLA
- [ ] Backfill a date range safely (runbook in `RELIABILITY_PLAYBOOK.md`)
- **Ship:** branch `feat/orchestration` → PR → tag `v0.8`

---

## Phase 7: Streaming fraud detection (6 days)
**Learn:** Kafka topics/partitions/offsets, consumer groups, event time, watermarks, state, exactly-once.
- [ ] Event producer → Redpanda topics (`logins`, `checkouts`, `payments`)
- [ ] Spark Structured Streaming: velocity features + rules engine (YAML)
- [ ] Decisions → Kafka topic + Iceberg table; dead-letter topic for bad events
- [ ] Precision/recall vs chargebacks
- **Ship:** branch `feat/fraud-streaming` → PR → tag `v0.9`

---

## Phase 8: Data quality and observability (2 days)
**Learn:** freshness, volume, schema, distribution checks; lineage; run metadata.
- [ ] Checks: freshness, row counts vs source, reconciliation totals, null rates
- [ ] A `pipeline_runs` audit table (who/what/when/rows/status)
- [ ] Simple data-health dashboard
- **Ship:** branch `feat/data-quality` → PR → tag `v0.10`

---

## Phase 9: Serving (4 days)
- [ ] Metabase dashboards: profit, customer behavior, fraud
- [ ] Project 4: ML feature tables (point-in-time correct)
- [ ] Project 6: recommendations (popular baseline → co-purchase → ALS) + evaluation
- **Ship:** one PR each → tag `v0.11`

---

## Phase 10: Hardening (failure drills + scale tests) (3 days)
**Learn:** this is what makes it senior-level.
- [ ] Run every failure drill in `RELIABILITY_PLAYBOOK.md` and log results in `INCIDENTS.md`
- [ ] Scale test: generate 10× data, record runtimes in `RESULTS.md`, fix the slowest step
- [ ] Cost notes: what would this cost in the cloud? What would you cut?
- **Ship:** branch `chore/hardening` → PR → tag `v0.12`

---

## Phase 11: Portfolio polish (2 days)
- [ ] README: problem → architecture diagram → how to run → results → decisions
- [ ] CI green on main (GitHub Actions)
- [ ] Port gold models to Databricks Free Edition and/or Snowflake trial; compare
- [ ] 3-minute demo video or GIF
- [ ] Release `v1.0` on GitHub
- [ ] Write your interview stories from `DECISIONS.md` and `INCIDENTS.md`

---

## If January arrives early
Minimum showable version: Phases 1–6 + Phase 7 basic + README.
Talk about later phases as "next steps": interviewers respect a clear roadmap.
