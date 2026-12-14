---
name: build-and-test
description: Build core and run its tests, for the whole build, one module or one class. Use before every pull request, since nothing runs tests on a pull request. Use it only when AGENTS.md or the owner names it.
metadata:
  tags: agents/skill area/build
  updated: "2026-12-14"
  related:
    - "[[gradle-build]]"
    - "[[github-workflows]]"
---

# Build and Test

Produces every module's jar and a passing JUnit 5 run.

## When to Use

- Before opening any pull request (see [[github-workflows#^no-pr-checks]]).
- After changing code, a build file or the version catalog.

## Prerequisites

- JDK 25 for Gradle itself. The Java 25 compile toolchain is downloaded by `foojay-resolver-convention` if missing.
- `GITHUB_ACTOR` and `GITHUB_TOKEN` only for `./gradlew publish`, never for building.

## Steps

1. Build every module and run every test:
   ```bash
   ./gradlew build
   ```
2. Or run only tests, one module, or one class:
   ```bash
   ./gradlew test
   ./gradlew :common:test
   ./gradlew test --tests '*TokenHandles*'
   ```
3. To try a release without publishing anywhere public:
   ```bash
   ./gradlew publishToMavenLocal
   ```

## Verification

- `BUILD SUCCESSFUL`. Failures are in `{module}/build/reports/tests/test/index.html`.

## Troubleshooting

> [!failure] Maven Central answers 429
> Dependency resolution can be throttled. Retry the same command later: Gradle caches every artifact that already resolved.

> [!failure] Loom refuses the JVM
> Gradle is running on a JDK older than 25. Point `JAVA_HOME` at a JDK 25.

## Related

- [Run a Dev Client](../run-dev-client/SKILL.md)
