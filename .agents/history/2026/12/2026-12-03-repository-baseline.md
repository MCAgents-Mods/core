---
name: 2026-12-03 Repository Baseline
description: Baseline of core's history up to 0.15.0, taken from the commit log and release commits, written when the history folder was created.
tags:
  - agents/history
  - area/repository
date: 2026-12-03
related:
  - "[[release-logs]]"
  - "[[tasks-overview]]"
---

# 2026-12-03 Repository Baseline

## Summary

Core's history before `.agents/history/` existed, summarized from `git log` on `master`. Per-version detail is in [[release-logs]]; per-task detail is in the task records listed in [[tasks-overview]].

## Changes

- 2026-08-07: initial commit and the first agent instruction set.
- 2026-10-11: 0.5.0, the shared foundation for mods: loader modules for Forge, NeoForge and Fabric; the Bukkit family removed.
- 2026-10-12 to 2026-10-13: 0.5.1 to 0.6.1, the Publish and Release workflows, the Forge `pack.mcmeta`, `wiki/api/`, and holograms replacing the web console (0.6.0).
- 2026-10-14 to 2026-10-17: 0.7.0 builds for Minecraft 26.2 and 26.3; 0.8.0 keeps 26.3 only; 0.9.0 shortens artifact ids.
- 2026-10-17: 0.10.0 folds the agents mod into core; 0.11.0 several holograms at once; 0.12.0 form panels; 0.13.0 chosen providers and the global model.
- 2026-10-18: 0.13.1 and 0.13.2, build-only changes to dependency scopes and one folder per platform module.
- 2026-10-22: 0.14.0 moves every file core keeps into `MCAgents/core/`.
- 2026-10-31: 0.15.0 adds `/agents` on dedicated servers at permission level 4 and splits two large classes.

## Verification

- `git log --format='%cs %s' | grep 'chore(release)'` on `master`.

## Agent Docs Updated

- None. This entry records history only.
