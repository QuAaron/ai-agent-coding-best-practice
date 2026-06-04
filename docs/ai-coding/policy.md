# AI Coding Policy

This policy defines how the team may use AI coding tools in this repository.
It applies to code, tests, documentation, scripts, configuration, and any other
repository change assisted by AI.

## Core Principle

AI may assist development, but it does not own decisions.

The human developer who accepts, commits, or submits a change is responsible for
understanding it and for ensuring that it meets the team's quality, security,
and compliance standards.

## Allowed Uses

Team members may use approved AI tools to:

- Explore and explain existing code
- Draft implementation plans
- Generate or modify code
- Generate or update tests
- Debug build, lint, type, test, or CI failures
- Refactor code within an approved scope
- Draft documentation, release notes, and pull request summaries
- Review code for correctness, maintainability, and risk

AI output must be reviewed before it is accepted.

## Human Responsibility

Before submitting AI-assisted work, the human developer must:

- Understand the change and be able to explain it
- Confirm the change is scoped to the request
- Review generated code for correctness and maintainability
- Check for security, privacy, and data handling risks
- Run appropriate validation where practical
- Disclose meaningful AI assistance when required by team or company policy

Do not submit code that you cannot explain.

## Prohibited Uses

Do not use AI tools to:

- Upload secrets, credentials, private keys, access tokens, or certificates
- Upload customer data, production data, personal data, or confidential business data
- Circumvent security controls, access controls, reviews, or approvals
- Generate code intended to hide behavior from reviewers or monitoring systems
- Make irreversible production data changes without explicit human approval
- Replace required human review for high-risk changes

## High-Risk Changes

The following areas require extra caution and explicit human review:

- Authentication and authorization
- Payments, billing, pricing, or financial logic
- Personal, customer, or production data
- Encryption, secrets management, and credential handling
- Network security, sandboxing, and permission boundaries
- Database migrations and data deletion
- Public APIs and backward compatibility
- Dependency upgrades with security or runtime impact
- Infrastructure, deployment, and release automation

For high-risk changes, the pull request should clearly state:

- What changed
- Why the change is needed
- What risks were considered
- What validation was performed
- Whether AI was used for implementation, review, or analysis

## Source Of Truth

AI tools must follow repository documentation and code over general model
knowledge.

When there is a conflict, prefer sources in this order:

1. Explicit user or issue requirements
2. Repository code and tests
3. Repository documentation
4. Team conventions and architecture decisions
5. General framework or library documentation
6. AI model assumptions

Outdated or missing documentation should be reported and, when appropriate,
updated as part of the change.

## Code Submission Requirements

AI-assisted changes must meet the same bar as human-written changes.

Before merge, changes should satisfy:

- Relevant tests pass or skipped checks are explained
- Lint and type checks pass when applicable
- Public behavior changes are documented
- New dependencies are justified
- Security-sensitive changes receive appropriate review
- The pull request is small enough to review effectively

AI-generated code should not be merged simply because it appears plausible.

## Review Expectations

Reviewers should evaluate AI-assisted changes with the same rigor as any other
change, with added attention to:

- Unnecessary or unrelated edits
- Overly broad abstractions
- Hallucinated APIs, files, commands, or requirements
- Missing error handling
- Missing tests for changed behavior
- Security and data handling issues
- Code that works locally but violates project conventions

Reviewers may ask the author to explain any AI-assisted change in their own
words.

## Tooling And Data Boundaries

Use only AI tools approved for the data and code being processed.

If a tool's data retention, training, or access policy is unclear, do not use it
with confidential code or data until the policy is reviewed.

Prefer tools that:

- Support enterprise access controls
- Do not train on private repository content by default
- Provide auditability or usage visibility
- Allow sensitive files or paths to be excluded

## Incident Handling

If sensitive data is accidentally shared with an AI tool:

1. Stop using the affected session.
2. Notify the appropriate team or security contact.
3. Rotate exposed credentials if any were shared.
4. Document what was exposed and when.
5. Follow company incident response requirements.

If AI-assisted code introduces a defect, treat it like any other defect:

- Fix or roll back the change
- Identify the missed review or validation step
- Update the relevant workflow, skill, or eval if needed

## Policy Maintenance

This policy should evolve with the team's tools, risks, and engineering
practices.

Review this document when:

- New AI tools are adopted
- Data handling rules change
- A significant AI-assisted defect occurs
- The team introduces new high-risk workflows
- Compliance or security requirements change
