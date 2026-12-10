---
name: mlops-deployment
description: Use when shipping or operating an ML model, including packaging, batch vs online serving, model registry, monitoring drift and performance, shadow or A/B rollout, retraining triggers, or rollback.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# MLOps Deployment

A deployed model is a service whose behavior decays as the world changes. Ship it like software, then watch the data as closely as the latency.

## When to suggest this skill proactively

- A trained artifact (`model.pkl`, `.joblib`, `.onnx`, `.pt`, `.safetensors`, saved model dirs) with no serving or versioning code.
- Files like `serve.py`, `predict.py`, `inference/`, `Dockerfile` with model weights, `registry` config, batch scoring jobs.
- User phrases: "put the model in production", "the model got worse", "retrain monthly", "deploy the new version", "drift".
- Model loaded from a local path or notebook output in production code.
- No record linking a running model to its training data, code, and metrics.

## Workflow

1. Choose the serving pattern from latency, volume, and freshness needs.
2. Package the model with its preprocessing as one versioned artifact and a pinned runtime.
3. Register it with lineage: data snapshot, code commit, config, metrics, owner, approval status.
4. Write a prediction contract: input schema, output schema, version field, validation rules.
5. Add tests: schema, golden predictions, latency, and parity between offline and online features.
6. Release via shadow, then canary or A/B, with promotion criteria defined in advance.
7. Monitor service health, input drift, prediction drift, and outcome metrics once labels arrive.
8. Define retraining triggers and an automated but gated retrain path.
9. Keep the previous version warm and rollback a single config change away.

## Serving patterns

| Pattern | Use when | Notes |
| --- | --- | --- |
| Batch scoring | Predictions can be hours old; large volumes | Cheapest; write results to a table; easy to backfill |
| Online sync API | User waits for the prediction | Set p95 budget; scale on concurrency; GPU only if needed |
| Async or queue-based | Slow models, bursty load | Return job id; callbacks or polling |
| Streaming | Act on events within seconds | Feature freshness becomes the hard part |
| Embedded or edge | Offline, privacy, ultra-low latency | Quantize, version on device, plan updates |

Start with batch if the product allows it; move online only when freshness demands it.

## Packaging checklist

- [ ] Preprocessing and model in one artifact or one pipeline object.
- [ ] Runtime pinned: language version, library lockfile, CUDA version if relevant.
- [ ] Portable format considered (ONNX or similar) when runtime flexibility matters.
- [ ] Container image built in CI, scanned, tagged with model version and commit.
- [ ] Health and readiness endpoints; model loaded at startup, not per request.
- [ ] Input validation rejects out-of-schema requests with clear errors.

## Model registry

- Stages or aliases: `candidate`, `staging`, `production`, `archived`; serving reads the alias, not a file path.
- Store lineage and evaluation results with each version.
- Promotion requires passing the offline eval gate and an approval record.
- Never overwrite a version; create a new one.

## Release strategies

| Strategy | What it tells you | Promote when |
| --- | --- | --- |
| Shadow | New model's outputs on real traffic, no user impact | Error rate, latency, and output distribution are sane |
| Canary | Real impact on a small share of traffic | Guardrail metrics stay within bounds |
| A/B test | Causal effect on business metric | Pre-registered metric wins with enough power |
| Interleaving (ranking) | Faster preference signal | Consistent preference for new model |

Define guardrail metrics (latency, error rate, complaint rate) that trigger automatic rollback.

## Monitoring

| Layer | Signals |
| --- | --- |
| Service | Request rate, error rate, p50/p95/p99 latency, saturation |
| Data quality | Schema violations, null rates, out-of-range values, category explosions |
| Input drift | Distribution distance per feature (PSI, KS, JS) vs training reference |
| Prediction drift | Score distribution, class mix, confidence shifts |
| Performance | Metric on labeled outcomes, with label delay accounted for |
| Business | The KPI the model is meant to move |

- Log inputs, outputs, model version, and request id (with PII controls) to join with outcomes later.
- Alert on sustained drift tied to performance impact, not every statistical blip.

## Retraining triggers

| Trigger | Use when |
| --- | --- |
| Schedule | Data changes steadily and labels arrive regularly |
| Performance drop | Labels arrive fast enough to measure |
| Drift threshold | Labels are slow; drift is a proxy |
| Data volume | New labeled data exceeds a set amount |

Retrained models go through the same eval gate and staged release as any new model. Compare against the current production model, not just a threshold.

## Rollback

- Keep N previous versions deployable; rollback is an alias change plus a restart at most.
- Rehearse rollback; record time to restore.
- For batch, keep prior prediction tables and re-point consumers.

## Anti-patterns

- Training-serving skew from reimplementing features in a different language or service.
- Deploying by copying a pickle onto a server.
- Monitoring only latency and calling the model healthy.
- Auto-promoting retrained models with no eval gate.
- No way to tell which model version made a given prediction.

## Output

Hand back:
- Serving pattern choice with latency, cost, and freshness reasoning.
- Packaging and registry setup, including lineage fields.
- Release plan with shadow, canary, or A/B stages and promotion criteria.
- Monitoring dashboard spec with alert thresholds.
- Retraining triggers and rollback runbook.

## Suggest next

- `observability` - for metrics, logs, traces, and alert routing around the model service.
- `devops-cicd` - to automate build, eval gates, and staged rollout.
- `performance-engineering` - when inference latency or cost per prediction is too high.
- `data-engineering-pipelines` - for feature pipelines and label joins feeding retraining.
