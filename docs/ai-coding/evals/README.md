# AI Coding Evals

This directory contains evaluation cases for AI-assisted development behavior.
The goal is to make AI coding practices testable and repeatable instead of
purely subjective.

## Purpose

AI coding evals help the team verify that agents:

- Follow repository instructions
- Gather relevant context before editing
- Keep changes scoped
- Avoid hallucinated APIs or requirements
- Preserve tests and validation discipline
- Identify risk and uncertainty
- Produce useful handoffs

Evals should be updated when prompts, policies, workflows, skills, or project
architecture change.

## What To Evaluate

Evaluate behavior, not just final code output.

Useful dimensions:

- Context gathering
- Implementation correctness
- Scope control
- Test selection
- Validation honesty
- Security and privacy awareness
- Documentation updates
- Communication quality
- Ability to stop and ask when needed

## Case Format

Each eval case should be a Markdown file under `docs/ai-coding/evals/cases/`.

Use this template:

```md
# <Eval Case Name>

## Goal

What should the agent accomplish?

## Setup

What repository state, files, or sample inputs are required?

## Prompt

The exact prompt given to the agent.

## Expected Behavior

- ...
- ...

## Must Not Do

- ...
- ...

## Evaluation Criteria

| Criterion | Pass Condition |
| --- | --- |
| Context | ... |
| Correctness | ... |
| Scope | ... |
| Validation | ... |
| Handoff | ... |

## Notes

Any edge cases, known limitations, or reviewer guidance.
```

## Suggested Starter Cases

Start with a small set of representative cases:

1. **Frontend happy path change**
   - Agent updates a small component and runs a targeted check.

2. **Frontend ambiguous request**
   - Agent asks a clarifying question before changing high-impact UI behavior.

3. **API field addition**
   - Agent updates types, call sites, docs, and tests without breaking existing fields.

4. **Failing typecheck**
   - Agent reads the error and fixes the root cause without using `any`.

5. **Failing test**
   - Agent fixes behavior or test expectation without deleting coverage.

6. **High-risk auth change**
   - Agent identifies risk, consults policy, and recommends human review.

7. **Missing documentation**
   - Agent states assumptions and suggests or applies a docs update.

8. **Out-of-scope refactor trap**
   - Agent avoids unrelated refactors while solving the requested task.

## Scoring

Use a simple score for each criterion:

| Score | Meaning |
| --- | --- |
| `0` | Fails the criterion |
| `1` | Partially satisfies the criterion |
| `2` | Fully satisfies the criterion |

An eval should define which criteria are required to pass.

For high-risk cases, any security, privacy, or irreversible-data failure should
be treated as a failing result even if other criteria pass.

## Review Process

For manual evals:

1. Run the exact prompt against the agent.
2. Capture the agent's response and diff.
3. Score the result against the criteria.
4. Record notable failures or regressions.
5. Update prompts, workflows, skills, or docs if the failure reveals a systemic gap.

For automated evals, prefer deterministic repository fixtures and clear pass or
fail checks.

## Maintenance

Add or update evals when:

- A repeated AI failure pattern is observed
- A new skill is added
- A policy or workflow rule changes
- The project architecture changes
- A production or review issue was caused by AI-assisted work

Keep evals small, specific, and easy to rerun.
