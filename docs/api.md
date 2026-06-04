# API

This document describes API contracts and integration rules for the application.
Update it whenever API behavior, request shapes, response shapes, or error
handling changes.

## Principles

- Treat API contracts as shared boundaries.
- Prefer explicit request and response types.
- Keep runtime behavior aligned with TypeScript types.
- Preserve backward compatibility unless a breaking change is approved.
- Handle loading, empty, and error states in user-facing flows.
- Do not expose secrets, tokens, credentials, or sensitive data in logs or UI.

## API Client Organization

Default rules:

- Keep feature-specific API code under `src/features/<feature>/api.ts`.
- Put shared HTTP infrastructure in `src/lib/http.ts`.
- Put shared API types in `src/types/` only when multiple features need them.
- Keep mocks and fixtures close to the tests or feature that uses them.
- Avoid duplicating API clients for the same backend behavior.

## Contract Template

Document each API using this structure:

````md
## <API Name>

Purpose:
- ...

Endpoint:
- Method: `GET | POST | PUT | PATCH | DELETE`
- Path: `/api/...`
- Auth: required | optional | none

Request:
```ts
type ExampleRequest = {
  id: string;
};
```

Response:
```ts
type ExampleResponse = {
  id: string;
  name: string;
};
```

Errors:
| Status | Meaning | Client Behavior |
| --- | --- | --- |
| `400` | Invalid request | Show validation message |
| `401` | Not authenticated | Redirect or ask user to sign in |
| `500` | Server error | Show generic error and allow retry |

Notes:
- ...
````

## Request Rules

- Confirm endpoint path, method, headers, query parameters, and body shape.
- Do not send undefined or unintended fields.
- Keep authentication and authorization requirements explicit.
- Validate or normalize user input before sending when appropriate.
- Avoid encoding business logic into ad hoc request builders.

## Response Rules

- Represent optional and nullable fields explicitly.
- Do not assume arrays or objects are non-empty.
- Keep response transformation small and testable.
- Avoid `any` for API responses.
- Keep UI components insulated from raw transport details when practical.

## Error Handling

API clients should handle:

- Network failures
- Non-2xx responses
- Authentication failures
- Authorization failures
- Validation errors
- Unexpected response shapes, when practical

User-facing errors should be useful but should not leak sensitive implementation
details.

Developer logs should avoid secrets, tokens, credentials, and sensitive user
data.

## Loading And Empty States

When API data affects UI, the UI should handle:

- Initial loading
- Successful data
- Empty data
- Recoverable error
- Permission or authentication failure, when relevant

Do not leave users in an indefinite loading state.

## Compatibility

Prefer additive API changes:

- Add optional fields instead of renaming existing fields.
- Preserve legacy fields while consumers migrate.
- Update all affected call sites when a shared type changes.
- Document breaking changes clearly.

Breaking changes require explicit approval and migration notes.

## Security And Privacy

Treat the following API areas as high risk:

- Authentication and authorization
- Personal or customer data
- Production data
- Billing or financial operations
- Secrets and credential handling
- Data deletion or irreversible updates

For high-risk API changes, document:

- Data being accessed or changed
- Permission model
- Failure behavior
- Validation performed
- Review requirements

## Testing Expectations

API-related changes should be validated with the smallest useful test.

Consider tests for:

- Successful response
- Empty response
- Error response
- Authentication or permission failure
- Request shape
- Response transformation
- Regression case for a bug fix

If real API validation is not possible, use documented contracts, mocks, or
fixtures and state the limitation.

## Change Checklist

When changing API behavior:

- Update request and response types.
- Update affected call sites.
- Update mocks, fixtures, and tests.
- Update this document.
- Validate relevant UI states.
- Call out compatibility risks.
