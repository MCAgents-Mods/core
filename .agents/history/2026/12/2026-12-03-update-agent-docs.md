---
name: 2026-12-03 Update Agent Docs
description: Rebuilt AGENTS.md and .agents/ to the owner's agent-docs layout, replacing the index tree with domain docs, skills, state, history and decisions.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-03
related:
  - "[[agent-docs]]"
  - "[Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md)"
---

# 2026-12-03 Update Agent Docs

## Summary

The owner asked for every repository's agent docs to follow one layout: `AGENTS.md` as a short index, and `.agents/` split into domain folders, `skills/`, `state/`, `history/` and `decisions/`, with required frontmatter and wikilinks by file name. Core's index tree, rules, agent wiki and memory state were folded into that layout. Part of a coordinated change with `chat` and `template`.

## Changes

- `AGENTS.md`: rewritten as the entry index.
- `.agents/index/`, `.agents/rules/`, `.agents/wiki/`, `.agents/knowledge/`, `.agents/memory/state/`, `.agents/memory/decisions/`: removed; their content moved into the files below.
- `.agents/memory/tasks/*.md`: frontmatter and title brought to the new rules; links into removed files repointed.
- `.gitignore`: ignores `.mcp.json` and `mcps/` for the shared instruction server.
- `README.md`, `wiki/information/overview.md`, `wiki/environments/setup.md`: describe the new layout.

## Verification

- Duplicate-name, frontmatter and wikilink checks from [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md#verification): clean.
- `./gradlew test`: not run, Maven Central answered 429.

## Agent Docs Updated

- Created: [[module-layout]], [[core-constraints]], [[minecraft-platform]], [[forge-loader]], [[mod-files]], [[gradle-build]], [[github-workflows]], [[repository-conventions]], [[git-workflow]], [[human-docs-map]], [[release-logs]].
- Created skills: [Maintain Agent Docs](../../../skills/maintain-agent-docs/SKILL.md), [Connect the Shared Instruction Server](../../../skills/connect-shared-instructions/SKILL.md), [Build and Test](../../../skills/build-and-test/SKILL.md), [Run a Dev Client](../../../skills/run-dev-client/SKILL.md), [Run a Task Chain](../../../skills/run-a-task-chain/SKILL.md), [Release a Version](../../../skills/release-a-version/SKILL.md), [Move to a New Minecraft Release](../../../skills/move-minecraft-version/SKILL.md).
- Created state: [[project-status]], [[open-work]], [[known-issues]].
- Created decisions: [[0001-minecraft-latest-only]], [[0002-mod-files-under-mcagents-dir]], [[0003-agents-mod-folded-into-core]], [[0004-holograms-replace-web-console]], [[decisions-index]].
- Created: [[history-index]], [[2026-12-03-repository-baseline]], [[tasks-overview]].

## Follow-ups

- [x] Release as 0.15.1: [[2026-12-04-release-0-15-1]].
