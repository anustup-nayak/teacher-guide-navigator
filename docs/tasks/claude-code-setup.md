# Claude Code setup

**Goal:** make the existing rules easier for Claude Code to follow. No product, content or design change.

**Owned files:** `.claude/`, `AGENTS.md` (session-start step 1 only), this note, `docs/HANDOFF.md` (log entry).

- `.claude/skills/teacher-guide-to-app` links to `skills/teacher-guide-to-app`, so Claude Code finds the skill by itself. The original stays the single source.
- `.claude/settings.json` turns three written rules into enforced ones: no direct edits to the design lock, its test or the source PDFs. Pushing and `design:approve` ask first.
- `AGENTS.md` now limits the opening read of HANDOFF.md to the current sections and the two newest log entries.

**Checks:** `npm test` 145 pass, `npm run check` pass.

**Limits:** the permission rules apply to Claude Code only. Codex does not read them. Not tried in a live Claude Code session on the owner's Mac.
