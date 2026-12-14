---
name: Release Logs
description: The layout of core's versioned change logs under wiki/logs/ and the list of every released version, newest first.
tags:
  - agents/domain
  - area/documentation
related:
  - "[Release a Version](../skills/release-a-version/SKILL.md)"
  - "[[human-docs-map]]"
source-paths:
  - wiki/logs/
updated: 2026-12-04
---

# Release Logs

Every released version has a directory `wiki/logs/{Major}/{Minor}/{Patch}/` (numeric segments only, no `v`, no padding) holding `CHANGELOG.md`. The Release workflow uses that file as the GitHub release notes.

## Rules and Invariants

- Creating a version directory is a version claim and needs the owner's approval. See [[repository-conventions#^version-rule]].
- Add a row to the table below in the same commit that adds a version directory.
- A version directory may also hold `MIGRATION.md`, `BREAKING.md`, `UPGRADE.md` or `NOTES.md`.

## Versions

| Version | Directory | Summary |
|---------|-----------|---------|
| 0.15.1 | `wiki/logs/0/15/1/` | Documentation only: the agent docs in `AGENTS.md` and `.agents/` follow the new layout; the jars are unchanged. |
| 0.15.0 | `wiki/logs/0/15/0/` | `/agents` on dedicated servers, hidden from and refused to everyone below permission level 4; the token rotation and the form drop-down split into classes of their own. |
| 0.14.0 | `wiki/logs/0/14/0/` | Every file core keeps is in `MCAgents/core/`: settings, the global model and the key file, a server's too, moved there from their old places on first start; `ModFiles` moves any mod's files the same way. |
| 0.13.2 | `wiki/logs/0/13/2/` | Build only: each platform module is one folder with one `build.gradle` and one `src/`, with no `26.3/` subproject, and the catalog names the Minecraft version; the jars are unchanged. |
| 0.13.1 | `wiki/logs/0/13/1/` | Build only: the loader modules declare core's own modules with `implementation`, while Fabric Loader, Fabric API and Forge stay `compileOnly`; the jars are unchanged. |
| 0.13.0 | `wiki/logs/0/13/0/` | Each request goes to the provider the player picked, at its own address; `ModelChoice`, `ModelProvider`, and the global model (`GlobalModels`, `Models`) every mod falls back to. |
| 0.12.0 | `wiki/logs/0/12/0/` | Pages with fields as holograms: the `Form` panel and its rows, typing into any box, `Hologram.onClose`, and SETTINGS as a Settings hologram. |
| 0.11.1 | `wiki/logs/0/11/1/` | Build only: the loader modules compile with `compileOnly` (plus a `runtimeOnly` for the dev client) instead of `implementation`; the jars are unchanged. |
| 0.11.0 | `wiki/logs/0/11/0/` | Several holograms stand at once, up to 8, each aimed, carried and closed on its own; new `PickList` panel and buttons under a `Transcript`. |
| 0.10.1 | `wiki/logs/0/10/1/` | Typing into a hologram's prompt works on Minecraft 26.3: the typing screen asks the game for text input. |
| 0.10.0 | `wiki/logs/0/10/0/` | The agents mod folded in: the `tool` module, the agent, the agents menu on G and its settings, under core's packages; `mcagents_agents` refused. |
| 0.9.0 | `wiki/logs/0/9/0/` | Artifact ids drop the repeated `mcagents-`, as in `core-api`, and only the library modules are published; the loader jars go to GitHub releases only. |
| 0.8.0 | `wiki/logs/0/8/0/` | Only the latest Minecraft release, 26.3: the 26.2 jars are gone and artifact ids no longer carry the Minecraft version. |
| 0.7.0 | `wiki/logs/0/7/0/` | Minecraft 26.3 beside 26.2: every loader jar built once per Minecraft version, with the version in jar names and artifact ids. |
| 0.6.1 | `wiki/logs/0/6/1/` | The Release workflow attaches the Forge, Fabric and NeoForge jars to each version's GitHub release; no code changes. |
| 0.6.0 | `wiki/logs/0/6/0/` | Holograms: panels a mod opens in the world, aimed at and clicked, carried with Z and gone beyond two chunks; the web console is removed. |
| 0.5.3 | `wiki/logs/0/5/3/` | The API documentation moves to `wiki/api/`, one page per scope; no code changes. |
| 0.5.2 | `wiki/logs/0/5/2/` | The Forge jar carries `pack.mcmeta`, so Forge 26.2 loads core's resources and creates worlds. |
| 0.5.1 | `wiki/logs/0/5/1/` | `mcagents-core-common`'s test fixtures resolve from the published artifacts; nothing in the jars changes. |
| 0.5.0 | `wiki/logs/0/5/0/` | Core becomes the mods foundation: Bukkit removed, one jar per loader, the shared model client and web console, and the Publish workflow that ships it. |
| 0.4.0 | `wiki/logs/0/4/0/` | The request timeout becomes configurable, and stays the only timeout in MCAgents. |
| 0.3.0 | `wiki/logs/0/3/0/` | The command becomes /agents and can add or revoke tokens in game, with masked handles in tab completion. |
| 0.2.0 | `wiki/logs/0/2/0/` | Credentials move into core entirely: its own config.yml, the shared mcagents.json, and the /mcagents command. |
| 0.1.0 | `wiki/logs/0/1/0/` | First functional release: the agent API, four vendors, a loadable Bukkit plugin, and credential pooling. |
