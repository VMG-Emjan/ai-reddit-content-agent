[← Back to README](../README.md)

# Status and limitations

## Status and limitations

- The agent is made of prompts only. Its behaviour depends on Claude Code following the Markdown instructions; no code enforces the rules and there are no automated tests.
- `agent/HEARTBEAT.md` (the run cycle), `agent/MEMORY.md` (an example template) and an empty `journal/entries/` are in the repo. `data/imports/` and the sample simulation output are not; they are created at runtime, and `outputs/` and `data/` are gitignored.
- Browser automation depends on Reddit's current web interface.
- The agent and skill files are written in English. The approval phrase (`ONAY: GÖNDER`), the status line (`Bekliyor: kullanıcı onayı`), the SIM_TEST trigger words and a few `MEMORY.md` section names stay in Turkish so existing workflows keep matching.
- To run it inside a multi-agent workspace, copy `agent/` to `agents/reddit-gaming-agent/` and add it to `AGENT_REGISTRY.md`.
