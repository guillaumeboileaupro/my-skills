---
name: ml-roc-auc
description: Evaluate ranking discrimination across thresholds. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate ranking discrimination across thresholds

## Definition
AUC = P(score_positive > score_negative) + 0.5 P(tie)

## Workflow
Use continuous scores, not hard labels; specify positive class and multiclass OvR/OvO averaging; report PR-AUC or average precision separately for rare positives.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Single-class evaluation undefined; test perfect, reversed and tied rankings; AUC does not measure calibration.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
