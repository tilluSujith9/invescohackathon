# Installed skills

Auto = Claude may load it when relevant. Manual = invoke with `/<name>` (description not loaded into context, zero per-turn cost).

| Skill | Mode | Source | Notes |
|---|---|---|---|
| adapt | Manual | tyfarrago-hub/taste |  |
| animate | Manual | tyfarrago-hub/taste |  |
| audit | Manual | tyfarrago-hub/taste |  |
| banner-design | Manual | nicohodt/claude-code-ui-ux-skill | AI image steps need a Gemini API key |
| bolder | Manual | tyfarrago-hub/taste |  |
| brand | Manual | nicohodt/claude-code-ui-ux-skill | AI image steps need a Gemini API key |
| brandkit | Manual | tyfarrago-hub/taste | written for image-generation/Codex agents |
| clarify | Manual | tyfarrago-hub/taste |  |
| colorize | Manual | tyfarrago-hub/taste |  |
| context-efficiency | Auto | faizanOckto/claude-token-skills |  |
| cosmic-glass-dashboard | Manual | tyfarrago-hub/taste |  |
| critique | Manual | tyfarrago-hub/taste |  |
| delegate-reading | Auto | faizanOckto/claude-token-skills |  |
| delight | Manual | tyfarrago-hub/taste |  |
| design-system | Manual | nicohodt/claude-code-ui-ux-skill |  |
| design-taste-frontend | Manual | tyfarrago-hub/taste |  |
| design | Manual | nicohodt/claude-code-ui-ux-skill | AI image steps need a Gemini API key |
| distill | Manual | tyfarrago-hub/taste |  |
| do | Manual | thedotmack/claude-mem | runs plan phases via subagents |
| emil-design-eng | Manual | tyfarrago-hub/taste |  |
| frontend-design | Auto | anthropics/skills |  |
| full-output-enforcement | Manual | tyfarrago-hub/taste |  |
| gpt-taste | Manual | tyfarrago-hub/taste | written for image-generation/Codex agents |
| handoff | Auto | thedotmack/claude-mem |  |
| harden | Manual | tyfarrago-hub/taste |  |
| high-end-visual-design | Manual | tyfarrago-hub/taste |  |
| image-to-code | Manual | tyfarrago-hub/taste | written for image-generation/Codex agents |
| imagegen-frontend-mobile | Manual | tyfarrago-hub/taste | written for image-generation/Codex agents |
| imagegen-frontend-web | Manual | tyfarrago-hub/taste | written for image-generation/Codex agents |
| impeccable | Auto | tyfarrago-hub/taste |  |
| industrial-brutalist-ui | Manual | tyfarrago-hub/taste |  |
| layout | Manual | tyfarrago-hub/taste |  |
| learn-codebase | Manual | thedotmack/claude-mem | reads every file — expensive; prefer Graphify |
| make-plan | Auto | thedotmack/claude-mem |  |
| memory | Auto | alexanderop/claude-code-memory |  |
| minimalist-ui | Manual | tyfarrago-hub/taste |  |
| optimize | Manual | tyfarrago-hub/taste |  |
| overdrive | Manual | tyfarrago-hub/taste |  |
| polish | Manual | tyfarrago-hub/taste |  |
| quieter | Manual | tyfarrago-hub/taste |  |
| redesign-existing-projects | Manual | tyfarrago-hub/taste |  |
| shape | Manual | tyfarrago-hub/taste |  |
| slides | Manual | nicohodt/claude-code-ui-ux-skill |  |
| stitch-design-taste | Manual | tyfarrago-hub/taste | Google Stitch DESIGN.md generator |
| superdesign | Manual | superdesigndev/superdesign-skill | needs `npx @superdesign/cli login` (Superdesign account) |
| token-optimization | Auto | khasky/claude-code-token-optimization (guide → skill) |  |
| typeset | Manual | tyfarrago-hub/taste |  |
| ui-styling | Manual | nicohodt/claude-code-ui-ux-skill |  |
| ui-ux-pro-max | Auto | nicohodt/claude-code-ui-ux-skill |  |
| website | Manual | tyfarrago-hub/taste |  |

Not installed: claude-mem's worker-backed skills (mem-search, smart-explore, etc.) need its background service and local database, which an ephemeral cloud container loses; `alexanderop/claude-code-memory` (wired via `.mcp.json` + `.claude/settings.json` hooks, stored in `.claude/memory/`) covers persistent memory instead. The taste repo's older duplicate `ui-ux-pro-max` was skipped in favor of nicohodt's newer one.
