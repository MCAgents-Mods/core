---
name: 0001 Only the Latest Minecraft Release
description: Core supports exactly one Minecraft version, the latest release, with the game version kept in jar names but not in artifact ids.
tags:
  - agents/decision
date: 2026-10-16
status: accepted
related:
  - "[[minecraft-platform]]"
  - "[Move to a New Minecraft Release](../skills/move-minecraft-version/SKILL.md)"
---

# 0001 Only the Latest Minecraft Release

## Context

From 0.7.0 core built every loader jar once for Minecraft 26.2 and once for 26.3. That doubled every build, release and dev-client check, for players who can update the game.

## Decision

The owner decided, as permanent, on 2026-10-16: core and every MCAgents mod support exactly one Minecraft version, the latest release (26.3 today). No older version is kept, restored or added beside it.

- Jar names keep the game version as a suffix: `MCAgentsCoreFabric-{version}+26.3.jar`.
- Gradle project names and artifact ids do not carry it: `:platforms:client`, `core-client`.
- The version is named once, by the `minecraft` entry in `gradle/libs.versions.toml`. Each Minecraft-facing module is one folder with no version subfolder.

## Consequences

- Moving to a new release replaces the catalog block and whatever the release breaks, in one change, deletes the old version's files, and bumps the minor version.
- Shared code never checks the Minecraft version.

## Evidence

- `gradle/libs.versions.toml` (comment above `minecraft`)
- `wiki/logs/0/8/0/CHANGELOG.md`, `wiki/logs/0/13/2/CHANGELOG.md`
- `.agents/memory/tasks/latest-minecraft.md`
