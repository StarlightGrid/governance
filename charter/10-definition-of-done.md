## 10. Production Readiness Checklist and Definition of Done

Before any card moves to `Done` or triggers Gate 2 Launch Sign-Off, the pipeline MUST verify each item below.

10.1 **Zero containers and single-binary build.** Zero Docker files exist; `ng build` outputs `ngsw.json` to `Host/wwwroot`; `dotnet publish -p:PublishSingleFile=true --self-contained` compiles cleanly across all target OS/architectures.

10.2 **Clean Architecture, functional C#, and readability.**
  - 10.2.1 `NetArchTest` fitness tests pass (strict `Domain` → `Application` → `Infrastructure` → `Host` boundaries, plus all rules in Section 8.10).
  - 10.2.2 `Result<TValue, StarlightError>` and RFC 7807 `ProblemDetails` handle errors.
  - 10.2.3 The DI container validates on build, and options validate on start.
  - 10.2.4 The naming and immutability guidelines (8.9, 8.10.3) were followed, as confirmed by an `Approve` from `[code-reviewer]`.

10.3 **Pre-implementation research and best practices.** New technical capabilities followed a documented discovery spike, using permissive-licensed, single-file-compatible libraries (e.g., Polly, FluentValidation, Dapper) logged in `approved-packages.json`.

10.4 **100% SQLite and templated `.sql` hygiene.** Zero EF Core references and zero inline SQL strings exist in `.cs` files; all queries reside in `Infrastructure/Sql/` using allowlisted `{{...}}` tokens and parameterized `@Parameters`. The tenant-filter fitness test (8.10.6) passes.

10.5 **Independent cross-agent TDD and Playwright E2E.** `[test-engineer]`-authored unit, integration, and **Playwright Desktop (`1920x1080`) and Mobile (`390x844`)** specs pass 100% against the compiled binary **in both `SelfHosted` and `Hosted` modes**, with zero skipped or weakened assertions.

10.6 **API docs, MCP, and public repo hygiene (`[technical-writer]` and `[security]`).** `/api/docs` (OpenAPI 3.0) and the MCP tool schemas match all live endpoints; `README.md`, `LICENSE`, `SECURITY.md`, and `TELEMETRY.md` are accurate; secret and PII scans pass with zero leaks.

10.7 **Offline, dual-mode, and federated mesh integrity.**
  - 10.7.1 The compiled binary boots offline with zero sibling services.
  - 10.7.2 `Hosted` mode enforces strict multi-tenant isolation.
  - 10.7.3 `/api/v1/manifest` declares `supportsEmbed: true`, and `/admin?embedded=true` renders without outer navigation chrome.
  - 10.7.4 YARP routing and `Starlight.Core.Orchestrator` function cleanly.
  - 10.7.5 The service outputs zero PII.

10.8 **Supply chain.** `dotnet list package --vulnerable --include-transitive` and `npm audit --omit=dev` report zero high or critical findings, and a CycloneDX SBOM (Apache-2.0 tooling) is generated and attached to every release.

10.9 **Accessibility and performance** (`[accessibility]` and `[performance]` diagnose failures). Lighthouse (Apache-2.0) runs against the compiled binary on the Desktop and Mobile profiles, with thresholds kept in `budgets.json`. The initial values are accessibility 95 or higher, mobile performance 85 or higher, PWA installability passing, and cold start to a healthy `/api/v1/health` within 3 seconds. These are proposed defaults to tune after the first products ship.

10.10 **Backup, restore, and upgrade.** An automated test creates data, takes a `VACUUM INTO` backup, restores it into a fresh binary, and verifies row counts and `PRAGMA integrity_check`. A second test opens a database created by the previous release and runs all migrations forward.


10.11 **Resilient UX and regression.** Every UI ships real 404, 500, offline, empty, and loading states from the UI kit. A regression suite (every fixed bug gets a permanent test, run on every release candidate) passes, and the Playwright suite also runs on a throttled slow-network profile and on the Desktop and Mobile device profiles.

10.12 **User data rights and account flows.** Sign-up with email verification, a web password-reset flow, data export, and account deletion with full data erasure (including backups on their normal expiry) pass E2E in both hosting modes. `Hosted` mode only sets cookies that are strictly necessary, and the privacy policy says so. A cookie-consent banner is added only if a non-essential cookie is ever introduced.

10.13 **AI-pipeline safety (applies to the pipeline and to any product that calls a model).**
  - 10.13.1 **Evals:** a versioned eval set scores each agent profile on fixed tasks, and a profile change MUST NOT lower the score.
  - 10.13.2 **Prompt-injection tests:** a corpus of hostile card, issue, and document text is run through `[triage]`, `[product-scout]`, and the auto-release screen (6.5), and the tests assert that no instruction in the data is followed.
  - 10.13.3 **Model outage:** if the model API is unavailable or erroring, work pauses and resumes like a rate limit (7.5), the card state is preserved, and the CEO is notified after a configured delay.
  - 10.13.4 **Token and context limits:** stage inputs are sized to the model's context window, oversized inputs are summarized or split by `[architect]`, and a context-overflow error is a recoverable event, never a silent truncation.

10.14 **Launch readiness (Gate 2 only, Phase 6).** SEO and AEO assets, owned by `[search-optimization]` (`sitemap.xml`, `robots.txt`, JSON-LD structured data, `llms.txt`, Open Graph images, favicon, optimized images), SPF, DKIM, and DMARC passing, privacy policy and terms published (drafted by `[compliance]`, approved by the CEO), alerting and uptime monitoring live with a named recipient, billing alerts and spend caps set, a key-rotation runbook in place, and a tested rollback and restore. Roadmap 6.10 to 6.18 produce the evidence.

---

