---
name: Project Status
description: Current state of core, including implemented capabilities, build and test health, versions, and the last change, as last verified.
tags:
  - agents/state
updated: 2026-12-03
---

# Project Status

> [!abstract] Snapshot
> Core 0.15.0 is released from `master`: the model API, the tool-calling agent, holograms, the agents menu on G and the `/agents` server command, built for Minecraft 26.3 on Forge, NeoForge and Fabric. The agent docs were rebuilt to the current layout on 2026-12-03.

## Implemented Capabilities

- Model API: `MCAgentsProvider` (OpenRouter, OpenAI, DeepSeek, Anthropic) and the routed `OpenRouterClient` with tool calling, embeddings, prompt-cache hints, retries, key rotation and direct provider routes. Complete. See [[module-layout]].
- Chosen providers and the global model every mod falls back to (`GlobalModels`, `Models`). Complete since 0.13.0.
- Tools and the agent: `ToolRegistry`, `WorkerPool`, `Agents`, `ToolAgent`, player `AgentSettings`. Complete since 0.10.0. See [[0003-agents-mod-folded-into-core]].
- Holograms: button grid, select list, pick list, transcript, prompt and form panels; up to 8 at once; aimed, clicked, scrolled, carried with Z, closed beyond two chunks. Checked by hand in each loader's dev client.
- Credentials: pooling, rotation and storage in `MCAgents/core/mcagents.json`, with masked handles. Security review on 2026-10-11.
- `/agents` on dedicated servers at permission level 4 (Fabric, NeoForge, Forge). Checked on a Fabric dedicated server on 2026-10-30.
- Files on disk under `MCAgents/core/`, moved from old locations on start. See [[mod-files]].
- Test fixtures `StubTransport` and `StubKeySource` published from `core-common`.

## Build and Test Health

| Check | Command | Last Result | Verified |
|-------|---------|-------------|----------|
| Tests | `./gradlew test` | not run: Maven Central answered 429 to dependency resolution in this environment | 2026-12-03 |
| Publish workflow | `.github/workflows/publish.yml` on `master` | pass for `v0.15.0` | 2026-10-30 |

## Versions and Environment

- `project-version` 0.15.0 (`gradle.properties`).
- Java 25 toolchain; Gradle 9.7.1 (`gradle/wrapper/gradle-wrapper.properties`).
- Minecraft 26.3, Fabric Loader 0.19.5, Fabric API 0.162.0+26.3, Fabric Loom 1.18.4, NeoForge 26.3.0.76, ModDevGradle 2.0.148, Forge 26.3-66.0.11, ForgeGradle 7.0.40, Gson 2.14.0, JUnit 6.1.3 (`gradle/libs.versions.toml`).

## Last Change

- [[2026-12-03-update-agent-docs|2026-12-03 Update Agent Docs]]
