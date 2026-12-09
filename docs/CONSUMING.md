# Consuming Generated Protobuf & gRPC Artifacts

All shared Protobuf and gRPC stubs for Worklligent services are generated automatically from this repository and published to **GitHub Packages** using Semantic Versioning (`MAJOR.MINOR.PATCH`).

Consuming services must **not** copy `.proto` files or run `buf generate` manually—depend on the published package version instead.

---

## 1. Artifact Coordinates & Version Mapping

Every release tag `vX.Y.Z` publishes **both** language artifacts with the exact same version `X.Y.Z`:

| Language | Registry | Coordinates / Package ID | Target Runtime |
| :--- | :--- | :--- | :--- |
| **Java** | GitHub Packages (Maven) | `io.worklligent:protobuf-contracts:<version>` | Java 21+ |
| **C# / .NET** | GitHub Packages (NuGet) | `Worklligent.Protobuf.Contracts` (`<version>`) | .NET 10 (`net10.0`) |

### Package & Namespace Mapping

Buf Managed Mode standardizes namespaces across all `.proto` packages:

| `.proto` Package | Java Package | C# Namespace |
| :--- | :--- | :--- |
| `api.v1` | `io.worklligent.contracts.api.v1` | `Worklligent.Contracts.Api.V1` |
| `common.v1` | `io.worklligent.contracts.common.v1` | `Worklligent.Contracts.Common.V1` |
| `statemachine.v1` | `io.worklligent.contracts.statemachine.v1` | `Worklligent.Contracts.Statemachine.V1` |
| `taskqueue.v1` | `io.worklligent.contracts.taskqueue.v1` | `Worklligent.Contracts.Taskqueue.V1` |

---

## 2. How to Choose the Right Version

Follow Semantic Versioning (`MAJOR.MINOR.PATCH`):

- **`PATCH` (`1.0.x`)**: Documentation/comment updates or non-wire fixes that do not alter RPCs or message fields.
- **`MINOR` (`1.x.0`)**: Backward-compatible contract additions (new optional fields, new enum values, new RPC methods or services). Safe to upgrade without coordinated deployment.
- **`MAJOR` (`x.0.0`)**: Breaking wire changes or new package major versions. Coordinate upgrades across producers and consumers before adopting.

To inspect available releases, check the **Releases / Tags** page or the **Packages** tab of `Worklligent/protobuf-contracts` on GitHub.

---

## 3. Java Consumption (SME, Task-Queue, Java SDK)

### 3.1 Authenticate to GitHub Packages

#### Local Development (`~/.m2/settings.xml`)
Create a GitHub Personal Access Token (classic) with `read:packages` scope and add it to `~/.m2/settings.xml`:

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
  <servers>
    <server>
      <id>github</id>
      <username>YOUR_GITHUB_USERNAME</username>
      <password>YOUR_GITHUB_PAT_WITH_READ_PACKAGES</password>
    </server>
  </servers>
</settings>
```

#### GitHub Actions CI
In your service workflow, configure `actions/setup-java@v4` with `GITHUB_TOKEN`:

```yaml
- name: Set up Java 21
  uses: actions/setup-java@v4
  with:
    distribution: temurin
    java-version: "21"
    server-id: github
    server-username: ${{ github.actor }}
    server-password: ${{ secrets.GITHUB_TOKEN }}
    cache: maven
```

> **Note:** If `protobuf-contracts` is a private repository in the `Worklligent` organization, ensure cross-repository package read access is granted in GitHub Package settings, or supply an organization read-packages secret.

### 3.2 Add Repository & Dependency to `pom.xml`

In your service's root `pom.xml`, register the GitHub Packages Maven repository and manage the version in `<dependencyManagement>`:

```xml
<repositories>
  <repository>
    <id>github</id>
    <name>Worklligent GitHub Packages</name>
    <url>https://maven.pkg.github.com/Worklligent/protobuf-contracts</url>
    <snapshots>
      <enabled>false</enabled>
    </snapshots>
  </repository>
</repositories>

<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>io.worklligent</groupId>
      <artifactId>protobuf-contracts</artifactId>
      <version>1.0.0</version>
    </dependency>
  </dependencies>
</dependencyManagement>
```

Then add the dependency **only** in your gRPC adapter modules (for example, `sme-adapter-grpc`, `sme-adapter-taskqueue`, `tq-adapter-grpc`, `tq-adapter-sme-client`) to preserve hexagonal architecture boundaries enforced by ArchUnit:

```xml
<dependency>
  <groupId>io.worklligent</groupId>
  <artifactId>protobuf-contracts</artifactId>
</dependency>
```

Transitive runtime dependencies (`com.google.protobuf:protobuf-java`, `io.grpc:grpc-api`, `io.grpc:grpc-protobuf`, `io.grpc:grpc-stub`) are pulled automatically. Add your transport implementation (such as `io.grpc:grpc-netty-shaded`) in your adapter/bootstrap module.

### 3.3 Example Java Usage

```java
import io.worklligent.contracts.common.v1.WorkflowExecution;
import io.worklligent.contracts.statemachine.v1.StateMachineServiceGrpc;
```

---

## 4. C# / .NET Consumption (Gateway)

### 4.1 Configure NuGet Package Source

#### Local Development
Add the Worklligent GitHub Packages NuGet source once using a GitHub PAT with `read:packages` scope:

```bash
dotnet nuget add source "https://nuget.pkg.github.com/Worklligent/index.json" \
  --name github-worklligent \
  --username YOUR_GITHUB_USERNAME \
  --password YOUR_GITHUB_PAT_WITH_READ_PACKAGES \
  --store-password-in-clear-text
```

#### Solution `nuget.config` (Recommended for CI)
Add a `nuget.config` at the root of the Gateway repository (never commit secrets):

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="github-worklligent" value="https://nuget.pkg.github.com/Worklligent/index.json" />
  </packageSources>
</configuration>
```

In GitHub Actions CI, authenticate before `dotnet restore`:

```yaml
- name: Authenticate GitHub Packages NuGet
  run: >
    dotnet nuget update source github-worklligent
    --username "${{ github.actor }}"
    --password "${{ secrets.GITHUB_TOKEN }}"
    --store-password-in-clear-text
```

### 4.2 Install the Package

```bash
dotnet add package Worklligent.Protobuf.Contracts --version 1.0.0
```

Or in your `.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="Worklligent.Protobuf.Contracts" Version="1.0.0" />
</ItemGroup>
```

Transitive runtime dependencies (`Google.Protobuf` and `Grpc.Core.Api`) are included automatically and are compatible with `Grpc.AspNetCore` and `Grpc.Net.Client`.

### 4.3 Example C# Usage

```csharp
using Worklligent.Contracts.Api.V1;
using Worklligent.Contracts.Common.V1;
```
