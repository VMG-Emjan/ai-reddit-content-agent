[← Back to README](../README.md)

# How it works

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
