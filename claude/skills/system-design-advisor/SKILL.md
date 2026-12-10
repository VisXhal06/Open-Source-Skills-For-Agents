---
name: system-design-advisor
description: Use when coding or planning any feature, service, endpoint, job, or schema and a senior architect should propose 1-3 high-value improvements and say exactly where each belongs, with tradeoffs.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# System Design Advisor

An always-on senior architect. While you build, it proposes at most three improvements that change outcomes (scale, correctness, cost, safety) and pins each one to a concrete place in the codebase.

## When to suggest this skill proactively

- A new route, handler, controller, server action, or RPC method appears in the diff.
- New files under `jobs/`, `workers/`, `queues/`, `cron/`, `webhooks/`, or `events/`.
- A migration adds a table, a `tenant_id`/`org_id` column, or a column used for status or ordering.
- Code calls an external API or payment, email, or LLM provider inside a request path.
- Loops that issue queries, `Promise.all` over unbounded lists, or `SELECT *` without `LIMIT`.
- User phrases: "will this scale", "how should I structure", "where should this live", "MVP", "we expect a lot of traffic", "add a background job", "multi-tenant", "rollout".
- The plan or PR description mentions launch, migration, pricing tiers, or enterprise customers.

## Workflow

1. Identify the change: what is the read path, what is the write path, what state does it own?
2. Map it onto the existing layers (UI, API, service/domain, data access, async workers, storage). Read 2-3 neighboring files to learn the project's conventions before proposing a location.
3. Run the review lenses below. Note every candidate, then score each by impact x likelihood / effort.
4. Keep the top 1-3. Drop anything speculative, anything that needs a new vendor for little gain, and anything the team cannot operate.
5. For each kept item, write the output template with an exact location (path pattern, module, boundary).
6. If the change is a one-way door (public API, data model, tenancy model, ID format), say so first.
7. Do not implement unless asked. Offer a smallest-first slice.

## Review lenses

| Lens | Ask | Typical suggestion |
| --- | --- | --- |
| Scalability | What grows with users, tenants, or rows? Which call is O(n) per request? | Pagination, batching, precomputed aggregates, partition keys |
| Caching | Is this read far more than written? What is the staleness tolerance? | Request memo, shared cache with TTL + tag invalidation, HTTP cache headers |
| Async work | Does the user need to wait for this? Can it fail and retry? | Move to a queue/outbox; return 202 + job id |
| Idempotency | Can this be retried by a client, proxy, or queue? | Idempotency key table, unique constraint, upsert |
| Multi-tenancy | Can one tenant see or starve another? | Tenant scoping in data layer, row-level security, per-tenant limits |
| Rate limits | Can one caller exhaust a shared resource or a paid upstream? | Token bucket per user/tenant/key at the edge or API middleware |
| Feature flags | Can this ship dark and roll back without a deploy? | Flag at the entry point, kill switch for risky dependencies |
| Data evolution | Will this schema survive the next two features? | Expand/contract migration, enum as lookup table, versioned payloads |
| Read/write split | Are reads and writes competing for the same hot rows? | Read model or materialized view, replica for reporting |
| Failure modes | What happens when the dependency is slow, down, or returns garbage? | Timeouts, retries with jitter, circuit breaker, fallback, dead-letter queue |

## Where things belong

| Concern | Put it in | Not in |
| --- | --- | --- |
| Validation of request shape | API boundary (`routes/`, `handlers/`, schema files) | Domain services |
| Business rules and invariants | Domain/service layer (`services/`, `domain/`, `lib/<feature>/`) | UI components or SQL triggers only |
| Tenant scoping | Data access layer or database policy, applied once | Every caller manually |
| Caching | Wrapper around the read function or repository | Scattered in components |
| Retries and timeouts | Client wrapper for each external dependency (`clients/`, `integrations/`) | Call sites |
| Slow or fallible side effects | Worker consuming a queue/outbox (`workers/`, `jobs/`) | Request handler |
| Rate limiting | Edge or API middleware keyed by caller | Business logic |
| Feature flags | One evaluation at the entry point, passed down | Deep conditionals in many files |
| Cross-service contracts | Shared schema package or OpenAPI/IDL file | Copy-pasted types |

## Back-of-envelope capacity

Do the arithmetic before recommending infrastructure.

- Peak RPS = daily requests / 86,400 x peak factor (use 3-10).
- Concurrency needed = RPS x average latency in seconds.
- Storage per year = rows/day x 365 x bytes/row x (1 + index overhead, assume 1.0-2.0).
- Queue depth trend = arrival rate - processing rate; if positive at peak, add workers or batch.
- Cache value = hit rate x (origin latency - cache latency) x RPS; below roughly 50% hit rate, question the cache.

| Scale signal | Usually fine | Start planning |
| --- | --- | --- |
| Single relational DB rows | Tens of millions with good indexes | Hundreds of millions in one hot table |
| Request RPS | Hundreds on modest hardware | Thousands with fan-out per request |
| Background jobs | Thousands per minute on one queue | Strict ordering + high volume together |

## Sane defaults

- Every external call has a timeout (connect + total) and bounded retries with exponential backoff and jitter.
- Every write endpoint that a client may retry accepts an idempotency key.
- Every list endpoint is paginated (cursor-based for large or changing sets).
- Every table holding customer data carries a tenant key and is scoped in one place.
- Every risky launch has a flag and a kill switch.
- Use a transactional outbox when a DB write and a message publish must both happen.
- Prefer boring, operable technology already in the stack over a new component.

## Anti-patterns

- Suggesting microservices, event sourcing, or a new datastore for a team that cannot run it.
- Caching before measuring, or caching without an invalidation story.
- "Fire and forget" calls in a request handler with no retry or record.
- Tenant filters added by convention in each query instead of enforced centrally.
- More than three suggestions. Advice that is all nice-to-have buries the one that matters.
- Vague locations like "in the backend". Name the folder, module, or boundary.

## Output

For each suggestion (1-3, highest value first):

```
Suggestion: <one line, imperative>
Why: <risk or gain, with a number if possible (latency, cost, failure rate, capacity)>
Where it goes: <layer> / <module or path pattern> / <service boundary if any>
Effort: S | M | L  (<what the smallest slice is>)
Risk: <what could go wrong doing it, and what goes wrong if you skip it>
```

End with one line: "One-way doors in this change: <list or none>".

## Suggest next

- `api-design` when a suggestion changes a public or cross-team contract.
- `database-design` when a suggestion touches schema, indexes, tenancy, or migrations.
- `performance-engineering` when the capacity math shows a hot path worth measuring.
- `observability` when a new async path or dependency needs metrics, traces, and alerts.
