---
name: move-minecraft-version
description: Replace the one supported Minecraft version with a new release across all three loaders. Use when a new Minecraft release has builds on every loader's maven. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/platforms
  updated: "2026-12-14"
  related:
    - "[[0001-minecraft-latest-only]]"
    - "[[minecraft-platform]]"
---

# Move to a New Minecraft Release

Produces a build for the new Minecraft version only, with the old one deleted.

## When to Use

- A new Minecraft release exists and Fabric (`meta.fabricmc.net`), NeoForge (`maven.neoforged.net`) and Forge (`maven.minecraftforge.net`) each publish a build for it.

## Steps

1. Replace the Minecraft block in `gradle/libs.versions.toml`: `minecraft`, `fabric-api`, `neoforge`, `forge`, and the toolchain versions if the new release needs them.
2. Copy `min_format` and `max_format` from the new Forge build's own `pack.mcmeta` into `platforms/forge/src/main/resources/pack.mcmeta`.
3. Fix the classes the new release breaks. Keep version-sensitive Minecraft calls in small classes of their own.
4. Delete anything kept only for the old version.
5. Bump the minor version in the release task.

## Verification

- [Build and Test](../build-and-test/SKILL.md) passes.
- Each loader's [dev client](../run-dev-client/SKILL.md) starts and shows the agents menu.

## Related

- [[0001-minecraft-latest-only]]
