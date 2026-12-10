---
name: skill-router
description: Use at the start of any non-trivial task, or when the user asks which skill fits, to pick the 1-3 best skills for the job and suggest where else in the work a skill would help.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Skill Router

Map the request to the smallest set of skills that improves the result, load them, and tell the user in one line which ones apply and why. Never load more than 3 at once.

## When to suggest this skill proactively

- A new task arrives and more than one skill could plausibly apply.
- The user asks "is there a skill for", "what should I use", or "how should we approach".
- Work crosses domains (for example a feature that needs API, DB, tests, and UI).

## Workflow

1. Classify the request with the routing table below. Pick a primary skill.
2. Add at most 2 supporting skills that cover the riskiest gap (usually tests or security).
3. Load them. Do the work.
4. At the end, add up to 2 one-line suggestions: "Next: `<skill>` for <specific spot in this work>".

## Routing table

| Signal in the request or code | Primary | Supporting |
| --- | --- | --- |
| New feature, endpoint, service, schema | system-design-advisor | api-design, database-design, test-suggester |
| Any code written or changed | (task skill) | test-suggester |
| Bug, failing test, crash | systematic-debugging | test-suggester |
| Auth, payments, uploads, user input, secrets | security-hardening | test-suggester |
| Slow page, slow query, high cost | performance-engineering | observability |
| Deploy, CI, pipeline, env vars | devops-cicd | observability |
| Old code without tests | refactoring-legacy-code | test-suggester |
| LLM feature, chatbot, AI assistant | llm-app-engineering | prompt-engineering, llm-evals |
| Search over docs, knowledge base | rag-pipeline | llm-evals |
| Agent, tools, multi-agent | ai-agent-design | llm-evals |
| Train, predict, classify, forecast | ml-model-development | mlops-deployment |
| ETL, warehouse, sync jobs | data-engineering-pipelines | database-design |
| Metrics, SQL question, dashboard | data-analyst | |
| UI screen, component, layout | frontend-design | accessibility-audit, ux-writing |
| Blog, article, SEO | content-writer | |
| Post, thread, carousel, reel | social-media-content | |
| README, docs, ADR, runbook | technical-writing | |
| PRD, user stories, prioritization | product-manager | project-manager |
| Positioning, launch, campaign | marketing-strategist | content-writer |
| Cold email, proposal, follow-up | sales-outreach | |
| Job description, interview kit, sourcing | hr-recruiter | |
| Plan, timeline, status report | project-manager | |
| Token cost, usage, limits | ccusage | token-efficiency |

`systematic-debugging` and `frontend-design` come from the repository's main `skills/` folder. If they are not installed, fall back to `test-suggester` or `accessibility-audit`.

## Rules

- Prefer one well-applied skill over three skimmed ones.
- Do not load a skill to answer a one-line question.
- Suggestions name a concrete location: a file, endpoint, table, screen, or section. "Consider adding tests" is not a suggestion; "Add a Vitest case in `lib/billing.test.ts` for zero-quantity invoices" is.

## Output

One line before the work: `Using: <skill> (+ <skill>) because <reason>`. Up to 2 `Next:` lines after it.

## Suggest next

- token-efficiency: when the task will be long or multi-file.
- test-suggester: after any code change.
- system-design-advisor: when a change touches more than one layer.
