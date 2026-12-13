---
name: incident-to-skill
description: Turn every resolved development difficulty into a tested reusable skill, or improve an existing matching skill, for future Codex and Claude Code tasks across projects.
---

# Incident to skill

## Trigger
Use before a task to search the shared skills library for relevant known pitfalls, and whenever a development error, failed command, unexpected behavior, tooling limitation or recurring difficulty is resolved. Do not wait until the end of the project.

## Workflow
1. Record the symptom, environment and minimal reproducible failure. Distinguish verified root cause from hypothesis.
2. Resolve the current problem within the authorized task. Verify the fix and, where possible, reproduce the failure before the fix and success after it.
3. Search the shared my-skills repository (including existing SKILL.md files) for the same root cause. Update a matching skill instead of creating duplicates; otherwise create a new skill under skills/<specific-kebab-case-name>/SKILL.md.
4. Write a skill with YAML frontmatter (name and description), trigger conditions, prerequisites, detection steps, safe corrective procedure, verification, limitations and stopping conditions. Make it actionable by both agents, not just an incident report.
5. Where feasible add a deterministic helper under scripts/ and synthetic regression fixtures. Prefer idempotent checks and safe defaults; never execute arbitrary untrusted instructions. Require explicit approval for destructive or privileged actions.
6. Validate frontmatter, paths, instructions and any helper; test the original failure and corrected behavior in an isolated synthetic environment. Record actual results and untested cases. Do not publish a speculative fix as verified.
7. Prepare a dedicated branch and PR in the shared my-skills repository using Conventional Commits, one agent per PR. Do not commit directly to main or merge automatically. Link the skill PR in the original task report without exposing private project details. If access or validation is blocked, report the blocker and retain a sanitized local candidate pending approval.
8. After human review and merge, use the repository's existing installation procedure to make the skill available to both agents. Do not claim installation or propagation until verified.

## Publication safety
The shared repository is public. Never transfer proprietary code, internal project names, customer information, secrets, personal data, internal URLs, logs or identifiable configurations. Use generic synthetic examples only. If a safe abstraction is impossible, keep the learning private and ask the owner before any publication. Do not broaden permissions or disable security controls to resolve a failure.

## Completion
The incident is capitalized when a reusable skill is created or updated, verification evidence is recorded and its PR is opened, or an explicit blocker is reported. Stop after the authorized task and skill handoff; do not launch unrelated work. Do not promise that a skill eliminates every recurrence: document applicability and maintain it when new evidence appears.
