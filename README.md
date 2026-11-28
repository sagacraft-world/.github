# `sagacraft-world/.github` — Organization-Wide Reusable CI/CD

Hosted at **`https://github.com/sagacraft-world/.github`** (must remain **Public** on GitHub Free Organizations so all private plugin repositories can invoke `reusable-plugin.yml`).

## What `reusable-plugin.yml` Does

- Builds and optionally tests any Maven or Gradle plugin on Temurin JDK `17`, `21`, or `25` with dependency caching.
- **Sibling API Hydration (`sibling_deps`):** Downloads required internal plugin JARs directly from private `sagacraft-world/<Repo>` **GitHub Releases** via REST API (`Accept: application/octet-stream`) and installs them into `~/.m2/repository` (`mavenLocal()`) before compilation — avoiding GitHub Packages Maven limitations and Classic PAT requirements.
- **Release Publishing (`v*.*.*` tags):** Injects the version from the Git tag (`-Drevision` / `-PprojectVersion`), computes `.sha256`, and creates a GitHub Release with both `<Plugin>-X.Y.Z.jar` and `<Plugin>-X.Y.Z.jar.sha256`.

## Required Secret for Plugins with `sibling_deps`

Because `sagacraft-world` is on the GitHub Free Organization plan (where org-wide secrets don't apply to private repos) and `.github` is public (so `secrets: inherit` is blocked by GitHub), repositories that declare `sibling_deps` pass a **Fine-Grained PAT** (`Resource owner: sagacraft-world`, `Contents: Read-only`) as a repository secret named **`PACKAGES_READ_TOKEN`**:

```powershell
$token | gh secret set PACKAGES_READ_TOKEN --repo "sagacraft-world/<ConsumerRepo>"
```

## Consumer Example (`.github/workflows/ci.yml`)

```yaml
name: CI

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:

permissions:
  contents: write

jobs:
  plugin:
    uses: sagacraft-world/.github/.github/workflows/reusable-plugin.yml@main
    with:
      build_tool: maven
      java_version: "25"
      sibling_deps: "AncientFactions:v1.0.0:me.tiaggy:ancientfactions:1.0.0,PlayerMasksBridge:v1.4.0:me.tiaggy:playermasksbridge:1.4.0"
      run_tests: true
    secrets:
      PACKAGES_READ_TOKEN: ${{ secrets.PACKAGES_READ_TOKEN }}
```
