## Phase 1 — Core Foundation Slice and Template

**Purpose:** build only the part of the Core that `kanban-board` and `agent-studio` need, plus the template that scaffolds them. Everything deferred to Phase 3 is deliberate: updater, orchestrator, aggregation and YARP routing, OIDC, public sign-up, rate limits, export/import, and the remaining UI-kit views.

**Exit criterion:** a module generated from the template, with auth, tenancy, templated SQL, OpenAPI and MCP, and the Angular shell, builds into a single binary, passes its architecture tests, and passes E2E in `SelfHosted` mode (Desktop and Mobile).

### 1A Solution Foundation

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.1 | **Core solution scaffold:** solution, `Directory.Build.props`, Central Package Management, `.editorconfig`, `global.json` pinning the .NET 10 SDK, `net10.0` as the target framework, nullable and warnings-as-errors, `BannedApiAnalyzers` | Phase 0 | `dotnet build` passes on the .NET 10 SDK with an empty project per package, and a banned API call fails the build |
| 1.2 | **Zero-token CI scripts:** build, test, `gitleaks`, license check against `approved-packages.json`, vulnerable-package scan | 1.1 | Each script exits non-zero on a planted violation |
| 1.51 | **Configuration loader:** a validated options type for `starlight.config.json` in `Starlight.Core.Hosting`, with environment-variable overrides | 1.4, 0.19 | Invalid config fails startup with a clear `ProblemDetails`-style message; unit tests cover defaults and overrides |
| 1.52 | **Service-manager abstraction:** one interface for service control and standard folders, with a `launchd` (macOS) and a `systemd` (Linux deployment server) implementation (Charter 2.13.3) | 1.4 | Fake-platform unit tests pass; the macOS implementation runs on the workshop and the Linux one in the Lima VM |
| 1.53 | **Event catalog and telemetry coverage check:** a versioned event catalog per product (name, properties, trigger, owner card) written by `[data-analyst]`, plus a zero-token check that every route, button, and feature flag in a diff has a catalog entry (Charter 3.1, 3.2) and that no event carries a PII-named property. The check runs as the first step of the `[data-analyst]` audit stage, which skips the LLM call when coverage is complete | 1.41 | A fixture diff with an uncovered button fails the check; a catalog entry with an `email` property is rejected; a fully covered diff passes the audit with 0 tokens |
| 1.3 | **Local feed publish and version stamping:** NuGet and npm to `~/Development/StarlightGridFeed/`; SemVer plus build datetime stamp (Charter 9.6) | 1.1 | A test package publishes, restores in a scratch project, and exposes `version` and `buildVersion` |
| 1.4 | **Abstractions assembly:** `Result<TValue, StarlightError>`, `StarlightError`, `IGuidGenerator`, `ITenantEntity`, `ITenantContext` (contracts only, no dependencies) | 1.1 | Unit tests cover `Result` map/bind/match; the assembly references nothing else |
| 1.5 | **`Starlight.Core.Testing` v0:** fake `TimeProvider` helpers, deterministic `IGuidGenerator`, `NetArchTest` rule set (layers, `sealed` domain types, no EF Core, banned APIs) | 1.4 | Rules fail on a deliberately bad sample solution and pass on a good one |

### 1B Data

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.6 | **SQLite connection factory** with `WAL`, `synchronous = NORMAL`, `foreign_keys = ON`, `busy_timeout = 5000` | 1.4 | A test reads each PRAGMA back from a new connection |
| 1.7 | **SQL template loader and cache** (embedded `.sql` resources) | 1.6 | Loads a template once, caches it, and fails clearly on a missing template |
| 1.8 | **Token resolver:** allowlisted `{{TenantFilter}}` and `{{OrderBy}}` | 1.7 | Unknown tokens and injection attempts are rejected; `OrderBy` accepts only allowlisted columns |
| 1.9 | **`IStarlightSqlRunner`** (Dapper, parameterized, `CancellationToken`) | 1.8 | Query, execute, and transaction tests pass; cancellation is honored |
| 1.10 | **Migration runner** (`_starlight_migrations`, ordered, idempotent, checksummed) | 1.9 | Applies in order, skips applied, and fails on a changed checksum |
| 1.11 | **Backup service** (`VACUUM INTO`) and restore helper | 1.9 | Backup, restore, row counts, and `PRAGMA integrity_check` pass (Charter 10.10) |
| 1.12 | **Tenant-filter fitness test** in the Testing kit (Charter 8.10.6) | 1.5, 1.8 | Fails on a sample query missing `{{TenantFilter}}`; allowlist works |

### 1C Hosting

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.13 | **`AddStarlightCore` skeleton:** validated options, `ValidateScopes`/`ValidateOnBuild`, `SelfHosted`/`Hosted` switch | 1.4 | Invalid options fail at startup with a readable message; a captive dependency fails the build of the host |
| 1.14 | **Path resolution** (portable vs. system paths) | 1.13 | Tests for the macOS and Linux conventions for data, config, and log paths |
| 1.15 | **`ProblemDetails` mapping** from `Result` and exceptions | 1.13 | Each `StarlightError` kind maps to the correct status and RFC 7807 body with `traceId` |
| 1.16 | **FluentValidation pipeline** | 1.15 | An invalid DTO returns a 400 `ProblemDetails` listing field errors |
| 1.17 | **OpenAPI and Scalar** at `/api/docs` | 1.13 | The OpenAPI document matches a sample endpoint set |
| 1.18 | **Embedded SPA fallback and `/manifest.webmanifest`** | 1.13 | Unknown routes serve `index.html`; the manifest reflects `StarlightCore` options |
| 1.19 | **MCP server transport** generated from annotated endpoints | 1.17 | An MCP client lists and calls tools that match the OpenAPI document |

### 1D CLI

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.20 | **Root command, `serve`, `--version`** (`System.CommandLine`) | 1.13 | `serve` boots the host; `--version` prints SemVer and build datetime |
| 1.21 | **`mcp` command** | 1.19, 1.20 | The MCP transport runs over stdio |
| 1.22 | **`db` commands:** migrate, status, backup, restore | 1.10, 1.11, 1.20 | Each command works against a scratch database |
| 1.23 | **`user` commands:** create-admin, reset-password | 1.27, 1.20 | Commands create and update a user without starting the web host |
| 1.24 | **`logs` and `diagnostics` commands** | 1.38, 1.20 | Output is scrubbed and bounded |
| 1.25 | **`IStarlightCommand` extensibility** | 1.20 | A sample module command registers and runs |

### 1E Auth

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.26 | **Argon2id hasher** | 1.4 | Hash and verify; parameters are configurable; timing test is sane |
| 1.27 | **User store:** schema migration and repository | 1.10, 1.26 | CRUD with tenant filtering and uniqueness rules |
| 1.28 | **Login, session, and token flow** | 1.27 | Valid login succeeds, invalid fails, tokens expire per injected `TimeProvider` |
| 1.29 | **RBAC** (`Anonymous`, `User`, `Admin`) and authorization policies | 1.28 | `401` and `403` cases are covered for each role |
| 1.30 | **API keys** | 1.29 | Keys are hashed at rest, scoped, revocable, and shown once |
| 1.31 | **Tenant context** and `Hosted` tenant resolution | 1.29 | A user can never read or write another tenant's rows (integration test) |
| 1.32 | **Service-token validation** (`X-Starlight-Hub-Token`) | 1.29 | Valid, missing, and wrong tokens are tested |
| 1.33 | **First-admin bootstrap** (`SelfHosted`): first run creates the admin; later runs refuse | 1.28 | First run creates the admin; a second attempt is rejected; the `user create-admin` CLI also works |

### 1F Mesh

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.34 | **`/api/v1/manifest`, `/health`, `/metrics`** | 1.13 | Manifest declares `supportsEmbed`, `version`, `buildVersion`, and `contractVersion`; health works with no siblings |
| 1.35 | **Standard `/api/v1/admin/*` endpoints** | 1.29, 1.34 | Admin-only access is enforced |
| 1.36 | **Polly outbound connector** with local queue fallback | 1.41 | Retries, circuit-breaker behavior, and queue fallback pass against a fake downstream |

### 1G Observability

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.37 | **Metrics collection** | 1.13 | Counters and timers appear in `/api/v1/metrics` |
| 1.38 | **Local logging:** rolling file and SQLite sink | 1.9 | Logs rotate by size and age |
| 1.39 | **Global exception capture** | 1.38 | An unhandled exception is recorded with correlation data |
| 1.40 | **PII and secret scrubber,** with a test corpus | 1.38 | The corpus (keys, emails, tokens, paths) is fully scrubbed with no false negatives |
| 1.41 | **Offline event queue** (SQLite) | 1.9 | Events persist across restarts and drain in order |

### 1H UI Kit

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.42 | **Angular workspace and packaging,** with lint, tests, and local npm publish | Phase 0 | `ng lint`, `ng test`, and a local publish and install all pass |
| 1.43 | **App shell:** mode-aware navigation and footer showing `buildVersion` (Charter 9.6.2) | 1.42 | Playwright Desktop and Mobile checks pass |
| 1.44 | **Auth views:** login and first-admin setup | 1.43, 1.28 | E2E against a local host in `SelfHosted` mode |
| 1.45 | **PWA install prompt and `SwUpdate` reload banner** | 1.43 | Update banner appears after a new build is served |
| 1.46 | **Admin views:** users, API keys, settings | 1.43, 1.35 | Role-based visibility and CRUD pass E2E |

### 1I Template

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 1.47 | **Template: four-project solution** and test projects, `Program.cs` composition root, sample architecture tests | 1A–1H complete | `dotnet new` produces a module that builds and passes its architecture tests |
| 1.48 | **Template: Angular PWA skeleton** on the UI kit, embedded into `wwwroot`; single-file publish for four targets | 1.47 | A generated module publishes to one binary per target, and boots offline |
| 1.49 | **Template: Playwright harness** (Desktop `1920x1080` and Mobile `390x844`) with a sample spec | 1.48 | The sample spec passes against the compiled binary |
| 1.50 | **Template: repo hygiene files:** `README`, `LICENSE`, `SECURITY.md`, `TELEMETRY.md`, workflows, `gitleaks` config | 1.47 | The generated repo passes `gitleaks` and the doc checks |

---

