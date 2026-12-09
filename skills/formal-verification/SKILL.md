---
name: formal-verification
description: Prove critical properties against explicit specifications when risk warrants it.
---

# formal-verification

## When to apply
Prove critical properties against explicit specifications when risk warrants it. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Define system model, assumptions, safety and liveness properties as applicable
2. choose model checking, SMT or proof assistant
3. check model and implementation correspondence
4. investigate counterexamples
5. record tool version, bounds and proof artifacts.

## Guardrails
- Never claim universal correctness from bounded checks or unverified assumptions; distinguish proof, testing and model checking.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Each claimed property has reproducible evidence and stated assumptions; unresolved properties explicitly marked unproven.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
