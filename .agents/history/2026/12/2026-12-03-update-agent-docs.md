---
name: 2026-12-03 Update Agent Docs
description: Rebuilt AGENTS.md and .agents/ to the owner's agent-docs layout, replacing the index tree with domain docs, skills, state, history and decisions.
tags:
  - agents/history
  - area/agent-docs
date: 2026-12-03
related:
  - "[[agent-docs]]"
  - "[[maintain-agent-docs]]"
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

- Duplicate-name, frontmatter and wikilink checks from [[maintain-agent-docs#Verification]]: clean.
- `./gradlew test`: not run, Maven Central answered 429.

## Agent Docs Updated

- Created: [[module-layout]], [[core-constraints]], [[minecraft-platform]], [[forge-loader]], [[mod-files]], [[gradle-build]], [[github-workflows]], [[repository-conventions]], [[git-workflow]], [[human-docs-map]], [[release-logs]].
- Created skills: [[maintain-agent-docs]], [[connect-shared-instructions]], [[build-and-test]], [[run-dev-client]], [[run-a-task-chain]], [[release-a-version]], [[move-minecraft-version]].
- Created state: [[project-status]], [[open-work]], [[known-issues]].
- Created decisions: [[0001-minecraft-latest-only]], [[0002-mod-files-under-mcagents-dir]], [[0003-agents-mod-folded-into-core]], [[0004-holograms-replace-web-console]], [[decisions-index]].
- Created: [[history-index]], [[2026-12-03-repository-baseline]], [[tasks-overview]].

## Follow-ups

- [x] Release as 0.15.1: [[2026-12-04-release-0-15-1]].
