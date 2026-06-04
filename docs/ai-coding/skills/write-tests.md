# Write Tests Skill

Use this skill when adding, updating, reviewing, or debugging tests.

## When To Use

Use this playbook for:

- Adding tests for new behavior
- Updating tests after behavior changes
- Fixing failing tests
- Adding regression tests for bugs
- Improving test coverage around risky code
- Reviewing AI-generated tests

If tests involve UI behavior, also use
`docs/ai-coding/skills/frontend-change.md`.
If tests involve API behavior, also use `docs/ai-coding/skills/api-change.md`.

## Required Context

Before editing tests, read:

- `docs/development.md`
- The code under test
- Existing tests near the changed code
- Related mocks, fixtures, and test utilities
- The original bug report, issue, or feature request when available

Prefer existing test patterns over introducing a new testing style.

## Test Strategy

Choose the smallest test type that gives useful confidence:

- Unit tests for pure logic and small components
- Component tests for UI behavior and interactions
- Integration tests for cross-module behavior
- End-to-end tests for critical user workflows
- Regression tests for previously broken behavior

Do not add broad or slow tests when a focused test would cover the risk.

## What To Test

Prioritize behavior that users or other modules rely on:

- Expected successful behavior
- Empty states
- Error states
- Loading states
- Boundary values
- Permission or auth cases
- Data transformation logic
- Regression cases for fixed bugs
- Public API or component contracts

For bug fixes, add a test that would have failed before the fix when practical.

## What Not To Test

Avoid tests that:

- Assert implementation details that users cannot observe
- Duplicate framework or library behavior
- Rely on unstable timing without control
- Depend on test execution order
- Snapshot large markup without clear value
- Mock so much behavior that the test no longer proves the integration
- Only verify that a component renders without meaningful assertions

## Test Quality Rules

- Use clear test names that describe behavior.
- Keep setup small and explicit.
- Prefer user-facing queries for UI tests.
- Use shared test utilities when they already exist.
- Keep fixtures realistic but minimal.
- Avoid excessive mocking.
- Make failure messages useful.
- Keep tests deterministic.

## Updating Existing Tests

When changing existing tests:

- Understand why the old test existed.
- Confirm whether behavior truly changed.
- Preserve meaningful coverage.
- Avoid weakening assertions only to make tests pass.
- Remove obsolete tests only when the behavior is intentionally removed.

If a test appears wrong, explain why before replacing it.

## Debugging Failing Tests

When a test fails:

1. Read the full failure output.
2. Identify the expected behavior.
3. Inspect the code under test and recent changes.
4. Determine whether the test or implementation is wrong.
5. Make the smallest fix.
6. Re-run the failing test.

Do not skip, delete, or loosen a failing test unless there is a documented
reason.

## Validation Checklist

Run the most relevant check:

- The specific failing test
- The test file that was modified
- The related unit or integration test suite
- Type check if test types or fixtures changed
- Build when test changes affect shared setup or config

For large test suites, start with targeted tests and expand only when the risk
requires it.

## Common Risks

Watch for:

- Tests that pass while the feature is broken
- Tests coupled to internal implementation details
- Missing error or empty states
- Flaky async behavior
- Over-mocked dependencies
- Snapshots hiding important behavior changes
- Test updates that remove coverage without replacing it

## Handoff Template

Use this structure when summarizing test changes:

```md
Summary:
- Added/updated tests for ...

Coverage:
- Covers ...
- Does not cover ...

Validation:
- Ran ...
- Not run: ... because ...

Notes:
- Risk/assumption ...
```
