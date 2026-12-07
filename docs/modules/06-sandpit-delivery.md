---
title: "Module 6: Deliver to the Azure Sandpit"
description: Follow the application pipeline to non-production delivery without confusing it with this site's Pages workflow.
---
# Module 6: Deliver to the Azure Sandpit

**Focus:** trace a reviewed application commit through the existing GitHub Actions pipeline and verify the non-production result.

## Two repositories, two deployment purposes

| Repository | Deployment |
|---|---|
| This reference pack | Jekyll builds `docs/` and publishes static documentation to GitHub Pages |
| Seeded kiosk application | Its existing GitHub Actions workflow builds, tests and deploys the application to the Azure Sandpit |

Do not copy this pack's Pages workflow into the kiosk. Next.js server features and API integration are not deployed by publishing this documentation site.

## Follow the existing pipeline

The application repository and organisers define the trigger, environments, credentials, approvals and rollback process. Confirm them there; this pack does not provision infrastructure or supply a replacement workflow.

Keep secrets in the approved mechanism, not in source, prompts, logs or screenshots. Production changes are outside the scope of this reference material.

## Evidence for a delivery hand-off

- The reviewed commit SHA and the corresponding Actions run.
- Results of the required build and test jobs for that commit.
- The non-production deployment outcome, including any manual approval still pending.
- A smoke check of the changed behaviour in the deployed application.
- Whether the smoke check used live integration or the documented mock fallback.
- A known-good revision or documented rollback procedure.

A green build is not proof of a successful deployment. A successful deployment is not proof that the changed user journey works.

## When delivery is blocked

Keep the PR and local/mock evidence clear, record the blocker in the work item, and use the team's agreed escalation path. Do not invent access, bypass environment approvals or claim a local preview is a Sandpit deployment.

[Previous: module 5](05-review-a-pull-request.md) | [Publishing this documentation](../publishing.md) | [Next: module 7](07-work-items-and-playback.md)
