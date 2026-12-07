# 5. Hands-on exercises

Run these in the seeded kiosk repo after the [import checklist](00-bring-your-customisations.md). Confirm its npm scripts, mock-backend setup and Actions deployment first. These are build-sprint exercises, not a 35-minute session agenda.

| # | Exercise | Mode | Outcome |
|---|---|---|---|
| 1 | **Orient** — "Explain the repo and how to run it locally. Do not change files." | Plan | Run instructions identified; start the kiosk separately |
| 2 | **Issue → plan** — create an issue with the *Copilot-ready task* template; use the `plan-issue` template | Plan | Review the plan, then post it on the issue |
| 3 | **Build** — implement the issue on a branch; run tests | Interactive | Passing tests |
| 4 | **Verify visually** — use the `kiosk-ui-check` skill in the browser preview | Interactive | Screenshot + pass/fail table |
| 5 | **Review** — ask the read-only `kiosk-reviewer` agent to review your diff; fix findings in your implementation session | Interactive | Findings reviewed and addressed |
| 6 | **Delegate (optional)** — if enabled by PN policy, send a small issue to the cloud agent | Cloud | Review the resulting PR; otherwise continue locally |
| 7 | **Ship** — merge after peer review; watch GitHub Actions deploy to the Sandpit | — | Deployed change |
| 8 | **Parallel (optional)** — use separate worktrees/clones for non-overlapping tasks; confirm isolation before starting | Interactive or Autopilot | Independently reviewable changes without overwriting shared files |

Record for the Day 2 playback: tokens used, time taken, blockers, AI-assisted vs manual steps.

Prompt-file slash commands and input variables are client-specific (verify). If unavailable, paste the template body and replace the issue number or file path yourself. If browser tooling is unavailable, record a manual UI check rather than claiming the skill ran successfully.

[Previous: harnesses and toolkits](04-harness-and-toolkits.md) · [Guide index](index.md) · [Next: guardrails and tokens](06-guardrails-and-tokens.md)
