# 5. Guardrails, models and tokens

- **Data:** synthetic data only; no real employee data, committed secrets or production URLs. Keep local credentials in ignored environment files and Actions secrets where needed.
- **Autopilot:** only for clear, bounded tasks. Production changes and destructive operations stay under explicit human review.
- **Same rules for humans and agents:** branch protection, required reviews and Actions checks apply to every PR.
- **Models:** use the models allowed by PN policy. Model names, Auto/Fusion availability and usage reporting depend on your build and entitlement (verify); the Day 2 tokenomics session covers the detail.
- **Tokens:** keep sessions focused (one task per session), give context via files rather than long pastes, and note usage in the PR.

[Previous: harnesses and toolkits](04-harness-and-toolkits.md) · [Guide index](index.md) · [Cheat sheet](cheat-sheet.md)
