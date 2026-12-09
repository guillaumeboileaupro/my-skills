---
name: property-based-mutation-testing
description: Test invariants across generated inputs and assess test sensitivity with mutation testing.
---

# property-based-mutation-testing

## When to apply
Test invariants across generated inputs and assess test sensitivity with mutation testing. Apply proportionately to the project's risk, scope and existing conventions.

## Workflow
1. Derive properties from specifications
2. generate valid and invalid inputs with boundary cases
3. record seeds and minimized counterexamples
4. run targeted mutation testing
5. investigate surviving mutants and add meaningful assertions.

## Guardrails
- Do not equate random testing with proof; classify equivalent mutants and avoid arbitrary score targets.
- Preserve existing public contracts unless a change is authorized. Do not introduce unrelated refactors, dependencies or CI jobs.
- Use existing repository tooling and focused tests. Never fabricate results or bypass security checks.

## Completion criteria
Properties pass with reproducible configuration; meaningful surviving mutants resolved or documented.

## Evidence to report
List impacted files, requirement or risk addressed, design decisions, commands actually run, results and remaining limitations. Mark unavailable checks as not run; do not claim completion when mandatory evidence is missing.
