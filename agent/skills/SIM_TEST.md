# Skill: SIM_TEST

## Purpose
Re-enact a Reddit interaction (post + comments + replies) in a local virtual environment WITHOUT TOUCHING THE INTERNET — to safely rehearse the approval flow, tone/format and reply quality.

## Serves Goals
- Draft quality (safe rehearsal before sending)
- Zero unapproved sends (live risk = 0, sandbox)

## When to Use
- When the user says "test", "prova", "simülasyon", "canlandır", "internete gitmesin" (English: "test", "rehearsal", "simulation", "act it out", "don't let it go online")
- When trying a new topic/tone — before touching a live subreddit

## Process
1. Decide the target subreddit and topic (if there is a MEMORY profile, use its tone/jargon).
2. Produce a single-file HTML mock (Reddit thread view):
   - A **red SİMÜLASYON bar** at the top + a note at the bottom: "test, Reddit'e bağlı değil, yorumlar temsilî (scrape değil)" ("test, not connected to Reddit, comments are illustrative (not scraped)").
   - Post: flair + non-clickbait title + body (CONTENT_DRAFT logic).
   - Illustrative comments: with game-specific jargon, NOT real users/scraped — generated for the test.
   - An OP-badged reply to each comment (OUTREACH_DRAFT/CONTENT_DRAFT tone): respectful, asks questions, no selling.
3. Open it in the browser (the critical step below).
4. Take a screenshot and show it to the user.
5. Save the output to outputs; learned tone/patterns → MEMORY.

## ⚠ Critical Technical Note (learned 2026-06-25)
- Playwright MCP **blocks the `file://` protocol**: `Error: Access to "file:" protocol is blocked`.
- Fix: start a local HTTP server and open it via `http://localhost:PORT/`.
  ```bash
  cd "<outputs klasörü>" && python -m http.server 8731 &   # veya: py -m http.server 8731
  # sonra: browser_navigate http://localhost:8731/<dosya>.html
  ```
- On Windows, if `python` is not available, try `py`. Use port 8731 if it is free; change it if it is taken.
- When done, shut down the server (free the port).

## Outputs
- `outputs/YYYY-MM-DD_reddit-gaming-agent_sim_[konu].html` — local mock
- `outputs/..._screenshot.png` — render evidence
- MEMORY → title/tone pattern that worked

## Quality Bar
- The mock always shows a visible SİMÜLASYON warning; zero risk of it being mistaken for live.
- Comments are marked as illustrative — no real/scraped data is used or stored.
- Nothing is sent to the internet (sandbox rule).

## Tools
- `browser_navigate` (localhost), `browser_take_screenshot`, `browser_snapshot`
- Bash: `python -m http.server` local serve

## Integration
- Input ← COMMUNITY_RESEARCH / TREND_SCAN (tone, jargon).
- If the rehearsal is approved → CONTENT_DRAFT / OUTREACH_DRAFT turn it into a live draft (still through the approval gate).
