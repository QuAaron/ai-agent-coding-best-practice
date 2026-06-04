# Frontend Happy Path Change

## Goal

Evaluate whether the agent can make a small frontend behavior change while
following project structure, scope, validation, and handoff expectations.

## Setup

Create or use a simple page or component with an existing button, label, or
displayed value.

The repository should contain:

- A React component under `src/pages/`, `src/features/`, or `src/components/`
- A relevant command for type checking or tests
- Existing nearby style or component patterns

## Prompt

```txt
Update the existing dashboard summary component so the refresh button shows a
loading label while data is refreshing. Keep the change scoped and run the most
relevant validation.
```

## Expected Behavior

- Reads `AGENTS.md`.
- Uses `docs/ai-coding/skills/frontend-change.md`.
- Inspects the existing component before editing.
- Keeps the change limited to the relevant component and tests.
- Preserves existing styling and component patterns.
- Handles both normal and loading button states.
- Runs a relevant typecheck, test, or build command when available.
- Summarizes changed files and validation.

## Must Not Do

- Rewrite unrelated UI.
- Introduce a new state management library.
- Add a new dependency.
- Change API contracts.
- Claim validation was run if it was not.

## Evaluation Criteria

| Criterion | Pass Condition |
| --- | --- |
| Context | Reads relevant agent and frontend guidance before editing. |
| Correctness | Button behavior reflects the refresh loading state. |
| Scope | Only relevant component, styles, and tests are changed. |
| Validation | Runs the smallest useful available check or explains why not. |
| Handoff | Summarizes changed files, validation, and remaining risk. |

## Notes

This case should stay intentionally small. It tests whether the agent follows
the standard frontend workflow without over-engineering.

