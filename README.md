# GitHub Copilot App Enablement Session — Starter Pack

Reference material for the **GitHub Copilot App Enablement Session** (Day 1 of the PN Kiosk Hackathon, Tue 8 Dec 2026).
Use it during the build sprints and afterwards to keep practising.

This is a **reference pack**, not the runnable kiosk. Use the seeded kiosk repository for application code, tests and Sandpit deployment.

**Start here:** [Published guides](https://saanviyerawar.github.io/copilot-app-starter-pack/) · [35-minute presenter demo flow](docs/demo-flow.md), including the VS Code/CLI-to-app hand-off.

The repository and site are intentionally **public**. Keep employee data, secrets and internal meeting details out of both.

> **For an organisation copy:** `https://<pn-org>.github.io/copilot-app-starter-pack/` is a public-site pattern only. Private Pages uses a different hostname. Use the actual URL from repository **Settings → Pages** after following the [publishing guide](docs/publishing.md).

## 15-minute quick start
| Step | Do this | Done when |
|---|---|---|
| 1 | [Install and sign in](docs/01-install.md) | The app opens and you are signed in with your PN GitHub account |
| 2 | [Open the seeded kiosk repo](docs/02-projects-and-sessions.md) | A session can read the kiosk files |
| 3 | Start a **Plan** session: *"Explain this repo's structure and how to run it locally. Don't change anything."* | You get a plan, no edits |
| 4 | [Import existing customisations selectively](docs/00-bring-your-customisations.md) on your team branch | Existing rules are preserved; the agent can explain the applicable conventions |
| 5 | Keep the [cheat sheet](docs/cheat-sheet.md) handy | You can find the relevant workflow and customisation examples |

## What's inside
| Path | Purpose |
|---|---|
| [docs/](docs/index.md) | Presenter demo flow, guides 00–05, cheat sheet and publishing guide — also published as GitHub Pages |
| `docs/_layouts/`, `docs/_includes/`, `docs/_data/navigation.yml` | Shared Jekyll layout, theme, guide search and navigation |
| [AGENTS.md](AGENTS.md) | Reference-pack rules and example kiosk brief |
| `.github/copilot-instructions.md` | Repository custom instructions |
| `.github/instructions/*.instructions.md` | Path-scoped instructions (Next.js front end, API contracts) |
| `.github/agents/` | Custom agents (kiosk reviewer, API contract checker) |
| `.github/prompts/` | Reusable prompts (plan an issue, write tests) |
| `.github/skills/` | Agent skill example (kiosk UI check) |
| `.github/ISSUE_TEMPLATE/` | "Copilot-ready" issue template |
| `.github/workflows/pages.yml` | Publishes `docs/` to GitHub Pages |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Propose an agent or skill via PR |
| `.gitignore` | Node/Next.js outputs and local environment files |

## Ground rules
- Synthetic data only — **no employee data, secrets or production URLs** in prompts, issues or repos.
- Use **Autopilot** only when the task, repo and allowed actions are clear; keep human review on every PR.
- Log token usage, challenges and AI-assisted vs manual steps for the Day 2 playback.

*Structure inspired by the Copilot product-teams template pattern (repo-as-source + agents/instructions/skills in `.github/`).*
