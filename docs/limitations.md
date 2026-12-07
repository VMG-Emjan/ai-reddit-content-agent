[← Back to README](../README.md)

# Status and limitations

## Status and limitations

- The agent is made of prompts only. Its behaviour depends on Claude Code following the Markdown instructions; no code enforces the rules and there are no automated tests.
- The docs mention files that are not in this repo: `agent/HEARTBEAT.md` (the run cycle), `MEMORY.md`, `journal/`, `data/imports/` and a sample simulation output. They are created at runtime or need to be added; `outputs/` and `data/` are gitignored.
- Browser automation depends on Reddit's current web interface.
- The agent and skill files are written in English. The approval phrase (`ONAY: GÖNDER`), the status line (`Bekliyor: kullanıcı onayı`), the SIM_TEST trigger words and a few `MEMORY.md` section names stay in Turkish so existing workflows keep matching.
- To run it inside a multi-agent workspace, copy `agent/` to `agents/reddit-gaming-agent/` and add it to `AGENT_REGISTRY.md`.
