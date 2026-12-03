---
name: Core Constraints
description: The three load-bearing constraints of core (API only, no memory, nothing blocks) that every change must keep.
tags:
  - agents/domain
  - area/architecture
related:
  - "[[module-layout]]"
  - "[[minecraft-platform]]"
source-paths:
  - api/
  - common/
updated: 2026-12-03
---

# Core Constraints

Core is the foundation every MCAgents mod calls. A change that breaks one of these constraints is wrong however well it works.

## Rules and Invariants

- **API only.** Core adds no gameplay: no items, no blocks, no gameplay listeners. It ships one mod jar per loader so every MCAgents mod calls the same copy, and the jar adds nothing a player uses directly except the agents menu, its settings and the `/agents` server command. ^api-only
- **No memory.** Core stores no conversation, no cache of answers, and no per-player state. A consumer keeps its own history and replays it. ^no-memory
- **Nothing blocks.** Every remote call returns a `CompletableFuture` and runs off the calling thread. A tick or a rendered frame never waits on a network call. ^nothing-blocks

## What Core Owns

- Two public model entry points: `MCAgentsProvider` (one client per vendor: OpenRouter, OpenAI, DeepSeek, Anthropic) and `OpenRouterClient` (routed client with tool calling, embeddings, prompt caching, retries, key rotation).
- Credential pooling, rotation and storage in `MCAgents/core/mcagents.json`.
- The tool registry, the tool-calling agent, the agents menu on G, and holograms.

## Related

- [[module-layout|Module Layout]]: where each of these lives.
- [[minecraft-platform#Threading|Threading]]: how a future's callback reaches the game thread.
