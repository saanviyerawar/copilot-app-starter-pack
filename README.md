# GitHub Copilot App Enablement Session — Starter Pack

Reference material for the **GitHub Copilot App Enablement Session** (Day 1 of the PN Kiosk Hackathon, Tue 8 Dec 2026).
Use it during the build sprints and afterwards to keep practising.

This is a **reference pack**, not the runnable kiosk. Use the seeded kiosk repository for application code, tests and Sandpit deployment.

**Start here:** [Published guides](https://saanviyerawar.github.io/copilot-app-starter-pack/) · [35-minute presenter demo flow](#presenter-demo-flow) (README only), including the VS Code/CLI-to-app hand-off.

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
| [docs/](docs/index.md) | Before-session checklist, guides 00–05, cheat sheet and publishing guide — also published as GitHub Pages |
| [docs/modules/](docs/modules/01-setup-check.md) | Eight developer reference modules: setup, context, planning, build/test, PR review, Sandpit delivery, work-item hand-offs and tool selection |
| [Presenter demo flow](#presenter-demo-flow) | Run sheet kept in this README, outside the Pages site |
| `docs/_layouts/`, `docs/_includes/`, `docs/_data/navigation.yml` | Shared Jekyll layout, theme, guide search, module journey and navigation |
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

*Module structure inspired by [Vic's Copilot product-teams template](https://github.com/vicperdana/copilot-product-teams-template). The developer content is independently written for this reference pack.*

## Presenter demo flow

These notes are for the presenter and are not published to GitHub Pages. **This README remains public in this repository.** The original presenter attachment remains unchanged and unpublished.

**Pacific National kiosk hackathon | Tue 8 Dec 2026 | 9:10-9:45 am AEDT | 35 minutes**

**Session focus:** Copilot app features and Integrated Canvas, Projects. Harnesses and toolkits.

The segments below total 35 minutes. The VS Code/CLI-to-app hand-off makes these topics concrete without turning the session into an agent-basics tutorial.

**Audience:** developers already using Copilot agents in VS Code/CLI, mostly working in Azure DevOps.

**Outcome:** open the seeded kiosk in the app, bring existing instructions/agents/skills into the workflow, and complete a small Plan -> Interactive -> review loop. This is app enablement, not an introduction to agents or a live rebuild.

### Run of show

| Start | Minutes | Segment | Show |
|---|---|---|---|
| 9:10 | 3 | Why the app | Issue -> plan -> build -> review -> PR -> Actions -> Sandpit |
| 9:13 | 7 | Copilot app features | Sessions, modes, available models and a prepared PR |
| 9:20 | 7 | Projects and cross-client hand-off | VS Code / CLI -> GitHub Copilot app using the same repo, task and rules |
| 9:27 | 7 | Integrated Canvas and dashboard | Review a plan, preview the kiosk, inspect a diff and show a synthetic dashboard |
| 9:34 | 7 | Customise, connect and automate | Repository customisations, an approved read-only connector and a disabled automation |
| 9:41 | 4 | Close and hand-off | Share this pack, guardrails and the first build-sprint task |
| Total | 35 | | |

### Before the session

- Sign in with an approved account and confirm access to the seeded kiosk repo.
- Prepare a local clone, a small demo issue and a feature branch. Confirm the kiosk's documented install, test and start commands; this pack has no runnable sample app.
- Open the same clone in VS Code, confirm Copilot CLI is ready if using it, and rehearse the app hand-off. Record the expected checkout path and branch; do not assume session history or uncommitted work transfers to a separate checkout.
- Merge only the selected customisations using the [import checklist](docs/00-bring-your-customisations.md). Do not copy this pack's Pages workflow into the kiosk.
- Have the kiosk running with synthetic data and its documented mock-backend fallback.
- Prepare a small implementation diff, test output and screenshots in case live generation is slow. Keep recordings free of credentials and employee data.
- Check the installed app's open-repository controls, model options, instruction settings, agent/skill discovery and available canvas/browser tools (verify).
- If demonstrating cloud agents, MCP or plugins, confirm policy, authentication and permissions in advance (verify). These are optional.
- Prepare an approved connector, such as Work IQ if available, with a dedicated synthetic reference document. Do not use the internal hackathon agenda or other customer documents in a public demo.
- Prepare a small HTML dashboard with synthetic issue/check counts, labelled **Synthetic data - not live**. Keep the saved artifact ready if generation is slow.
- Prepare a disabled, review-only automation example. Confirm the installed app's available controls and execution location (verify); do not activate a schedule or grant permissions during the session.

### 9:10 - Opening: why the app (3 min)

**Say:** "You already use Copilot agents. Today is about bringing your existing context and tools into the app, then keeping a small task moving from issue to reviewed change."

Show the delivery path: issue, plan, branch, implementation, review, PR, Actions checks and Azure Sandpit. Explain that the seeded kiosk uses Next.js and TypeScript, with APIs through a gateway to TMS and mocks as the fallback.

Keep the architecture explanation short; the next hackathon session covers design and implementation.

### 9:13 - Copilot app features (7 min)

1. Show an existing repository session and how its conversation relates to the task.
2. Contrast **Plan**, **Interactive** and **Autopilot**. Start in Plan; tool approvals depend on the configured permissions, and human review is still required.
3. Show only the models available in this installation. Auto/Fusion availability and usage reporting need confirming before the demo (verify); defer tokenomics detail to Day 2.
4. Open a prepared PR or diff using the supported controls (verify). Ask Copilot to explain one small change.

**Say:** "Start with a plan, implement a bounded task, inspect the evidence and review before merging."

### 9:20 - Projects: VS Code / CLI to the GitHub Copilot app (7 min)

**Use one task:** plan a 60-second idle timeout. Do not generate separate implementations in three clients.

| Within this segment | Surface | Demo action |
|---|---|---|
| First 2 min | VS Code | Start in the existing kiosk clone. Show the branch, `AGENTS.md`, `.github/copilot-instructions.md`, one custom agent and the skill folder |
| Next 1 min | Copilot CLI | From that clone, run `copilot` if ready. Ask which repository rules apply to the idle-timeout task, without editing; use a prepared response if slow |
| Next 3 min | GitHub Copilot app | Open the existing local clone with the supported controls (verify). Check the actual checkout and branch, then start a Plan session with the prompt below |
| Last 1 min | Compare | Show the same repository files and explain the boundaries: shared code/context files, not automatic chat-history or permission transfer |

> Read AGENTS.md and the repository Copilot instructions. Inspect the current branch and uncommitted diff. Explain the existing work and how to continue the idle-timeout task, including tests. List any missing context. Do not change files.

Use the [read-only checkout checks and import checklist](docs/00-bring-your-customisations.md). If the app opens an isolated worktree or another branch, state that explicitly; do not claim uncommitted edits have moved. Pause the previous editing agent before switching surfaces.

**Say:** "Same project, same task, same version-controlled rules - a different surface. You do not need to rewrite your agents, but you do need to check discovery, tools and permissions. The app does not automatically inherit this chat."

### 9:27 - Integrated Canvas: plan, preview, review and dashboard (7 min)

Use the seeded kiosk, not this reference pack:

> Plan an idle timeout that returns to the sign-on screen after 60 seconds and clears session state. Identify the affected files and tests. Do not implement yet.

Use the first five minutes for the plan, kiosk preview and diff:

1. Review the plan in chat or an available document panel. Check assumptions before approving implementation.
2. Show the prepared implementation diff, or approve one small Interactive change only if it fits the timebox.
3. Use the repo's documented start command and an available browser preview to inspect the screen at kiosk and mobile widths. Browser panels, resizing and screenshot tools depend on the build (verify); a normal browser is the fallback.
4. Inspect the diff, ask about one line and show test evidence. If using the same checkout, return briefly to VS Code to show the same changed files; with an isolated checkout, compare the intended branch/commit instead. Distinguish tests actually run from prepared output.

#### Dashboard (last 2 minutes)

Show a prepared, self-contained HTML dashboard in an available browser/Canvas preview (verify). Explain that it is a generated artifact, not a built-in app analytics screen or live project telemetry.

Prepared prompt:

> Create a self-contained HTML delivery dashboard using only these synthetic counts: issues planned 6, in progress 3, in review 2, done 4; checks passed 12, failed 1. Label it "Synthetic data - not live". Include a compact status summary and accessible labels. Do not connect external systems, include employee data or deploy anything.

If live generation is slow, open the saved artifact. Do not use internal work-item data to make the dashboard look realistic.

**Say:** "The useful loop is plan, running UI, diff and evidence - not accepting generated code unseen."

### 9:34 - Customise, connect and automate (7 min)

#### Customise (first 2 minutes)

Show the layers in [guide 4](docs/04-harness-and-toolkits.md): repo brief, shared instructions, path rules, custom agents, skills and prompt templates. Point to any available app customisation controls only after checking their labels in this build (verify).

Use the existing `kiosk-reviewer` role and a prepared read-only finding. Show the `kiosk-ui-check` skill's trigger and required tools; do not ask the review agent to edit files. Explain how these repository files carry over from VS Code/CLI where supported.

The `plan-issue` prompt body is a fallback if slash-command/input-variable support differs (verify). Awesome Copilot and HVE Core remain optional; no live installation.

#### Connector (next 2 minutes)

Show a connector already approved and authenticated for the demo, such as Work IQ if available. Use a dedicated synthetic document, not the real event agenda.

Prepared prompt:

> Read only the synthetic kiosk reference document selected for this demo. Summarise its acceptance criteria and identify the source. Do not search other documents, send messages, update work items or change access.

Point out the source, granted scope and read/write boundary. Connecting a service does not automatically grant approval for every action. Azure DevOps connector compatibility and exposed tools require separate checking (verify).

#### Automations (next 2 minutes)

Show a prepared, disabled automation configuration in the supported app controls (verify). Explain its repository scope, schedule/timezone, execution location, owner and output destination.

Prepared prompt:

> Draft, but do not save or enable, a weekday repository-health summary. Read the selected repository's open PRs and failed Actions checks, then propose a concise review-only digest. Do not edit files, comment, change work-item status or merge. Ask me to confirm the repository, schedule/timezone and destination before activation.

Keep it disabled. If automation controls are unavailable, show the proposed configuration as text and state that nothing has been scheduled.

Use the final minute to recap the boundary: customisations shape behaviour, connectors provide scoped access, automations repeat approved work, and dashboards present labelled evidence. None replaces human review.

**Say:** "The model is only part of the system. Repository context, tools, permissions and review make the workflow useful in your codebase."

### 9:41 - Close and hand-off (4 min)

- Share the [guide index](docs/index.md), [import checklist](docs/00-bring-your-customisations.md) and [cheat sheet](docs/cheat-sheet.md).
- First build-sprint task: open the seeded repo, confirm the applicable instructions, then propose one small issue and plan.
- Repeat the guardrails: synthetic data only; no employee data, secrets or production URLs; peer review and required Actions checks before merging.
- Record time, blockers and available usage metrics for the Day 2 playback. Defer cloud-agent and tokenomics detail to their dedicated sessions.

**Close:** "Bring the agents and skills you already use. Keep the task small, the context in the repo and the evidence visible."

### Timebox and fallback rules

| If this happens | Do this |
|---|---|
| Clone or sign-in fails | Use the approved pre-cloned kiosk and prepared screenshots |
| Seeded kiosk is unavailable | Walk through repository customisations and prepared evidence; do not claim this pack supplies a sample app |
| Live APIs fail | Use the kiosk's documented mocks; confirm its environment-variable names first |
| A response takes over 60 seconds | Switch to the prepared diff or clip and keep the agenda moving |
| A model, panel or integration is unavailable | Skip it, state the limitation and use the local/manual fallback |
| Cloud work is disabled | Show a prepared PR if available; otherwise omit delegation |
