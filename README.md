# `sagacraft/.github` — Organization-Wide Reusable CI/CD

Push the contents of this folder to **`https://github.com/sagacraft-world/.github`**.

## What It Provides

- **`.github/workflows/reusable-plugin.yml`** — Universal CI/CD workflow for every Sagacraft Maven & Gradle plugin:
  - Builds & runs JUnit tests on every push and PR using cached Temurin JDK `8`, `17`, `21`, or `25`.
  - Automatically filters out `original-*.jar` and `*-plain.jar` traps.
  - On `vX.Y.Z` Git tags:
    1. Injects the version directly from the tag (`-Drevision` for Maven, `-PprojectVersion` for Gradle — no manual version-bump commits required if using `${revision}`).
    2. Optionally publishes API libraries (`PluginCore`, `PlayerMasksBridge`, `AncientFactions`) to **GitHub Packages Maven** (`https://maven.pkg.github.com/sagacraft-world/<repo>`).
    3. Publishes a **GitHub Release** with both `<Plugin>-X.Y.Z.jar` and `<Plugin>-X.Y.Z.jar.sha256`.

## Required Organization Secret (One-Time Setup)

GitHub's default per-repo `GITHUB_TOKEN` can **write** packages to its own repo, but reading *private* Maven packages across *different* repos in the `sagacraft` org requires a read-only token:

1. Create one GitHub Classic PAT (or Fine-Grained Org Token) with **`read:packages`** scope.
2. Save it in **`github.com/organizations/sagacraft-world/settings/secrets/actions`** as **`PACKAGES_READ_TOKEN`** (shared with private repos).

## Consumer Example (`.github/workflows/ci.yml` in any plugin repo)

```yaml
name: CI

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:

jobs:
  plugin:
    uses: sagacraft-world/.github/.github/workflows/reusable-plugin.yml@main
    with:
      build_tool: maven
      java_version: "25"
      publish_maven_package: false
    secrets: inherit
```
