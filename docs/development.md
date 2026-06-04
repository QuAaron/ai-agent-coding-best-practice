# Development

This document describes local development conventions for this TypeScript web
application.

## Runtime

Expected stack:

- TypeScript
- React
- Vite
- Node.js
- npm

If the team standardizes on a specific Node.js or package manager version, add
it here and commit the relevant version files.

## Setup

Install dependencies:

```sh
npm install
```

Start the local development server:

```sh
npm run dev
```

Build the app:

```sh
npm run build
```

Preview the production build:

```sh
npm run preview
```

Run TypeScript checks:

```sh
npm run typecheck
```

## Scripts

Current scripts are defined in `package.json`.

| Script | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Type check and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run typecheck` | Run TypeScript without emitting files |

When new lint, test, format, or e2e commands are added, document them here.

## Package Management

Default package manager: npm.

Rules:

- Do not add dependencies without a clear project-level reason.
- Prefer built-in platform, framework, or existing project utilities first.
- Keep dependency changes focused and reviewable.
- Commit the lockfile when dependency installation creates one.
- Avoid broad dependency upgrades during unrelated work.

Before adding a dependency, consider:

- Is it already available through an existing dependency?
- Is the dependency actively maintained?
- Does it increase bundle size significantly?
- Does it affect security, privacy, licensing, or runtime behavior?

## Environment Variables

Environment variables should be documented before use.

Rules:

- Do not commit secrets.
- Use `.env.example` for required variable names without secret values.
- Prefix client-exposed Vite variables with `VITE_`.
- Treat all client-exposed variables as public.
- Keep production secrets in the approved secret management system.

If an environment variable is added, document:

- Name
- Purpose
- Required or optional
- Local development default, if any
- Whether it is exposed to the browser

## Code Style

Follow existing code style and nearby patterns.

Default TypeScript guidance:

- Use strict TypeScript.
- Avoid `any` unless there is a documented reason.
- Prefer explicit exported types.
- Keep functions small and purpose-driven.
- Prefer readable code over clever code.
- Avoid unrelated formatting churn.

Default React guidance:

- Prefer function components.
- Keep state local when practical.
- Keep side effects explicit.
- Prefer composition over inheritance or broad configuration.
- Keep user-facing behavior accessible.

## Testing

Testing strategy is defined in `docs/ai-coding/skills/write-tests.md`.

When test tooling is added, document:

- Unit test command
- Component test command
- Integration test command
- End-to-end test command
- Test setup files
- Mocking and fixture conventions

Until test tooling exists, AI agents and developers should still identify what
should be tested and state when validation is limited.

## Quality Checks

Before handing off a change, run the smallest relevant check.

Use broader checks when shared code, config, routing, or public behavior
changes.

Expected checks may include:

- `npm run typecheck`
- `npm run build`
- lint command, once added
- test command, once added
- e2e command, once added

Do not claim a check passed unless it was actually run.

## Local Development Guidelines

- Keep changes focused.
- Preserve unrelated local changes.
- Prefer existing project patterns.
- Update documentation when commands, setup, or behavior changes.
- Keep generated files out of version control unless explicitly required.
- Avoid machine-specific paths or assumptions.

## Debugging

When debugging locally:

1. Capture the exact failing command or behavior.
2. Read the full error output.
3. Identify whether the issue is code, type, lint, test, build, dependency, or environment related.
4. Make the smallest useful fix.
5. Re-run the failing check.
6. Document any setup or command changes.

## Pull Request Readiness

Before opening or merging a pull request:

- The change is scoped to the task.
- Relevant docs are updated.
- Relevant tests or checks were run.
- New dependencies are justified.
- Public API or behavior changes are described.
- High-risk areas receive explicit human review.

## AI Agent Notes

AI agents should:

- Read `AGENTS.md` before making changes.
- Use `docs/ai-coding/knowledge-map.md` to find context.
- Use task-specific skills under `docs/ai-coding/skills/`.
- Prefer targeted validation first.
- State skipped validation and remaining risk.
