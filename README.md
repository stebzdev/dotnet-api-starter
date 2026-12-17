# .NET API Starter

> The `SampleItem` feature is intentionally included as an end-to-end reference and can be removed when starting a real project.

A reusable, production-oriented starter project for building modern .NET 11 APIs.

The project provides a ready-to-use foundation based on .NET 11, Clean Architecture and Vertical Slice Architecture, with authentication, persistence, caching, observability, automated testing and containerized local development already configured.

It is intended to reduce the amount of infrastructure and cross-cutting setup required when starting a new backend project.

Want to try the starter without building the source code? See the
[Quick start with Docker Compose](#quick-start-with-docker-compose) guide.

## Project goals

The starter aims to provide a practical foundation for .NET backend applications with:

- Clean Architecture dependency boundaries
- Vertical Slice Architecture for application use cases
- ASP.NET Core Minimal APIs
- Entity Framework Core with PostgreSQL
- Redis distributed caching
- HybridCache with local and distributed caching
- OAuth 2.0 and OpenID Connect authentication with Keycloak
- Role-based and policy-based authorization
- Consistent Problem Details error responses
- OpenTelemetry observability
- Structured logging
- Distributed tracing
- Runtime and HTTP metrics
- Seq integration
- Aspire 17 local orchestration
- Docker Compose support
- Automated unit, integration and architecture tests
- Testcontainers and Respawn
- Static analysis with SonarQube Cloud
- GitHub Actions CI
- Container image publication to GitHub Container Registry
- Versioned Docker image releases through GitHub Actions
- Shared build configuration through `Directory.Build.props`
- NuGet Central Package Management
- Shared MSBuild configuration
- Repository-wide code style and formatting through `.editorconfig`

The project intentionally avoids introducing abstractions that do not provide a concrete benefit.

## Architecture

The solution is structured as a modular monolith using Clean Architecture principles combined with Vertical Slice Architecture.

```text
src/
├── Starter.Api
├── Starter.Application
├── Starter.Domain
├── Starter.Infrastructure
├── Starter.AppHost
└── Starter.ServiceDefaults

tests/
├── Starter.Domain.Tests
├── Starter.Application.Tests
├── Starter.Api.Tests
└── Starter.Architecture.Tests
```

Clean Architecture defines the dependency boundaries between the main projects, while Vertical Slice Architecture organizes application code around individual use cases.

The core dependency direction is:

```text
Starter.Api ------------> Starter.Application
Starter.Api ------------> Starter.Infrastructure

Starter.Infrastructure -> Starter.Application
Starter.Application ----> Starter.Domain
```

The following dependencies are intentionally prevented:

```text
Starter.Domain ---------> Starter.Application
Starter.Domain ---------> Starter.Infrastructure
Starter.Application ----> Starter.Infrastructure
```

Architecture tests automatically enforce important dependency and structural rules.

## Example feature

The repository includes a small `SampleItem` feature that demonstrates how a complete vertical slice can be implemented.

The example includes:

```text
SampleItem
├── Domain model
├── Strongly typed identifier
├── Value object
├── Create command
├── Get query
├── EF Core persistence
├── HybridCache
├── Redis distributed cache
├── Authorization
├── Structured logging
└── Automated tests
```

Available endpoints:

```http
POST /api/sample-items
GET  /api/sample-items/{id}
```

The example feature is intentionally simple and can be removed when starting a real project.

Its purpose is to provide an executable reference for implementing new features.

## Quick start with Docker Compose

The starter can be run as a standalone demo environment using Docker Compose
and prebuilt container images from GitHub Container Registry (GHCR). No
repository clone, .NET SDK, Visual Studio or .NET Aspire installation is
required when the published images are accessible.

### Prerequisites

- Docker with Docker Compose v2 support (for example, Docker Desktop)
- Internet access to download the container images
- The [docker-compose.yml](docker-compose.yml) file from this repository

Download the Compose file into a local directory, for example `StarterDemo`.
Make sure Docker is running and the required host ports are available. Do not
run Starter and Finaura, or the Aspire and Docker Compose environments, at the
same time if they use the same host ports.

Public GHCR images can be pulled anonymously. If the Starter packages are
private, authenticate to GHCR with an account that has package read access
before pulling the images.

### 1. Start the application

By default, Docker Compose uses the `latest` tag for all three Starter
images. To run a specific published release instead, see
[Run a specific release](#run-a-specific-release) before starting the
environment.

Open a terminal in the directory containing the Compose file and run:

```bash
docker compose pull
docker compose up -d
```

Docker Compose creates the network and named volumes, starts the infrastructure
services, initializes the Keycloak realm on first startup and applies the
database migrations before starting the API.

Check the status of the containers:

```bash
docker compose ps -a
```

The `starter-migrations` container is expected to exit with code `0` after
successfully applying the migrations. Allow Keycloak to finish initializing
before attempting to authenticate.

#### Run a specific release

To run a stable release rather than the latest development images, select a
published version from the
[GitHub Releases](https://github.com/stebzdev/dotnet-api-starter/releases)
page and download the `docker-compose.yml` file from the corresponding Git
tag. This keeps the Compose configuration aligned with the selected release.

Set `STARTER_VERSION` to the Docker image version, without the `v` prefix.
For example, for release `v1.0.0`, create a `.env` file alongside the Compose
file containing:

```dotenv
STARTER_VERSION=1.0.0
```

Alternatively, set the variable in the current terminal:

PowerShell:

```powershell
$env:STARTER_VERSION = "1.0.0"
```

Bash:

```bash
export STARTER_VERSION=1.0.0
```

Use either method. A variable set in the current shell takes precedence over
the value in the `.env` file.

Check the resolved image references before starting the application:

```bash
docker compose config --images
docker compose pull
docker compose up -d
```

The API, migrations and Keycloak images all use the same selected version.
The infrastructure images (PostgreSQL, Redis and Seq) continue to use the
tags defined in the Compose file.

Release `v1.0.0` is the published .NET 10 baseline. To run a newer release,
select its published version instead and use the Compose file from that tag.

### 2. Access the application

| Service | URL |
| --- | --- |
| Scalar API documentation | [http://localhost:8081/scalar/v1](http://localhost:8081/scalar/v1) |
| OpenAPI document | [http://localhost:8081/openapi/v1.json](http://localhost:8081/openapi/v1.json) |
| Keycloak Admin Console | [http://localhost:8080/admin/](http://localhost:8080/admin/) |
| Seq | [http://localhost:5341](http://localhost:5341) |

PostgreSQL and Redis are also accessible from the host at `localhost:5432`
and `localhost:6379`, respectively. All published service ports are bound to
the local loopback interface.

### 3. Authenticate through Scalar

Open [Scalar](http://localhost:8081/scalar/v1) and follow these steps:

1. Open the authentication section and select the `authorizationCode` tab.
2. Enter `Starter-api` as the client ID, if requested.
3. Start the authorization flow and sign in through the Keycloak login page
   in the `Starter` realm using one of the demo accounts below.

| Username | Password | Application role |
| --- | --- | --- |
| `starter.admin` | `starter.admin` | Admin |
| `starter.user` | `starter.user` | User |

To switch between demo users:

1. Remove the current authorization in Scalar.
2. [Sign out of the Keycloak session](http://localhost:8080/realms/Starter/protocol/openid-connect/logout)
   and confirm the logout if prompted.
3. Return to Scalar, select the `authorizationCode` tab and authenticate using
   another demo account.

This prevents Keycloak from automatically reusing the previous Single Sign-On
(SSO) session. Alternatively, use separate browser profiles to maintain
independent sessions for different users.

The Keycloak Admin Console uses separate bootstrap administrator credentials
(`admin` / `admin`). Access to the Admin Console is not required for the
sample API flow.

All these credentials are intended exclusively for local development and
demonstration.

### 4. Test the SampleItem feature

The following operations can be executed directly from Scalar.

#### Create a sample item

Authenticate with a demo account authorized by the create endpoint's policy.
Start with `starter.admin`.

```http
POST /api/sample-items
```

Example request:

```json
{
  "name": "Sample Item",
  "code": "SAMPLE-001"
}
```

Save the identifier returned by the API. If repeating the demo without
resetting the database, use a unique code for the new item.

#### Retrieve the sample item

```http
GET /api/sample-items/{id}
```

Replace `{id}` with the identifier returned by the create operation and execute
the request. Verify that the returned item matches the values supplied when
creating it.

Execute the GET request again to demonstrate cached reads through HybridCache.
The retrieval use case uses the local memory cache and Redis, with PostgreSQL
as the source of data when a cache entry is not available.

```text
HTTP request
    |
    v
HybridCache
    |
    +---- L1 memory
    |
    +---- Redis
    |
    +---- PostgreSQL on cache miss
```

#### Test authentication and authorization

Remove the authorization in Scalar and call a protected endpoint to verify that
an unauthenticated request is rejected (`401 Unauthorized`). Then switch between
the two demo accounts and exercise the create endpoint to verify the configured
role-based authorization policy. An authenticated user who does not satisfy the
required policy receives `403 Forbidden`.

### 5. Verify observability

Open [Seq](http://localhost:5341) to inspect structured application logs and
distributed traces, including API requests, database operations and cache
operations when applicable.

Container logs can also be inspected directly:

```bash
docker compose logs -f starter-api
```

Use `Ctrl+C` to stop following the logs without stopping the application.

### 6. Stop and restart the application

To stop and remove the containers while keeping the named volumes:

```bash
docker compose down
```

PostgreSQL data, Keycloak runtime configuration and Seq events are retained.
Redis cache entries are not guaranteed to survive container recreation, as
Redis does not use a named persistent volume in this setup.

To restart with the existing data:

```bash
docker compose up -d
```

To update the container images, use the Compose file matching the desired
release and set `STARTER_VERSION` accordingly. To return to the latest
development images, use the Compose file from `main` and remove the
`STARTER_VERSION` setting from the `.env` file and the current shell, if set.

Then check the selected images and recreate the containers as needed:

```bash
docker compose config --images
docker compose pull
docker compose up -d
```

An existing Keycloak realm is not automatically overwritten by the bootstrap
import when the Keycloak image is updated. Existing database data and schema
are also retained; switching to an older application version does not
automatically roll back database migrations. Use a separate demo environment
or fresh volumes when testing incompatible versions.

### 7. Reset the demo environment

To repeat the demonstration with a completely fresh environment, run the
following commands from the demo directory:

```bash
docker compose down -v
docker compose up -d
```

> **Warning:** `docker compose down -v` permanently removes the named volumes
> belonging to the current Compose project, including PostgreSQL data,
> Keycloak configuration and Seq events. Use it only when the existing demo
> data is no longer needed.

The Docker Compose environment is designed for local development, testing and
demonstration, not for production use. See [Docker Compose](#docker-compose)
for additional technical details.

## Application layer

Application code is organized as vertical slices.

For example:

```text
Starter.Application/
├── Common/
│   ├── CQRS/
│   ├── Caching/
│   └── Persistence/
│
└── SampleItems/
    ├── Create/
    └── GetById/
```

Commands and queries are implemented directly without MediatR.

Entity Framework Core is also used directly by application handlers instead of being hidden behind generic repository or unit of work abstractions.

This allows individual use cases to use:

- LINQ queries
- Projections
- Change tracking
- Transactions
- `AsNoTracking()`
- EF Core-specific optimizations

without introducing unnecessary indirection.

## Persistence

PostgreSQL is used as the relational database.

Entity Framework Core provides:

- Database mappings
- Change tracking
- LINQ query composition
- Transactions
- Schema migrations
- PostgreSQL persistence

The `DbContext` belongs to the Application layer and is consumed directly by application handlers.

Generic repository and unit of work abstractions are intentionally not used because Entity Framework Core already provides those capabilities.

## Caching

The starter uses `HybridCache` for cached application reads.

The cache architecture is:

```text
Application
    |
    v
HybridCache
   /     \
  /       \
L1         L2
Memory     Redis
  \         /
   \       /
   PostgreSQL
```

The local memory cache provides fast access within an individual API instance.

Redis acts as the distributed secondary cache and can be shared by multiple application instances.

Redis is configured through the .NET Aspire Redis distributed cache integration, which also provides telemetry for Redis operations.

Cache entries remain disposable and can always be rebuilt from PostgreSQL.

## Authentication and authorization

Keycloak is used as the external identity provider.

Authentication is based on:

- OAuth 2.0
- OpenID Connect
- JWT Bearer tokens

The example configuration includes the following application roles:

```text
Admin
User
```

The example create endpoint demonstrates policy-based authorization.

Keycloak uses:

```text
Realm: Starter
Client: Starter-api
```

The realm configuration is versioned in the repository and packaged into a dedicated Keycloak container image.

The bootstrap realm includes two demo accounts (`starter.admin` and
`starter.user`) with the `Admin` and `User` roles, respectively. See
[Authenticate through Scalar](#3-authenticate-through-scalar) for local login
and user switching instructions.

Generated signing and encryption key material is not stored in source control.

## Error handling

Expected application failures are represented using a Result pattern.

Errors can represent categories such as:

```text
Validation
Not Found
Conflict
```

The API translates application failures into consistent RFC 7807 Problem Details responses.

Domain invariant violations are represented by domain exceptions and handled centrally.

Unexpected exceptions are converted into generic `500 Internal Server Error` responses without exposing internal implementation details.

## Observability

OpenTelemetry is configured centrally in `Starter.ServiceDefaults`.

The current telemetry setup includes:

### Logging

Application logging uses the standard `Microsoft.Extensions.Logging` abstractions.

Structured message templates are preferred:

```csharp
logger.LogWarning(
    "Sample item with code {Code} already exists",
    code.Value);
```

Properties such as `Code` remain independently searchable in observability backends.

Serilog is not required by the current setup.

### Tracing

Distributed tracing currently covers:

- ASP.NET Core requests
- outgoing `HttpClient` calls
- Entity Framework Core database operations
- PostgreSQL queries
- Redis operations

This makes it possible to follow a request across the API, cache and database layers.

### Metrics

Metrics include:

- ASP.NET Core metrics
- `HttpClient` metrics
- .NET runtime metrics

Metrics are available through the Aspire Dashboard.

### Seq

Seq is integrated as an additional OpenTelemetry backend for:

- structured logs
- distributed traces

Seq is useful for searching structured properties and correlating application events with traces.

## .NET Aspire

`Starter.AppHost` uses Aspire 17 to orchestrate the local development
environment. It is an SDK-style .NET project based on `Microsoft.NET.Sdk`
with explicit `Aspire.Hosting.AppHost` and `Aspire.Hosting.Dotnet` package
references.

.NET project resources and the EF Core migrations project are registered
by project path rather than through generated project resource types.
The Aspire CLI bundle provides the Dashboard and Developer Control Plane (DCP)
used for local orchestration.

It coordinates:

```text
Starter API
    |
    +---- PostgreSQL
    |
    +---- Redis
    |
    +---- Keycloak
    |
    +---- Seq
    |
    +---- EF Core migrations
```

Aspire provides:

- service discovery
- connection string injection
- resource dependencies
- health checks
- logs
- traces
- metrics
- local resource management

The Aspire Dashboard provides a single place to inspect the complete application topology.

## Docker Compose

The project also provides a Docker Compose environment that can run independently from .NET Aspire.

The Compose environment includes:

- PostgreSQL
- Redis
- Keycloak
- Seq
- database migrations
- Starter API

Database migrations run in a dedicated one-shot container. The API starts
only after the migration container completes successfully.

The Starter-specific Keycloak image contains the versioned realm bootstrap
configuration. The realm is initialized on first startup; existing realm data
is retained in the named Keycloak volume and is not automatically overwritten
when a new image is pulled.

The `Starter-api` client supports Scalar authentication in both local
environments:

| Environment | Valid redirect URI | Web origin |
| --- | --- | --- |
| .NET Aspire | `https://localhost:7055/scalar/v1` | `https://localhost:7055` |
| Docker Compose | `http://localhost:8081/scalar/v1` | `http://localhost:8081` |

The Compose configuration supplies the public Keycloak authority and issuer
using `http://localhost:8080`, while the API connects to Keycloak internally
through `http://keycloak:8080`.

Seq is configured for unauthenticated local development on first startup.
Its web interface is exposed at `http://localhost:5341` (mapped to port `80`
inside the Seq container). The API exports OpenTelemetry data using the
following environment variables:

```yaml
OTEL_EXPORTER_OTLP_ENDPOINT: "http://seq:5341/ingest/otlp"
OTEL_EXPORTER_OTLP_PROTOCOL: "http/protobuf"
```

The API uses the internal Compose network to communicate with Seq, PostgreSQL,
Redis and Keycloak. Published host ports are bound to `127.0.0.1`.

The named volumes `starter-postgres-data`, `starter-keycloak-data` and
`starter-seq-data` preserve database data, realm state and Seq events across
container recreation.

The Compose file references the following container images in GitHub Container
Registry:

```yaml
services:
  starter-api:
    image: ghcr.io/stebzdev/dotnet-api-starter-api:${STARTER_VERSION:-latest}
  starter-migrations:
    image: ghcr.io/stebzdev/dotnet-api-starter-migrations:${STARTER_VERSION:-latest}
  keycloak:
    image: ghcr.io/stebzdev/dotnet-api-starter-keycloak:${STARTER_VERSION:-latest}
```

The `STARTER_VERSION` environment variable selects a common image tag for
all three Starter images. If it is unset or empty, Docker Compose uses
`latest`. For versioned deployments, use the Compose file from the matching
release and specify its version explicitly.

See [Run a specific release](#run-a-specific-release) for usage examples and
[CI and release management](#ci-and-release-management) for the image
publication process.

The local configuration uses known development credentials and is not intended
for production. A real deployment requires appropriate secret management, TLS,
authentication for infrastructure services and environment-specific hardening.

For startup and demonstration instructions, see
[Quick start with Docker Compose](#quick-start-with-docker-compose).

## Testing strategy

Automated testing is divided into separate projects according to responsibility.

### Domain tests

`Starter.Domain.Tests` contains fast unit tests for domain behaviour and invariants.

These tests have no database or external infrastructure dependencies.

### Application integration tests

`Starter.Application.Tests` verifies application handlers and persistence against a real PostgreSQL instance.

The tests use:

- xUnit
- Testcontainers
- PostgreSQL
- Entity Framework Core migrations
- Respawn

Entity Framework Core is not mocked.

### API integration tests

`Starter.Api.Tests` verifies the application through its HTTP boundary.

The tests cover:

- HTTP endpoints
- request and response contracts
- Problem Details responses
- authentication
- authorization policies
- persistence
- cache behaviour

Authentication is replaced by a dedicated test authentication scheme so that application authorization can be tested independently from Keycloak.

### Architecture tests

`Starter.Architecture.Tests` automatically verifies architectural rules such as:

- project dependency boundaries
- Domain independence
- namespace conventions
- structural conventions

This makes architectural constraints executable rather than relying only on documentation.

## Code quality

The project uses SonarQube Cloud for static analysis.

The GitHub Actions CI pipeline:

```text
Restore
   |
Build
   |
Tests
   |
Coverage
   |
SonarQube analysis
   |
Quality Gate
   |
Docker image build
   |
GitHub Container Registry
```

The CI workflow restores, builds and tests the solution using the .NET 11 SDK.
It also builds the API and migrations container images using the .NET 11
base images.

Container image publication only happens after the build, tests and SonarQube Quality Gate succeed, and only on pushes to `main`. Pull request runs verify the changes and build the images without publishing them.

SonarQube Cloud reports pull request analysis separately from the analysis of
the `main` branch.

Compiler warnings are treated as errors.

Test coverage is collected automatically and reported to SonarQube Cloud.

Generated and orchestration-focused code such as migrations, AppHost and ServiceDefaults can be excluded from coverage metrics.

## CI and release management

The repository separates continuous integration from versioned Docker image
publication using two GitHub Actions workflows:

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `ci.yml` | Push or pull request targeting `main` | Build, test and analyse the application; build Docker images and publish them on pushes to `main` |
| `release.yml` | Push of a Git tag matching `v*` | Publish versioned tags for existing Docker images |

### Continuous integration

After a successful CI run on `main`, the API, migrations and Keycloak images
are published to GHCR with the following tags:

| Image tag | Purpose |
| --- | --- |
| `latest` | Latest successfully published development image |
| `sha-<commit-sha>` | Image associated with a specific Git commit |

The commit-specific tag uses the full Git commit SHA, allowing the release
workflow to identify the images produced for the exact commit being released.

### Versioned Docker images

The release workflow follows a build-once approach: it reuses images already
produced by CI rather than rebuilding the application.

When a Git tag such as `v1.0.0` is pushed, the workflow:

1. Checks out the commit associated with the Git tag.
2. Resolves the release version (`1.0.0`) and the full commit SHA.
3. Verifies that all three source images tagged `sha-<commit-sha>` exist in GHCR.
4. Publishes the corresponding versioned image tags using
   `docker buildx imagetools create`.

For release `v1.0.0`, the resulting image references are:

```text
ghcr.io/stebzdev/dotnet-api-starter-api:1.0.0
ghcr.io/stebzdev/dotnet-api-starter-migrations:1.0.0
ghcr.io/stebzdev/dotnet-api-starter-keycloak:1.0.0
```

The release workflow does not modify the `latest` tags. Versioned tags should
not be overwritten after publication.

### Publishing a new release

1. Merge the changes into `main` (or commit and push directly to `main`).
2. Verify that CI has completed successfully for the commit to be released,
   including publication of all three Docker images.
3. Synchronize the local checkout with `main` and verify the full commit SHA:

   ```bash
   git switch main
   git pull --ff-only
   git rev-parse HEAD
   ```

4. Confirm that the SHA matches the successful CI run, then create and push
   a new annotated Git tag. Replace `vX.Y.Z` with the intended, unused release
   version:

   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   git push origin vX.Y.Z
   ```

5. Verify that the `release.yml` workflow completes successfully.
6. Create a GitHub Release from the existing Git tag and publish the release
   notes.
7. Verify that the versioned images can be started using Docker Compose with
   `STARTER_VERSION=X.Y.Z`, using the actual version without the `v` prefix.

The Git tag triggers the Docker image release workflow but does not create a
GitHub Release automatically. The GitHub Release is published separately
after the image publication succeeds.

The CI and release workflows are independent. If the Git tag is pushed before
CI has published the commit-specific images, the verification step fails.
After CI succeeds, the failed release workflow can be rerun without creating
a new Git tag. If publication fails partway through, verify all three image
tags and rerun the workflow before announcing the release.

## Shared build, package and code style configuration

The solution centralizes common build settings and NuGet package versions at repository level.

### Directory.Build.props

`Directory.Build.props` defines shared MSBuild configuration that is applied automatically to projects in the solution.

It is used for cross-project build conventions such as:

- compiler settings
- nullable reference types
- implicit usings
- warnings treated as errors
- common analysis and quality rules

This avoids duplicating the same configuration across individual project files and helps keep build behaviour consistent throughout the solution.

### Directory.Packages.props

NuGet package versions are managed centrally through `Directory.Packages.props` using NuGet Central Package Management.

Individual `.csproj` files declare only the packages they depend on:

```xml
<PackageReference Include="Microsoft.EntityFrameworkCore" />
```

while the corresponding version is defined once at repository level:

```xml
<PackageVersion Include="Microsoft.EntityFrameworkCore" Version="..." />
```

This keeps dependency versions consistent across projects and makes package upgrades easier to review and maintain.

### .editorconfig

The repository includes an `.editorconfig` file to keep formatting and code
style rules consistent across editors and IDEs.

It defines shared conventions for areas such as:

- indentation and whitespace
- C# language style
- naming conventions
- analyzer preferences
- formatting rules

This helps keep the codebase consistent independently of individual developer
environment settings and complements the build-time quality rules defined in
`Directory.Build.props`.

## Technology stack

The starter currently uses:

- .NET 11
- ASP.NET Core Minimal APIs (.NET 11)
- Entity Framework Core 11
- PostgreSQL
- HybridCache
- Redis
- Aspire 17
- Keycloak
- OAuth 2.0
- OpenID Connect
- JWT Bearer authentication
- OpenTelemetry
- Seq
- OpenAPI
- Scalar
- xUnit
- Testcontainers
- Respawn
- NetArchTest
- SonarQube Cloud
- GitHub Actions
- Docker
- Docker Compose
- GitHub Container Registry
- NuGet Central Package Management
- Shared MSBuild configuration
- EditorConfig

## Running with .NET Aspire

### Prerequisites

These prerequisites apply when running the application from the source code:

- .NET 11 SDK
- Docker running locally (for example, Docker Desktop)
- A compatible Aspire 17 CLI for explicit CLI or IDE-based orchestration
- An optional IDE or code editor that supports .NET 11

Verify the installed SDK and Aspire CLI:

```bash
dotnet --version
aspire --version
```

See the [Aspire CLI installation guide](https://aspire.dev/get-started/install-cli/)
for installation options. On Windows, the CLI can also be installed using
WinGet from a non-elevated terminal:

```powershell
winget install --id Microsoft.Aspire --exact
```

If using Visual Studio, restart the IDE after installing the CLI and rebuild
the solution so the AppHost can resolve the orchestration binaries.

### Start the local environment

From the repository root, start the AppHost:

```bash
dotnet run --project src/Starter.AppHost
```

Aspire will start the required local resources, apply the database migrations
and expose the Aspire Dashboard.

Alternatively, set `Starter.AppHost` as the startup project in a compatible
IDE and run it from there.

If you only want to try the published images, follow the
[Quick start with Docker Compose](#quick-start-with-docker-compose) instead.
The .NET SDK and Aspire CLI are not required for that approach.

## Using the starter for a new project

When starting a new application:

1. Rename the `Starter.*` projects and namespaces.
2. Replace the `SampleItem` example with the real domain model.
3. Update the database name and connection strings.
4. Rename the Keycloak realm and client.
5. Replace the sample authorization policies and roles.
6. Update Docker image names in the CI and release workflows and Docker Compose, including the version-selection variable if renamed.
7. Configure the SonarQube project.
8. Configure repository secrets used by CI.
9. Update this README with the new project's domain and purpose.

The infrastructure and cross-cutting configuration can remain largely unchanged.

## Design principles

The starter follows a few deliberate principles:

- Prefer simple framework APIs over unnecessary wrappers.
- Introduce abstractions only when they provide a concrete benefit.
- Keep API endpoints thin.
- Keep business rules in the Domain where appropriate.
- Organize application behaviour around use cases.
- Test against real infrastructure when practical.
- Treat observability, security and automated testing as part of the application foundation rather than later additions.

## Project status

The starter currently provides a complete baseline for developing a modern .NET 11 backend application with Aspire 17.

It includes persistence, caching, authentication, authorization, observability, testing, CI and local/containerized orchestration.

The `SampleItem` feature serves only as a reference implementation and is intended to be replaced by the domain-specific features of applications created from this starter.
