# Project rules

## Skill routing (installed in `.claude/skills/`)

Use the first matching rule; load at most one design skill per task unless a rule says otherwise.
Full catalog and sources: `.claude/skills/README.md` (read only when choosing a manual skill).

**UI / frontend**
- Building a NEW page, component, or app UI → `frontend-design` for aesthetic direction, then
  `ui-ux-pro-max` (`python3 .claude/skills/ui-ux-pro-max/scripts/search.py "<query>" --design-system`)
  for concrete palette, fonts, and UX rules. Do not load both skills' full references; query the script.
- Improving, critiquing, auditing, or polishing EXISTING UI → `impeccable` (umbrella for
  /audit /critique /polish /layout /typeset /colorize /animate /harden /adapt /optimize etc.).
  For a quick fix, skip impeccable's PRODUCT.md/shape gates only if the user says so.
- Checking accessibility, contrast, touch targets, or UX rules only → `ui-ux-pro-max` search, `--domain ux`.
- Charts / dashboards → built-in `dataviz` skill first; `ui-ux-pro-max --domain chart` for chart-type choice.
- Named style presets (minimalist, brutalist, cosmic-glass, high-end agency, Emil polish), brand kits,
  banners, slides, Superdesign canvas → manual only: the user invokes `/<name>`; suggest one at most.

**Tokens / context**
- Every session: follow `context-efficiency` tactics (bounded tool output, no re-reads, Edit over Write,
  parallel independent calls).
- Task needs scanning many files or "where is X / which files touch Y" → prefer Graphify MCP tools;
  if not indexed, `delegate-reading` (one subagent, summary only).
- Session long/expensive, or user asks about cost/usage → `token-optimization`.

**Planning / continuity**
- Multi-step feature or "plan this" → `make-plan`; execute with `/do` only when the user asks.
- Session getting long, stuck retrying, or user wants to stop and resume later → `handoff` (writes HANDOFF.md).

**Memory**
- User states a lasting preference, corrects you, or says "remember" → `memory` skill
  (tools `memory_add` / `memory_replace` / `memory_remove`). Store durable facts only, never secrets.
- Memory lives in `.claude/memory/` (committed, so it persists across cloud sessions) and is
  injected at session start by a hook. Commit changes to it with the rest of the work.
