---
title: "Module 5: Review through a pull request"
description: Review generated code against acceptance criteria, tests and integration risks.
---
# Module 5: Review through a pull request

**Focus:** review what changed and the evidence behind it, not how persuasive the agent's summary sounds.

## A useful PR description

Link the issue and identify the intended behaviour, scope, implementation choices, checks actually run and known gaps. Include synthetic screenshots only where they help explain a visible change.

If work happened in an isolated checkout, confirm the intended branch and commit reached the PR.

## Developer review lens

| Area | Questions |
|---|---|
| Behaviour | Do the acceptance criteria hold, including error and recovery paths? |
| Types and contracts | Are DTOs, nullability and error handling consistent across UI, gateway client and mocks? |
| State | Are timers, subscriptions and requests cleaned up? Can data leak into the next kiosk session? |
| Tests | Would these tests fail without the fix? Are the important edge cases represented? |
| Scope | Are unrelated refactors, generated files or dependency changes justified? |
| Safety | Are secrets, employee data and production endpoints absent? |

## Agent review is input, not approval

The example `kiosk-reviewer` and `api-contract-checker` agents are read-only roles. Discovery and available tools vary by client (verify). Findings still need human judgement, and fixes belong in an implementation session.

Human review, branch protection and required Actions checks apply to AI-assisted changes just as they do to manual changes. Security scanning and automated fix capabilities depend on licensing, policy and repository configuration (verify).

## After a revision

Review the updated diff and rerun checks affected by the change. A successful old run does not validate new commits. Do not merge simply because the agent reported success.

[Previous: module 4](04-build-and-test.md) | [Guardrails](../05-guardrails-and-tokens.md) | [Next: module 6](06-sandpit-delivery.md)
