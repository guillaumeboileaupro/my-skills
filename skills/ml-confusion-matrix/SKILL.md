---
name: ml-confusion-matrix
description: Diagnose classification errors. Use when implementing, reviewing or reporting ML evaluation.
---

# Diagnose classification errors

## Definition
C[i,j] = count(y_true=i, y_pred=j)

## Workflow
Use rows=true and columns=predicted; fix label order; report raw counts and optional row-normalized rates; inspect error slices.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Check sum equals sample count; handle absent classes and zero rows; test known asymmetric matrix.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
