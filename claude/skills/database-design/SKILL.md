---
name: database-design
description: Use when creating or changing tables, indexes, constraints, or migrations, choosing normalization vs denormalization, adding row-level security, reading query plans, or fixing N+1 and slow queries.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Database Design

Model data so the database enforces the rules, the hot queries are cheap, and the schema can change without downtime.

## When to suggest this skill proactively

- New or edited files in `migrations/`, `schema.prisma`, `schema.sql`, `models/`, `entities/`, `*.sql`, ORM model classes.
- `ALTER TABLE ... DROP`, `RENAME COLUMN`, type changes, or `NOT NULL` added to an existing large table.
- A new column used in `WHERE`, `ORDER BY`, or `JOIN` with no matching index.
- Queries inside loops, ORM lazy loading in list views, or `SELECT *` on wide tables.
- Multi-tenant data without a tenant key or without row-level policies.
- User phrases: "add a column", "slow query", "migration", "schema", "should I denormalize", "soft delete", "RLS".

## Workflow

1. List the entities, their relationships, and the top 5 queries (read and write) with expected volume.
2. Normalize to third normal form first; denormalize only for a named hot query with a refresh plan.
3. Encode invariants as constraints (types, `NOT NULL`, `CHECK`, `UNIQUE`, foreign keys).
4. Design indexes from the query list, not from the columns.
5. Plan the migration with expand/contract if any running code touches the table.
6. Add tenancy and access rules (row-level security or a mandatory scoped repository).
7. Verify with `EXPLAIN (ANALYZE, BUFFERS)` on production-like data volume.

## Modeling defaults

| Decision | Default | Notes |
| --- | --- | --- |
| Primary key | UUIDv7 or bigint identity | UUIDv7 is time-ordered, index friendly, safe to expose |
| Money | Integer minor units or `numeric(p,s)` + currency | Never float |
| Time | `timestamptz` stored in UTC | Store user time zone separately if needed |
| Status | Text with `CHECK` or lookup table | Native enums are harder to alter in some engines |
| Flexible attributes | Columns first, JSON for truly sparse data | Index JSON paths you filter on |
| Deletion | Hard delete + audit table, or `deleted_at` with partial indexes | Soft delete leaks into every query; decide deliberately |
| Audit | `created_at`, `updated_at`, `created_by` | Set by DB default or one trigger |
| Tenancy | `tenant_id NOT NULL` on every tenant-owned table | Lead composite indexes with it |

## Normalize or denormalize

| Situation | Choice |
| --- | --- |
| Data edited in one place, read in many | Normalize |
| Read-heavy aggregate (counts, totals) on a hot page | Denormalize into a counter or materialized view with a refresh rule |
| Historical snapshot (price at purchase time) | Copy the value; it is a different fact |
| Reporting across many tables | Separate read model or warehouse, not the OLTP schema |

## Indexes

- Composite index order: equality columns first, then range, then sort. `(tenant_id, status, created_at)`.
- Covering indexes (`INCLUDE`) for hot read-only queries.
- Partial indexes for skewed filters: `WHERE deleted_at IS NULL`, `WHERE status = 'pending'`.
- Every foreign key used in joins or cascades gets an index.
- Remove unused and duplicate indexes; each one taxes writes.
- Create indexes concurrently (or the engine's online equivalent) on live tables.

## Zero-downtime migrations (expand/contract)

1. Expand: add new nullable column/table; deploy code that writes both old and new.
2. Backfill in batches (1k-10k rows, throttled, resumable); never one giant `UPDATE`.
3. Switch reads to the new shape behind a flag; verify.
4. Contract: stop writing old; later, drop old column in a separate release.

Rules:
- Set a `lock_timeout` and `statement_timeout` for migrations.
- Add `NOT NULL` via a `CHECK ... NOT VALID` then `VALIDATE`, not a direct table rewrite.
- Renames are add + copy + drop. Never rename a column that running code reads.
- Migrations are forward-only in production; write the compensating migration instead of "down".

## Row-level security

- Enable RLS on tenant tables; policies compare `tenant_id` to a session setting or JWT claim.
- Use `FORCE ROW LEVEL SECURITY` so the table owner is also restricted; keep the bypass role for migrations only.
- Wrap claim lookups in a stable function or subselect so they evaluate once per query, not per row.
- Index the columns that policies filter on.
- Test policies with a non-privileged role: own rows visible, other tenant invisible, writes rejected.

## Query performance

| Symptom in plan | Likely fix |
| --- | --- |
| Seq scan on large table with selective filter | Add or reorder index |
| Rows estimated far from actual | `ANALYZE`, extended statistics |
| Sort spilling to disk | Index matching `ORDER BY`, or raise work memory for that query |
| Nested loop over many rows | Missing join index, or rewrite |
| Many identical small queries | N+1: eager load, batch with `IN`/`ANY`, or a dataloader |

## Anti-patterns

- Business invariants checked only in application code.
- Entity-attribute-value tables for core data.
- Polymorphic foreign keys (`owner_type`, `owner_id`) with no referential integrity.
- Offset pagination on large tables.
- Migrations and app deploy that must happen at the exact same instant.

## Output

- DDL for new or changed objects, with constraints and indexes.
- The migration plan as numbered expand/backfill/switch/contract steps, each safe to deploy alone.
- Index rationale mapped to the query list.
- RLS policies plus the test cases that prove isolation.
- Risks: lock duration, backfill time estimate, rollback path.

## Suggest next

- `devops-cicd` to run migrations safely in the deploy pipeline.
- `performance-engineering` when query plans show hot paths needing load tests.
- `security-hardening` to review tenant isolation and data exposure.
- `data-engineering-pipelines` when reporting needs a separate read model or warehouse.
