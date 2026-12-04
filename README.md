# Reddit Gaming Content Agent

> 🇹🇷 **Türkçe sürüm:** Bu projenin Türkçe belgeli hâli [Releases → Türkçe sürüm](https://github.com/VMG-Emjan/ai-reddit-content-agent/releases/tag/turkce) altında. *(A Turkish-language edition is available under Releases.)*

A Markdown-defined Claude Code agent that researches Reddit gaming communities and drafts posts, replies and outreach messages. Nothing is published without the user's explicit approval.

<!-- TODO: add demo GIF here -->

## Overview

This repo contains no application code. The agent is a set of Markdown files (mission, rules and six skill playbooks) that Claude Code reads and follows. It reads subreddits through a browser session the user has already logged into, via Playwright MCP. It records each community's rules and tone, then writes drafts. A post, comment or message is sent only after the user replies with the exact approval phrase `ONAY: GÖNDER` ("APPROVE: SEND").

Usage guide: [KULLANIM.md](KULLANIM.md)

## Features

- Maps the subreddits relevant to a game and records each one's rules, post formats, banned content, self-promotion tolerance and tone
- Scans hot, top and rising threads for themes, jargon and sensitive topics, and links every trend to its source post
- Writes a separate draft for each subreddit; the same text is never posted to two subreddits
- Drafts outreach messages that state their purpose, say replying is voluntary and keep pressure low
- Rehearses a thread offline as a local HTML mock-up before anything goes live
- Saves only patterns confirmed by several data points to the agent's memory

## How it works

```
knowledge/STRATEGY.md + AUDIENCE.md + MEMORY.md
                │
COMMUNITY_RESEARCH ──► TREND_SCAN ──► CONTENT_DRAFT / OUTREACH_DRAFT
                                              │
                              (optional) SIM_TEST: local HTML rehearsal
                                              │
              Approval proposal: target · context · risk check · draft · expected impact
                                              │
                 "ONAY: GÖNDER" → send via browser   |   no approval → draft only
                                              │
                                   SELF_IMPROVEMENT ──► MEMORY.md
```

| Skill | What it does |
|---|---|
| `COMMUNITY_RESEARCH` | Maps the main, genre, competitor and general gaming subreddits for a game. Reads each one's rules, wiki and sidebar, then ranks the subreddits by fit. |
| `TREND_SCAN` | Reads hot, top and rising posts. Pulls out recurring topics, in-jokes, sensitive topics and content opportunities. |
| `CONTENT_DRAFT` | Writes a post for one subreddit (no clickbait, correct flair and format), runs a risk check and presents it for approval. |
| `OUTREACH_DRAFT` | Drafts comments, replies and DMs to players, modders and creators. |
| `SELF_IMPROVEMENT` | Reviews how approved content performed and studies high-engagement posts. Writes only validated patterns to `MEMORY.md`. |
| `SIM_TEST` | Builds a single-file HTML mock-up of a thread with a red SIMULATION banner and clearly labelled sample comments, serves it on localhost and takes a screenshot. |

Each skill writes date-prefixed reports to `outputs/`, for example `YYYY-MM-DD_reddit-gaming-agent_draft_<sub>.md`.

## Safety and rules

These rules come from [`agent/RULES.md`](agent/RULES.md) and [`agent/AGENT.md`](agent/AGENT.md):

- **Approval gate:** no post, comment, reply, DM, chat message or modmail is sent without explicit approval. Every proposal is marked *awaiting user approval*. If the user asks for changes, the agent revises the draft and submits it again.
- If there is a risk of a ban, spam or a rule violation, the agent does not send. It warns the user and hands the decision back.
- Browsing is slow and human-paced, with pauses between actions. The agent never tries to get around bans or rate limits, and never creates fake accounts, astroturfs or generates artificial hype.
- The agent discloses when it is acting for a brand or a game. It writes no hidden ads.
- The user logs in to Reddit manually. The agent never logs or displays passwords, tokens or session cookies.
- It does not keep deleted content or collect Reddit content as a training dataset.
- It does not message a user again after no reply unless the user approves.

Target KPIs are defined in `AGENT.md` and have not been measured: 0 unapproved sends, rules documented for every target subreddit before posting, at least 70% of first drafts approved, and at most 5% of posts removed or net-downvoted.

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

## Status and limitations

- The agent is made of prompts only. Its behaviour depends on Claude Code following the Markdown instructions; no code enforces the rules and there are no automated tests.
- The docs mention files that are not in this repo: `agent/HEARTBEAT.md` (the run cycle), `MEMORY.md`, `journal/`, `data/imports/` and a sample simulation output. They are created at runtime or need to be added; `outputs/` and `data/` are gitignored.
- Browser automation depends on Reddit's current web interface.
- The agent and skill files are written in English. The approval phrase (`ONAY: GÖNDER`), the status line (`Bekliyor: kullanıcı onayı`), the SIM_TEST trigger words and a few `MEMORY.md` section names stay in Turkish so existing workflows keep matching.
- To run it inside a multi-agent workspace, copy `agent/` to `agents/reddit-gaming-agent/` and add it to `AGENT_REGISTRY.md`.
