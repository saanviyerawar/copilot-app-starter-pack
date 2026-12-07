---
title: "Module 3: Plan a bounded change"
description: Turn a kiosk issue into explicit behaviour, a small implementation plan and test evidence.
---
# Module 3: Plan a bounded change

**Focus:** make the task precise enough to review before code is generated.

## From work item to technical intent

A useful issue records the user-visible behaviour, acceptance criteria, relevant code and contracts, exclusions, dependencies and expected evidence. Separate confirmed requirements from assumptions.

For a sign-on kiosk, session clearing and API failure handling are behaviour decisions, not implementation details for an agent to invent.

## Example: an idle-timeout change

The 60-second timeout is a teaching example, not an approved product requirement.

| Decision | Planning question |
|---|---|
| Timer boundary | Which inputs reset the timer, and when is it active? |
| Session state | What must be cleared, and can another person see previous data? |
| API work | What happens to in-flight requests and late responses? |
| Navigation | Which existing sign-on route should receive the user? |
| Tests | How are time, activity and cleanup controlled deterministically? |
| Exclusions | Are authentication changes or a wider UI redesign explicitly out of scope? |

## What a reviewable plan contains

- Affected components, state boundaries and API contracts, using real repository paths.
- A small sequence of changes rather than an application rewrite.
- Tests that distinguish the new behaviour from the current behaviour.
- Unknowns that need a human decision before implementation.
- A fallback or rollback approach if the change cannot be integrated safely.

Use Plan to inspect the code and propose an approach. Plans are not evidence that tests passed or that a feature works.

## Scope across teams

Agree the UI/API boundary before separate agents or teams work in parallel. Document shared contract changes and ownership rather than letting each surface invent its own DTOs.

[Previous: module 2](02-repository-context.md) | [Projects and sessions](../02-projects-and-sessions.md) | [Next: module 4](04-build-and-test.md)
