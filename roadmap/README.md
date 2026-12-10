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

## Table of Contents

- [Phase 0 — Bootstrap Tooling](phase-0-bootstrap.md)
- [Phase 1 — Core Foundation Slice and Template](phase-1-core-foundation.md)
- [Phase 2 — The Agentic Pipeline (First Product)](phase-2-pipeline.md)
- [Phase 3 — Core Completion and Release](phase-3-core-completion.md)
- [Phase 4 — Enterprise-Essential Products](phase-4-essential-products.md)
- [Phase 5 — Non-Essential Products](phase-5-non-essential-products.md)
- [Phase 6 — Public Readiness](phase-6-public-readiness.md)
- [Roadmap: agent teams](../ROADMAP_AGENT_TEAMS.md)
- [Roadmap: agent isolation](../ROADMAP_AGENT_ISOLATION.md)
