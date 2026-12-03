---
name: "Agent Instruction, Knowledge, and Memory System Task Record"
description: "Task record for the agent instruction, knowledge, and memory system — what was built, the decisions behind it, and what was left out."
tags:
  - agents/history
  - area/tasks
---

# Agent Instruction, Knowledge, and Memory System Task Record

**Goal.** Bring `MCAgents/core` onto the centralized agent architecture: one flat
index folder, a separate agent wiki, and a committed memory tree — replacing the
scattered `INDEX.md` routing the repository used before.

**Branch.** `docs/agents-setup`, from `master`.

## 2026-08-12

**Status: done.** Pushed and opened as a pull request. Not merged — merging needs
explicit user approval per `.agents/planning/task-workflow.md`.

**What changed structurally.**

- Four `INDEX.md` files deleted — `INDEX.md`, `.agents/INDEX.md`, `wiki/INDEX.md`,
  `wiki/logs/INDEX.md`. `INDEX.md` is now forbidden repository-wide.
- Six indexes created in `.agents/index/`: `root-index.md`, `agents-index.md`,
  `agent-wiki-index.md`, `project-wiki-index.md`, `memory-index.md`,
  `logs-index.md`.
- `.agents/wiki/context/repository-map.md` added — the agent orientation page.
- `.agents/memory/` seeded with `state/repository-state.md` and this file.
- `.agents/rules/auto-activation.md`, `.agents/rules/memory-policy.md`, and
  `.agents/rules/no-session-links.md` added.
- `.agents/creators/memory-creator.md` added as the fifth creator.
- `AGENTS.md` gained the auto-activation contract and the trigger table; the trigger
  table is mirrored from `auto-activation.md`, which is the source of truth.

**Decisions made, so a later session does not re-litigate them.**

- **Session links are forbidden everywhere**, added as
  `.agents/rules/no-session-links.md` at the user's instruction. The rule covers
  files, commit subjects, bodies, and trailers, branch names, tags, and pull request
  titles, bodies, and comments. A product link is not a session link; a
  `Co-Authored-By:` trailer carrying no URL is not either.
- **The eight commits on this branch were rewritten to comply before merging.** They
  had been pushed with a `Claude-Session:` trailer that the harness appends by
  default. The user's instruction overrides that default, so the trailers were
  stripped and the branch force-pushed with `--force-with-lease` while it was still
  unmerged. Both pull request bodies were edited for the same reason. Had the
  trailers already reached `master`, the rule says to report them and leave them
  rather than rewrite published history.
- **No new version directory.** `wiki/logs/` already carries `0/1/0` through
  `0/4/0`, and `gradle.properties` says `0.4.0`. Creating a version directory is a
  version claim requiring user approval, so this task created none and bumped
  nothing.
- **`change-propagation.md` was kept**, not folded into the new rules. It predates
  this architecture, is not part of the baseline instruction set, and carries a real
  rule the baseline does not — so it was extended with rows for memory and the agent
  wiki instead of being replaced.
- **`.agents/wiki/sop/` and `.agents/wiki/domain/` were not created.** Empty folders
  are forbidden, and nothing concrete needed either type yet. They are listed as
  reserved in `.agents/rules/directories.md`.
- **The branch is `docs/agents-setup`**, not the harness-suggested
  `docs/agents-setup-8cn24s`. The suffix was a generated token with no meaning and
  broke the `{type}/{primary-noun}` convention in
  `.agents/git/branching-strategy.md`.
- **`wiki/` pages were not rewritten**, only the places that named a deleted
  `INDEX.md`. The human documentation was already accurate.

**What was left unchanged, deliberately.** `.agents/git/branching-strategy.md`,
`commit-conventions.md`, and `pull-request-template.md` already matched the new
specification; they took only the Discovery Protocol's new memory-scope paragraph.
`LICENSE` was not touched.
