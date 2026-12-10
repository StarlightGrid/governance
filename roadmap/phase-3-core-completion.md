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

