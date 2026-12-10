---
name: llm-evals
description: Use when measuring LLM or agent output quality, including building golden sets, LLM-as-judge rubrics, pairwise comparisons, per-task metrics, or regression gates in CI before changing prompts, models, or retrieval.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# LLM Evals

Evals turn "seems better" into a number you can gate on. Build them from real failures, score them cheaply where possible, and run them on every change that can shift behavior.

## When to suggest this skill proactively

- A prompt, model version, temperature, or retrieval change is about to merge with no test evidence.
- Directories like `evals/`, `golden/`, `datasets/*.jsonl`, or files named `judge_*.py`, `*.eval.ts`.
- User phrases: "is the new model better", "how do we know it works", "quality dropped", "LLM as a judge", "benchmark our agent".
- Production complaints about AI output with no reproducible test case.
- Agent or RAG features shipped without a pass-rate metric.

## Workflow

1. Define what good means per task as 3-6 observable criteria; write them down before collecting data.
2. Build a golden set: 50-200 cases from real traffic, labeled failures, edge cases, and adversarial inputs.
3. Choose scorers per criterion, cheapest first: code checks, then reference match, then judge.
4. Calibrate any judge against 30-50 human labels; iterate until agreement is acceptable.
5. Run the baseline and record scores, cost, and latency per case.
6. Gate changes: fast deterministic subset in CI on each PR, full judged suite nightly and before release.
7. Feed production: sample live traffic, score it online, and promote failures into the golden set.
8. Review scores alongside a sample of raw outputs every cycle; metrics drift from meaning.

## Golden set rules

- Each case: id, input, optional context, expected output or rubric notes, tags (task, difficulty, source).
- Balance by slice: languages, user types, lengths, rare but costly cases.
- Keep a held-out set you do not tune against.
- Version the dataset; never silently edit labels. Log why a label changed.
- Strip or synthesize PII before cases enter the repo.

## Scorer selection

| Criterion | Scorer | Notes |
| --- | --- | --- |
| Valid format, schema, length | Code assertion | Always run, near zero cost |
| Exact or set answers (labels, extraction) | Exact match, F1, accuracy | Normalize case and whitespace |
| Numeric answers | Tolerance check | Define tolerance per field |
| Similar to reference | Judge with reference, or embedding similarity as weak signal | Similarity alone is noisy |
| Open-ended quality (helpful, tone, complete) | LLM judge with rubric | Calibrate against humans |
| Grounded in sources | Faithfulness judge per claim | Pair with citation validation |
| Agent task completion | Environment state check | Check outcome, not transcript wording |
| Safety and policy | Classifier or judge plus red-team set | Track separately, zero-tolerance gates |

## Metrics by task type

| Task | Primary metrics |
| --- | --- |
| Classification, routing | Accuracy, macro F1, confusion matrix per class |
| Extraction | Field-level precision, recall, exact match |
| Summarization | Faithfulness, coverage of key points, length adherence |
| RAG QA | Recall@k, faithfulness, answer correctness, "not found" accuracy |
| Code generation | Tests pass rate, compiles, lint clean |
| Agents | Task success rate, steps, tool error rate, cost per task |
| Chat | Judge rubric scores, pairwise win rate vs baseline |

## LLM-as-judge

- Use a strong model different from, or at least independent of, the one being judged when feasible.
- Score one criterion per judge call with a short rubric and anchored scale (binary or 1-4 with definitions).
- Ask for brief reasoning before the verdict; parse the verdict with structured output.
- Provide the reference answer or source context when correctness matters.
- Check agreement with humans (percent agreement or a kappa statistic); recheck after changing judge model or rubric.
- Watch for biases: length, position, self-preference, confident tone.

## Pairwise comparison

- Show baseline and candidate outputs for the same input; ask which better meets the rubric, allow tie.
- Run each pair twice with order swapped; count inconsistent verdicts as ties.
- Report win rate with a confidence interval; small sets need large margins to mean anything.

## CI regression gates

| Gate | Runs | Blocks merge when |
| --- | --- | --- |
| Smoke (20-50 cases, code scorers) | Every PR touching prompts, models, tools | Any hard assertion fails |
| Core (full set, judged) | Nightly and pre-release | Score drops beyond threshold vs main |
| Safety | Every release | Any policy failure |
| Cost and latency | Every release | p95 or cost per case exceeds budget |

- Cache model outputs by input hash plus config to cut cost on unchanged cases.
- Report per-slice deltas, not just the overall mean; regressions hide in slices.
- Set temperature low for evals and run noisy cases multiple times to measure variance.

## Anti-patterns

- Only judge-based scoring with no calibration against humans.
- Tuning prompts on the full golden set until it saturates, then trusting the number.
- Single overall score with no slices or failing examples attached.
- Evals that check transcript wording instead of whether the task got done.
- Treating a 2-point change on 40 cases as significant.

## Output

Hand back:
- Criteria definitions and the scorer chosen for each.
- Golden set location, size, slice breakdown, and versioning approach.
- Judge prompts with calibration results, if judges are used.
- Baseline scores, cost, latency, and a table of failing cases.
- CI gate config with thresholds and where results are reported.

## Suggest next

- `prompt-engineering` - to fix the failure categories the evals expose.
- `rag-pipeline` - when failures trace to retrieval rather than generation.
- `devops-cicd` - to wire eval gates into the pipeline.
- `observability` - to score sampled production traffic continuously.
