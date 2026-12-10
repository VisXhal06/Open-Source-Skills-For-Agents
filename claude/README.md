# Claude Pack

31 skills written by Claude (Anthropic's model, via Claude Code) to fill the gaps in this collection: AI/ML engineering, proactive testing and system design, senior-dev specialties, design, content generation, and non-engineering roles. Also included: a token-lean global `CLAUDE.md` and a skill for tracking spend with [ccusage](https://github.com/ccusage/ccusage).

Every skill uses the same `SKILL.md` format as the rest of the repository and includes four parts:

- **When to suggest this skill proactively**: the signals that should make an agent offer it unprompted.
- **Workflow**: the steps to follow.
- **Output**: what to hand back.
- **Suggest next**: related skills to chain to.

## Always-on layer

These three skills shape every session. `CLAUDE.md` tells the agent to use them by default.

| Skill | What it does |
| --- | --- |
| `skill-router` | Maps any request to the 1-3 best skills. Ends with up to 2 suggestions, each naming where it applies. |
| `test-suggester` | After every code change, lists the missing tests ranked by risk, the edge cases, where each test file goes, and a code skeleton. |
| `system-design-advisor` | While you plan or code, proposes 1-3 features or improvements: why, where each goes (layer, module, file), effort, and risk. |

## Efficiency

| Skill | What it does |
| --- | --- |
| `token-efficiency` | Keeps the main session lean. Delegates bulk building, testing, and review to subagents (at most 3 in parallel) that return short reports. |
| `ccusage` | Runs the ccusage CLI for daily, session, and 5-hour-window spend, and sets up the cost status line. Covers the Windows Smart App Control workaround. |

## Senior developer

| Skill | What it does |
| --- | --- |
| `api-design` | REST, GraphQL, and RPC contracts: naming, versioning, pagination, errors, idempotency keys, OpenAPI. |
| `database-design` | Schemas, indexes, constraints, zero-downtime migrations, row-level security, query plans. |
| `security-hardening` | OWASP Top 10 and API security review for a change. |
| `performance-engineering` | Measure-first profiling, budgets, caching, Core Web Vitals, load tests. |
| `observability` | Logs, metrics, and traces with OpenTelemetry; SLOs, symptom-based alerting, runbooks. |
| `devops-cicd` | Pipelines, build caching, preview environments, canary and blue/green rollouts, rollback. |
| `refactoring-legacy-code` | Safe changes to untested code: characterization tests, seams, strangler fig. |

## AI / ML

| Skill | What it does |
| --- | --- |
| `llm-app-engineering` | Production LLM features: model choice, structured output, tools, streaming, caching, cost, guardrails. |
| `rag-pipeline` | Chunking, embeddings, hybrid search, reranking, citations, retrieval evals. |
| `prompt-engineering` | Prompt structure, examples, output contracts, versioning, regression tests. |
| `llm-evals` | Golden sets, LLM-as-judge rubrics, pairwise comparisons, CI regression gates. |
| `ai-agent-design` | Tool schemas, loop control, memory, subagents, human-in-the-loop, cost caps. |
| `ml-model-development` | Framing, baselines, leakage-safe splits, features, metrics, error analysis. |
| `mlops-deployment` | Model packaging, serving, registry, drift monitoring, shadow and A/B tests, rollback. |
| `data-engineering-pipelines` | ETL/ELT, batch vs. stream, idempotency, schema evolution, data quality, backfills. |

## Design

| Skill | What it does |
| --- | --- |
| `accessibility-audit` | WCAG 2.2 AA audit: semantics, keyboard, focus, contrast, ARIA, forms, motion. |
| `ux-writing` | Microcopy: buttons, empty states, errors, onboarding, dialogs, glossary. |

The repository's `skills/` folder already has the main design skills (`frontend-design`, `visual-ui-design`, `design-systems`, and others). These two add to them.

## Content generation

| Skill | What it does |
| --- | --- |
| `content-writer` | Long-form blog and SEO content: search intent, outline, hooks, meta tags. |
| `social-media-content` | Posts, threads, carousels, and short-video scripts per platform; content calendars. |
| `technical-writing` | READMEs, API docs, ADRs, runbooks, changelogs, tutorials (Diataxis). |

## Roles

| Skill | What it does |
| --- | --- |
| `product-manager` | PRDs, user stories with acceptance criteria, RICE/ICE prioritization, roadmaps. |
| `project-manager` | Plans, WBS, RACI, risk register, status reports. |
| `marketing-strategist` | Positioning, ICP, messaging, go-to-market plans, campaign briefs. |
| `sales-outreach` | Outreach sequences, discovery scripts, objection handling, proposals. |
| `hr-recruiter` | Inclusive job descriptions, Boolean sourcing strings, structured interview kits, onboarding. |
| `data-analyst` | Business question to SQL or pandas: cohorts, funnels, A/B readouts, executive summaries. |

## Where each skill fits in a typical feature

```text
idea ............ product-manager -> system-design-advisor
contract/data ... api-design, database-design
build ........... (task skill) + test-suggester after every change
harden .......... security-hardening, performance-engineering, accessibility-audit
ship ............ devops-cicd, observability
tell people ..... technical-writing, content-writer, social-media-content
```

## Install (Claude Code)

Windows (PowerShell), from the repository root:

```powershell
Copy-Item claude\skills\* "$env:USERPROFILE\.claude\skills\" -Recurse -Force
# Optional always-on rules. Only if you have no global CLAUDE.md yet:
Copy-Item claude\CLAUDE.md "$env:USERPROFILE\.claude\CLAUDE.md"
```

macOS / Linux:

```bash
cp -r claude/skills/* ~/.claude/skills/
[ -e ~/.claude/CLAUDE.md ] || cp claude/CLAUDE.md ~/.claude/CLAUDE.md
```

Restart Claude Code to load them. For OpenCode, copy `claude/skills/*` into `~/.config/opencode/skills/` or `~/.agents/skills/`.

Every installed skill adds its name and description to each session (about 50 tokens per skill). Install only the groups you use.

## About `CLAUDE.md`

The rules in `claude/CLAUDE.md` are adapted from [claude-token-efficient](https://github.com/drona23/claude-token-efficient) (MIT). They are combined with delegation and skill-suggestion rules. That repository's PreCompact hook, which auto-commits with `--no-verify`, is deliberately left out.
