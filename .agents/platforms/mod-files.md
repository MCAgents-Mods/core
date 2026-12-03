---
name: Mod Files on Disk
description: Where core keeps files on a player's or server's disk, and how a moved file is carried over for players who update.
tags:
  - agents/domain
  - area/platforms
related:
  - "[[0002-mod-files-under-mcagents-dir]]"
source-paths:
  - common/src/main/java/io/github/mcagentsmods/core/common/file/
updated: 2026-12-03
---

# Mod Files on Disk

Every file core keeps lives in `{game_dir}/MCAgents/core/`. A dedicated server uses the same path under its run directory.

## Rules and Invariants

- Never write a file loose in the game directory or at the root of `MCAgents/`. ^mod-files-rule
- Files core keeps there: the agents settings, the global model (`models.properties`) and the credential file `mcagents.json`.
- When a file moves, move it from the old place on start with `ModFiles.moveIfAbsent` (`common/src/main/java/io/github/mcagentsmods/core/common/file/ModFiles.java`), so a player who updates keeps working.
- The rule is the same for every MCAgents mod: mod `{mod}` keeps its files in `MCAgents/{mod}/`. See [[0002-mod-files-under-mcagents-dir]].
