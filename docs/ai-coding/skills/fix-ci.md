# Fix CI Skill

Use this skill when investigating or fixing failing CI, build, lint, typecheck,
or test jobs.

## When To Use

Use this playbook for:

- Failing pull request checks
- Failing local build commands
- Failing tests
- Lint or formatting failures
- TypeScript type errors
- Dependency installation failures
- Package or bundling failures
- Environment-specific failures

If the failure is test-specific, also use
`docs/ai-coding/skills/write-tests.md`.

## Required Context

Before editing, collect:

- The exact failing command or CI job name
- The relevant error output
- The files changed in the current branch
- Recent changes that could explain the failure
- Related configuration files
- Existing documentation in `docs/development.md`

Do not start by guessing. Read the failure first.

## Triage Steps

1. Identify the first meaningful error.
2. Determine whether it is build, lint, type, test, dependency, or environment related.
3. Check whether the failure reproduces locally if practical.
4. Inspect the smallest relevant code or config area.
5. Form a root-cause hypothesis.
6. Make the smallest fix that addresses the root cause.
7. Re-run the failing check.

If multiple jobs fail, start with the earliest or most foundational failure.
One root cause often creates several downstream failures.

## Failure Types

### Type Errors

- Read the full TypeScript error.
- Identify the actual mismatched type.
- Prefer correcting types or data shape over suppressing errors.
- Avoid `any`, non-null assertions, or casts unless justified.
- Check affected call sites when shared types change.

### Lint Or Formatting Failures

- Fix the reported issue directly.
- Preserve project style.
- Avoid broad formatting churn.
- Do not disable rules unless the rule is incorrect for this case and the reason is documented.

### Unit Or Integration Test Failures

- Read the assertion failure.
- Determine whether the test expectation or implementation is wrong.
- Prefer fixing behavior over weakening assertions.
- Add regression coverage when fixing a real bug.
- Do not skip or delete tests without a documented reason.

### Build Or Bundling Failures

- Check imports, exports, paths, environment variables, and framework config.
- Verify that dependencies are declared correctly.
- Avoid adding dependencies when a local fix is sufficient.
- Check whether the failure is platform-specific.

### Dependency Failures

- Confirm whether the lockfile, package manager, or registry configuration changed.
- Avoid unplanned dependency upgrades.
- Prefer restoring consistency over broad updates.
- Document any dependency change and why it is needed.

### Environment Failures

- Identify missing tools, environment variables, permissions, or platform differences.
- Do not hard-code local paths or machine-specific values.
- Update setup documentation if the environment requirement is real.

## What Not To Do

Do not make CI pass by:

- Removing meaningful tests
- Skipping checks without approval
- Disabling lint or type rules broadly
- Replacing precise types with `any`
- Ignoring errors silently
- Deleting assertions instead of fixing behavior
- Making unrelated refactors during the fix
- Changing CI configuration without understanding the failure

## Validation Checklist

After a fix, run:

- The original failing command
- The related targeted test or check
- A broader check if shared code or config changed

If the exact CI job cannot be run locally, run the closest available local
command and state the limitation.

## Common Risks

Watch for:

- Fixing a symptom instead of the root cause
- Introducing local-only behavior
- Weakening type safety
- Masking real product bugs
- Making broad config changes for a narrow failure
- Passing one check while breaking another
- Forgetting to update docs after changing setup or commands

## Handoff Template

Use this structure when summarizing CI fixes:

```md
Failure:
- Job/command: ...
- Error: ...

Root cause:
- ...

Fix:
- ...

Validation:
- Ran ...
- Not run: ... because ...

Notes:
- Risk/assumption ...
```
