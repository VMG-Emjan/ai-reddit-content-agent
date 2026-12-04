# Reddit Gaming Content Creator & Analysis — Usage Guide

This package is a Markdown-based Claude Code agent that does **research + content + outreach** for Reddit gaming communities. No build, no runtime — everything works with `.md` files + Claude Code.

> ⚠ **ABSOLUTE RULE:** No post / comment / reply / DM / modmail is sent **without explicit approval**. The approval command is: **`ONAY: GÖNDER`** ("APPROVE: SEND").

---

## 1. Requirements (on another computer)

| Required | Why | Installation |
|---------|-------|---------|
| **Claude Code** (CLI / VSCode extension) | Interprets/runs the agent | claude.com/code |
| **Playwright MCP** | Primary method — browser automation (reading Reddit + sending) | Add as an MCP (below) |
| **Python 3** | SIM_TEST local server (`python -m http.server`) | python.org |
| **Reddit account** | A logged-in session in the browser | Manual login (the password is never given to the agent) |

The Reddit Data API is **optional** — not currently used; the browser is primary.

### Adding Playwright MCP
```bash
claude mcp add playwright -- npx @playwright/mcp@latest
```
(or define the playwright server in the project's `.mcp.json`)

---

## 2. Setup (moving this package to a new machine)

1. Copy the `Reddit Gaming Content Creator and Analysis` folder to the new machine.
2. Open Claude Code in the folder.
3. The contents of `agent/` are the complete agent. Standalone folders: `knowledge/`, `journal/`, `data/` (empty stubs — at the root level).
4. If you want to embed it in an existing multi-agent workspace: copy the `agent/` folder as `agents/reddit-gaming-agent/` and add a row to `AGENT_REGISTRY.md`.

---

## 3. Running

Tell Claude Code:
```
Read agent/HEARTBEAT.md and run this cycle.
```
The agent: reads context (MEMORY, journal) → picks a skill → produces output → logs to the journal.

### Skill flow
| Skill | What it does | Trigger |
|-------|----------|-------------|
| **COMMUNITY_RESEARCH** | Subreddit map + rules/tone/self-promo tolerance | "Research the subreddits for game X" |
| **TREND_SCAN** | Current trends/jargon/sensitivities | "What are people talking about on r/X" |
| **CONTENT_DRAFT** | Post draft (subreddit-specific, no copy-paste) | "Prepare a post" |
| **OUTREACH_DRAFT** | Outreach/DM/reply draft | "Write an outreach message to this person" |
| **SELF_IMPROVEMENT** | Learn the community's language → MEMORY | automatic / "improve yourself" |
| **SIM_TEST** | Local virtual rehearsal (NO internet) | "test / simulation / act it out" |

---

## 4. Approval Flow (for every send)

The agent presents every send proposal in this format:
1. **Target:** subreddit / user / thread link
2. **Context:** why we are replying/posting
3. **Risk check:** spam / advertising / rules / misunderstanding
4. **Draft to be written:** `[full text]`
5. **Expected impact:** discussion / feedback / outreach invitation

Status: **"Awaiting: user approval"**.
- To send: **`ONAY: GÖNDER`**
- To change: write the correction → the agent revises → resubmits for approval.
- Without approval: the agent only produces analysis + drafts and **does not write** to Reddit.

---

## 5. SIM_TEST (virtual rehearsal — does not touch the internet)

When a "test/simulation" is requested, the agent:
1. Generates an HTML mock-up (Reddit thread view, with a red SİMÜLASYON (SIMULATION) bar at the top).
2. Starts a local server: `python -m http.server 8731` (folder = `agent/outputs`).
3. Opens `http://localhost:8731/...html` in the browser and takes a screenshot.

> ⚠ **Note:** Playwright blocks the `file://` protocol (`Access to "file:" protocol is blocked`). That is why the HTML must always be opened via a **localhost HTTP server**. If `python` is not available, try `py -m http.server`.

A sample output is included in this package: `agent/outputs/2026-06-25_reddit-gaming-agent_sim_bg3-thread.html`

---

## 6. Prohibitions (the agent must comply)
- Unapproved sending — **never**.
- Copy-pasting the same text to 2+ subreddits.
- Astroturfing, fake users, artificial hype, hidden advertising.
- Manipulation by hiding the AI/agent identity (if you represent a brand, say so transparently).
- Circumventing bans/rate limits.
- Turning Reddit content into training data/datasets; keeping deleted content.
- Logging account information/tokens/secrets or writing them into reports.
- Messaging a user who has not replied again without approval.

---

## 7. KPIs
| KPI | Target |
|-----|-------|
| Unapproved sends | **0 (absolute)** |
| Subreddit preparation coverage | ≥100% (before sending) |
| First-draft approval rate | ≥70% |
| Removal / net-negative votes | ≤5% |

---

## 8. Suggested first use
1. "Research the subreddits for Baldur's Gate 3" → COMMUNITY_RESEARCH
2. "Scan the trends on r/BaldursGate3" → TREND_SCAN
3. "Prepare a post draft" → CONTENT_DRAFT → waits for approval
4. Before going live: "run a simulation first" → SIM_TEST

Detailed rules: `agent/RULES.md` · Behavior cycle: `agent/HEARTBEAT.md` · Goals/KPIs: `agent/AGENT.md`
