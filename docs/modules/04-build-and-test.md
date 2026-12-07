---
title: "Module 4: Build and test a vertical slice"
description: Connect a small Next.js and TypeScript change to typed API boundaries and meaningful tests.
---
# Module 4: Build and test a vertical slice

**Focus:** deliver one narrow behaviour across the UI, state and API boundary before expanding scope.

## Work inside the application's conventions

Use the seeded repository's actual Next.js layout, TypeScript types, data-access helpers and test runner. Paths shown in this starter pack are examples, not proof of the application structure.

Keep environment access and credentials on the appropriate server side. Do not put secrets in browser code or expose them through public configuration.

## Live API and mock boundary

The event brief uses APIs through a gateway to TMS, with a mock backend as fallback. The application repository is the authority for endpoint paths, DTOs and fallback configuration.

| Boundary | Check |
|---|---|
| Request | Required fields, validation, cancellation and duplicate submission behaviour |
| Response | Typed success, empty and error states; safe handling of unexpected data |
| Mock | Same contract as the intended API, with synthetic fixtures and explicit failure cases |
| UI | Loading, retry and recovery states; keyboard and touch interaction |
| Integration | A mock pass is labelled as a mock pass, not evidence that the gateway was reached |

## Evidence worth keeping

Use the documented lint, type-check, test and build commands. Do not assume every repository defines the same npm scripts.

For an idle-timeout example, focused tests would cover expiry, activity reset, session cleanup and unmount cleanup. Check kiosk, tablet and mobile presentation where the changed behaviour is visible.

Record the command, result and relevant limitations. Distinguish tests actually run from suggested tests or prepared screenshots.

## Review the running result

Use an available browser/Canvas preview (verify), or a normal browser. Inspect the diff as well as the screen: a convincing UI is not a substitute for correct state or API handling.

[Previous: module 3](03-plan-a-change.md) | [Integrated Canvas](../03-canvas.md) | [Next: module 5](05-review-a-pull-request.md)
