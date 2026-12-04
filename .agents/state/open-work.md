---
name: Open Work
description: Work that is in progress or planned for core, with the evidence for each item.
tags:
  - agents/state
updated: 2026-12-04
---

# Open Work

## In Progress

- None.

## Planned

- [ ] Fold the two request stacks together: `MCAgentsProvider`/`HttpLlmClient` and `OpenRouterClient` each keep their own request records, JSON handling and transport. Deferred to a minor version as an API change. Evidence: `.agents/memory/tasks/mods-foundation.md` (Deferred section).
- [ ] Make `ping` test a key without downloading the whole model catalogue. Evidence: `.agents/memory/tasks/mods-foundation.md`.
- [ ] Add a cross-process lock on `mcagents.json`. Evidence: `.agents/memory/tasks/mods-foundation.md`.
