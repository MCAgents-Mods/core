---
name: 0002 Mod Files Under MCAgents Directory
description: Every file core keeps on disk lives in MCAgents/core/ under the game or server directory, and files from older locations are moved there on start.
tags:
  - agents/decision
date: 2026-10-22
status: accepted
related:
  - "[[mod-files]]"
---

# 0002 Mod Files Under MCAgents Directory

## Context

Before 0.14.0 core kept its settings, global model and key file in several places, including the old agents mod's `MCAgents/agents/` directory.

## Decision

On 2026-10-22 the owner set a permanent rule for every MCAgents mod: mod `{mod}` keeps its files in `.minecraft/MCAgents/{mod}/`, named for its repository. Core uses `MCAgents/core/`.

## Consequences

- Nothing is written loose in the game directory or at the root of `MCAgents/`.
- Files are moved from their old places on first start with `ModFiles.moveIfAbsent`, which any mod can call for its own files.

## Evidence

- `common/src/main/java/io/github/mcagentsmods/core/common/file/ModFiles.java`
- `wiki/logs/0/14/0/CHANGELOG.md`
- `.agents/memory/tasks/config-paths.md`
