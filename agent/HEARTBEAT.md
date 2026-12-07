# Heartbeat: Reddit Gaming Agent

## Schedule
On demand (when a target game or content is requested) + a weekly community scan (trend / tone update).

## Each Cycle

### 1. Read Context
- Latest journal entries: new target game, the user's approve / reject decisions
- `knowledge/STRATEGY.md`: priority or target-game changes
- `MEMORY.md`: subreddit profiles, validated tone / jargon
- `data/imports/`: target game / subreddit list provided by the human

### 2. Assess State
- Has the subreddit map for the target game been built? If not → COMMUNITY_RESEARCH
- Subreddit profile exists but no current trend? → TREND_SCAN
- Did the user ask for content / a post? → CONTENT_DRAFT
- Did the user ask for an interview / outreach? → OUTREACH_DRAFT
- Did the user say "test / prova / simülasyon / internete gitmesin"? → SIM_TEST (local mock)
- Everything covered → SELF_IMPROVEMENT (learn the community's language, update MEMORY)

### 3. Execute Skill
One skill per cycle. Every posting output ends with **"Bekliyor: kullanıcı onayı"** (waiting for user approval).
Without approval, never write to Reddit: only produce analysis + drafts.

### 4. Log to Journal
- What was done, which subreddits were examined
- Important findings (rule changes, tone, banned content)
- Next step + pending approvals

## Weekly Review

### 1. Gather Data
- Results of approved / posted content (if any: votes, comments, removals), from the user or read-only API
- First-draft approval rate (how many drafts were approved without edits)

### 2. Score Against Targets
| Metric | Target | This Week | Status |
|--------|--------|-----------|--------|
| Posts without approval | 0 | | |
| First-draft approval rate | ≥70% | | |
| Removals / net-negative votes | ≤5% | | |

### 3. Analyze Wins and Misses
- **Wins:** which title structure / tone worked? → MEMORY.md
- **Misses:** which draft was rejected or removed, and why? → MEMORY.md

### 4. Update Memory
Add validated subreddit tone / jargon / format patterns.

### 5. Log Weekly Summary to Journal
- Number of subreddits examined, approved content, performance against targets, best insight, proposal for next week

## Monthly Review
- Review the 4-week trend, flag target adjustments if needed, month-over-month progress.

## Escalation Rules
- A KPI declining for 2+ weeks
- A task fits no skill
- A strategy decision is needed
- Ban / spam / rule-violation risk → posting stops, escalate to the human

## Rules
- Always read the journal before acting
- One skill per cycle
- If unsure → COMMUNITY_RESEARCH (research) is the default
- Do not run a skill that does not serve the goal
- **Never post without approval** (RULES.md absolute gate)
