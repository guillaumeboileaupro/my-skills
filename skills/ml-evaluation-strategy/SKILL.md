---
name: ml-evaluation-strategy
description: Select and validate ML evaluation metrics. Use when implementing, reviewing or reporting ML evaluation.
---

# Select and validate ML evaluation metrics

## Definition
Choose primary metric from task, error costs and acceptance requirements before final testing.

## Workflow
Identify classification/regression/probabilistic task; define baseline and class support; split by group/time where needed; fit preprocessing only on training; tune on validation; freeze threshold and evaluate held-out test once; report uncertainty using appropriate bootstrap or repeated validation; log dataset version, split, seed, metric implementation and model version in existing tracking tools.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Check leakage, duplicate samples, imbalance, distribution shift and subgroup performance; never invent acceptance thresholds; distinguish statistical uncertainty from operational acceptance.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
