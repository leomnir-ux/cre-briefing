# Pre-approved publishing for the weekly task (2026-12-03)

What went wrong: the weekly briefing task writes and reviews the briefing on its own, but it stalled at the last step because pushing to main needed a manual approval. Nothing reached the site until someone clicked approve.

The rule that fixes it:
- .claude/settings.json now allows exactly one command: git push origin main. Nothing else is pre-approved.
- The weekly task merges the latest origin/main first, and if that conflicts it regenerates briefings-data.js with node build.js instead of choosing one side.
- If the push is still blocked, the task pushes only its branch and sends a notification that the briefing needs a one-click merge on GitHub.
