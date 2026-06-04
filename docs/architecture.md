# Architecture

This document defines the default architecture for this TypeScript web
application. Keep it updated as the project grows.

## Goals

The architecture should make the app:

- Easy to understand
- Easy to test
- Safe to change
- Friendly to AI-assisted development
- Consistent across features

Prefer clear module boundaries over clever abstractions.

## Expected Directory Structure

The project will use this structure when application code is added:

```txt
src/
  app/
    App.tsx
    routes.tsx
    providers.tsx

  pages/
    HomePage.tsx
    SettingsPage.tsx

  features/
    example-feature/
      components/
      hooks/
      api.ts
      types.ts
      utils.ts

  components/
    Button.tsx
    Modal.tsx
    FormField.tsx

  hooks/
    useDebounce.ts
    useLocalStorage.ts

  lib/
    http.ts
    logger.ts
    env.ts

  styles/
    globals.css

  types/
    common.ts

  test/
    setup.ts

tests/
  e2e/
```

Add folders only when they are needed.

## Directory Responsibilities

| Directory | Responsibility |
| --- | --- |
| `src/app/` | Application shell, routes, providers, and global composition |
| `src/pages/` | Route-level page components |
| `src/features/` | Business feature modules with feature-specific UI, hooks, API calls, and types |
| `src/components/` | Shared reusable UI components used by multiple features |
| `src/hooks/` | Shared reusable React hooks |
| `src/lib/` | Framework-independent utilities, clients, logging, environment helpers |
| `src/styles/` | Global styles, design tokens, and CSS entry points |
| `src/types/` | Shared TypeScript types used across features |
| `src/test/` | Test setup and shared test utilities |
| `tests/e2e/` | End-to-end tests for critical workflows |

## Module Boundaries

Feature modules should be self-contained by default.

A feature may contain:

- Feature-specific components
- Feature-specific hooks
- Feature-specific API clients or adapters
- Feature-specific types
- Feature-specific utilities
- Feature-specific tests

Shared code should move out of a feature only when at least two features need
it or when there is a clear architectural reason.

Avoid importing from one feature into another feature. If two features need the
same behavior, extract the shared piece into `src/components/`, `src/hooks/`,
`src/lib/`, or `src/types/`.

## Dependency Direction

Prefer this dependency direction:

```txt
pages -> features -> shared components/hooks/lib/types
app -> pages/features/shared
shared -> no feature imports
```

Rules:

- `src/app/` may compose pages, providers, routes, and shared infrastructure.
- `src/pages/` may import features and shared code.
- `src/features/*` may import shared code.
- Shared code must not import feature-specific code.
- Feature modules should not depend on other feature modules by default.

## Component Guidelines

Use route pages for layout and workflow composition.

Use feature components for business-specific UI.

Use shared components for reusable primitives or patterns.

Components should:

- Have clear props
- Keep state local when possible
- Avoid hidden side effects
- Render loading, empty, and error states when applicable
- Preserve accessibility basics

Avoid turning every UI element into a shared component too early.

## State Management

Start with local component state and feature-level hooks.

Introduce broader state management only when:

- Multiple distant parts of the app need the same state
- State must persist across routes
- Server cache management becomes complex
- There is a clear testability or maintainability benefit

Keep derived state computed when possible instead of storing duplicated values.

## API Integration

API integration should follow `docs/api.md`.

Default rules:

- Keep API request and response types explicit.
- Keep API clients close to the feature when they are feature-specific.
- Move API helpers to `src/lib/` only when they are shared infrastructure.
- Do not let UI components depend on raw transport details.
- Handle loading, empty, and error states in user-facing flows.

## Error Handling

Error handling should be explicit and user-aware.

Prefer:

- Typed or structured errors where practical
- Useful user-facing messages
- Developer-facing logs that avoid sensitive data
- Recovery paths for expected failures

Avoid swallowing errors silently.

## Styling Architecture

The project should use a consistent styling approach.

Until a design system is defined:

- Keep global styles minimal.
- Prefer component-local styling patterns already used in the project.
- Avoid broad selectors that affect unrelated components.
- Keep responsive behavior intentional.
- Ensure text does not overlap or overflow its container.

When a design system or component library is adopted, document it here.

## Testing Architecture

Testing guidance lives in `docs/ai-coding/skills/write-tests.md`.

Default expectations:

- Unit test pure logic and important small behaviors.
- Component test user-facing interactions.
- Integration test cross-module behavior when risk justifies it.
- End-to-end test critical workflows.
- Add regression tests for bugs when practical.

## AI-Friendly Architecture Rules

To make the project safer for AI-assisted development:

- Keep feature boundaries obvious.
- Keep file names descriptive.
- Document non-obvious decisions.
- Prefer explicit types and contracts.
- Avoid hidden global behavior.
- Keep tests close to the behavior they protect.
- Update this document when architecture changes.

## Change Guidance

When adding a new feature:

1. Create a folder under `src/features/<feature-name>/`.
2. Keep feature-specific code inside that folder.
3. Add a route-level page under `src/pages/` only when the feature has a route.
4. Extract shared code only after reuse is clear.
5. Add tests according to risk and behavior.
6. Update docs when architecture, commands, or public behavior changes.
