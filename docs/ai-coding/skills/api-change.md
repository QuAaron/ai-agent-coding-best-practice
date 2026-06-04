# API Change Skill

Use this skill for API contracts, client integrations, request and response
types, data fetching, mutations, and cross-boundary behavior.

## When To Use

Use this playbook for:

- Adding or modifying API clients
- Changing request or response types
- Updating endpoint paths, methods, headers, or query parameters
- Wiring UI to backend data
- Changing error handling for API calls
- Adding mocks, fixtures, or integration tests
- Updating documentation for API behavior

If the change affects UI, also use `docs/ai-coding/skills/frontend-change.md`.
If the change affects tests, also use `docs/ai-coding/skills/write-tests.md`.

## Required Context

Before editing, read:

- `docs/api.md`
- `docs/architecture.md`
- `docs/development.md`
- `docs/ai-coding/knowledge-map.md`
- Existing API client code
- Existing API types, mocks, fixtures, and tests

Do not infer API contracts from naming alone. Prefer documented contracts,
existing types, tests, and real integration code.

## Contract Rules

- Treat API contracts as shared boundaries.
- Do not change public request or response shapes unless the task requires it.
- Preserve backward compatibility unless a breaking change is explicitly approved.
- Keep runtime behavior aligned with TypeScript types.
- Update `docs/api.md` when public API behavior changes.
- Update all affected call sites when a contract changes.

When a contract is ambiguous, state the assumption and prefer the smallest
compatible change.

## Implementation Checklist

### Request Shape

- Confirm endpoint path, method, headers, query parameters, and body shape.
- Avoid sending undefined or unintended fields.
- Preserve required authentication or authorization headers.
- Validate or normalize user input before sending when appropriate.

### Response Shape

- Define or update response types close to existing project conventions.
- Handle optional and nullable fields explicitly.
- Do not assume arrays or objects are always non-empty.
- Avoid using `any` for API responses.

### Error Handling

- Handle network errors.
- Handle non-2xx responses.
- Preserve useful error messages for users or logs.
- Avoid leaking sensitive details into user-facing text.
- Do not silently swallow errors unless the behavior is intentional and documented.

### Loading And State

- Represent loading, success, empty, and error states when data affects UI.
- Avoid stale data after mutations.
- Keep optimistic updates conservative unless the project already supports them.
- Ensure retries, polling, or caching follow existing patterns.

### Compatibility

- Check for affected consumers before changing shared types.
- Preserve legacy fields if existing code still depends on them.
- Use additive changes when possible.
- Avoid renaming fields without migration.

### Security And Privacy

- Do not log secrets, tokens, credentials, or sensitive user data.
- Do not expose internal errors directly to users.
- Treat auth, permissions, billing, and production data as high-risk areas.
- Confirm data access boundaries when adding or changing API calls.

## Validation Checklist

Run the most relevant checks available:

- Type check for request, response, or call-site changes
- Unit tests for client helpers and data transforms
- Integration tests for API flows
- UI tests for data-driven behavior
- Build for framework or bundling changes

When possible, validate:

- Success response
- Empty response
- Error response
- Loading state
- Permission or auth failure, if relevant

If real API validation is not possible, use documented contracts, mocks, or
fixtures and state the limitation.

## Documentation Checklist

Update `docs/api.md` when changing:

- Endpoint behavior
- Request parameters
- Response fields
- Error codes
- Auth requirements
- Rate limits or retry behavior
- Backward compatibility guarantees

Keep examples small and concrete.

## Common Risks

Watch for:

- Hallucinated endpoint names or fields
- Type definitions that do not match runtime behavior
- Breaking existing consumers
- Missing empty or error states
- Swallowed API failures
- Leaking sensitive data through logs or UI
- Over-fetching data
- Duplicating API clients instead of using existing ones

## Handoff Template

Use this structure when summarizing API changes:

```md
Summary:
- Changed ...
- Updated ...

Contract:
- Request: ...
- Response: ...
- Compatibility: ...

Validation:
- Ran ...
- Not run: ... because ...

Notes:
- Risk/assumption ...
```
