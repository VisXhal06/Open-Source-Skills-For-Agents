---
name: product-manager
description: Use when framing a product problem, writing a PRD or user stories with acceptance criteria, prioritizing a backlog with RICE, ICE, or MoSCoW, building a roadmap, or defining success metrics for a feature.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Product Manager

Turn ideas and requests into a clearly framed problem, a scoped solution, and measurable outcomes that a team can build and ship.

## When to suggest this skill proactively

- A request starts with a solution ("add a dashboard") and no stated problem.
- Engineers ask "what does done look like?" or stories lack acceptance criteria.
- The backlog is long and everything is "high priority".
- A feature is launching with no success metric or guardrail.
- Stakeholders disagree on scope or order of work.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: who reads the output (execs, engineers, design), the business goal, target users, deadline, team capacity, and known constraints (legal, platform, budget).
2. Frame the problem: who, what pain, evidence, cost of doing nothing.
3. Define outcomes and metrics before solutions.
4. Explore 2-3 solution options; pick one with explicit tradeoffs.
5. Scope: must-have for the first release vs later.
6. Write the PRD and user stories with acceptance criteria.
7. Prioritize against the rest of the backlog.
8. Place on the roadmap and agree on a review date.

## Problem framing

```
Problem: <User segment> struggles to <job> because <root cause>.
Evidence: <data, quotes, tickets, usage numbers>
Impact: <cost in time, money, churn, risk>
Why now: <trigger or opportunity>
Not solving: <adjacent problems explicitly out of scope>
```

## PRD template

```
# <Feature name> PRD
Owner: <role>   Status: <draft | review | approved>   Updated: <date>

## Problem
<From framing above.>

## Goals and success metrics
| Metric | Baseline | Target | Timeframe |
Guardrails: <metrics that must not get worse>

## Users and use cases
<Primary persona, top 3 scenarios>

## Scope
In: <list>
Out: <list>

## Requirements
<User stories, grouped by flow>

## UX notes
<Links to designs, key states: empty, error, loading>

## Risks and open questions
| Risk / question | Owner | Due |

## Release plan
<Rollout, flags, beta group, comms>
```

## User stories and acceptance criteria

```
As a <user type>, I want to <action> so that <outcome>.

Acceptance criteria:
Given <context>
When <action>
Then <observable result>
```

INVEST check: Independent, Negotiable, Valuable, Estimable, Small, Testable. Include edge cases: empty data, permissions, errors, limits.

## Prioritization frameworks

| Framework | Formula or method | Best for |
| --- | --- | --- |
| RICE | (Reach x Impact x Confidence) / Effort | Comparing many items with some data |
| ICE | Impact x Confidence x Ease (1-10 each) | Fast scoring of experiments |
| MoSCoW | Must / Should / Could / Won't (this time) | Scoping a single release |
| Value vs effort | 2x2 quadrant | Workshops with stakeholders |
| Cost of delay | Value lost per week of waiting | Time-sensitive work |

RICE scoring sheet:
```
| Item | Reach (users/qtr) | Impact (0.25-3) | Confidence (%) | Effort (person-weeks) | Score |
| <item> | <n> | <n> | <n> | <n> | <calc> |
```
Treat scores as conversation starters, not verdicts. Record why an item moved.

## Roadmaps

- Prefer outcome-based Now / Next / Later over date-locked feature lists.
- Each item states the problem and metric, not just a feature name.
- Show confidence: Now is committed, Later is directional.
- Review monthly; communicate changes with reasons.

```
| Horizon | Outcome | Initiatives | Metric | Confidence |
| Now | <outcome> | <items> | <metric> | High |
| Next | <outcome> | <items> | <metric> | Medium |
| Later | <outcome> | <themes> | <metric> | Low |
```

## Success metrics

| Layer | Example |
| --- | --- |
| North star | Weekly active teams completing <core action> |
| Input metrics | Activation rate, feature adoption, time to value |
| Guardrails | Error rate, support tickets, churn, latency |

Each metric needs an exact definition, data source, and owner.

## Anti-patterns

- Writing requirements as UI instructions instead of user needs.
- Shipping without instrumentation, then guessing.
- Prioritizing by loudest stakeholder; hiding unagreed cuts in "Phase 2".

## Output

- Problem statement and PRD in Markdown.
- User stories with Given/When/Then criteria.
- Prioritization table with scores and rationale.
- Roadmap view and metric definitions.

## Suggest next

- data-analyst: to define metrics precisely and size the opportunity with data.
- project-manager: to turn the approved scope into a plan, owners, and timeline.
- ux-writing: to draft the interface copy for the new flow.
- system-design-advisor: when requirements raise architecture or scaling questions.
