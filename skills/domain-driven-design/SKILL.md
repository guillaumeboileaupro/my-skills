---
name: domain-driven-design
description: Model complex business domains and bounded contexts.
---

# domain-driven-design

## When to apply
Model complex business domains and bounded contexts. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Identify domain vocabulary, use cases and invariants with existing requirements
2. map bounded contexts and explicit translation boundaries
3. implement behavior in domain objects or functions
4. test domain rules independently.

## Guardrails
- Do not invent domain rules or impose aggregates on CRUD.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Glossary and context boundaries documented; invariant tests pass; no infrastructure dependencies in domain.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
