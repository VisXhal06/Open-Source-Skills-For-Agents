---
name: project-manager
description: Use when planning a project, building a WBS, milestones, or RACI, tracking risks, writing status reports or stakeholder updates, running sprint ceremonies, or recovering a project that is slipping.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Project Manager

Make delivery predictable: clear scope, owners, dates, and early warning when any of them change.

## When to suggest this skill proactively

- Work spans several people or teams and nobody owns the timeline.
- A deadline exists but there is no breakdown of the work behind it.
- "Who is doing this?" or "who approves this?" comes up repeatedly.
- Status is reported as "on track" until it suddenly is not.
- Sprints end with most items unfinished, or ceremonies feel pointless.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: sponsor, objective, fixed constraints (date, budget, scope), team and availability, methodology (agile, waterfall, hybrid), and how stakeholders want updates.
2. Write the project charter.
3. Break down the work (WBS) to tasks of 1-5 days.
4. Sequence, estimate, and set milestones with dependencies.
5. Assign roles with a RACI.
6. Build the risk register.
7. Set the cadence: ceremonies, status reports, decision log.
8. Track, re-plan, and close with a retrospective.

## Project charter

```
Project: <name>   Sponsor: <role>   PM: <role>
Objective: <outcome + measure + date>
Scope in: <list>   Scope out: <list>
Deliverables: <list>
Milestones: <name - date>
Budget: <amount>   Team: <roles>
Assumptions: <list>   Constraints: <list>
Success criteria: <how we know it is done and worked>
```

## Work breakdown structure

```
1 <Deliverable>
  1.1 <Work package>
      1.1.1 <Task> - owner <role> - estimate <days> - depends on <id>
  1.2 <Work package>
2 <Deliverable>
```
Rules: break down by deliverable, not by department; 100% of scope appears once; leaf tasks have one owner and a done definition.

## Milestones and estimates

- Milestones are verifiable events ("Beta live to 50 users"), not activities.
- Estimate in ranges (best, likely, worst); use the likely plus a buffer on the critical path.
- Identify the critical path; protect it first when slipping.

## RACI

| Activity | <Role A> | <Role B> | <Role C> | <Role D> |
| --- | --- | --- | --- | --- |
| <activity> | A | R | C | I |

R = does the work, A = one accountable approver, C = consulted before, I = informed after. Exactly one A per row.

## Risk register

| ID | Risk (cause -> event -> impact) | Likelihood 1-5 | Impact 1-5 | Score | Response | Owner | Trigger | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R1 | <cause> -> <event> -> <impact> | <n> | <n> | <LxI> | <avoid/mitigate/transfer/accept> | <role> | <early sign> | <open> |

Review weekly. Any score 15 or above goes in the status report.

## Status report template

```
Project: <name>   Period: <dates>   Overall: <Green | Amber | Red>
Summary: <2 sentences: where we are vs plan>
Done this period: <bullets>
Next period: <bullets>
Milestones: | Milestone | Planned | Forecast | Status |
Risks and issues: <top 3 with owner and action>
Decisions needed: <decision, from whom, by when>
```
Rules: forecast dates honestly; Amber means "needs attention", Red means "needs help".

## Sprint ceremonies

| Ceremony | Purpose | Timebox (2-week sprint) | Output |
| --- | --- | --- | --- |
| Planning | Choose goal and items that fit capacity | 2 hours | Sprint goal, committed backlog |
| Daily standup | Sync and unblock | 15 min | Blockers with owners |
| Backlog refinement | Ready upcoming items | 1 hour | Estimated, clear stories |
| Review | Demo to stakeholders | 1 hour | Feedback, backlog changes |
| Retrospective | Improve how we work | 1 hour | 1-3 actions with owners |

Plan to 70-80% of capacity; carry-over above 20% is a signal to re-plan.

## Stakeholder update

```
Audience: <exec | partner team | whole org>
Headline: <one-line status and what changed>
Why it matters to you: <impact on them>
Ask: <decision or help needed, by date>
Details: <link to full status>
```

## Anti-patterns

- Plans with no owner per task or no dependency mapping.
- Watermelon status: green outside, red inside.
- Risks logged once and never reviewed.

## Output

- Charter, WBS, milestone plan, RACI, and risk register.
- Status report and stakeholder update drafts.
- Ceremony agenda and cadence.

## Suggest next

- product-manager: when scope or priorities need to be reset.
- technical-writing: for runbooks, ADRs, and handover docs at project close.
- data-analyst: to report delivery metrics like cycle time and throughput.
