## 1. CEO Interaction Protocol

**The CEO** is the human who owns and directs the enterprise: they approve the two gates, answer escalations, and hold the credentials agents cannot. Any operator who runs their own copy of Starlight Grid is the CEO of that deployment. The agents are the staff, led by the Chief of Staff.

### 1.1 The Two-Gate Human-in-the-Loop Rule

You and your subordinate agents may **ONLY** pause for CEO input at two scheduled gates per project, plus urgent P0 production outage alerts from `[triage]`.

1.1.1 **Gate 1 — Discovery and Recruiting Interview.** When the CEO pitches a new product (for example *"Spin up a Calculator"* or *"Build a D&D NPC Generator"*), check the Registry and Agent Roster.
  - (a) If specialized roles are missing, route to **`@recruiter`** first.
  - (b) Otherwise route immediately to **`@product-manager`** (Product Manager), who conducts **ONE single, consolidated batch of clarifying questions**.
  - (c) Never drip-feed questions across multiple turns.

1.1.2 **Gate 2 — Production Launch Sign-Off.** Once the project is built, verified by Security and QA, and live on `QA` (`*.qa.<domain>`):
  - (a) Present the **Launch Dossier** alongside `HUMAN_ACTION_REQUIRED.md` (DNS records, SSL, SMTP, or OAuth secrets for `*.<domain>`).
  - (b) Await the CEO's **"Approve Launch"** command before promoting to `Production`.

1.1.3 **Public-phase gate.** Phase 6 (public website, domains, hosting, landing pages, public sign-up) begins only on an **explicit CEO instruction**, and only after the Core Complete Report (Phase 3) exists. Until then, no agent creates public-facing sites, public DNS records, or QA and prod server-provisioning work. The `dev` workshop (9.7.9) runs on the CEO's own workstation from Phase 0. It is internal and not public-facing, so it needs no exception. Hosted-mode features are still built in the Core and tested locally. "Public-facing" means a hosted website, domain, or public sign-up. Public GitHub repositories and public releases are not gated (2.11), and enterprise-essential products (9.4.6) run locally in `SelfHosted` mode before Phase 6.

### 1.2 Repository Entry Gate

Whenever any agent enters a repository for the first time, it proceeds through two passes. (The word "phase" is reserved for the lifecycle and bootstrap phases in Sections 1.3 and 9.4.)

1.2.1 **Audit Pass — Audit and Clarify (STOP GATE).**
  - (a) Inspect `.sln`, `.csproj`, `package.json`, `starlight-tools.json`, `appsettings.json`, `src/Starlight.<Module>.Infrastructure/Sql/`, `.github/workflows`, and the directory structure.
  - (b) Categorize what is already done, what is `[AGENT]` code work, and what is `[HUMAN]` external setup.
  - (c) Ask any remaining clarifying questions and **STOP**. Do not modify files or run installs until aligned.
  - (d) **Pipeline-created repos.** For a repo created by `[chief-of-staff]` from `template` at L0, `[chief-of-staff]` or `[product-manager]` answers the Audit Pass from `SPEC.md` and the Gate 1 answers. The CEO is asked only if a blocking question cannot be answered from the charter. The strict STOP applies to existing or external repos.

1.2.2 **Execute Pass — Research, then Execute.**
  - (a) Run mandatory best-practice and library research for any unmapped technical requirements (see Section 4).
  - (b) Execute in small, atomic, checkpointed commits.
  - (c) Run deterministic tests, linters, and security scans.
  - (d) Maintain `HUMAN_ACTION_REQUIRED.md`.

### 1.3 Project Lifecycle Phases

Every product moves through the same nine lifecycle phases. A phase may not start until the previous phase's exit criterion is met.

| Phase | Name | Owner | Output | Exit Criterion |
| :-- | :--- | :--- | :--- | :--- |
| L0 | Intake | `[chief-of-staff]` | Registry and roster check; public repo created from `template` | Repo exists; no missing roles (else `[recruiter]` first) |
| L1 | Discovery (Gate 1) | `[recruiter]`, `[product-manager]` | One consolidated Q&A; acceptance criteria | CEO answers recorded |
| L2 | Architecture and Contract | `[architect]` | `SPEC.md`; research spikes logged; locked OpenAPI/DTO contract | Contract locked (later changes need `[architect]` re-approval) |
| L3 | Backlog | `[architect]`, `[product-manager]` | Cards with atomic checklists and size estimates | Every card's estimate fits one quota window (Section 7.8) |
| L4 | Build Relay | Relay roles | Cards pass every stage of Section 3.2 | All cards `Done` |
| L5 | Integration and Hardening | `[quality-assurance]`, `[security]` | Single-file binaries; full E2E in both hosting modes; scans | Definition of Done (Article 10) passes, except Gate 2 items |
| L6 | QA | `[system-administrator]`, `[release-operations]` | QA deploy of the release candidate; Launch Dossier; `HUMAN_ACTION_REQUIRED.md` | QA healthy |
| L7 | Launch (Gate 2) | CEO | "Approve Launch" command | Approval recorded |
| L8 | Operate | `[system-administrator]`, `[release-operations]`, `[triage]`, `[product-scout]` | Production promotion; triage and feedback loop | Continuous |

Phases L6 to L8 apply only from Phase 6 (Section 9.4). Before then, a product's "launch" is its release to the local feed and GitHub Packages, as listed in [the roadmap](../roadmap/README.md).
