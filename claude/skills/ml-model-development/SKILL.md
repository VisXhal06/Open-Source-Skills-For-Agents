---
name: ml-model-development
description: Use when framing or building a classical ML or deep learning model, including baselines, train/validation/test splits, leakage, feature engineering, metric choice, model selection, error analysis, or reproducibility.
license: MIT
compatibility: claude-code, opencode
metadata:
  version: "1.0.0"
  pack: claude
---

# ML Model Development

A model is only as good as its framing, its split, and its metric. Beat a simple baseline honestly before reaching for anything complex.

## When to suggest this skill proactively

- Notebooks or scripts importing `sklearn`, `xgboost`, `lightgbm`, `catboost`, `torch`, `tensorflow`, `keras`, `jax`.
- Files like `train.py`, `features.py`, `model.ipynb`, `experiments/`, `config.yaml` with hyperparameters.
- User phrases: "predict churn", "build a classifier", "accuracy is 99%", "model works in notebook but not in prod", "which algorithm should I use".
- `train_test_split` on time-ordered or grouped data; scaling or encoding fit before the split.
- No fixed random seeds, no data version, results reported from a single run.

## Workflow

1. Frame the problem: decision the model supports, prediction target, prediction time, unit of prediction, cost of each error type.
2. Confirm ML is needed: try a rule or heuristic first and record its score.
3. Audit data: label quality, class balance, missingness, duplicates, time range, and what is known at prediction time.
4. Split correctly (see table) and lock the test set away.
5. Build baselines: majority or mean, simple rules, linear or logistic model.
6. Engineer features inside a pipeline fit only on training folds.
7. Try a strong default (gradient-boosted trees for tabular, pretrained models for text, images, audio).
8. Tune with cross-validation on train only; compare against baselines with variance across folds or seeds.
9. Run error analysis by slice; fix data and features before tuning further.
10. Evaluate once on the test set; document results, limits, and the model card.

## Problem framing checklist

- [ ] Target is defined precisely, with the label window and how labels are produced.
- [ ] Every feature is available at prediction time (no future information).
- [ ] Business metric and ML metric are linked (for example, precision at the review capacity).
- [ ] Error costs are asymmetric or not; threshold strategy is decided.
- [ ] Minimum useful performance is stated before training.

## Splits and leakage

| Data shape | Split | Why |
| --- | --- | --- |
| IID rows | Random stratified | Preserves class ratio |
| Time-dependent | Time-based, train past and test future; use expanding-window CV | Avoids peeking at the future |
| Groups (users, patients, devices) | Group k-fold | Same entity never in train and test |
| Small data | Repeated k-fold | Reduces variance in estimates |
| Duplicates or near-duplicates | Dedupe before split | Prevents memorization looking like skill |

Leakage signals: suspiciously high scores, a single feature dominating importance, features created after the outcome, preprocessing fit on all data, target encoding without out-of-fold computation.

## Feature engineering defaults

- Put all transforms in a pipeline object so train and serve share one code path.
- Tabular: impute plus missing-indicator, one-hot low-cardinality, target or hashed encoding (out-of-fold) for high-cardinality, log for skewed counts.
- Time: lags, rolling aggregates computed with strict cutoffs, calendar features.
- Text, images: start with pretrained embeddings or fine-tuning before handcrafted features.
- Trees do not need scaling; linear models and neural nets do.

## Metric choice

| Task | Metric | Watch out |
| --- | --- | --- |
| Balanced classification | Accuracy, F1, ROC-AUC | Accuracy misleads under imbalance |
| Imbalanced classification | PR-AUC, recall at fixed precision | Pick threshold on validation, not test |
| Probabilities used downstream | Log loss, squared-error probability score, calibration curve | Calibrate if needed |
| Regression | MAE, RMSE, MAPE | MAPE breaks near zero |
| Ranking, recommendations | nDCG@k, MAP, recall@k | Offline metrics need online validation |
| Forecasting | MASE, sMAPE, coverage of intervals | Compare against naive seasonal baseline |

## Model selection

| Data | Start with | Escalate to |
| --- | --- | --- |
| Tabular, under ~1M rows | Gradient-boosted trees | Ensembles, careful tuning |
| Text | Pretrained encoder or LLM embeddings plus linear head | Fine-tuning |
| Images, audio | Pretrained backbone, transfer learning | Full fine-tune, larger backbone |
| Sequences, time series | Lag features plus trees, or classical baselines | Sequence models when data is large |

Prefer the simpler model when scores are within noise; it is cheaper to serve and explain.

## Error analysis

- Slice metrics by segment, data source, time, and label confidence.
- Read 50 worst errors by hand; group them into causes (label noise, missing feature, distribution gap).
- Fix the largest cause, retrain, re-measure; repeat.
- Check fairness-relevant slices when predictions affect people.

## Reproducibility

- Fix seeds; log library versions, data snapshot hash, code commit, config, and metrics per run.
- Use an experiment tracker (open-source or hosted) and a data versioning approach.
- Keep training runnable from a single command with a config file, not notebook state.

## Anti-patterns

- Reporting test score after tuning on it.
- Oversampling before the split.
- Deep learning on small tabular data before trying trees.
- Choosing thresholds by default 0.5 when costs are asymmetric.
- One run, one seed, one number.

## Output

Hand back:
- Problem framing doc: target, prediction time, metric, error costs, success bar.
- Split strategy and leakage checks performed.
- Baseline vs candidate results table with variance.
- Error analysis summary with top failure causes and fixes.
- Reproducible training entry point and a short model card.

## Suggest next

- `mlops-deployment` - once the model beats the baseline and needs to serve traffic.
- `data-engineering-pipelines` - when features need reliable, scheduled computation.
- `data-analyst` - for exploratory analysis and explaining results to stakeholders.
- `test-suggester` - to add tests for feature code and pipeline invariants.
