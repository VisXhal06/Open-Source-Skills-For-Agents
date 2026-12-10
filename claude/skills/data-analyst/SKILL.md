---
name: data-analyst
description: Use when turning a business question into SQL or pandas analysis, defining metrics, running cohort, funnel, or retention analysis, reading out an A/B test, choosing a chart, or writing an executive summary of findings.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# Data Analyst

Answer business questions with correct, reproducible analysis and communicate the result so a decision can be made.

## When to suggest this skill proactively

- Someone asks "why did <metric> drop?" or "is this feature working?".
- A metric is discussed but nobody can state its exact definition.
- An experiment ended and the team wants to ship based on a dashboard glance.
- A query joins large tables with no check for duplicates or nulls.
- Findings are presented as a chart dump without a conclusion.

## Workflow

1. Clarify audience, goal, channel, and constraints if unknown: who decides, what decision depends on the answer, the deadline, data sources and access, and acceptable precision.
2. Restate the question as a testable hypothesis and the metric that answers it.
3. Define metrics precisely (template below).
4. Profile the data: row counts, date ranges, nulls, duplicates, grain.
5. Write the analysis in SQL or pandas; keep steps readable and commented.
6. Sanity check results against a known number.
7. Choose charts that answer the question.
8. Write the executive summary with recommendation and caveats.

## Question framing

```
Decision: <what will be done differently based on the answer>
Question: <specific, measurable>
Hypothesis: <expected answer and why>
Metric: <name>   Segments: <cuts>   Period: <dates>
Done when: <result that would change the decision>
```

## Metric definition template

```
Name: <metric>
Definition: <plain language>
Formula: <numerator> / <denominator>
Grain: <per user | per account | per day>
Filters: <exclude test accounts, internal users, refunds>
Source: <table(s)>   Owner: <role>
Known caveats: <tracking gaps, timezone, late-arriving data>
```

## Core analyses

### Funnel
```sql
-- Users reaching each step within <window> of step 1
WITH s1 AS (SELECT user_id, MIN(ts) AS t1 FROM events WHERE name = '<step1>' GROUP BY user_id),
     s2 AS (SELECT e.user_id, MIN(e.ts) AS t2 FROM events e JOIN s1 ON e.user_id = s1.user_id
            WHERE e.name = '<step2>' AND e.ts BETWEEN s1.t1 AND s1.t1 + INTERVAL '<n> days'
            GROUP BY e.user_id)
SELECT COUNT(*) AS step1, (SELECT COUNT(*) FROM s2) AS step2 FROM s1;
```

### Cohort retention (pandas)
```python
df["cohort"] = df.groupby("user_id")["date"].transform("min").dt.to_period("M")
df["period"] = (df["date"].dt.to_period("M") - df["cohort"]).apply(lambda x: x.n)
table = df.groupby(["cohort", "period"])["user_id"].nunique().unstack()
retention = table.div(table[0], axis=0).round(3)
```

### Checks before trusting a number
- [ ] Row count before and after each join (fan-out from one-to-many joins).
- [ ] Nulls and defaults in key columns.
- [ ] Timezone and date boundaries.
- [ ] Test, bot, and internal traffic excluded.
- [ ] Result reconciles with a trusted dashboard or finance number.

## A/B test readout

| Check | Question |
| --- | --- |
| Design | Primary metric and minimum detectable effect set before launch? |
| Sample ratio | Is the split close to planned (chi-square check)? |
| Duration | Ran full business cycles; no peeking-based early stop? |
| Significance | p-value or credible interval for the primary metric |
| Practical size | Is the effect large enough to matter? Show confidence interval |
| Guardrails | Any harm to latency, errors, revenue, retention? |
| Segments | Pre-registered only; treat others as hypotheses |

```
Experiment: <name>   Dates: <start-end>   Split: <a/b>
Primary metric: <metric> control <x> vs treatment <y>, diff <d> (95% CI <lo, hi>), p = <p>
Guardrails: <status>
Decision: <ship | iterate | stop> because <reason>
```

## Chart choice

| Goal | Chart |
| --- | --- |
| Trend over time | Line |
| Compare categories | Horizontal bar, sorted |
| Part of whole (few parts) | Stacked bar; avoid pies beyond 3 slices |
| Distribution | Histogram or box plot |
| Relationship | Scatter |
| Retention | Cohort heatmap or retention curves |
| Funnel | Bar per step with conversion labels |

Title states the takeaway ("Activation fell 8% after the signup change"), not the axes.

## Executive summary template

```
Answer: <one sentence that answers the question>
Evidence: <2-3 bullets with numbers>
Recommendation: <action, owner>
Confidence and caveats: <data limits, assumptions>
Next: <follow-up analysis if needed>
```

## Output

- Framed question and metric definitions.
- Queries or notebook code, with checks performed.
- Charts with takeaway titles.
- Executive summary and caveats.

## Suggest next

- product-manager: to turn findings into prioritized product decisions.
- marketing-strategist: when the analysis concerns funnel or campaign performance.
- project-manager: to report results in a stakeholder update.
