---
name: tdd-bdd
description: Implement behavior using test-first development and executable acceptance criteria.
---

# tdd-bdd

## When to apply
Implement behavior using test-first development and executable acceptance criteria. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Derive Given/When/Then scenarios from requirements
2. write a focused failing test and verify expected failure
3. implement minimal behavior
4. refactor with green tests
5. cover negative cases.

## Guardrails
- Do not weaken tests to pass or claim red-green history without evidence.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Acceptance criteria mapped to tests; red and green evidence recorded where feasible; regression tests pass.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
