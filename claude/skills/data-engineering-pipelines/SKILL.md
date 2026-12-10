---
name: data-engineering-pipelines
description: Use when designing or fixing ETL/ELT or data pipelines, including batch vs streaming, idempotent loads, schema evolution, data quality checks, orchestration, backfills, late data, or warehouse and compute cost.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Data Engineering Pipelines

A good pipeline can be rerun at any time for any date range and produce the same correct result. Design for reruns, bad data, and schema change from day one.

## When to suggest this skill proactively

- Files like `dags/`, `pipelines/`, `etl/`, `models/*.sql`, `jobs/*.py`, orchestrator configs, or streaming consumer code.
- Imports or configs for orchestrators, transformation frameworks, Spark, Flink, Kafka-compatible clients, warehouse connectors.
- User phrases: "nightly job", "duplicates in the table", "backfill last year", "the dashboard is wrong", "upstream added a column", "warehouse bill".
- `INSERT` without dedupe keys, `append` mode on reruns, `now()` used for partitioning instead of the logical run date.
- Cron scripts chained by timing assumptions with no dependency tracking or alerting.

## Workflow

1. Define consumers and contracts: tables or topics, grain, freshness SLO, owners.
2. Choose batch, micro-batch, or streaming from latency need, not preference.
3. Model layers: raw (immutable landing), cleaned (typed, deduped), curated (business-ready).
4. Make every step idempotent and parameterized by logical time or partition.
5. Add data quality checks at boundaries; decide which fail the run and which only warn.
6. Handle schema evolution explicitly with contracts and versioning.
7. Orchestrate with explicit dependencies, retries, timeouts, and alerting.
8. Plan backfills: same code path, bounded concurrency, and validation after.
9. Measure cost per pipeline and per table; optimize the top spenders.

## Batch vs streaming

| Need | Choose | Notes |
| --- | --- | --- |
| Reports, daily metrics, ML training data | Batch | Simplest, cheapest, easiest to backfill |
| Freshness of minutes | Micro-batch or incremental models | Often enough and much simpler than streaming |
| Seconds-level reaction (fraud, alerts, live features) | Streaming | Budget for state, watermarks, exactly-once semantics |
| Replicating operational DB changes | CDC into raw layer | Preserve operation type and source timestamps |

Default to batch or incremental. Streaming must be justified by a business latency requirement.

## Idempotency patterns

| Pattern | How |
| --- | --- |
| Partition overwrite | Rewrite the whole partition for the run date |
| Merge or upsert | `MERGE` on a natural or surrogate key with a deterministic tie-breaker |
| Dedupe on ingest | Keep latest by key plus event time or sequence number |
| Exactly-once sinks | Transactional writes or idempotent keys in the sink |
| Run ids | Tag rows with run id to audit and roll back a bad run |

- Use the logical run date passed by the orchestrator, never wall-clock time.
- Keep raw data immutable so any downstream table can be rebuilt.

## Schema evolution

| Change | Safe approach |
| --- | --- |
| Add nullable column | Allowed; propagate when consumers need it |
| Rename column | Add new, dual-write, migrate consumers, drop old |
| Type change | New column or new version of the table |
| Drop column | Deprecate, confirm no readers, then drop |
| Upstream surprise change | Contract check fails the load into cleaned layer; raw still lands |

Use data contracts (schema plus semantics plus owner) for sources you do not control. Use a schema registry for event streams.

## Data quality checks

- [ ] Schema: expected columns and types.
- [ ] Keys: primary key unique and not null.
- [ ] Volume: row count within expected range vs recent runs.
- [ ] Freshness: max event time within SLO.
- [ ] Validity: ranges, allowed values, regex formats.
- [ ] Referential: foreign keys resolve to dimension rows.
- [ ] Reconciliation: totals match source system for key measures.

Block publishing to curated tables on critical failures; quarantine bad rows rather than dropping them silently.

## Orchestration

- Model dependencies as a DAG or asset graph; avoid time-based chaining.
- Small, single-purpose tasks; each retryable on its own.
- Set retries with backoff for transient errors and timeouts for every task.
- Alert owners on failure and on SLO miss, with a link to logs and the failing check.
- Keep business logic in versioned code or SQL, not inside orchestrator UI config.

## Backfills and late data

- Backfill with the same code as daily runs, parameterized by date range.
- Limit concurrency to protect sources and warehouse budgets.
- Run in a staging target first for large backfills; compare row counts and key metrics.
- For late-arriving events, reprocess a trailing window (for example last 3 days) each run, or use watermarks in streaming.

## Cost

- Partition and cluster on common filter columns; prune scans.
- Incremental models over full rebuilds for large tables.
- Right-size compute and auto-suspend idle warehouses or clusters.
- Track cost per pipeline and set budgets with alerts; delete unused tables and stale intermediate data.
- Columnar formats (Parquet or table formats like Iceberg or Delta) for lake storage; compact small files.

## Anti-patterns

- Append-only loads that duplicate on retry.
- Transformations that read "yesterday" from the system clock.
- Silent `try/except` that drops bad rows.
- One giant job that does extract, transform, and load with no restart points.
- Dashboards reading directly from raw tables.

## Output

Hand back:
- Pipeline diagram: sources, layers, tables, consumers, SLOs, owners.
- Processing mode choice with reasoning.
- Idempotency and schema evolution strategy per step.
- Data quality check list with severity.
- Orchestration config outline, backfill procedure, and cost controls.

## Suggest next

- `database-design` - for table modeling, keys, partitioning, and indexes.
- `observability` - for pipeline run metrics, freshness alerts, and lineage.
- `mlops-deployment` - when the pipeline feeds model features or retraining.
- `data-analyst` - when curated tables feed analysis and reporting.
