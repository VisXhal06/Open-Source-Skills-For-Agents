---
name: observability
description: Use when adding logs, metrics, or traces, instrumenting with OpenTelemetry, defining SLOs and error budgets, designing symptom-based alerts and dashboards, propagating correlation IDs, or writing runbooks.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Observability

Make every important path answer three questions in production: is it working for users, where is it broken, and why. Instrument for questions you will ask during an incident.

## When to suggest this skill proactively

- New service, worker, queue consumer, cron job, webhook receiver, or external dependency client.
- Diffs with `console.log`, `print`, or unstructured string logs in server code.
- Catch blocks that swallow errors or log without context.
- A launch, on-call setup, incident retro, or "we did not notice it was down".
- Alerts on CPU or memory that page people at night with no user impact.
- User phrases: "how do we know if it breaks", "add logging", "monitoring", "SLO", "alert", "dashboard", "tracing", "postmortem".

## Workflow

1. List the user journeys and the critical operations behind them.
2. Define SLIs for each (availability, latency, freshness, correctness) and pick SLO targets.
3. Instrument with OpenTelemetry: traces for request flow, metrics for SLIs, structured logs linked by trace id.
4. Propagate context across HTTP, queues, and jobs (W3C `traceparent`; carry it in message headers).
5. Build one dashboard per service: SLIs first, then saturation and dependencies.
6. Create burn-rate alerts on SLOs that page; everything else is a ticket or a dashboard.
7. Write a runbook per paging alert. Test the alert by inducing the failure in a non-production environment.

## Signals: what to use for what

| Signal | Answers | Keep cardinality low on |
| --- | --- | --- |
| Metrics | How much, how often, how fast; trend and alert | Labels: no user ids, request ids, or raw URLs |
| Traces | Where time and errors go across services | Span attributes are fine for ids; sample wisely |
| Logs | What exactly happened in one event | Fields, not free text; never secrets or PII |
| Profiles | Which code burns CPU/memory | Continuous low-overhead sampling where available |

## Instrumentation checklist

- [ ] OpenTelemetry SDK initialized before app code loads; service name, version, environment set as resource attributes.
- [ ] Auto-instrumentation for HTTP server/client, DB driver, and queue client enabled.
- [ ] Manual spans around business operations (`checkout.place_order`) with key attributes (tenant, plan, item count).
- [ ] RED metrics per endpoint: rate, errors, duration histogram.
- [ ] USE metrics for resources: utilization, saturation (queue depth, pool wait), errors.
- [ ] Queue metrics: depth, age of oldest message, processing time, dead-letter count.
- [ ] Structured JSON logs with `timestamp`, `level`, `message`, `trace_id`, `span_id`, `request_id`, `tenant_id`, `event`.
- [ ] Correlation id returned to clients in a response header and shown on error pages.
- [ ] Redaction for tokens, passwords, emails, and payment data at the logger level.
- [ ] Sampling: keep all errors and slow traces (tail-based if supported), sample the rest.

## SLOs and error budgets

| Item | Example |
| --- | --- |
| SLI | Proportion of `GET /api/*` requests with status < 500 and latency < 300 ms |
| SLO | 99.5% over 28 days |
| Error budget | 0.5% of requests, about 3.4 hours of full outage per 28 days |
| Policy | Budget below 25%: freeze risky launches, prioritize reliability work |

Start with few SLOs tied to user journeys. Revisit targets after one month of data.

## Alerting rules

- Page on symptoms users feel (SLO burn), not on causes (CPU, memory, single pod restarts).
- Multi-window burn-rate alerts: fast burn (for example 14x over 1h confirmed by 5m) pages; slow burn (for example 2-3x over 6h or 1d) opens a ticket.
- Every page has an owner, a runbook link, and a dashboard link.
- Alert on absence: no successful job run in N hours, no heartbeat, zero traffic when there should be some.
- Review alerts monthly; delete any that were ignored or never actionable.

## Dashboard layout

1. Top row: SLI vs SLO, error budget remaining.
2. Traffic, errors, latency percentiles (p50/p95/p99) per endpoint.
3. Saturation: pools, queues, CPU/memory, rate-limit rejections.
4. Dependencies: latency and error rate for each downstream.
5. Deploy markers and feature flag changes on every time series.

## Runbook template

```
Alert: <name>  Severity: <page|ticket>  Owner: <team>
What it means: <user impact in one line>
Check first: <dashboard link>, <recent deploys/flags>, <dependency status>
Mitigate: <rollback steps>, <flag to disable>, <scale action>
Escalate to: <role> if not mitigated in <N> minutes
After: open incident record, capture timeline, schedule review
```

## Anti-patterns

- Logging everything at info and searching later.
- High-cardinality metric labels (user id, full path with ids) that explode cost.
- Alerts with no runbook, or runbooks that say "investigate".
- Dashboards with 40 panels and no SLI at the top.
- Trace context dropped at queue boundaries, so async work is invisible.

## Output

- SLI/SLO table for the changed service or journey.
- Instrumentation diff: spans, metrics (name, type, labels), log fields.
- Alert definitions with thresholds, windows, and severity.
- Dashboard panel list and a runbook per paging alert.

## Suggest next

- `devops-cicd` to add deploy markers and automatic rollback on SLO burn.
- `performance-engineering` when latency SLIs reveal hot paths.
- `security-hardening` to verify logs exclude PII and secrets.
- `mlops-deployment` when the service hosts models that need drift and quality monitoring.
