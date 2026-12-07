[← Back to README](../README.md)

# Safety and rules

## Safety and rules

These rules come from [`agent/RULES.md`](../agent/RULES.md) and [`agent/AGENT.md`](../agent/AGENT.md):

- **Approval gate:** no post, comment, reply, DM, chat message or modmail is sent without explicit approval. Every proposal is marked *awaiting user approval*. If the user asks for changes, the agent revises the draft and submits it again.
- If there is a risk of a ban, spam or a rule violation, the agent does not send. It warns the user and hands the decision back.
- Browsing is slow and human-paced, with pauses between actions. The agent never tries to get around bans or rate limits, and never creates fake accounts, astroturfs or generates artificial hype.
- The agent discloses when it is acting for a brand or a game. It writes no hidden ads.
- The user logs in to Reddit manually. The agent never logs or displays passwords, tokens or session cookies.
- It does not keep deleted content or collect Reddit content as a training dataset.
- It does not message a user again after no reply unless the user approves.

Target KPIs are defined in `AGENT.md` and have not been measured: 0 unapproved sends, rules documented for every target subreddit before posting, at least 70% of first drafts approved, and at most 5% of posts removed or net-downvoted.
