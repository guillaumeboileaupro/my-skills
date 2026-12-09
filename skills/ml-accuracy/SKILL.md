---
name: ml-accuracy
description: Evaluate classification accuracy. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate classification accuracy

## Definition
(TP+TN)/N; multiclass: correct/N

## Workflow
Compare against majority baseline; report class support and balanced accuracy when imbalanced.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Empty dataset undefined; test all-correct, all-wrong and majority-only predictions.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
