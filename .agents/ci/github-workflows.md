---
name: GitHub Workflows
description: What core's two GitHub Actions workflows (Publish and Release) do, when they run, and what that means for merging.
tags:
  - agents/domain
  - area/ci
related:
  - "[Release a Version](../skills/release-a-version/SKILL.md)"
source-paths:
  - .github/workflows/
updated: 2026-12-03
---

# GitHub Workflows

Two workflows run on `master`. Nothing runs on a pull request.

## Structure

| File | Trigger | What it does |
|------|---------|--------------|
| `.github/workflows/publish.yml` | Push to `master`, or by hand | Reads `project-version`. Stops if tag `v{version}` exists. Otherwise builds, tests, publishes `tool`, `api`, `common`, `shared` and `client` to GitHub Packages as `io.github.mcagentsmods:core-{module}`, then pushes the tag. |
| `.github/workflows/release.yml` | After each Publish run on `master`, or by hand | If `v{version}` has no GitHub release, builds the Forge, Fabric and NeoForge jars from the tag, attaches them to a new release, and deletes the run's copy of the jars. |

## Rules and Invariants

- Run `./gradlew test` before opening a pull request. No check runs on it. ^no-pr-checks
- Merging a new `project-version` to `master` publishes it. A published version can never be overwritten, so the version bump belongs in the release task alone.
- A failed Publish run leaves no tag, so running the workflow again retries the release.
- Do not describe a check that does not exist.

## Related

- [Release a Version](../skills/release-a-version/SKILL.md)
