---
name: design-by-contract
description: Specify and verify preconditions, postconditions and invariants.
---

# design-by-contract

## When to apply
Specify and verify preconditions, postconditions and invariants. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Define caller obligations, guarantees and persistent invariants
2. distinguish invalid external input from internal programming errors
3. enforce contracts with suitable types or runtime checks
4. test valid, invalid and boundary cases.

## Guardrails
- Never use removable assertions for security validation; do not silently weaken contracts.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Contracts trace to requirements; failure behavior and boundary tests pass.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
