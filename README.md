# governance

The rules and the plan for Starlight Grid: the Charter and the roadmap.

## What is here

| Path | Purpose |
| :--- | :--- |
| `charter/` | The Charter: rules, roles, standards, and the Definition of Done. Start at `charter/README.md`. |
| `roadmap/` | The phased delivery plan, in small numbered deliverables. Start at `roadmap/README.md`. |
| `REVIEW_TRACKER.md` | The review of the Charter: every finding and its status. |
| `ROADMAP_AGENT_TEAMS.md` | Deliverables that follow from the decision to use subagents, not agent teams (Charter 3.2.6). |
| `ROADMAP_AGENT_ISOLATION.md` | Deliverables to limit what each agent can touch: per-agent sandboxes, a delete guard, and git worktrees. To do, not scheduled. |
| `PUBLICATION_POLICY.md` | What must never be pushed to any repository, and where it lives instead. |

The old single-file names for the Charter and the roadmap are short pointers to these folders, kept so old links still work.

## Want to run Starlight Grid?

Do not start here. Clone **`bootstrapper`** and double-click its launcher. It sets up your folders, keys, and accounts through a guided wizard. This repository is the reference: the rules and the plan.

## Planned repositories

This repository is the first of several. They are created later, as roadmap deliverables:

| Repository | Role | Roadmap |
| :--- | :--- | :--- |
| `governance` | The Charter, roadmap, publication policy, and adoption docs: the vision and rules the agents refer to. **Required for a workshop.** | 0.x, 3.44 |
| `bootstrapper` | Double-click launcher; the starting point for new operators | 0.21 |
| `setup-wizard` | Guided setup wizard | 0.22 |
| `nexus` | The Starlight Grid Nexus dashboard; cloned and started by the wizard | 0.23 |
| `claude-library` | Source of truth for agent, skill, command, and hook definitions; `.claude/` copies are generated from it | 0.x, 3.50 |
| `infrastructure` | Idempotent host scripts, service templates, tool inventory | 0.16, 6.x |
| `core` | `Starlight.Core.*` packages and `@starlight-grid/ui-kit` | Phase 1, 3 |
| `kanban-board`, `agent-studio` | The agentic pipeline, the first product | Phase 2 |

Operator-specific values (org, agent account, domain, paths) live in your own `starlight.config.json`, which is git-ignored.
