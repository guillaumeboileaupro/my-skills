---
name: ml-f1-score
description: Evaluate harmonic mean of precision and recall. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate harmonic mean of precision and recall

## Definition
2TP/(2TP+FP+FN)

## Workflow
Report precision and recall alongside F1; specify binary, macro, micro or weighted averaging; use F-beta only with justified costs.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Zero denominator undefined; test asymmetric errors; do not confuse macro F1 with harmonic mean of macro precision and recall.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
