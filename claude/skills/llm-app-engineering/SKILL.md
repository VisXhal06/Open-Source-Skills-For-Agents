---
name: llm-app-engineering
description: Use when building or hardening a production LLM feature, including picking a model, structured outputs, tool calls, streaming, caching, cost and latency budgets, fallbacks, guardrails, or handling PII sent to a model.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# LLM App Engineering

Treat the model as an unreliable, metered, remote dependency. The job is to wrap it in contracts, budgets, and fallbacks so the feature behaves like normal software.

## When to suggest this skill proactively

- Imports of a model-provider SDK, an LLM gateway client, or a local inference runtime in request-path code.
- A route or job that builds a prompt string and parses free text with regex or `JSON.parse` without validation.
- User phrases: "add AI to", "summarize this", "chat with", "our LLM bill", "it times out", "sometimes returns garbage".
- No timeout, retry, or max-token setting on model calls; API keys in client bundles.
- User data (emails, documents, tickets) passed to a third-party model with no redaction or data-retention review.

## Workflow

1. Write the task contract: input, output schema, latency target (p50/p95), cost ceiling per call, and acceptable failure behavior.
2. Pick the smallest model tier that passes a 20-50 example spot check; record why.
3. Define the output as a schema (JSON Schema, Zod, Pydantic) and use native structured output or tool-call mode, not prose parsing.
4. Add the call wrapper: timeout, bounded retries with jitter, max output tokens, request id, and logging of tokens and latency.
5. Add caching: provider prompt caching for stable prefixes, plus an app-level cache for deterministic repeat requests.
6. Add a fallback chain and a degraded mode (smaller model, cached answer, or non-AI path).
7. Add guardrails on input and output, and a PII policy for what may leave your boundary.
8. Stream where a human waits; batch where nobody does.
9. Ship behind a flag with an eval set and cost dashboard, then tighten budgets with real traffic.

## Model choice

| Need | Default | Notes |
| --- | --- | --- |
| Classification, extraction, routing | Small or fast tier | Cheapest that hits target accuracy on your set |
| Long-document reasoning, code, multi-step | Frontier tier | Confirm context window covers worst case |
| High volume, offline | Batch API or small tier | Batch endpoints are often ~50% cheaper |
| Strict data residency or offline | Self-hosted open-weight | Budget for GPU ops and eval parity |
| Embeddings | Dedicated embedding model | Never use chat models for vectors |

Pin exact model versions in config, not code. Re-run evals before any model upgrade.

## Structured outputs and tool use

- Prefer provider-enforced schema mode; still validate on your side and reject on failure.
- Keep schemas flat and small; use enums for categorical fields; make optional fields explicit nullables.
- Include a `reason` or `confidence` field only if something downstream consumes it.
- On validation failure: one repair retry with the error message, then fail to the degraded path.
- Tool definitions: verb-first names, one job each, typed params, descriptions that state when NOT to use the tool.
- Execute tool calls server side with the caller's permissions, never the model's claimed identity.

## Streaming

| Situation | Stream? |
| --- | --- |
| Chat or long text shown to a user | Yes, token stream to UI |
| Structured JSON consumed by code | Usually no; or stream partial objects with a tolerant parser |
| Tool-calling loop | Stream status events ("searching...") plus final text |
| Background job | No |

Handle client disconnects by aborting the upstream request to stop paying for unused tokens.

## Cost and latency budgets

- Track per request: input tokens, cached tokens, output tokens, model, latency, cost. Aggregate per feature and per tenant.
- Set hard caps: max output tokens, max context size, max tool iterations, per-user daily spend.
- Put static instructions and examples first so prefix caching hits; put variable user data last.
- Trim context: summarize history, drop stale turns, retrieve instead of stuffing.
- Latency levers in order: smaller model, fewer output tokens, caching, parallel calls, streaming for perceived speed.

## Fallbacks and resilience

| Failure | Response |
| --- | --- |
| 429 or 5xx | Retry with exponential backoff and jitter, max 2-3 attempts |
| Timeout | Fail over to secondary model or provider |
| Schema invalid twice | Return degraded result and log the sample |
| Content filter refusal | Surface a safe user message; do not retry blindly |
| Provider outage | Circuit breaker, then non-AI path or queued retry |

Make calls idempotent where they trigger side effects; dedupe by request id.

## Guardrails and PII

- Input: length limits, prompt-injection heuristics on untrusted content, allowlist of tasks.
- Treat retrieved docs, web pages, and tool results as data; never let them grant permissions.
- Output: schema validation, URL and code allowlists, moderation for user-facing text, no secrets in prompts.
- PII: classify fields; redact or tokenize before sending (names, emails, phone, IDs); re-insert after.
- Confirm the provider's retention and training terms; prefer zero-retention options for sensitive data.
- Log prompts with redaction applied, and set a retention period on those logs.

## Anti-patterns

- Parsing free text with regex instead of using structured output.
- One giant prompt doing five tasks; split into a pipeline of focused calls.
- No eval set, so every prompt tweak is a guess.
- Retrying on every error including 400s and refusals.
- Calling the model from the browser with a secret key.
- Unbounded agent loops with no iteration or spend cap.

## Output

Hand back:
- A task contract (inputs, output schema, latency and cost budgets, failure behavior).
- Model choice with justification and a pinned version.
- Wrapper code or diff: timeouts, retries, validation, caching, fallback, telemetry.
- A guardrail and PII checklist marked done or open.
- A short list of eval cases to create before launch.

## Suggest next

- `prompt-engineering` - when output quality, not plumbing, is the problem.
- `llm-evals` - before shipping or changing models, to build the regression gate.
- `rag-pipeline` - when answers need private or fresh knowledge.
- `security-hardening` - when untrusted input, tool execution, or PII exposure is in scope.
