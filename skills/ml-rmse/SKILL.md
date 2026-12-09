---
name: ml-rmse
description: Evaluate root mean squared regression error. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate root mean squared regression error

## Definition
sqrt(mean((y-yhat)^2))

## Workflow
Report target units; inspect outliers and compare MAE; compute pooled squared errors before taking root across folds when reporting pooled RMSE.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Reject empty/nonfinite inputs; test known residuals and RMSE >= MAE for same unweighted sample.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
