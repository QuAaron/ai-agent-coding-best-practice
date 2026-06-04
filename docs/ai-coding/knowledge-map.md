# Knowledge Map

This document routes AI agents and developers to the right source of truth for
common tasks. Use it before relying on general model knowledge.

## Source Priority

When sources disagree, prefer them in this order:

1. Explicit product, issue, or user requirements
2. Existing code and tests in this repository
3. Repository documentation in `docs/`
4. Team conventions and architecture decisions
5. Official framework, library, or platform documentation
6. AI model assumptions

If an important source is missing or stale, call it out and update it when the
task scope allows.

## Core Documents

Use these documents for general orientation:

| Need | Source |
| --- | --- |
| Project architecture | `docs/architecture.md` |
| Local development commands | `docs/development.md` |
| API contracts | `docs/api.md` |
| AI usage policy | `docs/ai-coding/policy.md` |
| AI-assisted workflow | `docs/ai-coding/workflow.md` |
| Task-specific playbooks | `docs/ai-coding/skills/` |

## Task Routing

| Task | Read First | Then Inspect |
| --- | --- | --- |
| New UI or page change | `docs/architecture.md`, `docs/ai-coding/skills/frontend-change.md` | Related files under `src/pages/`, `src/features/`, `src/components/` |
| Shared component change | `docs/architecture.md`, `docs/development.md` | `src/components/`, existing component tests |
| Feature-specific change | `docs/architecture.md` | Matching folder under `src/features/` |
| API integration change | `docs/api.md`, `docs/ai-coding/skills/api-change.md` | API clients, types, mocks, integration tests |
| Type or model change | `docs/api.md`, `docs/architecture.md` | `src/types/`, feature-level `types.ts`, affected call sites |
| Test creation or update | `docs/development.md`, `docs/ai-coding/skills/write-tests.md` | Existing tests near the changed code |
| CI or build failure | `docs/development.md`, `docs/ai-coding/skills/fix-ci.md` | Failing command output, config files, recent changes |
| Dependency change | `docs/development.md` | `package.json`, lockfile, related imports and build config |
| Documentation change | Relevant existing docs | Code or commands being documented |
| Security-sensitive change | `docs/ai-coding/policy.md`, relevant architecture docs | Auth, permission, data, or infrastructure code involved |

## Code Area Map

Expected code organization:

| Area | Purpose |
| --- | --- |
| `src/app/` | App shell, routing, providers, global setup |
| `src/pages/` | Route-level page components |
| `src/features/` | Business feature modules |
| `src/components/` | Shared reusable UI components |
| `src/hooks/` | Shared React hooks |
| `src/lib/` | Shared utilities, clients, environment helpers |
| `src/styles/` | Global styles and design tokens |
| `src/types/` | Shared TypeScript types |
| `src/test/` | Test setup and shared test utilities |
| `tests/e2e/` | End-to-end tests |

This project may not contain all areas yet. Add folders only when the project
needs them.

## Documentation Area Map

| Area | Purpose |
| --- | --- |
| `docs/architecture.md` | Module boundaries, data flow, major decisions |
| `docs/development.md` | Setup, scripts, quality checks, local workflows |
| `docs/api.md` | API contracts, request and response shapes, integration rules |
| `docs/ai-coding/policy.md` | Team rules for AI usage |
| `docs/ai-coding/workflow.md` | Standard AI-assisted development process |
| `docs/ai-coding/skills/` | Reusable task playbooks |
| `docs/ai-coding/evals/` | Evaluation cases for AI coding behavior |

## External Documentation

Use official documentation for framework or platform behavior when repository
docs and code are insufficient.

Prefer official sources for:

- TypeScript language behavior
- React behavior and APIs
- Vite configuration
- Testing libraries
- Browser platform APIs
- Security-sensitive platform behavior

When external documentation affects a decision, mention the source in the
handoff or pull request summary.

## Missing Knowledge

If a task needs knowledge that is not documented:

1. Infer from existing code only when the pattern is clear.
2. State the assumption explicitly.
3. Prefer a minimal change.
4. Suggest adding documentation if the knowledge is likely to be reused.

Examples of missing knowledge worth documenting:

- Feature ownership
- API compatibility rules
- Design system rules
- Authentication and permission rules
- Error handling conventions
- Logging and observability conventions
- Release or rollback procedures

## Maintenance

Update this map when:

- New major folders are added
- The project architecture changes
- New AI skills are introduced
- Documentation is moved or split
- Repeated AI mistakes reveal missing context
