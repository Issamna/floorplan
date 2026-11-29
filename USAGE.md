# Using this fork

This is Floorplan v0.11.0, unchanged. Two safety settings apply whenever it runs:

1. No prompts: set `FLOORPLAN_NO_PROMPTS=1` in the environment. This turns off the Floorplan Cloud waitlist card.
2. No CLAUDE.local.md writing: pass `--no-claude-md` to `build.mjs` so it does not write `CLAUDE.local.md` into the project.

Do not run `serve.mjs` or `open.mjs` from this fork without the owner's approval.
