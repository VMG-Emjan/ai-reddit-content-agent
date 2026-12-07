[← Back to README](../README.md)

# Setup and reference

## Tech stack

Claude Code, Playwright MCP (`browser_navigate`, `browser_snapshot` and `browser_evaluate` for reading; `browser_type` and `browser_click` only after approval), Python 3 `http.server` for SIM_TEST, and Markdown. The Reddit Data API is optional and not currently used.

## Getting started

1. Install [Claude Code](https://claude.com/claude-code) and add Playwright MCP:
   ```bash
   claude mcp add playwright -- npx @playwright/mcp@latest
   ```
2. Install Python 3 (only SIM_TEST needs it).
3. Log in to Reddit by hand in the browser that Playwright uses.
4. Fill in `knowledge/STRATEGY.md` (target games, priority, tone) and `knowledge/AUDIENCE.md`. If STRATEGY is empty, the agent starts with COMMUNITY_RESEARCH.
5. Open the repo in Claude Code and give the agent a task:
   ```
   Read agent/AGENT.md and agent/RULES.md, then research the subreddits for <game>.
   ```
   A typical first session runs COMMUNITY_RESEARCH, then TREND_SCAN, then CONTENT_DRAFT, which stops and waits for approval. Ask it to "simulate first" to run SIM_TEST before anything goes live.

Playwright MCP blocks `file://` URLs, so SIM_TEST serves its mock-up with `python -m http.server 8731` and opens it at `http://localhost:8731/`.

## Project structure

```
agent/
├── AGENT.md         mission, KPI targets, input/output contracts
├── RULES.md         approval gate, boundaries, technical method
├── skills/          six skill playbooks
└── scripts/         empty placeholder
knowledge/
├── STRATEGY.md      template: target games, priority, tone
└── AUDIENCE.md      template: community, jargon, sensitivities
KULLANIM.md          usage guide
```
