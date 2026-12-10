# Charter Review Tracker

This file records the review of the [Charter](charter/README.md). It is not part of the Charter.

Living checklist of every finding from the charter review. `[x]` means addressed in this document; `[ ]` means still open. Update this list whenever an item changes status.

## High-Impact Findings

- [x] **Scope vs. capacity.** Superseded: the earlier "no light lane" decision is replaced by adaptive routing (3.2.7). The CEO's manual off always wins; otherwise a routing matrix of signals with yes/no tests decides which agents run, with floors for review, tests, and public pushes. Dispatch is never a judgment call.
- [ ] **Measure real cost.** Calibrate the ledger on the first cards and re-assess Phase 1 sizing against actual token costs (7.6, 7.7).
- [x] **Quota engine redesign.** Replaced the unreadable-percentage model with a learned budget, ledger, forecasting, and admission control (7.2, 7.6–7.8).
- [x] **Bootstrap circularity.** Defined delivery phases 0 to 6 (9.4). Agents run hands-off from Phase 0 using a JSON bootstrap board until the real board exists (9.4).
- [ ] **Bootstrap runner and `board.json` schema.** Design and build both in Phase 0 (roadmap 0.4, 0.5). They are the one piece that needs an interactive session (9.4.2).
- [x] **Code review agent.** Added `[code-reviewer]` (roster row 17) as a checkpoint after every stage that commits code, SQL, tests, or contract files, and to the circuit breaker (3.1, 3.2.5, 6.3).
- [x] **Agent Git identity.** Decided: a `<agent-account>` machine account in the org, with signed commits, isolated Git environment, role trailers, and org-level branch rules (2.11.5, 6.4.3, 6.4.4, 9.7.10 d).
- [ ] **CEO: create the `<agent-account>` GitHub account** (own email and 2FA) and tell me its actual name (roadmap 0.12).
- [ ] **Verify org-level branch rules are available on the CEO's GitHub plan** (roadmap 0.14).
- [ ] **Author the `[code-reviewer]` agent profile** (`.claude/agents/code-reviewer.md`) when the `.claude/` directory is generated.
- [x] **Lifecycle phases.** Defined L0–L8 project lifecycle phases (1.3), and renamed the repo-entry "phases" to passes (1.2).
- [x] **Environments and hosting.** Decided: `dev` workshop and `home` on the CEO's workstation, and `qa` and `prod` on DigitalOcean from Phase 6, starting on one shared droplet and splitting when load or budget requires. TLS by `nginx` with `certbot`; domain `starlightgrid.com` at Namecheap delegated to DigitalOcean DNS; droplet backups to Spaces (9.7).
- [x] **Dev workshop runs on the CEO's workstation, in the CEO's own account,** with sandboxed agents and no paid hosting before Phase 6 (6.4.3, 9.7.1, 9.7.9).
- [x] **Home environment** is the CEO's own use of the `Stable` products on the same machine, with data that agents cannot reach (9.7.12).
- [x] **Idle-gated self-update** and the working-pipeline/edge-instance rule (9.7.11).
- [x] **Workshop baseline defined:** always on, no automatic sleep or restart, full-disk encryption (9.7.9 a). The CEO's own confirmation is kept private.
- [ ] **CEO: folder layout and Claude Code install** (roadmap 0.15) and the **`<agent-account>` account** (roadmap 0.12).
- [ ] **Verify the agent sandbox** works as designed (Claude Code's sandbox or the `sandbox-exec` fallback): writes confined, personal reads denied, no `sudo` (roadmap 0.18).
- [ ] **CEO: an encrypted backup** of the workshop, by any method you trust (for example Time Machine on an external disk) (9.7.5 b).
- [x] **Genericized operator identity** (2.13.8, 2.13.9): placeholders in the text, reference table, identity scan. A configurable `brand` setting was considered and rejected: Starlight Grid is one owned brand. The human role is renamed from "Founder" to "CEO" throughout (Article 1).
- [x] **Open source and portfolio goal; nothing machine-specific.** Decided: all repos including governance are public (2.11.1), with a portability article (2.13): config-driven paths, reference deployment, macOS workshop with Linux deployment servers only, quickstart and adoption docs.
- [x] **Portability work in the roadmap.** Added deliverables 0.19, 1.51, 1.52, 3.44, 3.45, and 6.9, and genericized 0.15, 0.16, 0.18 and the CEO checklist (config-driven locations). Originally: add deliverables: `starlight.config.json` schema and loader (Phase 0), a service-manager abstraction for `launchd` and `systemd` (Phase 1), `QUICKSTART.md`, `ADOPTING.md`, and the clean-machine CI test (Phase 2/3), and the provider adapter in `infrastructure` (Phase 6). Replace hard-coded `~/Development` and `~/Starlight` in the roadmap and checklist with configuration values.
- [ ] **Review the public history** of `governance` before the first push: no emails, tokens, personal paths, or account names beyond what the CEO chooses to publish (2.11.3).
- [x] **Secrets handling defined** (9.7.14): one gitignored secrets file, three secret classes, backup rules. Checklist items B4 and B5 added.
- [ ] **Confirm GitHub Actions** builds the `linux-x64` release target (recommended; 9.7.9 g).
- [x] **Stock and fork operators; updates follow repository state** (2.13.13): stock follows the published governance and updates; a fork owns its changes and its governance; modified repositories are never overwritten.
- [x] **Two audiences, and three workshop modes** (2.13.11, 2.13.12): `governance` is required for any workshop; product users need no setup; operators choose a separate agent account (recommended), their own account (agents commit as them, with less separation), or local only.
- [x] **`nexus` is its own repository, started by the wizard; every repository has `Initialize.command`** (2.16). Operators may use a personal account or an organization, with defaults for everything else (2.13.10).
- [x] **Per-operator state in `operator/`; Claude check is local only** (2.15.1, 9.7.9 i): no loose files in the workspace root; setup verifies Claude Code is installed locally and defers the token and any API call.
- [x] **macOS only, with Linux for deployment servers** (2.13.3). Windows, Linux workstations, `linux-arm64`, and `win-x64` are removed from the Charter, roadmap, bootstrapper, and wizard.
- [x] **Server administration agent.** Added `[system-administrator]` (roster row 18) with the `[system-administrator]` relay stage before `[release-operations]`, the `@system-administrator` routing rule, and scoped host access (3.1, 3.2.1, 6.2.1, 6.4.2, 9.7.6–9.7.7).
- [x] **Seven more roles.** Added `[ux-designer]` (relay stage after `[architect]`), `[accessibility]`, `[performance]`, `[search-optimization]`, `[compliance]`, `[customer-support]`, and `[localization]` (roster rows 20 to 26). The last six are event-driven (3.2.2), and the dormant ones are listed in 3.1.3 (b2).
- [x] **Subagents, not agent teams** (3.2.6): the pipeline uses subagents through the relay; agent teams are not used unattended, and the flag is set to `0` in the agents' environment; operators may use them interactively; revisit when the feature matures.
- [x] **Commit messages** (2.11.7): one Conventional Commits format for every commit, with `Card` and `Agent` trailers, no AI attribution, template in `claude-library/.gitmessage`, enforced by the 0.20 check.
- [x] **Data analyst agent.** Two checkpoints: plan after `[architect]`, audit after `[frontend-engineer]` (3.2.1). Added `[data-analyst]` (roster row 19, Balanced tier, reports to `[product-manager]`). It writes a telemetry plan per card into the event catalog (relay stage after `[architect]`, roadmap 1.53) and analyzes usage once `analytics` is live (Phase 4). It does not write application code. Opt-in and PII-free only.
- [ ] **Author the `[system-administrator]` agent profile** (Phase 0) and create the `infrastructure` repo with `server-tools.json`, `ports.json`, and the hardened service templates (workshop version in Phase 0, roadmap 0.16; droplet version in Phase 6).
- [x] **Edge proxy.** Decided: `nginx` on the VPS, with YARP kept for in-app aggregation and the `SelfHosted` hub (9.7.2).
- [ ] **DigitalOcean API tokens** for the wildcard (DNS-01) challenge on the droplet (Phase 6; 9.7.8). *Provider decided: DigitalOcean DNS, with Namecheap delegating nameservers.*
- [ ] **Add `nginx` and `certbot` to `server-tools.json`** when `infrastructure` is created (Phase 6).
- [ ] **Droplet region and size, and Spaces bucket names** (Phase 6, roadmap 6.0). *Provider decided: DigitalOcean, starting on one shared droplet.*
- [x] **Audit Pass vs. two-gate rule.** Decided: auto-answered from `SPEC.md` for pipeline-created repos, strict STOP for existing or external repos (1.2.1 d).
- [x] **Untrusted input.** Added least-privilege, data-not-prompts, human-review-by-default, and a high-confidence auto-release rule (6.5).
- [x] **Tenant-filter test.** Added fitness test 8.10.6, and referenced it in 10.4.
- [x] **`FluentAssertions` license.** Replaced with `AwesomeAssertions` and added a license re-check on upgrades (4.1, 4.2.5).

## Medium Findings

- [x] **Naming enforcement.** Reclassified as an agent guideline, review-enforced (2.3, 8.9, 10.2.4).
- [x] **Mutability enforcement.** Reclassified as an agent guideline. CI checks only `sealed` (8.10.3, 10.2.4).
- [ ] **Spike: Dapper with `required` init records** (Phase 0).
- [ ] **Spike: SQLite native library in single-file publish** (Phase 0).
- [ ] **Spike: token usage capture from Claude Code output** (Phase 0; the ledger depends on it).
- [x] **Studio's dependency on `kanban-board`.** Declared as an exception with a degraded mode (2.6.1).
- [x] **Public-repo exposure of `HUMAN_ACTION_REQUIRED.md`.** Names and instructions only, never values (2.11.4).
- [x] **Versioning scheme.** SemVer for all technical versions; the datetime format `YYYY.MM.DD.HHmm` is shown only in website footers (9.6).
- [x] **Core package breaking-change and pinning policy** (9.6.1 b–e).
- [x] **Model-tier mapping** drafted (3.1.1, 3.1.2).
- [x] **Allowed models.** Not checked at setup: an unavailable model fails on first use, and the operator overrides the tier with `modelTiers` (3.1.2).
- [x] **Hosted SQLite ceiling and exit path** drafted (9.2.1).
- [ ] **Validate the Hosted SQLite thresholds with a load test** (Phase 3, roadmap 3.32).

## Gaps in the Definition of Done

- [x] Dependency vulnerability scanning and SBOM (10.8).
- [x] Accessibility checks and performance budgets, using Lighthouse (10.9). *`axe-core` was avoided because it is MPL-2.0.* Tune the thresholds after the first products ship.
- [x] Backup, restore, and upgrade tests (10.10).
- [x] E2E runs in both `SelfHosted` and `Hosted` modes (10.5).

## Scope and Roadmap

- [x] **Example projects reclassified** as illustrations of Core capabilities, not planned products (scope note, 9.1.1, 9.4.1 d).
- [x] **Phased roadmap with small deliverables** in [roadmap/README.md](roadmap/README.md), phases 0 to 6 (9.4).
- [x] **Public website deferred.** Phase 6 starts only on CEO instruction after Core Complete (1.1.3).
- [x] **Phase 5 scope answered.** `sqlite`, `logger`, `status`, and `analytics` are real products, built in order of importance as enterprise-essential products in Phase 4 (9.4.6).
- [x] **First product is the agentic pipeline** (`kanban-board` and `agent-studio`), built in Phase 2 on a minimal Core slice from Phase 1 (9.4.1 e).
- [x] **"Public-facing" clarified:** hosted websites, domains, and public sign-up only. Public repos and releases are not gated (1.1.3, 9.4.6 d).
- [x] **Production and launch checklist gap analysis.** Added Definition of Done items 10.11 to 10.14 and the scaling-limits record 9.7.13; roadmap rows 2.20, 2.21, 3.46 to 3.49, and 6.10 to 6.18.
- [x] **Repositories are unprefixed** (2.11.6): `governance`, `bootstrapper`, `setup-wizard`, `infrastructure`, `kanban-board`, `agent-studio`, and so on, all in one organization, cloned side by side.
- [x] **Workspace layout is a contract** (2.15): `StarlightGrid/<repository>` siblings, assumptions about locations allowed, runtime or build ties between repositories not.
- [x] **Public-repo privacy audit.** Removed personal machine details, plan and price, posture claims, and revenue wording from the docs; added `PUBLICATION_POLICY.md` and Charter 2.14 recording what must never be pushed, with a private-first, scan, then publish procedure.
- [ ] **Bootstrapper and Starlight Grid Nexus.** Decided: a double-click bootstrapper starts a localhost-only guided wizard that saves results to a file and produces the Nexus dashboard, where each service is a node (roadmap 0.21 to 0.23). The launcher lives in its own public repo `bootstrapper`, which clones the wizard from `setup-wizard`; both are separate from `governance`. Open: define how Nexus relates to the Studio control room (2.17) and `hub` (9.1.2), and exempt the setup site from 1.1.3 (it is documentation and tooling, not a public product site).
- [ ] **CEO: confirm the Phase 4 product order** (`sqlite`, `logger`, `status`, `analytics`) and that `hub` is non-essential (Phase 5).
- [ ] **Per-product Gate 1 interviews** for each Phase 4 and Phase 5 product, refining the seed deliverables in the roadmap.
- [x] **Agent account created** (reference values in 2.13.8). Remaining CEO steps are in the checklist (2FA, org invite, keys, token, org rules).
- [ ] **CEO: Gate 1 interview for the platform** (roadmap 0.0): GitHub org name, license for our repos, package ID prefix, and local feed paths.
