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
| `.github/agents/` | Custom agents (kiosk builder, kiosk reviewer, API contract checker) |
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

**Outcome:** use a synthetic kiosk to show repository context, a small Plan -> Interactive -> review loop, and a connector-backed requirements hand-off. Explain how the same workflow applies to the seeded hackathon application. This is app enablement, not an introduction to agents or a live rebuild.

**One story throughout:** supply synthetic idle-timeout criteria to **Work IQ**, inspect the testable brief it produces, carry the [private synthetic kiosk demo](https://github.com/saanviyerawar/copilot-kiosk-demo) across VS Code/CLI/app, and compare that brief with the draft PR's code and tests. Work IQ analyses the supplied text; it does not retrieve PN requirements or create the PR. The timeout is a teaching example, not an approved product requirement.

#### Demo identity and readiness

| Item | Use in this walkthrough |
|---|---|
| Repository | [copilot-kiosk-demo](https://github.com/saanviyerawar/copilot-kiosk-demo), a private synthetic Next.js/TypeScript demo, not the PN application |
| Separate implementation session | **Work IQ kiosk sample PR** in the presenter's Copilot app |
| PR | [Draft PR #2: expire synthetic kiosk sessions after 60 seconds idle](https://github.com/saanviyerawar/copilot-kiosk-demo/pull/2), open and unmerged; do not substitute the documentation-navigation PR |
| Feature commit | `696c42db3ff0a1b9c129c0c47ed3f0f158a353cd` on `demo/inactivity-timeout`, targeting `main` |
| Baseline | [Committed manual-sign-off baseline](https://github.com/saanviyerawar/copilot-kiosk-demo/commit/07490fc446dd0bc0c2c76f00f37f33f70a125ed3), with a runnable Next.js/TypeScript app |
| Connector | **Work IQ**, successfully called with supplied synthetic text in this conversation and the nested implementation session; no enterprise retrieval was requested |
| Input | The A1-A4 synthetic criteria below, supplied directly in the Work IQ prompt; no document upload is needed for the primary demo |
| Comparison | Supplied A1-A4 -> Work IQ testable brief -> draft PR #2 -> corresponding code/tests and commit-specific evidence |

**Confirmed preparation:** the runnable baseline and timeout feature are pushed, Work IQ returned a synthetic-only acceptance/test brief, and draft PR #2 is open, unmerged and has no auto-merge enabled. The repository remains private. No GitHub Actions checks or deployment are configured; the results below are local validation, not CI or Sandpit evidence.

**Baseline checks reported by the implementation session:** `npm test` passed one test; `npm run typecheck`, `npm run lint` and `npm run build` exited successfully at baseline commit `07490fc`. These results validate the baseline, not the subsequent timeout feature.

**Feature checks reported by the implementation session at `696c42d`:** `npm test` passed 12 tests; type-check, lint and production build passed. A temporary `npm start` smoke check returned HTTP 200 and displayed the synthetic kiosk/badge content, then the server was stopped. The tests cover exact expiry, both activity resets, session clearing, cleanup, repeated input, fresh sessions, Strict Mode and exact-boundary ordering. No remote checks are shown on this PR.

**Say:** "This is a synthetic kiosk aligned with the hackathon theme. It does not connect to TMS, contain employee data or deploy to the Azure Sandpit. Work IQ turns the synthetic criteria we supply into a testable brief. The coding session implements it; GitHub CLI creates the PR. The kiosk itself does not call Work IQ."

#### Run the confirmed baseline

Use an approved GitHub account with access to the private repository and Node.js 22.12 or newer. These commands come from its committed README and package scripts, not from the seeded PN application's setup:

```powershell
gh repo clone saanviyerawar/copilot-kiosk-demo copilot-kiosk-demo-presenter
Set-Location copilot-kiosk-demo-presenter
git switch --detach 07490fc446dd0bc0c2c76f00f37f33f70a125ed3
npm ci
npm run dev
```

Open `http://localhost:3000`. Select **Sign on with DEMO-001**, enter a synthetic session note and select **Sign off**. The badge and note are in-memory demonstration state, not authentication or a real employee record. Do not edit the detached baseline checkout.

Use a separate presenter checkout for the feature:

```powershell
gh repo clone saanviyerawar/copilot-kiosk-demo copilot-kiosk-demo-feature
Set-Location copilot-kiosk-demo-feature
gh pr checkout 2
git rev-parse HEAD
npm ci
npm test
npm run typecheck
npm run lint
npm run build
npm run dev
```

Compare `git rev-parse HEAD` with the PR's current head; the confirmed feature revision is `696c42d`. If the PR changes later, rerun checks for the new revision. Run baseline and feature servers one at a time to avoid port conflicts. `npm start` is available after a successful build.

#### Baseline versus timeout evidence

| Show | Baseline | Feature in draft PR #2 |
|---|---|---|
| Sign-on | DEMO-001 opens a synthetic session | Same flow remains functional |
| Manual sign-off | Clears in-memory session data and returns to sign-on | Same behaviour, with pending timeout cancelled |
| Inactivity | No automatic timeout | At 60 seconds without recognised activity, clear the session and return to sign-on |
| Activity | No inactivity timer to reset | `pointerdown` or `keydown` restarts the full countdown |
| Evidence | Inspect the pinned baseline commit | Inspect the actual PR head, changed files and deterministic tests |

Use focused test output to show the exact boundary quickly: active at 59,999 ms, expired after the next millisecond; activity at 30,000 ms moves expiry to 90,000 ms. Do not shorten the implemented threshold just to fit the live walkthrough. The PR tests and running UI must agree before claiming success.

**Jump to:** [Preparation](#before-the-session) | [PR showcase](#pr-showcase-last-5-minutes) | [Dashboard](#dashboard-last-2-minutes) | [MCP showcase](#connector-and-mcp-showcase-next-2-minutes) | [Fallbacks](#timebox-and-fallback-rules).

### Run of show

| Start | Minutes | Segment | Show |
|---|---|---|---|
| 9:10 | 3 | Why the app | Issue -> plan -> build -> review -> PR -> Actions -> Sandpit |
| 9:13 | 7 | Copilot app features and PR showcase | Two minutes on sessions/modes; five on the prepared PR, diff and check evidence |
| 9:20 | 7 | Projects and cross-client hand-off | VS Code / CLI -> GitHub Copilot app using the same repo, task and rules |
| 9:27 | 7 | Integrated Canvas and dashboard | Review a plan, preview the kiosk, inspect a diff and show a synthetic dashboard |
| 9:34 | 7 | Customise, connect and automate | Customize, Work IQ synthetic-criteria analysis, and a disabled automation |
| 9:41 | 4 | Close and hand-off | Share this pack, guardrails and the first build-sprint task |
| Total | 35 | | |

### Before the session

The supplied screenshot confirms these sidebar labels: **New**, **Pull requests**, **Issues**, **Dashboards**, **Automations** and **Customize**. Use those exact labels when pointing at the app. Controls inside each view still need checking in the installed build (verify).

Bookmark draft PR #2, the baseline commit and the actual Work IQ response. This demo PR contains the criteria and implementation evidence; no dedicated criteria issue was created by the implementation session. Show the **Issues** view to explain the team's normal issue-first workflow, but do not imply an unrelated issue supplied this PR's requirements. The seeded PN application is event context, not the demo repository.

| Prepare | Rehearsal check | Ready fallback |
|---|---|---|
| Approved account and synthetic kiosk clone | The app, VS Code and CLI can inspect `copilot-kiosk-demo`; record its actual path and branch | Prepared synthetic evidence if the runnable demo is not ready |
| One small issue and prepared PR | PR belongs to the kiosk, references the intended issue, has a small diff and relevant tests; note its head commit | Saved diff and genuine check output, labelled as prepared |
| Repository customisations | Read the existing rules; merge only the selected examples using the [import checklist](docs/00-bring-your-customisations.md) | Open `AGENTS.md`, the reviewer agent and skill files directly |
| Running synthetic kiosk | Its documented install/test/start commands are known; use synthetic local state without external API calls | Prepared preview and test evidence; this pack has no runnable app |
| Work IQ connection | Show the successful synthetic-only call and its input/output; confirm the available integration controls in the demo client (verify) | Prepared genuine response, clearly labelled; do not simulate tool execution |
| Synthetic criteria | Supply A1-A4 directly; no enterprise search or upload in the primary demo | Show the local text and say Work IQ was not called live |
| Dashboard | An approved synthetic board is available in **Dashboards**, if supported; check what it displays and whether it refreshes (verify) | Saved synthetic HTML artifact in a supported browser preview |
| Disabled automation | Repository, proposed schedule/timezone, execution location, owner and output destination are known | Plain-text proposal, clearly labelled not scheduled |

Keep sign-in and consent screens out of the live walkthrough. Check available models, customisation discovery and Canvas/browser support in advance (verify). Cloud agents, MCP servers, plugins and community toolkits remain optional.

**Live-demo boundary:** read, explain and inspect. Do not create or merge a PR, submit a review/comment, install a server, change access or enable an automation during this walkthrough. Any live implementation must be a separately approved, bounded change on the intended feature branch.

#### Synthetic connector fixture

Use this text directly in the Work IQ prompt. An external test document is needed only for the optional retrieval scenario:

```text
Teaching example only - not an approved product requirement.
Task: idle timeout in the sign-on kiosk.
A1: After 60 seconds without recognised user activity, return to the existing sign-on screen.
A2: Clear the synthetic user's session state before the next person uses the kiosk.
A3: Recognised user activity resets the timeout.
A4: Tests cover expiry, activity reset, session clearing and timer cleanup.
Out of scope: authentication redesign, production data and deployment changes.
```

The synthetic criteria and Work IQ provenance are recorded in the private demo's `fixtures/work-iq-acceptance.json` and draft PR #2. Show them within the private demo rather than copying that fixture's contents or conversation references into this public README. The brief makes recognised activity explicit as `pointerdown`/`keydown` and adds deterministic boundary tests and cleanup cases.

Keep the test document's private link out of this public README. Do not use the real event agenda or customer documents as demo fixtures.

### 9:10 - Opening: why the app (3 min)

**Say:** "You already use Copilot agents. Today is about bringing your existing context and tools into the app, then keeping a small task moving from issue to reviewed change."

Show the delivery path: issue, plan, branch, implementation, review, PR, Actions checks and Azure Sandpit. Explain that the seeded kiosk uses Next.js and TypeScript, with APIs through a gateway to TMS and mocks as the fallback.

| Within this segment | Action | What to say or establish |
|---|---|---|
| First minute | Open **Issues** to explain the issue-first workflow, then use draft PR #2's criteria for this synthetic example | "In the team's application, start with an agreed work item. For this demo, the synthetic criteria are recorded with the PR." |
| Second minute | Point to the intended repository and delivery path | Next.js/TypeScript, gateway APIs, mock fallback and non-production delivery |
| Final minute | State the boundaries | Same task throughout; prepared evidence where necessary; human review before merge |

**Expected on screen:** the Issues entry and a clear distinction between the team's issue-first workflow and this PR's synthetic criteria. Exact detail controls depend on the build (verify); use the approved GitHub browser view if needed.

**Transition:** "First, let's see how the app helps us inspect the change we are going to discuss."

Keep the architecture explanation short; the next hackathon session covers design and implementation.

### 9:13 - Copilot app features (7 min)

Use the first two minutes to show an existing repository session, explain **Plan**, **Interactive** and **Autopilot**, and point to a model available in this installation. Start in Plan. Approval prompts depend on configured permissions; human review remains required. Auto/Fusion availability and usage reporting need checking (verify).

#### PR showcase (last 5 minutes)

Open [draft PR #2](https://github.com/saanviyerawar/copilot-kiosk-demo/pull/2) in `copilot-kiosk-demo`. It is a real GitHub PR for synthetic application code, not a PN application PR or a documentation-navigation change. This walkthrough does not create, approve or merge it.

| Within this showcase | Click or action | Evidence and talk track |
|---|---|---|
| 0:00-0:45 | Open **Pull requests** and select the bookmarked PR | Confirm repository, PR title, source/base branches and head commit. "This is the actual change, not a generated summary." |
| 0:45-1:45 | Show the PR description and synthetic criteria; ask the explanation prompt below in a supported PR session (verify) | Connect A1-A4 to the diff; do not invent a linked requirements issue. State the actual draft/open state. |
| 1:45-2:45 | Inspect the changed session/timer code and corresponding tests | Ask about one concrete line or changed block. Point out cleanup, state clearing and missing edge cases. Use actual repository paths. |
| 2:45-3:45 | Show genuine local test output for the feature commit; show Actions only if a corresponding run exists (verify) | Match evidence to the PR's current head. If CI is not configured, say so. Separate passed, failed, pending and not-run checks; do not treat a green build as deployment evidence. |
| 3:45-4:30 | Ask the read-only review prompt below | Inspect one evidence-backed finding, or say no finding was established. Do not manufacture a defect for the demo. |
| 4:30-5:00 | Summarise the human decision | "Copilot helps us inspect the evidence. A person still decides whether the change meets the criteria." Leave the PR unchanged. |

**Explanation prompt:**

> Read only this selected PR's description, linked issue where accessible, diff and check results. Explain the behaviour change, map acceptance criteria to changed files/tests, and list gaps you cannot verify. Confirm the PR head commit and whether the checks refer to it. Do not edit files, post comments, submit a review, approve or merge.

**Follow-up prompt for one changed block:**

> Explain this selected timer/session-cleanup change. What happens when activity resets the timer, the component unmounts, or an API response arrives after the session is cleared? Use evidence from the code and tests. Do not change anything.

**Read-only review prompt:**

> Review the selected PR against its acceptance criteria. Report only substantiated correctness risks with file/line evidence and a test that would expose each risk. Distinguish missing evidence from a confirmed bug. Keep the response in this conversation; do not publish a review or comment, edit files, approve or merge.

Do not generate or update an Agent assessment block. Showing the PR and discussing its diff does not require an assessment.

**Expected on screen:** one real PR, a small relevant diff, the corresponding tests and accurately labelled check evidence. If the app cannot display a detail, open that same PR in the approved GitHub browser view. If the PR is inaccessible, use the saved evidence and say it is prepared; do not substitute a different PR silently.

**Files to point at:** `src/app/page.tsx` implements the timeout/session behaviour; `src/app/page.test.tsx` contains the deterministic tests. `AGENTS.md`, the private fixture and the demo README supply boundaries, provenance and run instructions. The exact expiry is a test assertion, not a claim that the presenter waited through it live.

**Transition:** "Now let's bring the repository context behind this change from VS Code and CLI into the app."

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

Keep this read-only terminal card ready in each surface:

```powershell
git rev-parse --show-toplevel
git branch --show-current
git status --short
git diff --stat
```

**Expected on screen:** matching intended repository context, or an explicit explanation of the separate checkout. The branch/commit behind the prepared PR must not be confused with whichever branch the local clone currently has checked out.

**Say:** "Same project, same task, same version-controlled rules - a different surface. You do not need to rewrite your agents, but you do need to check discovery, tools and permissions. The app does not automatically inherit this chat."

**Transition:** "With the context explicit, we can inspect a plan, a running screen and the evidence side by side."
### 9:27 - Integrated Canvas: plan, preview, review and dashboard (7 min)

Use the runnable synthetic `copilot-kiosk-demo` feature checkout, not this documentation pack. Its preview demonstrates the kiosk behaviour only; do not claim gateway integration or Sandpit delivery:

> Plan an idle timeout that returns to the sign-on screen after 60 seconds and clears session state. Identify the affected files and tests. Do not implement yet.

Use the first five minutes for the plan, kiosk preview and diff:

1. Review the plan in chat or an available document panel. Check assumptions before approving implementation.
2. Show the prepared implementation diff, or approve one small Interactive change only if it fits the timebox.
3. Use the repo's documented start command and an available browser preview to inspect the screen at kiosk and mobile widths. Browser panels, resizing and screenshot tools depend on the build (verify); a normal browser is the fallback.
4. Inspect the diff, ask about one line and show test evidence. If using the same checkout, return briefly to VS Code to show the same changed files; with an isolated checkout, compare the intended branch/commit instead. Distinguish tests actually run from prepared output.

#### Dashboard (last 2 minutes)

Open **Dashboards**, the sidebar entry confirmed in the screenshot. Select only a synthetic dashboard prepared and checked beforehand, if supported (verify). Explain what its visible data represents, where it comes from and whether it is static or refreshed. Do not claim particular dashboard widgets, data sources or editing controls without rehearsing them.

| Within this showcase | Action | Expected evidence |
|---|---|---|
| First 30 seconds | Open **Dashboards** and the prepared board, if available | Correct synthetic example; no employee data or internal project details |
| Next 60 seconds | Explain the status summary and its source/refresh behaviour | Synthetic counts: 6 planned, 3 in progress, 2 in review, 4 done; 12 checks passed, 1 failed |
| Final 30 seconds | Connect the summary back to the real PR | "The board helps us find questions. The PR and actual test results remain the evidence; Actions adds evidence only when configured and run." |

**Fallback, not a claim about the native Dashboards view:** show the prepared self-contained HTML artifact in a supported browser/Canvas preview (verify). Do not assume the native view can import arbitrary HTML. Say explicitly when switching to an artifact.

Prepared prompt:

> Create a self-contained HTML delivery dashboard using only these synthetic counts: issues planned 6, in progress 3, in review 2, done 4; checks passed 12, failed 1. Label it "Synthetic data - not live". Include a compact status summary and accessible labels. Do not connect external systems, include employee data or deploy anything.

The fixture totals 15 issues and 13 checks. Keep **Synthetic data - not live** visible. If generation is slow, use the saved artifact; do not connect a real system to fill the gap.

**Say:** "The useful loop is plan, running UI, diff and evidence - not accepting generated code unseen."

### 9:34 - Customise, connect and automate (7 min)

#### Customise (first 2 minutes)

Open **Customize**, using the exact sidebar label in the screenshot. Show the resources actually exposed by the installed build; controls and sub-sections inside this view still need checking (verify). Then relate them to [guide 4](docs/04-harness-and-toolkits.md): repo brief, shared instructions, path rules, custom agents, skills and prompt templates.

| Within this showcase | Action | What to point out |
|---|---|---|
| First 30 seconds | Open **Customize** | Reusable configuration is separate from the task conversation |
| Next 45 seconds | Show the existing `kiosk-reviewer` definition and prepared review output | Narrow, read-only role; available tools must match that role |
| Final 45 seconds | Show `kiosk-ui-check` and one path-scoped instruction | Trigger description, required tools and `applyTo` scope; discovery varies by client |

**Read-only prompt:**

> Read the repository instructions, kiosk-reviewer agent and kiosk-ui-check skill. Explain their scopes, required tools and any discovery or compatibility limits in this client. Do not edit configuration, install anything or grant permissions.

**Expected on screen:** the actual definitions, not just the agent's claim that it discovered them. If **Customize** does not expose a repository resource, open its file directly and explain the distinction. Do not silently replace team instructions or change tools during the demo.

The `plan-issue` prompt body is a fallback if slash-command/input-variable support differs (verify). Awesome Copilot and HVE Core remain optional; no live installation.

#### Connector and MCP showcase (next 2 minutes)

**Primary connector: Work IQ.** Analyse the A1-A4 synthetic text supplied in the prompt and produce the implementation/test brief for the `copilot-kiosk-demo` timeout PR. This is a requirements-to-code demonstration, not enterprise document retrieval or a connection to the kiosk's TMS backend.

Real Work IQ calls have already succeeded in this conversation and the nested implementation session. Both were restricted to supplied synthetic text and returned explicit synthetic-only provenance. Show that actual call and response when available; client-specific trace visibility still needs checking (verify). Do not describe every connector as MCP-backed or imply that this call proves SharePoint document access.

**Say:** "A connector is the service integration. MCP is one way an integration exposes tools to the agent. The model still needs the right tool, account, scope and permission for this particular read."

Use the integration entry actually available in **Customize**, or the client-specific configuration confirmed in rehearsal (verify). Do not invent a submenu name, tool name or installation command.

| Within this showcase | Click or action | Expected evidence |
|---|---|---|
| 0:00-0:30 | Show the available Work IQ integration or actual call in the nested session (verify) | Identify the integration; keep account details, credentials and consent screens hidden |
| 0:30-1:15 | Supply the synthetic criteria and send the prompt below, or show the genuine prepared call | Work IQ processes only the supplied text; no enterprise search, retrieval or write |
| 1:15-1:45 | Inspect the returned brief and its provenance statement | Exact boundary, session clearing, both reset events, cleanup and explicit exclusions |
| 1:45-2:00 | Map the brief to draft PR #2 and its 12 passing local tests | "Work IQ sharpened the criteria; the diff and tests show whether we implemented them." |

**Work IQ analysis prompt:**

> Using Work IQ, analyse only this supplied synthetic text. Do not search or retrieve enterprise documents, messages or meetings, and do not write to any system. Baseline: DEMO-001 sign-on, in-memory synthetic session and manual sign-off. A1: expire after exactly 60,000 ms without activity while signed in. A2: clear synthetic session data and return to sign-on. A3: pointerdown and keydown reset the full countdown. A4: remove timers/listeners on sign-off and unmount. Produce testable criteria and fake-timer edge cases, including 59,999 ms then 1 ms, activity at 30 seconds, repeated activity and a fresh sign-on. Exclude TMS, employee data, production deployment and authentication redesign. Label the result as analysis of supplied synthetic text, not retrieved company requirements.

**Optional follow-up if the Work IQ brief and actual PR diff/tests are both supplied in this conversation:**

> Compare the Work IQ synthetic-only brief with the supplied idle-timeout PR diff and tests from copilot-kiosk-demo. For A1-A4, label the evidence supported, contradicted or not demonstrated and cite the relevant file/test. Confirm the 60-second threshold, pointerdown/keydown resets, session clearing and cleanup separately. Distinguish test code from tests actually run. Do not fetch enterprise sources, edit files, publish a review or comment, approve or merge.

The optional follow-up must fit the existing two-minute slot; otherwise use a prepared comparison. Do not assume an app PR view and a separate conversation automatically share context.

Show only tool names, calls and results actually exposed by this build (verify). The response demonstrates a Work IQ analysis call, not document retrieval or TMS access. Do not fabricate a trace or a source citation.

**Optional document-retrieval scenario, not yet demonstrated:** place the synthetic fixture in an approved test source, verify the selected account can read that exact document, then request a narrow Work IQ read with a source/title citation and no other search or write. Document upload and retrieval have not been performed by the primary demo. Do not use the internal hackathon agenda, and do not silently switch the live walkthrough to retrieval without preparing it.

**MCP alternative:** if an approved GitHub MCP server with PR-read tools is already configured, use it to inspect the same prepared PR instead. Confirm the available tools and scope first (verify):

> Using the configured GitHub MCP read tools, inspect the selected PR's title, head commit, changed files and check results. Identify the source and any unavailable fields. Do not edit files, create a PR, comment, submit a review, approve or merge.

Opening **Pull requests** alone is native app navigation, not proof that an MCP call happened. If Work IQ is unavailable live, show its genuine prepared response, or show the fixture locally and say no live connector call occurred. Never install an unapproved server just to complete the demo.

**Boundary:** access to a service does not authorise all its actions. Azure DevOps compatibility, authentication and read/write tools require separate checking (verify). Work IQ/MCP remains optional; repository-based development still works without it.

#### Automations (next 2 minutes)

Open **Automations** and show a prepared, disabled configuration if the installed build supports it (verify). Do not enable it. If there is no suitable configuration view, show the proposal as text instead.

| Within this showcase | Action | What to establish |
|---|---|---|
| First 30 seconds | Open **Automations** | Repeated work is configured deliberately, not implied by a chat request |
| Next 60 seconds | Inspect the disabled example or text proposal | Repository scope, schedule/timezone, execution location, owner, output destination and read-only boundary |
| Final 30 seconds | Point out the activation decision without taking it | Nothing is scheduled or changed by this demo |

Prepared prompt:

> Draft, but do not save or enable, a weekday repository-health summary. Read the selected repository's open PRs and failed Actions checks, then propose a concise review-only digest. Do not edit files, comment, change work-item status or merge. Ask me to confirm the repository, schedule/timezone and destination before activation.

**Expected on screen:** a disabled example or clearly labelled draft, not a newly created schedule. Keep the proposed output as a review-only digest; no automatic comments, work-item changes or merges. Drafting a proposal is not evidence that an automation ran.

Use the final minute to recap the boundary: customisations shape behaviour, connectors provide scoped access, automations repeat approved work, and dashboards present labelled evidence. None replaces human review.

**Say:** "The model is only part of the system. Repository context, tools, permissions and review make the workflow useful in your codebase."

### 9:41 - Close and hand-off (4 min)

- Share the [guide index](docs/index.md), [import checklist](docs/00-bring-your-customisations.md) and [cheat sheet](docs/cheat-sheet.md).
- Point to the eight developer modules as reference material for the build sprints, not eight extra exercises in this session.
- Reconnect the story: issue -> reusable context -> plan/preview -> PR evidence; **Customize**, the connector, **Dashboards** and **Automations** support that loop rather than replacing it.
- State the transfer to the hackathon: use the team's seeded application and approved contracts for the actual build sprints; the synthetic demo is not production implementation or evidence of PN integration.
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
| Prepared PR is inaccessible | Show the saved diff and genuine check output, labelled as prepared; do not create or substitute a PR silently |
| PR checks are failed, pending or for an older commit | State their real status and commit; do not repair CI live or claim the PR is verified |
| Work IQ is unavailable live | Show its genuine prepared response, label it as prepared synthetic-text analysis, or show the fixture without claiming a live call |
| Optional document retrieval has no verifiable source | Do not present generated text as retrieved evidence; stay with the primary synthetic-analysis demo |
| Native Dashboards view cannot show the prepared example | Use the labelled HTML/browser artifact; distinguish it from the native view |
| An automation is already enabled | Do not edit its state on stage; use the plain-text proposal and leave the existing automation untouched |

### Presenter exit check

The session is finished when the audience has seen the issue, cross-client checkout checks, plan/preview, a real or explicitly prepared PR, reusable customisations and an honestly labelled connector/MCP result.

Confirm that the PR state and comments are unchanged, no Agent assessment was generated or updated, no automation was activated, no new permissions were granted, and the dashboard remains labelled synthetic. Keep the source document, private application links and presenter notes out of the Pages site.
