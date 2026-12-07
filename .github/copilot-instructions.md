# Repository instructions for GitHub Copilot

- Read `AGENTS.md` first. This repository is a reference pack; the rules below are examples for the Pacific National sign-on kiosk (Next.js + TypeScript). Apply them to application code only, after confirming the seeded repo's conventions.
- Follow the PN design system tokens and components; do not introduce new UI libraries without asking.
- Accessibility: kiosk mode is touch-first — min 48px touch targets, high contrast, no hover-only interactions.
- API calls go through `lib/api/` clients only; never call fetch directly from components.
- Use synthetic data only. Never generate or paste real employee identifiers, card numbers or production URLs.
- When unsure about an API contract, stop and ask rather than invent an endpoint.
- Prefer small, reviewable diffs. Explain trade-offs in the PR description.
