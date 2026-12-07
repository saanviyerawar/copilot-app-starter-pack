---
applyTo: "app/**,components/**,features/**"
---
- Use Server Components by default; add `"use client"` only for interactivity (swipe input, timers).
- Co-locate tests as `*.test.tsx` using the repo's test runner.
- Every screen must handle three states: loading, error (with retry), and success.
- Kiosk idle timeout returns to the sign-on screen and clears state.
