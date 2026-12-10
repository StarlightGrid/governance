## 8. .NET Clean Architecture, Functional C# and Code Standards

### 8.1 Multi-Project Solution Layout

8.1.1 Every microservice solution (`Starlight.<Module>.sln`) separates concerns across four projects with inward-only dependencies:

```text
Starlight.<Module>.sln
├── src/
│   ├── Starlight.<Module>.Domain/            # sealed records, pure functions, Result/StarlightError. References: nothing
│   ├── Starlight.<Module>.Application/       # use-case handlers, commands/queries, validators, repository interfaces. References: Domain
│   ├── Starlight.<Module>.Infrastructure/    # Dapper repositories, SQLite, outbound clients. References: Application, Domain
│   │   └── Sql/                              # embedded .sql templates and sequential migrations
│   └── Starlight.<Module>.Host/              # Minimal APIs, Program.cs (composition root), wwwroot (Angular PWA). References: all
├── tests/
│   ├── Starlight.<Module>.Domain.Tests/
│   ├── Starlight.<Module>.Application.Tests/
│   ├── Starlight.<Module>.Architecture.Tests/   # NetArchTest fitness tests
│   ├── Starlight.<Module>.Integration.Tests/
│   └── Starlight.<Module>.E2E/                  # Playwright (Desktop and Mobile)
├── approved-packages.json
├── starlight-tools.json
└── HUMAN_ACTION_REQUIRED.md
```

8.1.2 Dependency rule: `Domain` ← `Application` ← `Infrastructure` ← `Host`. Inner layers never reference outer layers.

### 8.2 Immutability and Pure Functions

8.2.1 Domain models, commands, queries, and DTOs are `public sealed record` types with `required` `init` properties and immutable collections.
8.2.2 Domain calculations and transformations are pure, stateless functions.

### 8.3 Railway-Oriented Error Handling

8.3.1 Expected domain and validation failures return `Result<TValue, StarlightError>`.
8.3.2 Results map to RFC 7807 `ProblemDetails` at the HTTP boundary (Section 8.8).
8.3.3 Exceptions are never used for control flow.

### 8.4 Strict Dependency Injection and Composition Root

8.4.1 **Constructor injection only.** Use primary constructors everywhere, for example `public sealed class CreateSavedFormulaHandler(ISavedFormulaRepository savedFormulaRepository)`.
8.4.2 **No service location.** `IServiceProvider.GetService(...)` is banned in domain, application, and infrastructure classes.
8.4.3 **Modular registration.** Each layer exposes its own extension (`services.AddApplicationServices()`, `services.AddInfrastructureServices()`), so `Program.cs` stays clean and acts strictly as the **Composition Root**.
8.4.4 **Explicit lifetimes.**
  - (a) `Scoped` for repositories and use-case handlers.
  - (b) `Singleton` for stateless pure evaluators and compiled `.sql` template caches.
  - (c) `ValidateScopes = true` and `ValidateOnBuild = true` in all environments, so DI misconfigurations (including captive dependencies) fail at startup.

### 8.5 Strongly Typed Options

8.5.1 No magic strings (`IConfiguration["Some:Key"]`), and `IConfiguration` is never injected into business logic.
8.5.2 All settings bind to strongly typed, validated `Options` records (`HostingOptions`, `MeshOptions`, `ObservabilityOptions`) using `AddOptionsWithValidateOnStart()` and `FluentValidation`, so invalid configuration fails fast with a human-readable message on boot.

### 8.6 Deterministic Time and Identifiers

8.6.1 `DateTime.UtcNow`, `DateTimeOffset.UtcNow`, and `Guid.NewGuid()` are banned in `Domain` and `Application`.
8.6.2 Inject .NET's built-in `TimeProvider` for time.
8.6.3 Inject `IGuidGenerator` for identifiers. This is a **Starlight-defined interface** (it is not part of the .NET BCL), shipped in the dependency-free abstractions assembly of `Starlight.Core.Data`, with a production implementation and a deterministic test implementation.
8.6.4 Unit tests can thereby freeze time, test token expirations, and verify `CreatedAtUtc` timestamps without clock races.

### 8.7 Async and Cancellation

8.7.1 Every I/O method (Dapper repositories, Polly HTTP clients, file-system exports, CLI runners) is `async Task<...>` and accepts a `CancellationToken cancellationToken`, passing it all the way down.
8.7.2 Never call `.Result` or `.Wait()`.

### 8.8 Centralized ProblemDetails Error Mapping

8.8.1 All failures and validation errors map automatically in `Starlight.Core.Hosting` to RFC 7807 `ProblemDetails` JSON (`type`, `title`, `status`, `detail`, `traceId`).
8.8.2 Angular clients and MCP tools thereby receive uniform, structured errors everywhere.

### 8.9 Explicit Human-Readable Naming

8.9.1 Always choose clear, descriptive names over clever one-liners or abbreviations. This is an **agent guideline**, enforced through code review (`[code-reviewer]`, with `[security]` and `[quality-assurance]` as backstops) and the repository `.editorconfig`, not through a hard CI gate.
8.9.2 Cryptic short names (`usr`, `mgr`, `ctx`, `res`, `req`, `idx`, `fn`) are forbidden. Write `userAccount`, `tenantContext`, `evaluationResult`, `cancellationToken`, and `savedFormulaRepository`.

### 8.10 Architecture Fitness Tests

`[test-engineer]` includes deterministic architecture tests (`NetArchTest.Rules`) in every solution so CI fails if an agent:

8.10.1 References `Infrastructure` or `Microsoft.Data.Sqlite` from `Domain` or `Application`.
8.10.2 Uses inline SQL strings in C# instead of embedded `.sql` templates.
8.10.3 Declares domain types that are not `sealed`. (Immutability itself, meaning `sealed record` types with `init` properties, is an agent guideline checked in review. It is not a hard CI gate.)
8.10.4 Uses `IServiceProvider` service location, `DateTime.UtcNow`, `Guid.NewGuid()`, `.Result`, or `.Wait()` in banned layers (enforced by `NetArchTest` plus `Microsoft.CodeAnalysis.BannedApiAnalyzers`).
8.10.5 References Entity Framework Core anywhere in the solution.
8.10.6 Omits `{{TenantFilter}}` from a tenant-owned query. The test scans every embedded `.sql` template, and any statement that reads or writes a table backing an `ITenantEntity` MUST contain `{{TenantFilter}}`. System tables (e.g., `_starlight_migrations`) may be exempted only through an explicit allowlist in the test, with a written justification.

---

