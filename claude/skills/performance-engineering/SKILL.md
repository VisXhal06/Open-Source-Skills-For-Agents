---
name: performance-engineering
description: Use when something feels slow, costs too much, or must hit a latency budget, via profiling, hot paths, caching layers, DB tuning, Core Web Vitals, k6 load tests, or catching perf regressions in CI.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Performance Engineering

Measure first, change one thing, measure again. Performance work without a baseline and a budget is guessing.

## When to suggest this skill proactively

- User phrases: "slow", "timeout", "laggy", "high CPU", "memory leak", "bill went up", "optimize", "Lighthouse score", "make it faster".
- Diffs adding loops over DB/API calls, large JSON serialization, synchronous file or crypto work in a request path.
- New heavy client dependencies, large images, client-side data fetching waterfalls, or unbounded lists rendered in the DOM.
- Endpoints without pagination, caching headers, or timeouts.
- A launch, campaign, or expected traffic spike is mentioned.
- CI shows bundle size growth or p95 latency drift.

## Workflow

1. Define the budget: which metric, which percentile, which page or endpoint, what target.
2. Reproduce with production-like data and record a baseline (at least 3 runs; report median and p95).
3. Profile to find where time goes. Do not optimize anything that is not in the top of the profile.
4. Form one hypothesis, make one change, re-measure against the baseline.
5. Keep the change only if it moves the budget metric beyond run-to-run noise.
6. Add a guard (benchmark, budget check, or load test) so it cannot regress silently.
7. Write down what was tried, including what did not help.

## Budgets (starting points)

| Surface | Metric | Good target |
| --- | --- | --- |
| Web page | LCP | <= 2.5 s at p75 |
| Web page | INP | <= 200 ms at p75 |
| Web page | CLS | <= 0.1 at p75 |
| Web page | JS shipped for first route | Set a KB cap per route and enforce it |
| API read | Server latency | p95 < 200-300 ms, p99 < 1 s |
| API write | Server latency | p95 < 500 ms; move slow work async |
| Background job | Throughput | Processing rate > peak arrival rate with headroom |
| DB query in request path | Duration | < 10-50 ms typical |

Use field data (real-user monitoring) for web vitals decisions; lab data for debugging.

## Find the bottleneck

| Layer | Tool type | Look for |
| --- | --- | --- |
| Backend CPU | Sampling profiler, flame graph | Wide frames, serialization, regex, crypto |
| Backend wall time | Distributed trace | Sequential calls that could be parallel, slow spans |
| Memory | Heap snapshots over time | Growing retained size, unbounded caches, listeners |
| Database | Query plan, slow query log, stats views | Seq scans, N+1, lock waits, missing indexes |
| Network | Trace + timing headers | Chatty calls, large payloads, no compression, no keep-alive |
| Frontend | Browser performance panel, Lighthouse, RUM | Long tasks, render-blocking resources, hydration cost, layout shift |

## Fix patterns by cause

| Cause | Fix |
| --- | --- |
| N+1 queries | Batch, eager load, or dataloader |
| Repeated expensive reads | Cache with explicit TTL and invalidation |
| Slow side effects in request | Queue them; return early |
| Sequential independent I/O | Run concurrently with a bounded pool |
| Large responses | Paginate, select fewer fields, compress |
| Big JS bundles | Route-level code splitting, remove unused deps, server rendering for static parts |
| LCP image slow | Correct size, modern format, preload/priority hint, CDN |
| Poor INP | Break up long tasks, defer non-critical work, reduce re-renders |
| CLS | Reserve space for images, ads, embeds, and fonts |

## Caching layers

| Layer | Good for | Invalidation |
| --- | --- | --- |
| HTTP/CDN | Public, cacheable GETs and static assets | `Cache-Control`, versioned URLs, purge by tag |
| Application shared cache | Cross-request reads, computed results | TTL + delete on write, tag-based |
| In-process memo | Per-request dedupe, hot config | Request scope or short TTL |
| Database | Materialized views, summary tables | Scheduled or trigger refresh |

Rules: cache keys include tenant and auth context; protect against stampede (request coalescing or stale-while-revalidate); measure hit rate.

## Load testing with k6

```js
import http from "k6/http";
import { check } from "k6";

export const options = {
  scenarios: { ramp: { executor: "ramping-arrival-rate", startRate: 10, timeUnit: "1s",
    preAllocatedVUs: 50, stages: [{ target: 100, duration: "5m" }, { target: 100, duration: "10m" }] } },
  thresholds: { http_req_failed: ["rate<0.01"], http_req_duration: ["p(95)<300"] },
};

export default function () {
  const res = http.get(`${__ENV.BASE_URL}/api/items?limit=20`);
  check(res, { "status 200": (r) => r.status === 200 });
}
```

Use arrival-rate executors for open-model traffic; test against an isolated environment, never shared production.

## Regressions in CI

- Bundle size check per route with a hard cap.
- Lighthouse or equivalent lab run on key pages with budgets; fail on large regressions only to avoid noise.
- Micro-benchmarks for hot pure functions, compared to main with a tolerance.
- Scheduled k6 smoke load against a preview environment.

## Anti-patterns

- Optimizing without a profile, or by intuition about "fast" code.
- Reporting averages instead of percentiles.
- Caching to hide an N+1 instead of fixing it.
- Load testing from a laptop against shared production.
- Micro-optimizations that hurt readability for no measured gain.

## Output

- Budget, baseline, and after numbers (median and p95) in one table.
- The bottleneck evidence (profile, plan, or trace excerpt).
- The change made and why it addresses the cause.
- The guard added to prevent regression.

## Suggest next

- `observability` to keep the measured metrics on a dashboard with SLOs.
- `database-design` when the bottleneck is indexes, plans, or schema shape.
- `system-design-advisor` when the fix needs caching tiers, queues, or read models.
- `devops-cicd` to wire budgets and load tests into the pipeline.
