---
title: Before the session
description: Developer readiness checks for the Pacific National kiosk hackathon.
---
# Before the session

**Purpose:** arrive ready to use the GitHub Copilot app with the kiosk repository and the customisations you already use in VS Code or CLI.

This public checklist supports the enablement session and subsequent build sprints. It does not reproduce the internal agenda or confirm anybody's access.

## Account and app

- Use your PN-authorised GitHub account and confirm the required Copilot entitlement with the organisers.
- Confirm repository access and any organisation SSO requirements.
- Install and sign in to the app using the [installation guide](01-install.md). App availability, models and controls depend on your build and policy (verify).
- Keep VS Code and Copilot CLI available if they are already part of your workflow. Neither needs replacing.

## Repository and local tooling

- Obtain the approved seeded **application** repository. This reference pack has no runnable kiosk.
- Read its README for the required Node/package-manager versions, dependency installation, test and start commands.
- Confirm the intended clone, branch and working-tree state before letting an agent edit files.
- Locate existing instructions, agents and skills. Merge relevant examples; do not overwrite team rules.
- Use the application's documented mock-backend configuration if live APIs are unavailable. Do not guess endpoint paths or environment-variable names.

## Delivery and safety

- Use synthetic test data only. Keep credentials outside source control and out of screenshots.
- Confirm the existing PR checks and non-production GitHub Actions workflow with the team.
- Treat connectors, MCP servers, plugins and cloud execution as optional. Check approval, authentication and permissions before relying on them.
- Do not configure production access or copy this pack's Pages workflow into the kiosk.

## How to use the modules

Modules 1-2 cover readiness and reusable context. Modules 3-6 follow a small change through planning, implementation, review and delivery. Modules 7-8 cover work-item continuity, playback evidence and choosing the right surface.

They are reference material, not extra exercises or a new event schedule. Model/token detail remains a separate topic; the modules only capture practical guardrails and evidence.

[Start: module 1 - setup check](modules/01-setup-check.md) | [Module index](index.md#modules-title)
