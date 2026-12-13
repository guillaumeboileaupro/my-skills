---
name: testing-pyramid
description: Choose cost-effective unit, integration and end-to-end coverage.
---

# testing-pyramid

## When to apply
Choose cost-effective unit, integration and end-to-end coverage. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Map risks and critical flows
2. use unit tests for logic, integration tests for boundaries, and E2E for critical journeys
3. isolate fixtures and external dependencies
4. run impacted tests and relevant CI checks.

## Guardrails
- No fixed universal ratios; avoid redundant brittle E2E and coverage-only targets.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Critical risks covered; tests reproducible; failures actionable; skipped tests disclosed.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
