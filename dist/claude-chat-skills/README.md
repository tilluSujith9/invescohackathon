# Skills for Claude chat (claude.ai, desktop and mobile apps)

Upload each zip at **Settings → Capabilities → Skills → Upload skill**.
"Code execution and file creation" must be on (same page). Upload one zip at a time, unzipped is not accepted.

| Zip | Use in chat |
|---|---|
| frontend-design | Visual direction for any UI you ask Claude to build |
| ui-ux-pro-max | Palette / font / UX-rule lookup from a local database (runs a Python script) |
| impeccable | Critique, audit, polish an existing UI |
| make-plan | Phased implementation plans |
| handoff | HANDOFF.md to continue work in a new chat |
| context-efficiency, delegate-reading, token-optimization | Written for Claude Code; in chat they mainly help with long, file-heavy work. Optional. |

Not included: `memory` (needs the Claude Code memory server; chat has its own memory under Settings → Capabilities).
Rebuilt from `.claude/skills/`; paths changed to `$SKILL_DIR` (the skill's own folder).
