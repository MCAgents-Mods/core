---
name: 0003 Agents Mod Folded Into Core
description: The separate MCAgents agents mod (tool registry, tool-calling agent, agents menu and settings) was merged into core, which refuses to load beside it.
tags:
  - agents/decision
date: 2026-10-16
status: accepted
related:
  - "[[module-layout]]"
---

# 0003 Agents Mod Folded Into Core

## Context

Tool calling, the agent and the menu on G lived in a separate mod, `mcagents_agents`, that every consumer had to install beside core.

## Decision

On 2026-10-16 the owner asked for the agents mod to be merged into core. Core 0.10.0 carries the `tool` module, `Agents` and `ToolAgent` in `common.agent`, and the agents menu, its settings and `AgentsRuntime` in `platforms/client`, under core's packages.

## Consequences

- One foundation mod remains. All three loader manifests refuse `mcagents_agents`.
- Consumers depend on core alone for tool calling and the G menu.

## Evidence

- `tool/`, `common/src/main/java/io/github/mcagentsmods/core/common/agent/`
- `wiki/logs/0/10/0/CHANGELOG.md`
- `.agents/memory/tasks/agents-merge.md`
