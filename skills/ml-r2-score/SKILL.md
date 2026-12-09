---
name: ml-r2-score
description: Evaluate regression relative to mean baseline. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate regression relative to mean baseline

## Definition
1 - sum((y-yhat)^2)/sum((y-mean(y))^2)

## Workflow
Report MAE/RMSE too; explain negative scores; compare held-out predictions with appropriate baseline.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Constant targets and fewer than two samples require explicit undefined policy; test perfect, mean baseline and worse-than-baseline predictions.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
