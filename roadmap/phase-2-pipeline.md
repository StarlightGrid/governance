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

