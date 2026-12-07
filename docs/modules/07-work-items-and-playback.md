---
title: "Module 7: Work-item hand-offs and playback"
description: Maintain issue-to-PR traceability and capture useful developer evidence without assuming Azure DevOps synchronisation.
---
# Module 7: Work-item hand-offs and playback

**Focus:** keep delivery evidence attached to the task, even when teams normally work in Azure DevOps.

## Choose the system of record

Confirm which work item owns scope, acceptance criteria and status. If the hackathon uses GitHub Issues while related work remains in Azure DevOps, cross-reference the approved items without duplicating sensitive content into public repositories.

Do not assume automatic two-way synchronisation or create a second backlog just for an agent.

## A durable hand-off

| Record | Keep |
|---|---|
| Issue | Accepted behaviour, exclusions, owner and unresolved decisions |
| Branch and PR | Work-item reference, reviewed changes and remaining risks |
| Checks | Commands actually run and Actions results for the relevant commit |
| Integration | Contract decisions and whether evidence uses mocks or live APIs |
| Delivery | Non-production deployment result and smoke-check outcome |
| Next step | A specific blocker or follow-up, not a vague claim of completion |

An approved Azure DevOps connector may help retrieve context, but supported operations, authentication and permissions require checking (verify). Manual linking is a valid fallback; a read connection does not authorise status updates.

## Playback evidence

Capture a short account of the change, where AI helped, what was done manually, defects found in review, integration blockers and the next useful improvement.

Record model and usage information only where exposed and allowed. Do not estimate tokens or invent a cost saving from an unavailable metric. Label prepared examples separately from observed results.

## Sharing safely

Use synthetic screenshots and a reviewed summary. Keep employee information, internal URLs, private work-item contents and credentials out of this public reference pack and any public dashboard.

[Previous: module 6](06-sandpit-delivery.md) | [Guardrails and tokens](../05-guardrails-and-tokens.md) | [Next: module 8](08-which-tool-when.md)
