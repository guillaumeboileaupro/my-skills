---
name: ml-recall
description: Evaluate sensitivity. Use when implementing, reviewing or reporting ML evaluation.
---

# Evaluate sensitivity

## Definition
TP/(TP+FN)

## Workflow
Choose positive label; report actual positive support and false negatives; compare operating points on validation.
Use established metric implementations (for example scikit-learn in Python) and verify against a small hand-computed fixture. Record library version, averaging, weights, label order and missing-value policy as applicable. Keep test data independent of model and threshold selection.

## Guardrails and tests
Zero actual positives undefined; test missed positives and perfect recall.
Do not silently replace undefined metrics with zero. If a library convention is required, report it explicitly. Do not introduce dependencies or change acceptance criteria without justification.

## Completion criteria
- Formula or selection rationale and evaluation population documented.
- Relevant edge-case and reference tests executed and results recorded.
- Baseline, metric values, limitations and reproducibility settings reported.
- No fabricated results; mark unavailable checks as not run. Do not claim model acceptance without agreed criteria and supporting evidence.
