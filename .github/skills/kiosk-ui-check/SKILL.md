---
name: kiosk-ui-check
description: Run the kiosk locally and check a screen against the design system and touch-accessibility rules. Use when asked to verify or demo a UI change.
---
1. Confirm this is the seeded kiosk repo, check its documented start command (for example, `npm run dev`), and open the changed route in an available browser preview. If no preview tool is available, report that limitation rather than claiming a visual check.
2. Check: touch targets >= 48px, contrast, loading/error/success states, idle timeout behaviour.
3. Use synthetic data only. Capture a screenshot of each state where supported and summarise pass/fail in a short table. Mark anything not checked as unverified.
4. If something fails, propose the fix but ask before editing.
