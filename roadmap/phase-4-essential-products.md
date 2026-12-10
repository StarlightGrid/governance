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

