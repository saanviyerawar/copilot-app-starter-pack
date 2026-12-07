# Contributing

Propose one small agent or skill change per PR. This is a reference pack, not the kiosk application.

1. Open an issue describing the task, expected behaviour and acceptance criteria, then create a branch.
2. Check existing examples before adding `.github/agents/name.agent.md` or `.github/skills/name/SKILL.md`. Use a unique lowercase, hyphenated name.
3. Include YAML front matter: agents need a `description` and an explicit, minimal `tools` list; skills need `name` (matching the folder) and `description` (including when to use it). Follow existing examples.
4. Try the agent or skill on a small synthetic example in the intended client. Record expected vs actual behaviour, permissions, client limitations and anything not tested. Do not claim cross-client compatibility without checking it.
5. Update the relevant guide and check Markdown links and front matter. Include the issue, rationale and demonstration result in the PR; request peer review before merging.

Keep Australian English and small diffs. Never include employee data, credentials or production URLs. Toolkits and MCP/plugin dependencies must stay optional and need PN approval. Do not copy the Pages workflow into an application repo.

This pack has no Node app, npm scripts or application test suite. Validate kiosk behaviour in the seeded kiosk repo, not here.
