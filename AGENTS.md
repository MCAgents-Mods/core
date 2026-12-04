---
name: Agent Entry File
description: Entry point for AI agents working in MCAgents-Mods/core. Summarizes the repository and links to detailed docs, skills, current state, and history.
tags:
  - agents/entry
updated: 2026-12-03
---

# Agent Entry File

> [!info] Audience
> This file and everything under `.agents/` are written for AI agents working in this repository. Human-facing documentation lives in `README.md` and `wiki/`.

`MCAgents-Mods/core` is MCAgents core (mod id `mcagents_core`), the shared foundation every MCAgents Minecraft mod builds on. It provides the language model API (`MCAgentsProvider`, `OpenRouterClient`), tools and the tool-calling agent, in-game holograms, the agents menu on G, and credential storage, shipped as one mod jar per loader. Consumer mods compile against its published library modules and never bundle it.

## Tech Stack

- Java 25, Gradle 9.7.1 via the committed wrapper (`gradle/wrapper/gradle-wrapper.properties`).
- Minecraft 26.3 only, on Forge, NeoForge and Fabric (`gradle/libs.versions.toml`).
- JUnit 5 tests wired in the root `build.gradle`; Gson provided by Minecraft.
- GitHub Actions for publishing to GitHub Packages and GitHub releases.

## Repository Map

| Path | Purpose |
|------|---------|
| `tool/` | Tools in pure Java: spec, schema, registry, worker pool. |
| `api/` | Pure Java contracts. |
| `common/` | Implementations: provider, routed model client, HTTP, agent, hologram arithmetic, `ModFiles`. |
| `platforms/shared/` | Loader-agnostic mod code: `CoreRuntime`, client and server halves. |
| `platforms/client/` | Holograms, the agents menu and settings, against vanilla Minecraft. |
| `platforms/server/` | The `/agents` dedicated server command. |
| `platforms/{forge,neoforge,fabric}/` | One mod jar per loader. |
| `gradle/libs.versions.toml` | Every dependency coordinate and the Minecraft version. |
| `.github/workflows/` | Publish and Release workflows. |
| `wiki/` | Human documentation, `wiki/api/` and `wiki/logs/`. |
| `.agents/` | Agent docs, skills, state, history, decisions, task records. |

## Key Boundaries

- Core is API only, keeps no memory, and never blocks: [Core Constraints](.agents/architecture/core-constraints.md).
- `api/`, `common/` and `platforms/shared/` never name a loader or Minecraft type; client code never reaches a dedicated server: [Module Layout](.agents/architecture/module-layout.md).
- Only the latest Minecraft release is supported: [Minecraft Platform](.agents/platforms/minecraft-platform.md).
- Every file on disk lives in `MCAgents/core/`: [Mod Files on Disk](.agents/platforms/mod-files.md).
- Never change `project-version` without the owner's approval: [Repository Conventions](.agents/conventions/repository-conventions.md).

## External Integrations

- Consumer mods (for example `chat`) depend on the published `io.github.mcagentsmods:core-{module}` artifacts from GitHub Packages and on the `mcagents_core` mod at runtime: [GitHub Workflows](.agents/ci/github-workflows.md).
- Model providers (OpenRouter, OpenAI, DeepSeek, Anthropic and custom providers) are called over HTTP with the player's keys: [Module Layout](.agents/architecture/module-layout.md).
- The owner's shared git and workflow conventions are served by the `lxagents-agents-base` MCP server: [Git Workflow](.agents/conventions/git-workflow.md).

## Documentation

### Architecture

- [Module Layout](.agents/architecture/module-layout.md): the eight modules, entry points, dependency and side rules.
- [Core Constraints](.agents/architecture/core-constraints.md): API only, no memory, nothing blocks.

### Platforms

- [Minecraft Platform](.agents/platforms/minecraft-platform.md): loaders, Minecraft version, sides, threading.
- [Forge Loader](.agents/platforms/forge-loader.md): `pack.mcmeta` and the drawing mixin.
- [Mod Files on Disk](.agents/platforms/mod-files.md): `MCAgents/core/` and moving old files.

### Build, CI and Conventions

- [Gradle Build](.agents/gradle/gradle-build.md): toolchain, catalog, scopes, generated paths.
- [GitHub Workflows](.agents/ci/github-workflows.md): Publish and Release.
- [Repository Conventions](.agents/conventions/repository-conventions.md): standing rules for every change.
- [Git Workflow](.agents/conventions/git-workflow.md): branches, commits, pull requests.

### Human Documentation

- [Human Documentation Map](.agents/documentation/human-docs-map.md): every `wiki/` page and what it covers.
- [Release Logs](.agents/documentation/release-logs.md): every released version.

## Skills

- [Maintain Agent Docs](.agents/skills/agent-docs/maintain-agent-docs.md): at the start and end of every task.
- [Connect the Shared Instruction Server](.agents/skills/agent-docs/connect-shared-instructions.md): when `lxagents-agents-base` is not listed.
- [Run a Task Chain](.agents/skills/workflow/run-a-task-chain.md): for every multi-step request.
- [Build and Test](.agents/skills/gradle/build-and-test.md): before every pull request.
- [Run a Dev Client](.agents/skills/gradle/run-dev-client.md): to see holograms or the menu.
- [Release a Version](.agents/skills/release/release-a-version.md): the last task of a chain.
- [Move to a New Minecraft Release](.agents/skills/platforms/move-minecraft-version.md): when a new release is out on every loader.

## State and History

- [Project Status](.agents/state/project-status.md): current state of the repository
- [Open Work](.agents/state/open-work.md): in-progress and planned work
- [Known Issues](.agents/state/known-issues.md): known bugs and limitations
- [History Index](.agents/history/history-index.md): chronological record of changes
- [Decisions Index](.agents/decisions/decisions-index.md): significant technical decisions
- [Task Records Overview](.agents/memory/tasks/tasks-overview.md): one record per task chain

## Working Rules

- Before starting a task, read Project Status, Open Work and Known Issues, and the task records that match the request.
- Run every multi-step request as a task chain: record on `plan/{slug}` first, release on `release/{version}` last.
- After changing the repository, update the affected `.agents/` files and add a history entry, as described in [Maintain Agent Docs](.agents/skills/agent-docs/maintain-agent-docs.md).
- Never write a session link or session identifier into anything committed or posted.
