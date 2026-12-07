# 0. Bring your existing customisations

Use the seeded **kiosk repository**, not this reference pack, for the hackathon. Nothing here installs Next.js, supplies a mock backend or deploys the kiosk.

1. Open a branch in the kiosk repo. Read its existing `AGENTS.md` and `.github/` before changing anything.
2. Bring your existing VS Code/CLI customisations with you. Merge only the relevant rules or examples below; do not overwrite existing files.
3. Check paths, npm scripts, API contracts and mock configuration against the seeded repo. The example `app/`, `components/`, `features/`, `lib/api/` and `mocks/` paths may need adapting, including a `src/` prefix.
4. Open a new session and ask: *"Read the repository instructions. List the applicable rules and available agents and skills. Do not change files."* Check the answer against the files; discovery and reload behaviour can vary by client (verify).
5. Try one small task, inspect the diff and propose the customisations in a PR.

| Bring across | Location in this pack | Check before use |
|---|---|---|
| Repository brief | `AGENTS.md` | Merge the example kiosk brief, not the reference-pack instructions |
| Shared instructions | `.github/copilot-instructions.md` | Merge kiosk rules into the existing file |
| Path-scoped rules | `.github/instructions/nextjs.instructions.md`, `.github/instructions/api-contracts.instructions.md` | Adapt `applyTo` globs to the actual layout |
| Read-only agents | `.github/agents/kiosk-reviewer.agent.md`, `.github/agents/api-contract-checker.agent.md` | Confirm discovery and supported tool aliases in each client |
| Skill | `.github/skills/kiosk-ui-check/SKILL.md` | Copy the whole skill folder; confirm local start command and browser tools |
| Prompt templates | `.github/prompts/plan-issue.prompt.md`, `.github/prompts/write-tests.prompt.md` | VS Code prompt-file support depends on the harness; app/CLI slash-command support (verify). Fallback: paste the body and replace its input variables |
| Optional issue template | `.github/ISSUE_TEMPLATE/copilot-task.yml` | Create the `copilot-ready` label if you want automatic labelling |

**Do not copy `.github/workflows/pages.yml` into the kiosk repo.** It publishes this pack's `docs/`, not the application. Keep the kiosk's existing scans and Azure Sandpit deployment workflow.

Community toolkits and MCP servers are optional. Existing repository files are enough to start; do not copy credentials or assume one client's permissions carry over to another.

[Guide index](index.md) · [Next: install and sign in](01-install.md)
