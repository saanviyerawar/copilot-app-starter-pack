# 2. Projects and sessions

Open the seeded kiosk repository in the app, then use a **session** for each task. Project/repository grouping and labels vary by app build (verify); do not assume every session has an isolated checkout.

## Add the kiosk repo
- **From GitHub:** use the repository-opening flow available in your build and select the seeded kiosk repo.
- **From disk:** open an existing local clone or folder.

Exact add/open menu labels need confirming in the session build (verify). Check the repository path and branch before starting work.

## Choose how a session runs
| Setting | Use it for |
|---|---|
| **Model: Auto** | Default — let Copilot pick |
| **Plan** | Ask for an approach before implementation (start here); still check requested tool permissions |
| **Interactive** | Work with Copilot; approval prompts depend on your permission settings |
| **Autopilot** | Clear, bounded tasks with less interaction; not a substitute for review or verification |
| **Local vs cloud** | Local uses your machine and tools. Cloud work requires repository access and enterprise policy approval; review any resulting PR |

## Project instructions
Keep shared kiosk rules in version-controlled repository files. Merge existing rules using [guide 0](00-bring-your-customisations.md). App settings for additional instruction scopes and their menu labels need confirming (verify); do not rely on an unshared local setting for team conventions.

**Try it:** New Plan session → *"Plan how you would add an idle-timeout that returns to sign-on after 60s. Do not make changes."*

[Previous: install](01-install.md) · [Guide index](index.md) · [Next: canvas](03-canvas.md)
