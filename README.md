<div align="center">

<img src="docs/assets/logo.svg" alt="Reddit Gaming Content Agent logo" width="120">

# Reddit Gaming Content Agent

**Research gaming subreddits and draft posts, with nothing sent unless you say so.**

A Markdown-defined Claude Code agent that maps communities, scans trends and drafts posts and replies.<br />
Every send waits for the exact approval phrase `ONAY: GÖNDER`.

[![Claude Code](https://img.shields.io/badge/Claude%20Code-agent-d97757?style=flat-square)](agent/AGENT.md)
[![Playwright MCP](https://img.shields.io/badge/Playwright-MCP-2ead33?style=flat-square)](https://github.com/microsoft/playwright-mcp)
[![Skills](https://img.shields.io/badge/skills-6-4493f8?style=flat-square)](agent/skills/)
[![Approval gate](https://img.shields.io/badge/sends-approval%20only-f4c430?style=flat-square)](docs/safety.md)

<sub>**English** · [Türkçe sürüm (Releases)](https://github.com/VMG-Emjan/ai-reddit-content-agent/releases/tag/turkce)</sub>

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/safety.md"><img alt="Safety and rules" src="https://img.shields.io/badge/Safety%20and%20rules-24292f?style=for-the-badge" height="40"></a> <a href="docs/architecture.md"><img alt="How it works" src="https://img.shields.io/badge/How%20it%20works-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="Strategy, community research, trend scan, draft, approval gate." width="1000" />

<sub>Research first, one draft per subreddit, and a hard stop before anything is posted.</sub>

<img src="docs/assets/readme/screen-approval-gate.jpg" alt="agent/RULES.md rendered by GitHub, showing the absolute approval gate." width="1000" />

<sub>The agent's top rule as written in `agent/RULES.md`, rendered with GitHub's Markdown API. The repo has no runnable code, so the rule file itself is shown.</sub>

</div>

## What the Reddit Content Agent does

Posting in gaming communities goes wrong when a brand ignores a subreddit's rules or tone. This agent is a set
of Markdown files (mission, rules and six skill playbooks) that Claude Code follows. It reads subreddits through
a browser you have logged into yourself, records each community's rules and tone, then writes drafts.

| Skill | What it does |
|---|---|
| `COMMUNITY_RESEARCH` | Maps relevant subreddits, reads rules, wiki and sidebar, ranks by fit |
| `TREND_SCAN` | Hot, top and rising posts: topics, in-jokes, sensitive subjects |
| `CONTENT_DRAFT` | One post per subreddit, risk check, approval proposal |
| `OUTREACH_DRAFT` | Comments, replies and DMs with low pressure |
| `SELF_IMPROVEMENT` | Writes only validated patterns to `MEMORY.md` |
| `SIM_TEST` | Local HTML rehearsal of a thread before going live |

## Get started

```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```

Log in to Reddit by hand in Playwright's browser, fill in `knowledge/STRATEGY.md` and `knowledge/AUDIENCE.md`,
then ask Claude Code: `Read agent/AGENT.md and agent/RULES.md, then research the subreddits for <game>.`
More in [setup and reference](docs/reference.md#getting-started) and [KULLANIM.md](KULLANIM.md).

## Showcases

### Every send waits behind the approval gate

<img src="docs/assets/readme/gate.svg" alt="Approval proposal with target, context, risk check, draft and expected impact; sent only on ONAY: GÖNDER." width="800" />

<img src="docs/assets/readme/screen-approval-gate.jpg" alt="The approval gate and boundaries in agent/RULES.md." width="800" />

<sub>`agent/RULES.md` rendered with GitHub's Markdown API (first screen).</sub>

### Rehearse a thread before it goes live

<img src="docs/assets/readme/simtest.svg" alt="SIM_TEST builds a local HTML mock-up with a SIMULATION banner and serves it on localhost." width="800" />

<img src="docs/assets/readme/screen-sim-test.jpg" alt="agent/skills/SIM_TEST.md rendered by GitHub." width="800" />

<sub>The SIM_TEST playbook, `agent/skills/SIM_TEST.md`, rendered with GitHub's Markdown API (first screen).</sub>

## How it works

Strategy and audience notes feed community research, then trend scans, then drafts. A draft becomes an approval
proposal; only `ONAY: GÖNDER` sends it through the browser. [Flow and skill table →](docs/architecture.md)

## Quality

- Prompts only: no code enforces the rules and there are no automated tests.
- KPI targets in `AGENT.md` (0 unapproved sends, ≥70% first drafts approved) have not been measured.

## Known limitations

- Behaviour depends on Claude Code following the Markdown instructions.
- `agent/MEMORY.md` is an empty example template; `data/imports/` and `outputs/` are created at runtime and not in the repo.
- Browser automation depends on Reddit's current web interface.

More in [status and limitations](docs/limitations.md).

## Documentation

| Page | Contents |
|---|---|
| [Overview and features](docs/overview.md) | What the agent is and its features |
| [How it works](docs/architecture.md) | Flow and the six skills |
| [Safety and rules](docs/safety.md) | Approval gate and boundaries |
| [Setup and reference](docs/reference.md) | Tech stack, getting started, project structure |
| [Status and limitations](docs/limitations.md) | What is missing and why |
| [KULLANIM.md](KULLANIM.md) | Usage guide |
