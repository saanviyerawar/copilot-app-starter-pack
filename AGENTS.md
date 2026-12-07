# AGENTS.md — PN Copilot app starter pack

## Working in this reference pack
This repository contains documentation and reusable customisations, not a runnable kiosk. Keep changes small, check local Markdown links and YAML front matter, and keep guides 00–05 and developer modules 1–8 aligned with `docs/index.md` and `docs/_data/navigation.yml`. Modules are reference material, not hands-on exercises. Presenter notes stay in the root README, outside the Pages source. Do not run kiosk npm commands or deploy to the Sandpit from this pack.

The kiosk brief below is an example to adapt when importing this file into the seeded kiosk repository. Confirm its paths, scripts and environment variables against that repository. Do not overwrite existing instructions.

## Example kiosk brief: product context
Web-based Next.js sign-on/sign-off kiosk for ~2,500 field staff. Modes: kiosk, tablet, mobile. Swipe-card sign-in (Authenticator being explored).
Reference: the PN design system, functional requirements and interactive prototype (link: `[add link]`).

## Architecture
- Front end: Next.js (App Router), TypeScript.
- APIs: kiosk APIs via the API gateway to TMS Dev/Test. **Fallback:** mock backend — confirm the `API_MODE` environment variable in the seeded repo.
- Hosting: Azure Sandpit (non-production) via GitHub Actions.

## How to work in the kiosk repo
1. Every change starts from a GitHub Issue. Reference it in the branch (`feat/<issue#>-short-name`) and PR.
2. Plan first for anything touching more than 2 files. Post the plan to the issue before coding.
3. Run `npm run lint` and `npm test` before opening a PR. Add/extend tests for every behaviour change.
4. Never commit secrets. Use `.env.local` (git-ignored) and synthetic test accounts only.
5. Keep PRs small (< ~300 lines). One issue per PR.

## Definition of done
Acceptance criteria met · tests pass in Actions · peer-reviewed PR · deployed to Sandpit · token usage noted in the PR description.
