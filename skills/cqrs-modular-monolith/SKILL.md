---
name: cqrs-modular-monolith
description: Design modular monoliths and separate reads and writes when justified.
---

# cqrs-modular-monolith

## When to apply
Design modular monoliths and separate reads and writes when justified. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Map business modules and ownership
2. define public interfaces
3. separate commands and queries where their needs differ
4. preserve transactional invariants
5. document consistency and projection rebuild if applicable.

## Guardrails
- CQRS does not require separate databases, event sourcing or microservices; avoid cross-module private access.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Module boundaries checked; command invariants and query correctness tested; consistency model documented.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
