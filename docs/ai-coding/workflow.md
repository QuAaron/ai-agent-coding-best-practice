# AI Coding Workflow

This workflow defines the standard process for AI-assisted development in this
repository. It is intended for both human developers and AI agents.

## Workflow Overview

Use this sequence for most engineering tasks:

1. Clarify the task
2. Gather context
3. Plan the change
4. Make focused edits
5. Validate the result
6. Review the diff
7. Summarize and hand off

Small tasks may compress these steps, but they should not skip context,
validation, or review entirely.

## 1. Clarify The Task

Before making changes, identify:

- The user request or issue being solved
- The expected behavior
- The affected feature, module, or workflow
- Any explicit constraints or non-goals
- Whether the task touches high-risk areas

Ask a concise clarifying question when:

- The expected behavior is ambiguous
- The change may affect public APIs or data contracts
- The task may delete data or user work
- Multiple implementation directions have meaningfully different tradeoffs

Do not ask for clarification when the repository context can answer the
question safely.

## 2. Gather Context

Read the smallest useful set of context before editing:

- Relevant documentation from `docs/`
- The knowledge map in `docs/ai-coding/knowledge-map.md`
- Existing code near the affected area
- Existing tests for the behavior being changed
- Similar implementations elsewhere in the repository

Prefer repository code and documentation over general AI knowledge.

For task-specific work, consult the matching skill:

- Frontend changes: `docs/ai-coding/skills/frontend-change.md`
- API changes: `docs/ai-coding/skills/api-change.md`
- Test work: `docs/ai-coding/skills/write-tests.md`
- CI failures: `docs/ai-coding/skills/fix-ci.md`

## 3. Plan The Change

For non-trivial work, define a short implementation plan before editing.

The plan should identify:

- Files or modules likely to change
- Behavior to preserve
- Tests or checks to run
- Known risks or assumptions

Prefer the smallest change that solves the request.

Avoid:

- Large unrelated refactors
- New dependencies without clear justification
- Rewriting stable code only to match AI preferences
- Changing public contracts unless the task requires it

## 4. Make Focused Edits

When editing:

- Follow existing naming, style, and architecture
- Keep changes scoped to the task
- Update tests with behavior changes
- Update documentation when commands, workflows, or contracts change
- Preserve user work and unrelated local changes
- Keep commits or pull requests reviewable

If new information invalidates the plan, pause and revise the plan before
continuing.

## 5. Validate The Result

Run the most relevant available checks.

Choose targeted checks first:

- Type check for TypeScript type or API changes
- Unit tests for local behavior changes
- Integration tests for cross-module behavior
- Lint for style and static analysis
- Build for packaging or framework-level issues

Run broader checks when:

- Shared code was modified
- Public APIs changed
- Configuration changed
- The change has a high blast radius
- The targeted check is insufficient

If validation cannot be run, document:

- Which check was skipped
- Why it could not be run
- What risk remains

## 6. Review The Diff

Before handing off, inspect the resulting diff.

Check for:

- Unrelated changes
- Debug code or temporary files
- Accidental formatting churn
- Overly broad abstractions
- Missing tests
- Missing documentation updates
- Security or privacy issues
- Behavior that differs from the request

For AI-assisted changes, be especially alert for hallucinated APIs, incorrect
assumptions, and plausible-looking code that is not supported by the project.

## 7. Summarize And Hand Off

The final handoff should include:

- What changed
- Which files were touched
- What validation was run
- Any validation that could not be run
- Remaining risks, assumptions, or follow-up work

Do not claim a test, build, or review was completed unless it actually was.

## High-Risk Workflow

For high-risk changes, add extra checkpoints.

High-risk areas include:

- Authentication and authorization
- Payments and billing
- Production or customer data
- Secrets and credentials
- Security-sensitive infrastructure
- Database migrations and irreversible data changes
- Public APIs and backward compatibility

For these tasks:

1. Identify the risk before editing.
2. Gather authoritative documentation.
3. Prefer an explicit implementation plan.
4. Keep the change as small as possible.
5. Add or update tests where practical.
6. Clearly state the risk in the handoff.
7. Recommend human review before merge.

## Review-Only Workflow

When asked to review code, do not rewrite the code by default.

Prioritize findings in this order:

1. Correctness bugs
2. Security or privacy risks
3. Behavioral regressions
4. Missing tests
5. Maintainability issues
6. Style issues

A review should include file paths and specific reasoning. If no issues are
found, say so and mention any remaining test or context gaps.

## Debugging Workflow

When debugging a failure:

1. Capture the exact failing command or behavior.
2. Read the error output carefully.
3. Identify the smallest likely cause.
4. Inspect related code and recent changes.
5. Make the smallest useful fix.
6. Re-run the failing check.
7. Summarize the root cause and verification.

Do not mask a failure by weakening tests, suppressing errors, or removing checks
unless the task explicitly requires that and the reason is documented.

## Documentation Workflow

When updating documentation:

- Keep docs aligned with actual code and commands
- Prefer concrete examples over vague guidance
- Link to authoritative files when possible
- Remove or update stale guidance
- Avoid documenting aspirational behavior as if it already exists

Documentation changes should be reviewable like code changes.
