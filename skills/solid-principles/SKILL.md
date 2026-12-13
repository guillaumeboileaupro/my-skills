---
name: solid-principles
description: Apply SOLID when designing or refactoring modules.
---

# solid-principles

## When to apply
Apply SOLID when designing or refactoring modules. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Identify actual change axes (SRP)
2. extend stable behavior through appropriate composition (OCP)
3. test substitutability and contracts (LSP)
4. keep interfaces consumer-specific (ISP)
5. invert dependencies at volatile boundaries (DIP).

## Guardrails
- Avoid speculative interfaces, inheritance and one-class-per-function dogma.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Behavior preserved; dependency direction checked; each abstraction has a concrete justification.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
