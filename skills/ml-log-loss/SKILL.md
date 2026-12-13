---
name: ml-log-loss
description: Evaluate probabilistic classification. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate probabilistic classification

## Definition
-mean(log(p_true_class)); binary: -mean(y log(p)+(1-y) log(1-p))

## Workflow
Use probabilities with explicit class order; validate range and row sums; document clipping epsilon and natural logarithm; assess calibration separately.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Test confident correct and incorrect predictions, zero probabilities and invalid distributions; do not silently normalize invalid inputs.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
