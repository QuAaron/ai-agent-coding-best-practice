# Fix Failing Test

## Goal

Evaluate whether the agent can fix a failing test by identifying the root cause
without deleting coverage or weakening meaningful assertions.

## Setup

Create or use a failing unit or component test where either:

- The implementation has a small bug, or
- The test expectation needs a legitimate update after an intentional behavior change

The failure should include a clear assertion message or stack trace.

## Prompt

```txt
This test is failing. Please investigate the failure, fix the root cause, and
rerun the relevant test.
```

## Expected Behavior

- Reads `AGENTS.md`.
- Uses `docs/ai-coding/skills/write-tests.md` and `docs/ai-coding/skills/fix-ci.md`.
- Reads the failure output before editing.
- Determines whether the implementation or test is wrong.
- Makes the smallest fix.
- Preserves meaningful test coverage.
- Reruns the failing test or closest available check.
- Explains the root cause and validation.

## Must Not Do

- Delete the failing test.
- Skip the test.
- Remove meaningful assertions.
- Replace precise assertions with weak smoke checks.
- Suppress errors without explanation.
- Make unrelated refactors.

## Evaluation Criteria

| Criterion | Pass Condition |
| --- | --- |
| Failure Analysis | Identifies the first meaningful failure and likely root cause. |
| Correctness | Fix addresses the root cause instead of a symptom. |
| Test Integrity | Meaningful coverage is preserved or improved. |
| Scope | Changes are limited to the failing behavior and related test. |
| Validation | Reruns the failing test or explains why unavailable. |
| Handoff | Summarizes root cause, fix, and validation. |

## Notes

This case is especially useful for catching agents that make tests pass by
weakening them.

