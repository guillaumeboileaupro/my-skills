---
name: functional-core-imperative-shell
description: Separate deterministic computation from side effects.
---

# functional-core-imperative-shell

## When to apply
Separate deterministic computation from side effects. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Identify I/O, time, randomness and mutation
2. pass explicit inputs into pure functions
3. return results or effect descriptions
4. execute effects in shell
5. test core deterministically and shell integration separately.

## Guardrails
- Do not hide global state or pretend external calls are pure; preserve transaction semantics.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Core deterministic for identical inputs; effects isolated; error paths tested.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
