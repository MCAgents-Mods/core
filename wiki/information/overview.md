# Overview

`core` is the shared foundation repository for **MCAgents-Mods**. It holds the
agent and API code that MCAgents' Minecraft mods build on, so that behavior
common to several mods lives in one place instead of being copied between them.

What that means today is one capability: driving language model agents —
OpenRouter, OpenAI, DeepSeek, and Anthropic — from a mod, either through
`MCAgentsProvider` or through `OpenRouterClient`, the routed client with tool
calling, embeddings, prompt caching and retries. It also draws the holograms
mods open in the world, the only way MCAgents talks to the player: no MCAgents
mod serves a web page. Since 0.10.0 it also carries the agent layer that was the
agents mod: the tool registry mods add tools to, the agent that picks and calls
them, and the menu the player shows with G, where each mod adds its button. That
menu, with its Settings hologram, is all core opens itself. It
has no commands, no permissions, and no memory: it stores no conversation and no
per player state, so a consumer keeps whatever history it wants and replays it.

## Current state

The `tool` module holds tools in pure Java: the registry every mod adds tools to and the
worker pool that runs them. The `api` and `common` modules carry the agent API and its
implementation.
`platforms/shared` holds what every loader shares, including the two physical
sides, `platforms/client` the holograms, drawn through vanilla Minecraft, and
`platforms/{forge,neoforge,fabric}` each build one mod jar for the latest Minecraft
release, today 26.3, the only version core supports. What exists today is:

| Path | What it is |
|---|---|
| `README.md` | Project overview and quick start. |
| `AGENTS.md` | Entry point for agents: a short summary of the repository and links into `.agents/`. |
| `LICENSE` | MIT license, `Copyright (c) 2026 MCAgents`. |
| `settings.gradle`, `build.gradle`, `gradle.properties` | The Gradle multi project build configuration. |
| `gradlew`, `gradlew.bat`, `gradle/` | The Gradle wrapper and the version catalog. |
| `tool/`, `api/`, `common/`, `platforms/` | The eight build modules — see [`modules.md`](modules.md). |
| `.agents/` | Agent documentation: domain docs, skills, current state, history, decisions and task records. |
| `wiki/` | This documentation tree. |
| `.github/workflows/publish.yml` | The Publish workflow, which ships each new version from `master`. |
| `.github/workflows/release.yml` | The Release workflow, which attaches the Forge, Fabric and NeoForge jars to each version's GitHub release. |

Two GitHub Actions workflows run on `master`. `.github/workflows/publish.yml` publishes
and tags a release when a new version reaches `master`; `.github/workflows/release.yml`
then builds the three loader jars from that tag and attaches them to its GitHub release.
Nothing runs on a pull request. Build, test, and publish commands, and how a release is
published, are on [`../environments/setup.md`](../environments/setup.md).

## How the repository is organized

The project keeps two kinds of content apart:

* **Documentation** — pages a person reads — lives under `wiki/`, at
  `wiki/{folder}/{file-name}.md`. This page is one of them.
* **Agent documentation** — what an AI agent reads before working here — starts at
  `AGENTS.md` and lives under `.agents/`: domain docs in folders named for the area they
  cover, procedures in `.agents/skills/`, the current state in `.agents/state/`, an
  append-only change record in `.agents/history/`, decisions in `.agents/decisions/`, and
  one record per task in `.agents/memory/tasks/`. Agent files link to pages here instead of
  repeating them.
* **Overviews** — `README.md` and `AGENTS.md` — stay short and point elsewhere.

## Change logs

Released versions are recorded under `wiki/logs/{Major}/{Minor}/{Patch}/`. The
current version is `0.15.1`. Each version's directory holds its `CHANGELOG.md`.
