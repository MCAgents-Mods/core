---
name: 0004 Holograms Replace the Web Console
description: In-game holograms replaced core's local web console, so nothing in core listens on a port.
tags:
  - agents/decision
date: 2026-10-12
status: accepted
related:
  - "[[module-layout]]"
---

# 0004 Holograms Replace the Web Console

## Context

Up to 0.5.x a mod's pages were served by a web console in `api.web` and `common.web`, opened in a browser.

## Decision

On 2026-10-12 the owner asked for the website to go and for interaction to happen in game. Core 0.6.0 added holograms in `platforms/client` and removed the web console with `api.web` and `common.web`.

## Consequences

- Nothing in core listens on a port.
- Every page a mod shows is a hologram built from core's panel kinds; seeing one requires a dev client, since no test draws it.

## Evidence

- `platforms/client/src/main/java/io/github/mcagentsmods/core/client/hologram/`
- `wiki/logs/0/6/0/CHANGELOG.md`
- `.agents/memory/tasks/hologram.md`
