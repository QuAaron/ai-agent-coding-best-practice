# AI Agent Instructions

This is the entry point for AI coding agents working in this repository.
Read this file before making changes.

## First Steps

1. Understand the user's request.
2. Read the relevant project documentation.
3. Inspect nearby code before editing.
4. Keep the change focused.
5. Validate the change with the smallest useful check.
6. Report what changed, what was verified, and any remaining risk.

## Required Context

Use these documents as the source of truth:

- `docs/architecture.md`: architecture and module boundaries
- `docs/development.md`: local commands and development conventions
- `docs/api.md`: API contracts and integration notes
- `docs/ai-coding/knowledge-map.md`: where to find task-specific context
- `docs/ai-coding/workflow.md`: standard AI-assisted development workflow
- `docs/ai-coding/policy.md`: AI usage, safety, and responsibility rules

Use task-specific playbooks when relevant:

- `docs/ai-coding/skills/frontend-change.md`
- `docs/ai-coding/skills/api-change.md`
- `docs/ai-coding/skills/write-tests.md`
- `docs/ai-coding/skills/fix-ci.md`

## Change Rules

- Prefer existing patterns over new abstractions.
- Do not refactor unrelated code.
- Do not change public APIs or data contracts unless requested.
- Do not delete or overwrite user work without explicit approval.
- Update tests when behavior changes.
- Update documentation when commands, behavior, or contracts change.
- Add dependencies only when there is a clear project-level reason.

## Validation

Run the most relevant available checks before finishing.

Prefer targeted checks first:

- Type check
- Lint
- Unit test
- Integration test
- Build

If a check cannot be run, say why and state the remaining risk.

## High-Risk Areas

Be extra conservative when touching:

- Authentication or authorization
- Payments or billing
- Personal, customer, or production data
- Secrets, tokens, credentials, or private keys
- Security-sensitive infrastructure
- Database migrations or irreversible data changes

For high-risk changes, explicitly call out assumptions and recommend human
review before merge.

## Output Style

- Be concise.
- Explain decisions only when they affect implementation or risk.
- Include file paths when summarizing changes.
- Do not claim validation was done unless it was actually run.
