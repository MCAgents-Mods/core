---
name: Minecraft Platform
description: The mod loaders and Minecraft version core targets, the two physical sides, the threading rules shared code must honour, and where loader coordinates are declared.
tags:
  - agents/domain
  - area/platforms
related:
  - "[[module-layout]]"
  - "[[0001-minecraft-latest-only]]"
  - "[[forge-loader]]"
source-paths:
  - platforms/
  - gradle/libs.versions.toml
updated: 2026-12-03
---

# Minecraft Platform

Core is consumed by Minecraft mods only. It builds one jar per mod loader for the single Minecraft version the version catalog names.

## Supported Platforms

| Loader | Module | Toolchain | Catalog entries |
|--------|--------|-----------|-----------------|
| Forge | `platforms:forge` | ForgeGradle 7 | `forge`, `forgegradle` |
| NeoForge | `platforms:neoforge` | ModDevGradle | `neoforge`, `moddevgradle` |
| Fabric | `platforms:fabric` | Fabric Loom | `minecraft`, `fabric-loader`, `fabric-api`, `fabric-loom` |

- Minecraft version: the `minecraft` entry in `gradle/libs.versions.toml` (26.3 today). It is the only supported version; see [[0001-minecraft-latest-only]].
- Minecraft 26.x ships unobfuscated. No module declares a mappings coordinate.
- Each loader builds its own jar. Jars are never merged, and a loader never loads another loader's classes.
- Server plugin platforms (Bukkit, Spigot, Paper, Folia), Sponge and proxies are out of scope. Do not write code or docs for them.
- Every coordinate is declared once in `gradle/libs.versions.toml`, never inline in a module.

## Physical Sides

A mod runs on a client (window and player) and on a dedicated server (neither). Client-only code must never sit where a dedicated server can reach it. Side rules for core's modules: [[module-layout#^side-separation]]. Human explanation: `wiki/information/mod-sides.md`.

## Threading

- The game thread renders or ticks the game. Blocking it freezes the game. See [[core-constraints#^nothing-blocks]].
- A future completes on whichever thread finished the work. A callback that touches the world, an entity, a screen or an inventory must hop back onto the client or server thread first. ^thread-hop
- Static mutable state and shared collections can be reached from several threads at once. Synchronize them.
- Never assume which thread a caller is on. For anything core exposes, document which thread it may be called from.

## Rules and Invariants

- Write new code in `api/` or `common/` by default, where it names no loader.
- Isolate and clearly mark loader-specific code.
- Code whose Minecraft API changes between releases goes in a small class of its own. Shared code never checks the Minecraft version.

## Related

- [[forge-loader|Forge Loader]]: Forge-only packaging and drawing details.
- [Move to a New Minecraft Release](../skills/move-minecraft-version/SKILL.md): the procedure for a version change.
