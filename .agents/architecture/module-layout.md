---
name: Module Layout
description: The eight Gradle modules of core, what each one holds, its entry points, and the dependency and side-separation rules between them.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[core-constraints]]"
  - "[[gradle-build]]"
source-paths:
  - tool/
  - api/
  - common/
  - platforms/
  - settings.gradle
updated: 2026-12-03
---

# Module Layout

Core is a Gradle multi project build, root project `core`, group `io.github.mcagentsmods`, base package `io.github.mcagentsmods.core`. `settings.gradle` includes the eight modules below.

## Structure

| Path | Role |
|------|------|
| `tool/` | Tools in pure Java: `ToolSpec`, `ToolSchema`, `ToolArguments`, `ToolResult`, the shared `ToolRegistry`, `WorkerPool` and `ToolExecutor`. Depends on the JDK alone. |
| `api/` | Pure Java contracts: `chat`, `llm`, `token`, `model`, `http`, `hologram`, `agent` and `button` packages. Depends on `tool/` alone. |
| `common/` | The implementation: `MCAgentsProvider`, the vendor clients, token pooling and rotation, the routed `OpenRouterClient` (`common.model`), `JdkHttpTransport` (`common.http`), hologram arithmetic (`common.hologram`), `ModFiles` (`common.file`) and the agent layer (`common.agent`: `Agents`, `ToolAgent`, `AgentSettings`). |
| `common/src/testFixtures/` | `StubTransport` and `StubKeySource`, published for consumers' tests. |
| `platforms/shared/` | What every loader shares: `CoreRuntime`, the side-guard machinery, and the client and server halves as packages. Plain Java, no loader type. |
| `platforms/client/` | Holograms (drawing, aiming, clicks, wheel, Z key, two-chunk range), the agents menu on G, the Settings form hologram, `AgentsRuntime`, and the `en_us` lang file. Built against vanilla Minecraft through Loom. Client only. |
| `platforms/server/` | `AgentsCommand`, the `/agents` command registered on a dedicated server at permission level 4. Built against vanilla Minecraft through Loom. Server only, not published. |
| `platforms/{forge,neoforge,fabric}/` | One entry point, one manifest and a client half per loader, plus Forge's drawing mixin. Each builds its own mod jar, mod id `mcagents_core`. |

The module graph, dependency rules and published coordinates are documented for humans in `wiki/information/modules.md`. Read that page rather than inferring the layout from the directory listing.

## Entry Points

| Entry point | Where | Role |
|-------------|-------|------|
| `MCAgentsProvider` | `common/src/main/java/io/github/mcagentsmods/core/common/MCAgentsProvider.java` | One registered client per vendor. |
| `OpenRouterClient` | `common/src/main/java/io/github/mcagentsmods/core/common/model/` | The routed client: tools, embeddings, caching, retries, key rotation. |
| `CoreRuntime` | `platforms/shared/` | What each loader's entry point calls to start and stop core. |
| `SideEntrypoint`, `ModBootstrap` | `platforms/shared/` (`shared.environment`) | Mod-side bootstrap and the client/server split. |
| `Holograms`, `HologramClient` | `platforms/client/` (`client.hologram`) | Opening holograms, and the hook each loader's client half connects its events to. |

## Rules and Invariants

- `api/`, `common/` and `platforms/shared/` never name a loader type or a Minecraft type. ^no-loader-types
- Loader types appear only in the module for that loader.
- Nothing outside `…shared.client` imports it, and nothing outside `…shared.server` imports that package. `SideSeparationTest` fails the build otherwise. ^side-separation
- `platforms/client` is reached only from a loader's client half. Naming it from a loader's common entry point links Minecraft client classes on a dedicated server.
- Testable hologram logic belongs in `common.hologram`, which needs no game.

> [!warning] Client code on a dedicated server
> Client classes are absent from a dedicated server, so client code reached there fails with `NoClassDefFoundError`. A green build proves nothing about it. See `wiki/information/mod-sides.md`.

## Related

- [[core-constraints|Core Constraints]]: the three properties every module must keep.
- [[minecraft-platform|Minecraft Platform]]: loaders, sides and threading.
