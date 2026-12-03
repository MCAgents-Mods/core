---
name: Known Issues
description: Known bugs, limitations, and technical debt currently present in core.
tags:
  - agents/state
updated: 2026-12-03
---

# Known Issues

## No Pull Request Checks ^no-pr-ci

- **Where:** `.github/workflows/`
- **Symptom:** Publish and Release run only on `master`. A pull request is never built or tested.
- **Workaround:** Run `./gradlew test` before opening a pull request.
- **Evidence:** `.github/workflows/publish.yml`, `.github/workflows/release.yml`

## Dedicated Server Has No Provider ^server-no-provider

- **Where:** `platforms/server/`, `platforms/shared/`
- **Symptom:** A dedicated server logs "MCAgents core has no provider installed", so keys it stores with `/agents` are not put into use on the server.
- **Workaround:** None.
- **Evidence:** `.agents/memory/tasks/code-cleanup.md` (Task 5)

## Removed Key Logged as Rejected ^removed-key-wording

- **Where:** `/agents {platform} token remove`
- **Symptom:** Removing a key by command logs it as "rejected", the wording for a key the provider refused.
- **Workaround:** None.
- **Evidence:** `.agents/memory/tasks/code-cleanup.md` (Task 5)

## Two Game Instances Can Race on the Key File ^key-file-race

- **Where:** `MCAgents/core/mcagents.json`
- **Symptom:** Two game instances sharing one file can interleave a read and a write. The in-process lock and atomic move do not cover that.
- **Workaround:** Do not run two instances against one game directory.
- **Evidence:** `.agents/memory/tasks/mods-foundation.md`
