# Skill: OUTREACH_DRAFT

## Purpose
Prepare respectful interview/outreach drafts for players, mod makers, content creators and community members; produce replies to comments/DMs/threads. **Every message is sent only with user approval.**

## Serves Goals
- Draft quality
- Zero unapproved sends (absolute)

## Inputs
- Target user/thread link (from the user)
- MEMORY.md → community tone/jargon
- TREND_SCAN → interview opportunities (active, relevant people)

## Process
1. Clarify the target and context: why we are reaching out to this person and what we want to talk about.
2. The first interview message draft states EXPLICITLY:
   - why we reached out
   - what we want to talk about
   - that it is voluntary
   - that not replying is fine
3. Tone: short, respectful, low pressure. No mass DMs / spam / manipulative language.
4. If it is a reply to a comment/thread/DM: read the thread context and write a natural, relevant reply.
5. Risk check: perceived spam, pushiness, misunderstanding.
6. Present it in the approval format (RULES.md) → **"Bekliyor: kullanıcı onayı"** ("Waiting: user approval").
7. "ONAY: GÖNDER" → send. Correction → revise → back to approval.
8. **Get the user's approval before writing again to a user who has not replied.**

## Outputs
- `outputs/YYYY-MM-DD_reddit-gaming-agent_draft_outreach_[kim].md` — message draft + risk + approval status
- Journal entry (message sent, reply status)

## Quality Bar
- The first message conveys that it is voluntary and low pressure.
- No mass/serial messages; each one is personal to the recipient.
- If no reply comes, no follow-up is sent without approval.
- No manipulation by hiding the AI/agent identity; transparent if acting as a brand representative.
- Never sent without approval.

## Tools (primary: Chrome/Playwright MCP)
- Reading: `browser_navigate`, `browser_snapshot` (thread/profile context)
- Sending (ONLY after "ONAY: GÖNDER"): `browser_navigate` to chat/DM/reply → `browser_type` → `browser_click` send. Slow, user's session.
- Optional: if the Reddit API works, the DM/comment endpoint

## Integration
- Input ← TREND_SCAN (opportunity), COMMUNITY_RESEARCH (tone).
- Result → SELF_IMPROVEMENT, weekly review.
