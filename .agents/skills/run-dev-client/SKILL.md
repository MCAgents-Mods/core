---
name: run-dev-client
description: Start a Minecraft development client with core loaded for Fabric, NeoForge or Forge. Use to see holograms or the agents menu, which no test draws. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/build
  updated: "2026-12-14"
  related:
    - "[[minecraft-platform]]"
    - "[[forge-loader]]"
---

# Run a Dev Client

Starts Minecraft with core loaded as its jar would load it, in the module's ignored `run/` directory.

## When to Use

- Checking a hologram, the agents menu (G), or the Settings hologram by hand.
- Checking that a loader jar starts after a build or Minecraft version change.

## Prerequisites

- A display. A 26.3 client draws through Vulkan or OpenGL with an sRGB surface; a virtual display (Xvfb) needs a Vulkan driver such as Mesa's lavapipe.

## Steps

1. Run the client for one loader:
   ```bash
   ./gradlew :platforms:fabric:runClient
   ./gradlew :platforms:neoforge:runClient
   ./gradlew :platforms:forge:runClient
   ```
2. For NeoForge on a virtual display, set `earlyWindowControl = false` in the run's `config/fml.toml`, because its early loading window is OpenGL only.

## Verification

- The main menu loads, and G in a world shows the agents menu.

## Troubleshooting

> [!failure] Forge draws no hologram
> The run is missing `--mixin.config mcagents_core.mixins.json`. See [[forge-loader]].

## Related

- [Build and Test](../build-and-test/SKILL.md)
