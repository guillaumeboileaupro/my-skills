---
name: ml-mae
description: Evaluate absolute regression error. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate absolute regression error

## Definition
mean(abs(y-yhat))

## Workflow
Report target units and baseline; inspect residuals and subgroup errors; compare on identical samples.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Reject empty/nonfinite inputs or document missing policy; test perfect predictions and known residuals.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
