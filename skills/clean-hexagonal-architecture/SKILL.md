---
name: clean-hexagonal-architecture
description: Isolate domain and application logic from external infrastructure.
---

# clean-hexagonal-architecture

## When to apply
Isolate domain and application logic from external infrastructure. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Map use cases and dependencies
2. define ports at application boundaries
3. implement adapters for persistence, APIs and external services
4. compose dependencies at startup
5. test core with fakes and adapters with integration tests.

## Guardrails
- Avoid framework imports in the core and unnecessary layers for simple applications.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Dependency direction verified; core runs without infrastructure; adapter contracts tested.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
