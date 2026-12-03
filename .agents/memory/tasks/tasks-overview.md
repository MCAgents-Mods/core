---
name: Task Records Overview
description: Lists every task record in core's .agents/memory/tasks/, so an agent can find the record that matches a request and continue it instead of restarting.
tags:
  - agents/overview
  - area/tasks
updated: 2026-12-03
---

# Task Records Overview

Each task chain has one record, `.agents/memory/tasks/{slug}.md`, created by task 1 on `plan/{slug}` and appended to by every later task in the same commit as its work. Records are history: never rewrite one except to fix a fact or a broken link. Read the records that match a request before planning it.

## Records

- [[agent-docs|Agent Docs Restructure]]: Task record for rebuilding AGENTS.md and .agents/ in core to the owner's agent-docs layout (domain docs, skills, state, history, decisions), released as 0.15.1.
- [[agents-instruction-rewrite|Agent Instruction Rewrite]]: Re-writing the agent instruction system against the connector-served shared set — what was removed, what was kept, and why.
- [[agents-merge|Merge the Agents Mod into Core]]: Folding the MCAgents agents mod into core — the tool module, the tool-calling agent, the menu G opens and its settings — so one foundation mod remains, and releasing it as a minor.
- [[agents-setup|Agent Instruction, Knowledge, and Memory System]]: Task record for the agent instruction, knowledge, and memory system — what was built, the decisions behind it, and what was left out.
- [[api-wiki|API Wiki]]: Splitting core's one-page API reference into wiki/api/, one page per scope, so an agent reads only the API it is about to use, and releasing 0.5.3 with it.
- [[artifact-ids|Shorter Artifact Ids, Library Modules Only]]: Dropping the repeated mcagents- from every published artifact id, publishing only the library modules and never the loader jars, and releasing 0.9.0 with it.
- [[artifact-names|Artifact Names]]: Renaming every core module's jar base name to MCAgentsCore{Module} and its Maven artifact id to mcagents-core-{module}, and publishing all six modules.
- [[change-propagation-promotion|Drop the Local Change-propagation Rule]]: Deleting the local change-propagation rule once the shared set grew its own — the shadowing problem, the merge gate, and what replaced it.
- [[code-cleanup|Code Cleanup and Command Permissions]]: Splitting core's two largest mixed-purpose classes, registering the /agents command on dedicated servers behind permission level 4, and releasing 0.15.0.
- [[compile-only|CompileOnly Instead of Implementation]]: Replacing every implementation dependency in the loader modules with compileOnly plus a dev-client runtimeOnly twin, without changing a jar, and releasing 0.11.1.
- [[config-paths|Core's Files in MCAgents/core/]]: Moving every file core keeps on disk into MCAgents/core/ — settings, the global model and the credential file — moving a player's old files there on first start, and releasing 0.14.0.
- [[discovery-protocol-extraction|Extract the Discovery Protocol into its Own Rule]]: Task record for extracting the discovery protocol into its own rule — why it was duplicated, and which six copies were kept on purpose.
- [[flat-platforms|One Build File Per Platform Module]]: Giving every platform module one build.gradle and one src/ at its root, removing the 26.3/ version folders and the {module}.gradle scripts, and releasing 0.13.2.
- [[forge-pack-metadata|Forge Pack Metadata]]: Adding pack.mcmeta to core's Forge jar, without which Forge 26.2 refuses the jar's resources and crashes on world creation, and releasing 0.5.2 with it.
- [[hologram-forms|Forms on Holograms]]: Adding the form panel so every agents menu button can open a hologram instead of a flat screen, turning core's own Settings into one, and releasing 0.12.0.
- [[hologram|Hologram]]: Adding the in-game hologram framework to core, removing the web console, and releasing 0.6.0 with it.
- [[latest-minecraft|Only the Latest Minecraft Version]]: Dropping Minecraft 26.2 so core supports only the latest release (26.3), removing the Minecraft suffix from project and artifact ids, and releasing 0.8.0.
- [[minecraft-26-3|Minecraft 26.3, Keeping 26.2]]: Building every loader jar for both Minecraft 26.2 and 26.3, one Gradle subproject per Minecraft version, and releasing 0.7.0 with it.
- [[model-providers|Model Providers and the Global Model]]: Routing each request to the provider the player picked, custom providers, and the global model every task falls back to; released as 0.13.0.
- [[mods-foundation|Core Becomes the Mods Foundation]]: Turning core into the foundation for MCAgents-Mods — Bukkit removed, the io.github.mcagentsmods namespace, one jar per mod loader, the shared language model client, and the web page registry.
- [[multi-hologram|Several Holograms at Once]]: Letting several holograms stand in the world at once, adding the pick list panel and transcript buttons that chat's session picker needs, and releasing 0.11.0.
- [[no-session-links|Universal No-Session-Links Rule]]: Task record for making the no-session-links rule universal — what was threaded where, and the two judgement calls behind it.
- [[own-modules|Loader Modules Implement Their Own Submodules]]: Making each loader module declare core's own submodules with implementation, keeping the loader and Fabric API compileOnly, without changing a jar, and releasing 0.13.1.
- [[prompt-typing|Typing into a Hologram's Prompt on 26.3]]: Making typed text reach a hologram's prompt box again on Minecraft 26.3, where the game hands characters only to a screen that asks for text input, and releasing it as a patch.
- [[publish-workflow|Publish Workflow]]: Adding the Publish GitHub Actions workflow, which tests, publishes and tags a release when a new project-version lands on master, and shipping 0.5.0 through it.
- [[release-workflow|Release Workflow]]: Adding the Release workflow, which attaches the Forge, Fabric and NeoForge mod jars to the GitHub release of each v{version} tag, and releasing 0.6.1 with it.
- [[test-fixtures-capability|Test-fixtures Capability]]: Fixing the capability name on mcagents-core-common's published test fixtures, which 0.5.0 shipped as common-test-fixtures, and releasing 0.5.1 with the fix.
