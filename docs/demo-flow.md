# GitHub Copilot App Enablement Session - demo flow

**Pacific National kiosk hackathon | Tue 8 Dec 2026 | 9:10-9:45 am AEDT | 35 minutes**

**Audience:** developers already using Copilot agents in VS Code/CLI, mostly working in Azure DevOps.

**Outcome:** open the seeded kiosk in the app, bring existing instructions/agents/skills into the workflow, and complete a small Plan -> Interactive -> review loop. This is app enablement, not an introduction to agents or a live rebuild.

## Run of show

| Start | Minutes | Segment | Show |
|---|---|---|---|
| 9:10 | 3 | Why the app | Issue -> plan -> build -> review -> PR -> Actions -> Sandpit |
| 9:13 | 7 | Copilot app features | Sessions, modes, available models and a prepared PR |
| 9:20 | 7 | Projects | Open the kiosk, orient a session and find repo instructions |
| 9:27 | 7 | Integrated Canvas | Review a plan, preview the kiosk and inspect a diff |
| 9:34 | 7 | Harnesses and toolkits | Reuse instructions, a read-only agent and a skill; optional tools |
| 9:41 | 4 | Close and hand-off | Share this pack, guardrails and the first build-sprint task |
| Total | 35 | | |

## Before the session

- Sign in with an approved account and confirm access to the seeded kiosk repo.
- Prepare a local clone, a small demo issue and a feature branch. Confirm the kiosk's documented install, test and start commands; this pack has no runnable sample app.
- Merge only the selected customisations using the [import checklist](00-bring-your-customisations.md). Do not copy this pack's Pages workflow into the kiosk.
- Have the kiosk running with synthetic data and its documented mock-backend fallback.
- Prepare a small implementation diff, test output and screenshots in case live generation is slow. Keep recordings free of credentials and employee data.
- Check the installed app's open-repository controls, model options, instruction settings, agent/skill discovery and available canvas/browser tools (verify).
- If demonstrating cloud agents, MCP or plugins, confirm policy, authentication and permissions in advance (verify). These are optional.

## 9:10 - Opening: why the app (3 min)

**Say:** "You already use Copilot agents. Today is about bringing your existing context and tools into the app, then keeping a small task moving from issue to reviewed change."

Show the delivery path: issue, plan, branch, implementation, review, PR, Actions checks and Azure Sandpit. Explain that the seeded kiosk uses Next.js and TypeScript, with APIs through a gateway to TMS and mocks as the fallback.

Keep the architecture explanation short; the next hackathon session covers design and implementation.

## 9:13 - Copilot app features (7 min)

1. Show an existing repository session and how its conversation relates to the task.
2. Contrast **Plan**, **Interactive** and **Autopilot**. Start in Plan; tool approvals depend on the configured permissions, and human review is still required.
3. Show only the models available in this installation. Auto/Fusion availability and usage reporting need confirming before the demo (verify); defer tokenomics detail to Day 2.
4. Open a prepared PR or diff using the supported controls (verify). Ask Copilot to explain one small change.

**Say:** "Start with a plan, implement a bounded task, inspect the evidence and review before merging."

## 9:20 - Projects: bring the repo and its context (7 min)

1. Open the seeded kiosk repository. Use a pre-cloned local folder if cloning or permissions fail. Exact Project/repository labels depend on the installed build (verify).
2. Start a Plan session with:

   > Explain this repo's structure and how to run it locally. Read the repository instructions first. Do not change files.

3. Open `AGENTS.md` and `.github/copilot-instructions.md`. Explain that team rules belong in version-controlled files, not only in personal app settings.
4. Show the path-scoped rules and confirm their globs match the kiosk's actual layout.
5. Explain one task per session. For parallel changes, use separate worktrees/clones and confirm isolation; a second session alone does not guarantee a separate checkout.

**Say:** "Bring your existing rules with you. Merge the examples; do not overwrite what already works."

## 9:27 - Integrated Canvas: plan, preview and review (7 min)

Use the seeded kiosk, not this reference pack:

> Plan an idle timeout that returns to the sign-on screen after 60 seconds and clears session state. Identify the affected files and tests. Do not implement yet.

1. Review the plan in chat or an available document panel. Check assumptions before approving implementation.
2. In Interactive, approve one small, bounded change on the feature branch. If generation runs past the timebox, switch to the prepared diff rather than skipping review.
3. Use the repo's documented start command and an available browser preview to inspect the screen at kiosk and mobile widths. Browser panels, resizing and screenshot tools depend on the build (verify); a normal browser is the fallback.
4. Inspect the diff, ask about one line and show test evidence. Distinguish tests actually run from prepared output.

**Say:** "The useful loop is plan, running UI, diff and evidence - not accepting generated code unseen."

## 9:34 - Harnesses and toolkits: reuse what you have (7 min)

1. Show the layers in [guide 4](04-harness-and-toolkits.md): repo brief, shared instructions, path rules, custom agents, skills and prompt templates.
2. Use `kiosk-reviewer` for a read-only review of the prepared diff. Return to the implementation session to fix findings; do not ask the reviewer to edit files.
3. Show `.github/skills/kiosk-ui-check/SKILL.md` and its trigger description. Ask for a UI check only if the required browser tools are ready.
4. Show the `plan-issue` prompt template. Slash-command and input-variable support differ by client (verify); the fallback is to paste its body and supply the issue number.
5. Briefly show Awesome Copilot and HVE Core as **optional** sources, not prerequisites. Avoid a live installation unless already approved and rehearsed.
6. If time and policy allow, show a prepared cloud-agent PR or an approved MCP/plugin example. Azure DevOps integration and exposed tools need checking before demonstrating them (verify). Otherwise, keep the demo local.

**Say:** "The model is only part of the system. Repository context, tools, permissions and review make the workflow useful in your codebase."

## 9:41 - Close and hand-off (4 min)

- Share the [guide index](index.md), [import checklist](00-bring-your-customisations.md) and [cheat sheet](cheat-sheet.md).
- First build-sprint task: open the seeded repo, confirm the applicable instructions, then propose one small issue and plan.
- Repeat the guardrails: synthetic data only; no employee data, secrets or production URLs; peer review and required Actions checks before merging.
- Record time, blockers and available usage metrics for the Day 2 playback. Defer cloud-agent and tokenomics detail to their dedicated sessions.

**Close:** "Bring the agents and skills you already use. Keep the task small, the context in the repo and the evidence visible."

## Timebox and fallback rules

| If this happens | Do this |
|---|---|
| Clone or sign-in fails | Use the approved pre-cloned kiosk and prepared screenshots |
| Seeded kiosk is unavailable | Walk through repository customisations and prepared evidence; do not claim this pack supplies a sample app |
| Live APIs fail | Use the kiosk's documented mocks; confirm its environment-variable names first |
| A response takes over 60 seconds | Switch to the prepared diff or clip and keep the agenda moving |
| A model, panel or integration is unavailable | Skip it, state the limitation and use the local/manual fallback |
| Cloud work is disabled | Show a prepared PR if available; otherwise omit delegation |

This is a sanitised presenter guide. The original attachment remains unchanged and is not published here.

[Guide index](index.md) | [Hands-on exercises](05-exercises.md)
