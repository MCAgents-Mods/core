---
name: Gradle Build
description: How core's Gradle build is configured (toolchain, version catalog, dependency scopes, generated paths) and the build pitfalls specific to this repository.
tags:
  - agents/domain
  - area/build
related:
  - "[Build and Test](../skills/build-and-test/SKILL.md)"
  - "[[module-layout]]"
source-paths:
  - build.gradle
  - settings.gradle
  - gradle.properties
  - gradle/
  - platforms/client/build.gradle
  - platforms/server/build.gradle
  - platforms/shared/build.gradle
  - platforms/fabric/build.gradle
  - platforms/neoforge/build.gradle
  - platforms/forge/build.gradle
updated: 2026-12-03
---

# Gradle Build

The build runs on Gradle 9.7.1 (`gradle/wrapper/gradle-wrapper.properties`) and compiles for Java 25. Always use `./gradlew`.

## Structure

| Path | Role |
|------|------|
| `settings.gradle` | Module list, plugin repositories, and the `foojay-resolver-convention` plugin that downloads the Java 25 toolchain. |
| `build.gradle` | Group, version, JUnit wiring for every module, publishing and the `core-{module}` artifact id rule. |
| `gradle.properties` | `project-version`, the version carrier. |
| `gradle/libs.versions.toml` | Every dependency coordinate and the Minecraft version. |
| `platforms/{client,server,shared,forge,neoforge,fabric}/build.gradle` | Each platform module's whole build, next to its one `src/`. Minecraft-facing modules read the version from the catalog's `minecraft` entry and name the jar `+{minecraft}`. |

## Rules and Invariants

- Declare every coordinate in `gradle/libs.versions.toml`. Never inline one in a module.
- Change `project-version` only in a release task, with the owner's approval. See [[repository-conventions#^version-rule]].
- Modules declare `api` and `common` as `compileOnly`, which does not reach tests. A module with tests repeats them as `testImplementation` in its own build file.
- Gson is provided by Minecraft at runtime and is only ever `compileOnly`.

## Generated Paths

`build/`, `{module}/build/`, `.gradle/`, `run/` and `run-data/` are generated and ignored by git. Never commit them or document a path under them as source. Test reports land in `{module}/build/reports/tests/test/index.html`.

> [!warning] Gradle needs Java 25
> Fabric Loom 1.18, the first for Minecraft 26.3, refuses an older JVM and needs Gradle 9.7 or newer.

> [!note] First build is slow
> NeoForge and Forge decompile Minecraft on the first build of a machine. That takes minutes, not a hang.

## Related

- [Build and Test](../skills/build-and-test/SKILL.md): the commands.
- [[github-workflows|GitHub Workflows]]: what builds on `master`.
