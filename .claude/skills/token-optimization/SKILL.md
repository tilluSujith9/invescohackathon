---
name: token-optimization
description: Session-level token and context budgeting for Claude Code - effort/model choice, when to compact or clear, subagents as dirty-context isolators, LSP/structural search over grep-read loops, pruning MCP and plugin surface, protecting the prompt cache. Use when a session is getting long or expensive, before a large multi-file task, when the user asks to cut cost/usage/tokens, or when choosing which tooling to add for efficiency.
---

# Token optimization (session level)

Condensed from khasky/claude-code-token-optimization (MIT). Full guide with install
steps and measurements: `references/guide.md` — read only the section you need
(grep its headings first; do not read the whole file).

Per-turn tactics (output limits, no re-reads, Edit over Write) live in the
`context-efficiency` skill; multi-file reading via subagents lives in
`delegate-reading`. This skill covers the session-level decisions.

## Decisions, in order of payoff

1. **Effort and model.** Effort scales thinking tokens. `low` for renames and
   sketches, `medium` for scoped daily work, `high` for bugs with edge cases,
   `xhigh`/`max` only for hard autonomous problems. Do not switch models
   mid-session: each model has its own prompt cache, so a switch re-bills the
   whole context.
2. **Navigate structurally, not by reading.** Prefer the Graphify MCP tools
   (definitions, callers, impact, tests) or an LSP over `grep -> read -> grep`
   chains. Use text search only for literal strings and config values.
3. **Isolate dirty context.** For investigations that touch many files, use one
   exploration subagent that returns only: relevant files, symbols, call chain,
   likely change points, open questions — never file contents. Do not spawn a
   subagent for a single small lookup; each has its own startup cost.
4. **Compact deliberately.** When context is large and the task continues:
   `/compact Preserve: goal, changed files, confirmed architecture, failing
   tests, open issues. Drop: successful command output, superseded plans.`
   When the task changes, `/clear` instead.
5. **Keep the always-loaded surface small.** CLAUDE.md stays lean; skills that
   are rarely needed stay `disable-model-invocation: true`; unused MCP servers
   and plugins are disabled.
6. **Protect the cached prefix.** Do not edit CLAUDE.md, settings, or the skill
   set mid-session unless needed — it invalidates the cache for the rest of the
   session.

## Not worth it by default

Shell-output compressors and status lines that re-run every turn (see guide,
Part V). Terse-output plugins shorten replies but often cost more on short tasks.

## Measuring

Change one thing at a time; compare `/context` and `/usage` before and after.
Keep only what measurably helps.
