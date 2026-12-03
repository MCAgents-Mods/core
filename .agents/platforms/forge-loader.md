---
name: Forge Loader
description: Forge-specific packaging and rendering details in core, namely pack.mcmeta and the hologram drawing mixin.
tags:
  - agents/domain
  - area/platforms
related:
  - "[[minecraft-platform]]"
source-paths:
  - platforms/forge/
updated: 2026-12-03
---

# Forge Loader

`platforms/forge/` needs two things the Fabric and NeoForge modules do not.

## Rules and Invariants

- **The Forge jar carries `pack.mcmeta`.** Without it Forge refuses the mod's resources, warns at start-up and crashes when a world is created. It lives in `platforms/forge/src/main/resources/pack.mcmeta`. Its `min_format` and `max_format` are copied from the Forge build's own `pack.mcmeta` and change with the Minecraft version.
- **Holograms are drawn by a mixin.** Forge has no level-render event in 26.3, so a mixin on `LevelRenderer.submitFeatures` draws them. The configuration is `platforms/forge/src/main/resources/mcagents_core.mixins.json`.
- The jar names that configuration in its `MixinConfigs` manifest attribute, and the dev client passes `--mixin.config mcagents_core.mixins.json`; both are set in `platforms/forge/build.gradle`. Renaming the mixin configuration means changing both.

## Related

- [[minecraft-platform|Minecraft Platform]]
