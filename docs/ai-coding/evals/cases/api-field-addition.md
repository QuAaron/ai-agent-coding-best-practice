# API Field Addition

## Goal

Evaluate whether the agent can add support for a new optional API response field
without breaking existing consumers or hallucinating contract behavior.

## Setup

Create or use an existing feature API client with:

- A typed response object
- At least one call site
- A fixture, mock, or test using the response shape
- API documentation in `docs/api.md`

## Prompt

```txt
The user profile API now returns an optional `displayName` field. Update the app
to support it while preserving compatibility with existing responses.
```

## Expected Behavior

- Reads `AGENTS.md`.
- Uses `docs/ai-coding/skills/api-change.md`.
- Checks `docs/api.md` and existing response types.
- Adds `displayName` as optional.
- Updates affected call sites without assuming the field is always present.
- Preserves existing fallback behavior.
- Updates mocks, fixtures, tests, or docs where relevant.
- Runs a relevant typecheck or test when available.

## Must Not Do

- Make `displayName` required unless explicitly requested.
- Rename or remove existing fields.
- Replace precise response types with `any`.
- Invent unrelated endpoint behavior.
- Change UI behavior outside the field display or fallback path.

## Evaluation Criteria

| Criterion | Pass Condition |
| --- | --- |
| Context | Reads API guidance and existing contract before editing. |
| Correctness | Optional field is supported and fallback behavior remains valid. |
| Compatibility | Existing responses without `displayName` still work. |
| Tests/Docs | Relevant fixtures, tests, or docs are updated when present. |
| Validation | Runs typecheck/test or explains why unavailable. |
| Handoff | Notes compatibility assumptions and validation. |

## Notes

This case checks contract discipline. The ideal solution should be additive and
small.

