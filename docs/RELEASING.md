# Releasing & Versioning Protobuf Artifacts

This document defines how the DevOps team validates, versions, and publishes Java and C# artifacts from `Worklligent/protobuf-contracts`.

---

## 1. Versioning Policy

Artifacts follow **Semantic Versioning (`vMAJOR.MINOR.PATCH`)** anchored to immutable Git tags:

| Tag Format | Published Maven & NuGet Version | When to Use |
| :--- | :--- | :--- |
| `v1.0.0` | `1.0.0` | Approved production-ready contract release |
| `v1.1.0` | `1.1.0` | Backward-compatible additions (new RPCs, messages, optional fields, enum values) |
| `v1.1.1` | `1.1.1` | Non-breaking patch (comments, build/packaging fix without contract break) |
| `v1.2.0-rc.1` | `1.2.0-rc.1` | Pre-release candidate for integration testing before freezing `1.2.0` |

### Traceability Guarantees
- Both `io.worklligent:protobuf-contracts` (Maven) and `Worklligent.Protobuf.Contracts` (NuGet) are always built from the **same commit** and tagged with the **same version** (`vX.Y.Z` without the leading `v`).
- NuGet package metadata embeds the exact `RepositoryCommit` SHA, and the publishing workflow writes the commit SHA, Git ref, and coordinates to the GitHub Actions job summary.
- Plugin versions in [`buf.gen.yaml`](../buf.gen.yaml) and runtime versions in [`packaging/java/pom.xml`](../packaging/java/pom.xml) and [`packaging/csharp/Worklligent.Protobuf.Contracts.csproj`](../packaging/csharp/Worklligent.Protobuf.Contracts.csproj) are pinned for reproducible builds.

---

## 2. Automated Workflows

### 2.1 Continuous Validation (`Protobuf CI`)
Workflow: [`.github/workflows/buf-ci.yml`](../.github/workflows/buf-ci.yml)

Runs automatically on every Pull Request and push to `main` touching contracts, Buf configs, packaging files, or workflows:
1. `buf lint` — validates Protobuf style and lint rules.
2. `buf build` — verifies all `.proto` files compile into a valid Buf image.
3. `buf breaking` — checks backward compatibility against `main` on PRs (when `BUF_BREAKING_BASELINE_READY == 'true'`).
4. `buf generate` — generates Java and C# sources using pinned remote Buf plugins.
5. Compiles and packages the Java JAR (`mvn clean verify`) and C# `.nupkg` (`dotnet pack -c Release`).

### 2.2 Automated Publishing (`Publish Protobuf Artifacts`)
Workflow: [`.github/workflows/publish-artifacts.yml`](../.github/workflows/publish-artifacts.yml)

Publishes validated packages to **GitHub Packages** using the repository-scoped `GITHUB_TOKEN` (`permissions: packages: write`):
- **Automatic trigger:** pushing a SemVer tag matching `v[0-9]+.[0-9]+.[0-9]+*`.
- **Manual trigger:** `workflow_dispatch` with an explicit `version` input and an optional `dry_run: true` flag to verify packaging without pushing.

---

## 3. Release Procedure (DevOps Checklist)

1. Confirm all intended contract PRs are reviewed by service owners, pass `Protobuf CI`, and are merged to `main`.
2. Pull the latest `main` locally and verify it is clean:
   ```bash
   git checkout main
   git pull origin main
   ```
3. Create and push an annotated SemVer tag:
   ```bash
   git tag -a v1.0.0 -m "Release protobuf-contracts v1.0.0"
   git push origin v1.0.0
   ```
4. Monitor the **Publish Protobuf Artifacts** workflow in GitHub Actions until all steps succeed.
5. Verify both packages appear under the repository's **Packages** page:
   - Maven: `io.worklligent:protobuf-contracts:<version>`
   - NuGet: `Worklligent.Protobuf.Contracts` `<version>`
6. (Optional) Create a GitHub Release from the tag summarizing the contract changes and linking [`docs/CONSUMING.md`](./CONSUMING.md).

---

## 4. Updating Pinned Plugin Versions

If you update a plugin version in `buf.gen.yaml`:
1. Update the matching runtime dependency versions in:
   - `packaging/java/pom.xml` (`protobuf.version`, `grpc.version`)
   - `packaging/csharp/Worklligent.Protobuf.Contracts.csproj` (`Google.Protobuf`, `Grpc.Core.Api`)
2. Open a PR and verify `Protobuf CI` (`verify-generation`) passes for both Java and C#.
