# STARLIGHT GRID — DELIVERY ROADMAP

> Companion to `STARLIGHT_MASTER_SPEC.md` (the "Charter"). The Charter defines the rules and the phases (Section 9.4). This file breaks each phase into **small, agent-drivable deliverables**. It changes often; the Charter does not.
>
> **How agents use this file**
> - `[architect]` seeds board cards for a phase from the tables below, in dependency order.
> - Each deliverable is **one card, or an epic of at most 3 cards**, sized to fit one quota window (Charter 7.8.3). `[architect]` splits any that do not fit.
> - The "Done when" column is the acceptance criteria. `[test-engineer]` writes these as failing tests first (Charter 2.12), then implementers make them pass.
> - Every deliverable passes the full relay (Charter 3.2), including `[code-reviewer]` checkpoints (3.2.5). Stages with no work are N/A passes.
> - **Deliverable Done** means: relay complete; tests green; `[code-reviewer]` approved; README or docs updated; ledger recorded; all checklist items checked; committed.
> - Deliverables run one at a time (`MaxConcurrentAgents: 1`). "Depends on" lists prerequisites, and a deliverable may start when they are Done.

> **Strategy.** The first product is the **agentic pipeline** (`kanban-board` and `agent-studio`). The Core is therefore built in two parts. Phase 1 builds the **Foundation Slice** that the pipeline needs. Phase 2 builds the pipeline on that slice. From then on the pipeline builds the rest of the Core (Phase 3) and every later product, so the CEO's own tooling is dogfooded from the start.
>
> **Scope notes**
> - The example projects named in the Charter (calculator, D&D generators, and the like) are **not planned products**. Phase 3 builds small reference modules that exercise those capability classes.
> - "Public-facing" in the Charter means a **hosted website, domain, or public sign-up** (Phase 6). Public GitHub repositories and releases are not gated. Enterprise-essential products run locally in `SelfHosted` mode and ship as public releases before Phase 6.

---

## Table of Contents

- [Phase 0 — Bootstrap Tooling](#phase-0--bootstrap-tooling)
- [Phase 1 — Core Foundation Slice and Template](#phase-1--core-foundation-slice-and-template)
- [Phase 2 — The Agentic Pipeline (First Product)](#phase-2--the-agentic-pipeline-first-product)
- [Phase 3 — Core Completion and Release](#phase-3--core-completion-and-release)
- [Phase 4 — Enterprise-Essential Products](#phase-4--enterprise-essential-products)
- [Phase 5 — Non-Essential Products](#phase-5--non-essential-products)
- [Phase 6 — Public Readiness](#phase-6--public-readiness)

---

## Phase 0 — Bootstrap Tooling

**Purpose:** create the workshop and everything agents need to run hands-off. The workshop is any machine the operator chooses (0.15), with agents confined by a sandbox (0.18). All machine-specific values come from `starlight.config.json` (0.19; Charter 2.13), never from hard-coded paths. Deliverables 0.1–0.5 are the only work that needs an interactive session, because nothing exists yet to run them.

**Exit criterion:** the bootstrap runner takes a dummy card through every relay stage, including review checkpoints, N/A passes, and a simulated rate-limit pause, with no CEO involvement.

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 0.0 | **Gate 1 interview for the platform.** One consolidated Q&A with the CEO. It covers GitHub org name, the `<agent-account>` account name, license for our repos, package ID prefix, local feed paths, and any other open decisions. | none | Answers are recorded in `SPEC.md` and the Charter tracker |
| 0.1 | **`.claude/` directory:** lean `CLAUDE.md` plus one profile per roster role (27 profiles), authored and versioned in the `claude-library` repo (the source of truth, Charter 7.3.2a) and copied into each working repo's `.claude/` and the workspace's `.claude/` by `tools/sync_agents.py`. The copy step is temporary until 3.50 | 0.0 | Lint script confirms `CLAUDE.md` is under 150 lines, and every roster tag has a profile with required front matter |
| 0.2 | **Manifests:** `approved-packages.json` and `starlight-tools.json`, with JSON Schemas | 0.0 | Validators pass on the files and reject malformed copies |
| 0.3 | **`check-env.sh`** zero-token pre-flight (POSIX `sh`, for macOS and the Linux deployment servers) | 0.2 | Reports each missing tool by name and exits non-zero; passes on a complete machine |
| 0.4 | **`board.json` schema and validator,** with sample cards | 0.0 | A valid sample passes; invalid samples fail with a readable message |
| 0.5 | **`bootstrap-relay` v0:** picks the next unchecked step, runs the stage agent headlessly in a fresh context, commits a checkpoint as `<agent-account>`, writes a ledger entry | 0.1, 0.4, 0.13, 0.17, 0.18 | A 3-step dummy card completes with correct commits and ledger entries |
| 0.6 | Runner: **review checkpoints and N/A passes** (Charter 3.2.4, 3.2.5) | 0.5 | Dummy card with a failing review returns to the stage, and passes on retry |
| 0.7 | Runner: **rate-limit pause and resume** (Charter 7.5, 7.8) | 0.5 | A simulated rate limit with a fake reset time pauses at zero API calls and resumes from the exact next sub-task |
| 0.8 | **Spike S1:** Dapper with `required` init records and sealed records | 0.2 | Written result on the card; `approved-packages.json` updated if needed |
| 0.9 | **Spike S2:** `Microsoft.Data.Sqlite` native library in single-file self-contained publish on `osx-arm64` and `linux-x64` | 0.2 | Published binary opens a SQLite database on both targets, or the blocker and workaround are recorded |
| 0.10 | **Spike S3:** capture token usage from Claude Code headless output | 0.5 | Ledger entries contain real input, output, and cache token counts |
| 0.11 | **Claude token (CEO action), deferred until the pipeline first calls Claude unattended:** create a long-lived token (`claude setup-token`), store it in the secrets file, and confirm a headless run works. Setup only verifies that Claude Code is installed locally | none | A headless run with the token succeeds |
| 0.12 | **Agent account (CEO action):** create the `<agent-account>` GitHub account with its own email and 2FA; add it to the org with the write role; register an SSH authentication key and an SSH signing key; create a token for `gh` and packages | 0.0 | The account can push to a scratch repo, and its commits show Verified |
| 0.13 | **Agent Git environment:** the per-process environment that gives agents the commit identity recorded by the setup wizard (`git.authorName` and `git.authorEmail` in `operator/starlight.config.json`; in every mode, including local only) and, with an agent account, the `<agent-account>` identity without touching the CEO's own configuration (`GIT_CONFIG_GLOBAL`, `GIT_CONFIG_NOSYSTEM`, empty credential helper, separate `GH_CONFIG_DIR`, agent-only SSH key and signing key), plus role trailers (Charter 6.4.3) and the agent-teams guard in `ROADMAP_AGENT_TEAMS.md` (T.1), `commit.template` pointing at `claude-library/.gitmessage`, and Claude Code's commit and pull request attribution turned off (Charter 2.11.7) | 0.12 | A test run commits as `<agent-account>` with `Agent` and `Card` trailers, and the CEO's own `git config` and `gh` login are unchanged and unreachable |
| 0.15 | **Workshop setup (operator action):** choose the workshop root, the `home` folder, and the `secrets` folder (defaults `~/Development/StarlightGrid/`, `~/Development/StarlightGridSupport/home/`, `~/Development/StarlightGridSupport/secrets/`), record them in `starlight.config.json` (0.19), install Claude Code, and set up backups. | 0.19 | The folders exist and the operator can run `claude` in the workshop root |
| 0.16 | **`infrastructure` repo (minimal):** `server-tools.json`, `ports.json`, service templates (`launchd` for the workshop, `systemd` for deployment servers), idempotent scripts with dry-run, capturing the 0.15 setup as code and reading every path from `starlight.config.json` | 0.12, 0.15 | Re-running the scripts changes nothing; dry-run output reviewed; scripts pass `gitleaks` |
| 0.17 | **Workshop toolchain check and install** from `starlight-tools.json` and `server-tools.json`: .NET SDK, Node and Angular CLI, Playwright browsers, `gitleaks`, Lima, and the other tools (many are already installed). `check-env.sh` requires the .NET 10 SDK | 0.2, 0.3, 0.16 | `check-env.sh` passes |
| 0.18 | **Agent sandbox:** configure Claude Code's sandbox (macOS Seatbelt, with `sandbox-exec` as the fallback) to confine writes to the workshop root, deny reads of personal Git and SSH configuration, keychains, the `secrets` and `home` folders, and other personal folders, limit the network to an allowlist, and give agents no `sudo`; keep secrets where agents cannot read them (Charter 6.4.3). Per-agent least privilege, a delete guard, backups before deletes, and git worktrees are in `ROADMAP_AGENT_ISOLATION.md` | 0.16 | A test agent cannot read a personal file, a secret, or `home/` data, cannot write outside the workshop root, cannot `sudo`, and can still build and push as `<agent-account>` |
| 0.19 | **Configuration schema:** `starlight.config.json` (workshop root, `home` and `secrets` folders, org, agent account, domain, ports, hosting provider, backup target) with a JSON Schema, documented defaults, and a git-ignored per-operator file stored in `StarlightGrid/operator/`; no script, profile, or template may hard-code these values (Charter 2.13.1) | 0.2 | A scan fails on a hard-coded personal path, username, or host; the schema validates the CEO's file and a second sample file |
| 0.20 | **Identity and privacy scan:** a zero-token pre-commit and CI check that fails on non-allowlisted email addresses, absolute personal paths, private IPs and hostnames, values from a private denylist read from the secrets file (never committed), and secret patterns, in source, scripts, templates, docs, and agent profiles (Charter 2.13.9). Also run on a repository's full history before its first push. Includes a `commit-msg` check for the commit format and for AI attribution lines (Charter 2.11.7) | 0.19 | A planted email, path, IP, denylist value, and fake token each fail the scan; the allowed files pass; the denylist itself is not in any repository; a commit message with a bad header or a `Co-Authored-By` naming an AI model is rejected, and a correct one passes |
| 0.21 | **Double-click bootstrapper** (repo `bootstrapper`): `Initialize.command`, a macOS double-click launcher (the same entry name every repository uses, Charter 2.16). It prints each step in plain language (checking for `git` and Python, installing them if missing with the CEO's consent, creating folders), clones `setup-wizard` from the upstream location in `upstream.conf` (so a fork can point elsewhere, Charter 2.13.13 g), verifies it, and runs its `Initialize.command` | 0.19 | On a clean machine one double-click reaches the wizard, every step is shown in the terminal, and a failed step stops with a clear message |
| 0.22 | **Setup wizard (localhost only)** (repo `setup-wizard`): a small Python standard-library server on `127.0.0.1` with a random per-run token, `Origin` checks, and an allowlist of actions (`wizard/actions.py`) driven by a `steps.json` step definition file (create folders, generate keys, run the key and `claude` checks, write `starlight.config.json` and the secrets file). It never runs arbitrary commands, never logs secret values, and exits when the wizard finishes. On success it clones `governance`, `claude-library`, and `nexus` into the workspace and starts `nexus/Initialize.command` (0.23). It reports stock or fork (Charter 2.13.13) and records the edition, the upstream, and each fetched repository's baseline commit in `starlight.config.json`. Progress saves to `StarlightGrid/operator/progress.json` | 0.21 | The wizard completes Phase 0 section A to C of the CEO checklist; a request without the token or from another origin is refused; no secret appears in any log; `governance`, `claude-library`, and `nexus` are cloned beside it on success |
| 0.23 | **Starlight Grid Nexus v0** (repo `nexus`, cloned by the wizard when it completes, which then runs `nexus/Initialize.command`): a local dashboard showing each service and setup item as a node with status, reading a `nodes.json` registry plus `operator/nodes.local.json`. Starts with the workshop, agent account, secrets, repositories, and toolchain nodes; later services register themselves | 0.22 | Nexus opens when the wizard completes, shows every Phase 0 node with a live status, and adding a node to `nodes.json` adds it to the page |
| 0.24 | **`Initialize` convention check:** a zero-token check that every repository has an executable `Initialize.command` that supports `--check`, is idempotent, and prints its steps (Charter 2.16); the `template` repository ships one | 0.21 | A repository without it, or one that fails `--check` twice in a row with different results, fails the check |
| 0.25 | **Governance split and reference check:** the Charter becomes `charter/`, one file per section (sections 3 and 9 one file per subsection) plus an index, with every section number unchanged; the Review Tracker moves to its own file; the roadmap becomes `roadmap/`, one file per phase plus an index; the old file names stay as short pointers. A zero-token checker (`claude-library/tools/charter_check.py`) verifies that every "Charter" clause reference in every workspace repository, and every link in the two indexes, resolves. The Playbook tells agents to read the index, then only the sections they need (plan: `claude-library/specs/0.25-governance-split.md`) | 0.1 | Concatenating the new files reproduces the old ones byte for byte before the link edits; the checker exits 0 on the workspace and 1 on a broken reference or index link; no file except the two pointers and the plan names the old files |
| 0.14 | **Org branch rules:** no force-push or deletion on `main`, pull requests with passing checks required, employee account cannot bypass; verify plan support (Charter 6.4.4) | 0.12 | The agent account's force-push to `main` is rejected; a plan limitation, if any, is recorded with a fallback |

---

---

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

## Phase 2 — The Agentic Pipeline (First Product)

**Purpose:** build `kanban-board` and `agent-studio` as the CEO's first product, then hand the bootstrap stand-ins over to them (Charter 9.4.4). After the handovers, the pipeline drives all remaining work.

**Exit criterion:** Board Handover and Studio Handover are complete, and the first Phase 3 deliverable has been executed end to end by Studio (2.19).

### 2A Board

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 2.1 | **Card model and state machine,** including `Needs Human Review`, `Waiting on Dependency`, `Paused: Quota`, and `Blocked: Escalated` | Phase 1 | Valid and invalid transitions are tested |
| 2.2 | **Checklists and progress,** with timestamps for ETA | 2.1 | Items check individually; progress and timing update |
| 2.3 | **`@mentions`, linked sub-cards, and auto-unblock** | 2.1 | A blocking mention creates a sub-card, and resolving it unblocks the parent |
| 2.4 | **Review state and CEO Inbox** (Charter 6.5) | 2.1 | Untrusted-source cards start gated; auto-release follows the 6.5.5 rules |
| 2.5 | **Board API, OpenAPI, and MCP tools** (next card, check item, comment, mention, create card) | 2.2, 2.3, 2.4 | OpenAPI and MCP tools match; an agent can drive a card through MCP alone |
| 2.6 | **Kanban UI** (Desktop and Mobile) | 2.5 | E2E on both profiles |
| 2.7 | **Board Handover:** import `board.json` (cards and checklists) | 2.6 | No data loss; the bootstrap runner switches to the Board API |

### 2B Studio

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 2.8 | **Agent profile loader and workspace manager:** reads `.claude/agents`, clones, branches, commits checkpoints, scrubs logs, never force-pushes `main`, and commits as `<agent-account>` with signing and trailers (Charter 6.4) | 2.5 | Tests prove a force-push is refused, commits are Verified with the right trailers, and logs contain no secrets |
| 2.9 | **Claude executor adapter:** headless run with a fresh context per stage, usage capture, and exit handling | 2.8 | A stub run records real token counts; failures are classified |
| 2.10 | **Relay dispatcher:** stage order, adaptive routing with manual off and floors (Charter 3.2.7), N/A passes, review checkpoints, bounce handling (Charter 3.2) | 2.9 | A dummy card passes every stage it is routed to; an agent switched off is never run even where a floor applies; a docs-only card skips the stages it does not need; every card carries a routing snapshot (matrix version, signals with evidence, and a Run, Skip, or Off decision with reason for every agent); a failing review returns to the same stage |
| 2.11 | **Zero-token pre-flight gates:** environment check, build, test, lint, `gitleaks`, error-fingerprint dedup (Charter 7.4) | 2.10 | Passing steps check off at zero tokens |
| 2.12 | **Ledger and forecasting** (Charter 7.6, 7.7) | 2.10 | p50 to p80 ranges render; "Uncalibrated" shows until 5 samples |
| 2.13 | **Budget learning, admission control, and pause and resume** (Charter 7.2, 7.5, 7.8) | 2.12 | A forced rate limit pauses at zero API calls and resumes at the exact next sub-task |
| 2.14 | **Live progress** over SignalR or SSE | 2.10 | The UI updates within seconds of a checklist change |
| 2.15 | **Circuit breaker** (Charter 6.3) | 2.10 | The third bounce freezes the card and alerts the Inbox |
| 2.16 | **Degraded mode** when Board is unreachable (Charter 2.6.1) | 2.10 | Shows cached state and dispatches nothing |
| 2.17 | **Control-room UI:** cards, ETAs, quota, Working Windows, CEO Active pause, Inbox | 2.14 | E2E on Desktop and Mobile, served on `localhost` |
| 2.20 | **Agent evals:** a versioned eval set and runner that scores each agent profile on fixed tasks, with a stored baseline (Charter 10.13.1) | 2.10 | A deliberately weakened profile scores lower and fails the check |
| 2.21 | **Pipeline resilience tests:** a prompt-injection corpus against `[triage]`, `[product-scout]`, and the auto-release screen; model-outage pause and resume; context-overflow handling (Charter 10.13.2 to 10.13.4) | 2.13, 2.20 | Hostile text is never followed; a simulated outage and an oversized input both end in a resumed or split card, with no truncation |
| 2.22 | **Ideas import:** import the operator's `operator/ideas.md` into the Board's Idea Incubator column, including ideas about Starlight Grid itself, then retire the file | 2.7 | Every idea in the file is an Incubator card with its text intact, and the file is replaced by a one-line pointer to the board |
| 2.18 | **Studio Handover:** import the runner ledger and replace the bootstrap runner | 2.13, 2.15, 2.17 | Handover criteria in Charter 9.4.4 are met |
| 2.19 | **First dogfood run:** Studio executes the first Phase 3 deliverable end to end | 2.18 | The deliverable reaches Done with no CEO involvement beyond Charter 1.1 |

---

## Phase 3 — Core Completion and Release

**Purpose:** with the pipeline running, build the rest of the Core, prove it with reference modules, harden it, and release it. This is the **Core Complete** checkpoint. Reference modules stand in for the Charter's illustrative examples: tenant-owned CRUD, pure-function evaluation with saved items, two interchangeable leaves in one category, and an aggregator over them.

**Exit criterion:** the Core Complete Report is delivered to the CEO Inbox, with every Charter 9.3 responsibility covered by at least one passing test.

### 3A Remaining Hosting, CLI, and Auth

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3.1 | **Forwarded-header trust** for a configured edge proxy | 1.13 | Headers are honored only from the configured loopback proxy |
| 3.2 | **Rate limiting and quotas** (`Hosted` only) | 1.13 | Limits apply in `Hosted` and are off in `SelfHosted`; quota overruns return `429` |
| 3.3 | **Export/import** (JSON and ZIP) | 1.9, 1.13 | Export then import into an empty database round-trips all data |
| 3.4 | **`export` / `import` commands** | 3.3, 1.20 | Round-trip through the CLI |
| 3.5 | **Public sign-up with email verification** (`Hosted`) via an SMTP abstraction and a local fake sink | 1.28 | Sign-up and verification pass E2E locally with the fake sink |
| 3.6 | **OIDC client hooks** | 1.28 | Login against a local test identity provider |

### 3B Remaining Mesh and Observability

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3.7 | **Category discovery** (`ConsumesCategories`) | 1.34, 1.36 | An aggregator discovers fake leaf manifests by category |
| 3.8 | **YARP gateway:** subpath and subdomain routing | 3.7 | Requests route to the correct leaf, and a down leaf degrades gracefully |
| 3.9 | **Embedded-mode behavior** (`?embedded=true` contract) | 1.34 | The embed flag is exposed to the UI kit through the manifest |
| 3.10 | **Async sink interface and HTTP sink** (for logger, analytics, OTLP, Developer Hub) | 1.36, 1.41 | Delivery, retry, and queue fallback pass against a fake receiver |
| 3.11 | **`/api/v1/feedback` endpoint** | 1.40, 1.41 | Feedback is scrubbed, stored, and queued |

### 3S Workshop Test Targets

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3S.1 | **Linux test VM and CI job:** a Lima Ubuntu VM with `systemd` (not Docker) on the Mac, plus a GitHub Actions Ubuntu job, used for Linux-only tests | 0.17 | A `systemd` unit starts, stops, and restarts in both |
| 3S.2 | **Edge test instances** of merged builds on the workshop as `-edge.N` prereleases, with watchdog rollback, running beside the working pipeline under a separate user, ports, and data directory (Charter 9.7.9 e) | 3.15 | A forced bad deploy rolls back automatically, and the working pipeline is untouched |

### 3C Updater and Orchestrator

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3.12 | **Release check** (GitHub Releases, SemVer, `Stable` and `Prerelease` channels) | 1.36 | Against a fake releases API, it picks the right release per channel |
| 3.13 | **Download and SHA256 verification** | 3.12 | A tampered asset is rejected |
| 3.14 | **Pre-update snapshot and atomic binary swap** (POSIX), with an optional host idle hook that defers the apply (Charter 9.7.11) | 1.11, 3.13 | Swap succeeds, a crash mid-swap leaves a runnable binary, and a busy idle hook defers the apply |
| 3.15 | **Health watchdog and rollback** (15 seconds) | 3.14, 1.34 | A bad release is rolled back automatically, including the snapshot |
| 3.16 | **Orchestrator: catalog fetch and loopback port allocator** (`5100–5999`) | 1.36 | No port collisions; the catalog parses and validates |
| 3.17 | **Orchestrator: download, verify, and write pre-linked configs** | 3.13, 3.16 | Child binaries install with correct configs |
| 3.18 | **Orchestrator: YARP route registration** | 3.8, 3.17 | A route appears and disappears with the child process |
| 3.19 | **Orchestrator: OS service control** (`launchd` on macOS, `systemd` on Linux) | 3.17, 3S.1 | Start, stop, and status work on both; unit tests use an abstraction, and the `systemd` test runs in the Lima VM and on CI |
| 3.20 | **Orchestrator: decommission** (Keep Data or Purge) | 3.19 | Keep retains the database; Purge removes it |

### 3D Remaining UI Kit

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3.21 | **User feedback drawer** | 1.43, 3.11 | Submits feedback and shows confirmation |
| 3.22 | **Module provisioning matrix UI** | 1.43, 3.18 | Check and uncheck a module against a fake orchestrator |
| 3.23 | **Auth views:** sign-up and email verification | 1.43, 3.41 | E2E in both hosting modes |
| 3.24 | **`?embedded=true` framing** (no outer navigation) | 1.43, 3.9 | Admin views render without chrome inside an iframe |

### 3E Reference Modules

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3.25 | **`ref-notes`:** tenant-owned entity with CRUD, templated SQL, validation, `Result` mapping, OpenAPI, and MCP tools | 1.47–1.50 | Tenant isolation test, OpenAPI/MCP parity, and E2E pass in both modes |
| 3.26 | **`ref-evaluator`:** pure-function domain, singleton evaluator, saved items, injected `TimeProvider` and `IGuidGenerator` | 3.25 | Deterministic tests with frozen time; lifetime validation passes |
| 3.27 | **`ref-generator-a`:** seeded deterministic generator in category `ref-generator` | 3.25 | Same seed gives the same output; E2E passes |
| 3.28 | **`ref-generator-b`:** a second leaf in the same category | 3.27 | Both leaves boot independently with no siblings |
| 3.29 | **`ref-aggregator`:** `ConsumesCategories`, YARP routing, unified UI | 3.27, 3.28 | Rolls up active leaves and degrades gracefully when one is stopped |
| 3.30 | **Offline and isolation suite** across all reference modules | 3.29 | Each module boots, passes `/health`, and serves core features alone |
| 3.31 | **Dual-mode E2E matrix** (`SelfHosted` and `Hosted`) for all modules, with the fake SMTP sink | 3.30 | The matrix passes on Desktop and Mobile |
| 3.32 | **`Hosted` SQLite load test** against the thresholds in Charter 9.2.1 | 3.31 | Results are recorded, and the thresholds are confirmed or adjusted |
| 3.33 | **Orchestrator end-to-end** from a local catalog | 3.29 | Install, start, stop, and decommission (Keep and Purge) all pass |
| 3.34 | **Updater end-to-end** with a fake release server | 3.29 | Upgrade succeeds; a forced bad release rolls back |
| 3.35 | **Observability end-to-end** with fake sinks | 3.29 | Scrubbing, queueing, and sink delivery pass; no PII leaves the module |
| 3.36 | **Embed test:** aggregator hosts a leaf's `?embedded=true` admin view | 3.29 | Renders with no outer chrome |

### 3F Hardening and Release

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 3.37 | **Capability coverage matrix:** generated report mapping each Charter 9.3 responsibility to passing tests | All earlier Phase 3 deliverables | No uncovered row; any gap becomes a card |
| 3.38 | **Security pass** by `[security]` over the whole Core: tenancy, RBAC, scrubber, SQL tokens, updater verification, secrets | 3.37 | Findings are fixed or accepted with a written reason |
| 3.39 | **Naming and guideline audit** by `[code-reviewer]` across the Core | 3.37 | Findings are fixed |
| 3.40 | **Documentation:** README per package, a module-author guide, and API docs | 3.37 | `[technical-writer]` confirms docs match live behavior |
| 3.41 | **Definition of Done run** on the template and reference modules, excluding public-facing items: supply chain and SBOM, Lighthouse budgets, backup, restore, and upgrade | 3.38, 3.46 to 3.49 | Charter 10.1–10.10 pass, minus QA, prod, and Gate 2 items |
| 3.42 | **Release Core v1.0.0** (SemVer) to the local feed and GitHub Packages, plus the UI kit | 3.41, 3.45 | Packages restore from both sources into a clean project |
| 3.44 | **Adoption docs:** `QUICKSTART.md` and `ADOPTING.md` in `governance`, plus ADRs for the major decisions (including the scaling-limits record, Charter 9.7.13), a changelog, and the license file (Charter 2.13.4, 2.13.6) | 3.40 | `[technical-writer]` confirms a reader can run the pipeline on their own machine from the docs alone |
| 3.45 | **Clean-machine CI test:** a job that follows `QUICKSTART.md` on a fresh macOS runner, plus a Linux smoke job for the deployment target | 3.44, 3S.2 | The job passes from a clean runner and fails when a quickstart step is broken |
| 3.46 | **UI kit states:** standard 404, 500, offline, empty, and loading components, wired into the template (Charter 10.11) | 1.43 | E2E shows each state in both hosting modes |
| 3.47 | **Regression and slow-network suites:** a regression stage that reruns every fixed-bug test, and a throttled-network Playwright profile (Charter 10.11) | 3.38 | Both run in CI; a reintroduced bug fails the regression stage |
| 3.48 | **Account deletion and erasure** in Core `Auth` and `Data`, including tenant data and session revocation (Charter 10.12) | 3.3, 1.27 | Deleting an account removes all its rows and exports; verified by test in `Hosted` mode |
| 3.49 | **Web password reset** with expiring single-use tokens over the SMTP abstraction (Charter 10.12) | 3.5 | E2E reset works with the fake sink; a reused or expired token fails |
| 3.50 | **Agent definition sync service:** watches `claude-library` and updates the generated `.claude/` copies (agents, skills, commands, hooks) in each working repository when definitions change. Never edits `claude-library`. Replaces the temporary manual copy from 0.1 (Charter 7.3.2a) | 2.1 | A change in `claude-library` updates every `.claude/` copy; a hand-edited copy is detected and overwritten |
| 3.51 | **Workshop update tooling** (shown in Nexus): reports each workshop repository as clean, modified, or diverged against its upstream, and updates clean ones to the latest verified release (`Stable` by default). A modified or diverged repository is never overwritten: it shows both sides of the change, trial-merges in a throwaway copy, runs the tests, and waits for approval. Claude-assisted risk summaries are advice only and are deferred (Charter 2.13.13) | 0.23, 3.50 | A clean fixture updates automatically; a modified fixture is left untouched and reported; a fixture with a conflict reports it without changing anything |
| 3.43 | **Core Complete Report** to the CEO Inbox | 3.42 | Report includes the coverage matrix, ledger costs, forecast accuracy, and known risks |

---

## Phase 4 — Enterprise-Essential Products

**Purpose:** the products the virtual enterprise itself uses. Each runs locally in `SelfHosted` mode and ships as a public release, with no hosted website (Charter 1.1.3). They are built **in order of importance**, which is the order of the enterprise's need:

| Order | Product | Why the enterprise needs it | Feeds |
| :-- | :--- | :--- | :--- |
| 1 | `sqlite` | `[database-administrator]` verifies every query with `EXPLAIN QUERY PLAN` | `[database-administrator]` |
| 2 | `logger` | Central log and crash capture | `[triage]` |
| 3 | `status` | Uptime and SSL monitoring, and P0 alerts | `[triage]`, `[release-operations]` |
| 4 | `analytics` | Usage and feature metrics | `[data-analyst]`, `[product-scout]` |

Each product starts with its own Gate 1 interview, which refines the seed deliverables below into a full list. `[triage]` becomes active when `logger` is live, and `[product-scout]` when `analytics` is live (Charter 3.1.3).

**Exit criterion for each product:** it passes Charter Article 10 (excluding Phase 6 items), and Studio uses it in place of the stand-in it replaces.

### 4A `sqlite` (seed deliverables)

| ID | Deliverable | Done when |
| :-- | :--- | :--- |
| 4A.1 | Connection registry for SQLite files (read-only by default) | Opens and lists databases; write access requires an explicit flag |
| 4A.2 | Schema browser: tables, indexes, foreign keys | Matches `sqlite_master` for a fixture database |
| 4A.3 | Safe query runner: read-only mode, timeout, row limit | Write statements are rejected in safe mode |
| 4A.4 | `EXPLAIN QUERY PLAN` view with index hints | A known unindexed query is flagged |
| 4A.5 | Saved queries (tenant-owned) | Isolation test passes |
| 4A.6 | MCP tools for `[database-administrator]` (schema, explain, read-only query) | `[database-administrator]` completes a card using only the MCP tools |
| 4A.7 | UI (Desktop and Mobile) | E2E on both profiles |

### 4B `logger` (seed deliverables)

| ID | Deliverable | Done when |
| :-- | :--- | :--- |
| 4B.1 | Batch ingest endpoint with API keys | Accepts the Core sink's payload; rejects bad keys |
| 4B.2 | Storage, retention, and search | Filters by level, service, time, and text |
| 4B.3 | Crash grouping by fingerprint, with occurrence counts | Duplicates group into one issue |
| 4B.4 | Alert rules and P0 webhook to the CEO Inbox | A planted crash raises one alert, deduplicated |
| 4B.5 | MCP tools for `[triage]` | `[triage]` lists, groups, and files a card from structured fields only (Charter 6.5) |
| 4B.6 | UI (Desktop and Mobile) | E2E on both profiles |

### 4C `status` (seed deliverables)

| ID | Deliverable | Done when |
| :-- | :--- | :--- |
| 4C.1 | Monitor model: HTTP, TCP, SSL expiry, DNS | Each type passes against local fixtures |
| 4C.2 | Scheduler and check history | Intervals hold; history survives restarts |
| 4C.3 | Uptime calculation and incident detection with dedup | A fixture outage opens and closes one incident |
| 4C.4 | Alerts to the CEO Inbox | P0 routing works with no external service |
| 4C.5 | MCP tools for `[triage]` and `[release-operations]` | Tools list monitors and incidents |
| 4C.6 | Private dashboard UI (the public status page belongs to Phase 6) | E2E on both profiles |

### 4D `analytics` (seed deliverables)

| ID | Deliverable | Done when |
| :-- | :--- | :--- |
| 4D.1 | Privacy-first event ingest (no PII) | The scrubber corpus passes; PII is rejected |
| 4D.2 | Daily rollups and retention | Rollups match raw events for a fixture |
| 4D.3 | Feature-usage and funnel views | Fixture funnels compute correctly |
| 4D.4 | Opt-in heartbeat receiver (Developer Hub tier) | Opt-out sends nothing |
| 4D.5 | MCP tools for `[product-scout]` and `[data-analyst]` | `[product-scout]` drafts an Incubator card from rollups only; `[data-analyst]` produces a findings report from rollups only |
| 4D.6 | UI (Desktop and Mobile) | E2E on both profiles |

---

## Phase 5 — Non-Essential Products

**Purpose:** everything the enterprise does not strictly need, scoped by the CEO, one Gate 1 interview per product. The only candidate currently in the Charter is `hub` (local control plane, catalog, check-the-box orchestration, local OIDC provider, federated admin). It depends on the Orchestrator and Mesh from Phase 3. It is listed here because the enterprise does not need it, and can be moved to Phase 4 on request.

Each product must pass Charter Article 10 (excluding Phase 6 items).

---

## Phase 6 — Public Readiness

**Purpose:** everything public-facing: the droplet, domains, landing pages, and launch. **This phase begins only on an explicit CEO instruction** and only after the Core Complete Report (Charter 1.1.3). It starts on **one shared droplet** hosting `qa` and `prod`, and splits into two droplets when load or budget requires (Charter 9.7.1).

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 6.0 | **CEO inputs:** the droplet's region and size, the Spaces buckets, Namecheap nameservers delegated to DigitalOcean DNS, and DigitalOcean API tokens | CEO instruction | Recorded in `HUMAN_ACTION_REQUIRED.md` as names only |
| 6.9 | **Hosting provider adapter:** DigitalOcean (droplet, Spaces, DNS) behind one thin adapter interface, with generic scripts for any Linux VPS (Charter 2.13.5) | 6.0 | Swapping the adapter for a stub changes no other script; docs list what another provider must implement |
| 6.10 | **SEO and AEO assets:** generated `sitemap.xml`, `robots.txt`, JSON-LD structured data, `llms.txt`, Open Graph images, favicon, and image optimization in the landing-page template | 6.6 | A validator run passes and the files are served correctly on `qa` |
| 6.11 | **Email deliverability and inbound mail:** recreate the inbound forwarding in DigitalOcean DNS before delegating nameservers (Namecheap forwarding stops working once nameservers move, so the `agent@` and role addresses would go dark), then SPF, DKIM, and DMARC records (automated through the DNS adapter), bounce and complaint handling | 6.3, 6.9 | A mail-tester check passes and the `agent@` and sign-up mail reach a major inbox |
| 6.12 | **Legal pages:** privacy policy and terms from reviewed templates, a cookie notice only if a non-essential cookie exists (Charter 10.12). *Templates are not legal advice; the CEO decides whether to have them reviewed.* | 6.6 | Pages are linked in the footer and sign-up, and the CEO has approved the text |
| 6.13 | **Alerting and monitoring rules:** alert thresholds and a named recipient and channel, external uptime monitoring, and performance dashboards from Core `Observability` | 6.4 | A forced failure produces an alert within the target time |
| 6.14 | **Spend caps and billing alerts:** DigitalOcean and Spaces billing alerts and usage limits, with a monthly cost line in the CEO report | 6.0 | An alert fires at a test threshold; the report shows the cost |
| 6.15 | **Key rotation, leak response, and secret backup:** the two-place backup of irreplaceable secrets (Charter 9.7.14 c), a runbook and schedule for the agent token, SSH keys, DigitalOcean tokens, and the Claude token, plus a tested leaked-key procedure | 6.8 | A rotation drill completes with no downtime and the old key is rejected |
| 6.16 | **Device and slow-network launch pass:** Playwright device and throttled profiles on the live `qa` site, plus a CEO pass on a real phone | 6.4 | Results are attached to the Launch Dossier |
| 6.17 | **Caching and static delivery:** `nginx` cache headers and compression for static assets, with a documented CDN trigger (Charter 9.7.13) | 6.3 | Repeat loads are served from cache; headers verified |
| 6.18 | **Launch checklist run:** verify Charter 10.14 and the full Production and Launch Checklist, with evidence per item | 6.10 to 6.17 | Every item passes or has a recorded, CEO-approved exception |
| 6.1 | **Extend `infrastructure`:** Linux `systemd` unit templates, `nginx` and `certbot` templates, per-environment `ports.json`, and resource limits that keep `qa` from starving `prod` | 6.0, 6.9 | Dry-run output reviewed; scripts pass `gitleaks` |
| 6.2 | **Host hardening and tool installation** on the droplet | 6.1 | Firewall, key-only SSH, updates, and tools verified |
| 6.3 | **`nginx` and `certbot`** with generated config and validated reload | 6.2 | Valid wildcard certificates for `*.qa.<domain>` and `*.<domain>`; `nginx -t` gates every reload |
| 6.4 | **QA deploy** of release candidates (`-rc.N`) with health-watchdog rollback | 6.3, 6.8 | A forced bad deploy rolls back |
| 6.5 | **Backups:** nightly copy to Spaces and monthly restore test | 6.4 | A restore from Spaces passes |
| 6.6 | **Hosted-mode landing page and sign-up** (`[product-marketing]` copy) | 6.4 | E2E sign-up with real email delivery on `qa` |
| 6.7 | **Launch Dossier** and **Gate 2** | 6.5, 6.6, 6.18 | CEO replies "Approve Launch"; promotion to `prod` follows |
| 6.8 | **Studio deploy wrapper:** allowlisted deploy and host-change actions with the droplet's SSH key held by Studio, never by agents (Charter 9.7.10) | 6.2, 2.18 | An agent cannot read the key; each call is audit-logged; the `prod` path is refused without an "Approve Launch" record |
