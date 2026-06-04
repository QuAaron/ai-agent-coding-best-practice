# Frontend Change Skill

Use this skill for UI, page, component, styling, interaction, state, and
client-side behavior changes.

## When To Use

Use this playbook for:

- Creating or modifying pages
- Creating or modifying React components
- Changing layout, styling, or responsive behavior
- Adding client-side interactions
- Updating feature-level UI state
- Wiring UI to existing APIs
- Fixing frontend bugs
- Improving accessibility or usability

For API contract changes, also use `docs/ai-coding/skills/api-change.md`.
For test-only work, also use `docs/ai-coding/skills/write-tests.md`.

## Required Context

Before editing, read:

- `docs/architecture.md`
- `docs/development.md`
- `docs/ai-coding/knowledge-map.md`
- Existing components near the affected area
- Existing tests or stories, if present

Inspect similar UI patterns before adding a new pattern.

## Implementation Checklist

### Scope

- Identify the page, feature, or component being changed.
- Confirm whether the change is shared or feature-specific.
- Keep business-specific UI inside the relevant feature folder.
- Use shared components only for genuinely reusable UI.

### Component Design

- Prefer small components with clear props.
- Keep state as local as possible.
- Avoid global state unless the state is truly shared.
- Avoid premature abstractions.
- Do not introduce a new design pattern when an existing one fits.

### TypeScript

- Use explicit types for exported props and public helpers.
- Prefer domain-specific types over broad `any` or loosely shaped objects.
- Avoid `any` unless there is a documented reason.
- Keep API response types aligned with `docs/api.md`.

### Styling

- Follow existing styling conventions.
- Keep layout responsive across supported viewport sizes.
- Avoid styling changes outside the requested scope.
- Do not introduce one-off visual patterns if a shared component or token exists.
- Ensure text fits in its container and does not overlap other UI.

### Accessibility

- Use semantic HTML where possible.
- Ensure interactive elements are keyboard accessible.
- Provide accessible names for icon-only buttons.
- Preserve visible focus states.
- Associate labels with form controls.
- Do not rely on color alone to communicate state.

### Data And State

- Handle loading, empty, success, and error states when data is involved.
- Avoid duplicating derived state unless necessary.
- Keep data fetching and transformation logic near existing project patterns.
- Do not silently swallow errors.

### User Experience

- Preserve existing user workflows unless the task changes them.
- Avoid unnecessary navigation or layout shifts.
- Use clear user-facing text.
- Do not add explanatory in-app text about implementation details.

## Validation Checklist

Run the most relevant checks available:

- Type check for TypeScript changes
- Lint for component or styling changes
- Unit tests for component logic
- Integration tests for feature behavior
- Build for routing, bundling, or framework changes

For visual or responsive changes, manually inspect the affected UI when a local
dev server or preview is available.

Check at least:

- Primary desktop viewport
- Narrow mobile viewport
- Loading state
- Empty state
- Error state
- Long text or dense data, if applicable

If visual inspection is not possible, state that clearly in the handoff.

## Common Risks

Watch for:

- Breaking shared components used by other features
- Changing layout globally through broad CSS selectors
- Introducing state that becomes stale
- Missing loading or error states
- Incorrect assumptions about API shape
- Accessibility regressions
- Components that only work for the happy path
- Unrelated formatting churn

## Handoff Template

Use this structure when summarizing frontend changes:

```md
Summary:
- Changed ...
- Updated ...

Validation:
- Ran ...
- Not run: ... because ...

Notes:
- Risk/assumption ...
```

Include screenshots or visual verification notes when the change is primarily
visual.
