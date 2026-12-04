# 0.15.1

Released: 2026-12-04

Documentation only. The agent documentation in `AGENTS.md` and `.agents/` follows a new
layout; nothing in the jars changes.

## Upgrading

- **Players: nothing to do.** The `v0.15.1` release carries
  `MCAgentsCoreForge-0.15.1+26.3.jar`, `MCAgentsCoreFabric-0.15.1+26.3.jar` and
  `MCAgentsCoreNeoforge-0.15.1+26.3.jar`, which behave exactly like 0.15.0.
- **Mods built on core:** no public type changed.

## Changed

- **Agent documentation.** `AGENTS.md` is a short index for AI agents. `.agents/` holds
  domain docs (`architecture/`, `platforms/`, `gradle/`, `ci/`, `conventions/`,
  `documentation/`), procedures in `skills/`, the current state in `state/`, an append-only
  change record in `history/`, and decision records in `decisions/`. The old index tree,
  rules, agent wiki and memory state are gone; task records stay in `.agents/memory/tasks/`.
- `README.md`, `wiki/information/overview.md` and `wiki/environments/setup.md` describe the
  new layout.
- `.gitignore` ignores `.mcp.json` and `mcps/`, where the shared instruction server is set up
  locally.
