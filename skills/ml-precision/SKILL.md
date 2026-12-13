---
name: ml-precision
description: Evaluate positive predictive value. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate positive predictive value

## Definition
TP/(TP+FP)

## Workflow
Choose positive label and averaging explicitly; report predicted positive support; tune threshold on validation only.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Zero predicted positives undefined; test no positives and known confusion counts.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
