---
title: "Module 1: Setup check"
description: Establish app access and a known local baseline before changing kiosk code.
---
# Module 1: Setup check

**Focus:** distinguish app readiness from application readiness. A signed-in app does not prove that the kiosk can build or reach its APIs.

## The baseline

| Area | Evidence to look for |
|---|---|
| Identity | PN-authorised GitHub account, required Copilot entitlement and repository access |
| Application | Seeded kiosk clone with its README and package-manager lockfile |
| Local tools | Versions and commands documented by that repository, not guessed npm scripts |
| Workspace | Actual checkout path, current branch and uncommitted changes |
| Runtime | Documented local start procedure and synthetic data; mock fallback if required |
| Delivery | Existing PR checks and non-production workflow identified |

This reference repository supplies none of the application runtime, API access or Azure resources.

## App orientation

Use Projects/repository grouping to find the intended code and a session to keep one task focused. Exact controls depend on the installed build (verify).

Start with Plan for unclear work. Interactive supports incremental implementation and review; approval prompts depend on permissions. Autopilot is for explicitly bounded work, not permission to bypass checks.

Supported Canvas panels can keep plans, previews and diffs alongside the conversation. A normal browser and terminal remain valid fallbacks.

## If something is unavailable

An approved pre-cloned repository can avoid a clone delay. The documented mock backend can replace an unavailable API dependency; it does not prove live integration. Unavailable optional tools should not block the core repository workflow.

Do not install an unapproved connector or change shared environment settings to work around an access issue.

[Readiness checklist](../before-the-session.md) | [Install and sign in](../01-install.md) | [Projects and sessions](../02-projects-and-sessions.md) | [Next: module 2](02-repository-context.md)
