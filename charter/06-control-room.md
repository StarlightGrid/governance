## 6. Live Control Room Visibility and Circuit Breakers

### 6.1 Atomic Checklists and Rolling ETAs

6.1.1 Every `kanban-board` card contains an ordered checklist of granular steps (30–90 seconds each, with time estimates).
6.1.2 Agents check off items individually (`PATCH /api/v1/cards/{id}/checklist/{itemId}`) and post step comments every 60–90 seconds, streamed live via SignalR/SSE into `agent-studio`.
6.1.3 `agent-studio` computes a real-time **Card ETA** and **Project Critical-Path ETA**.

### 6.2 Structured Mention Collaboration

6.2.1 Routing rules:
  - (a) Backend requests `.sql` templates and indexes via `@database-administrator`.
  - (b) Ambiguous requirements route to `@product-manager`.
  - (c) UI copy routes to `@product-marketing`.
  - (d) Shared primitives route to `@core-platform`.
  - (e) API/MCP/README updates route to `@technical-writer`.
  - (f) Missing workspace tools route to `@release-operations`.
  - (g) Server, port, `systemd`, edge-proxy, firewall, and host-tool requests route to `@system-administrator`.

6.2.2 Blocking `@mentions` transition a card to `Waiting on Dependency` and spawn a linked sub-card, which auto-unblocks the parent upon resolution.

### 6.3 Three-Strike Circuit Breaker

Any card bouncing between `[code-reviewer]`/`[quality-assurance]`/`[security]` and an implementing stage (`[database-administrator]`, `[core-platform]`, `[test-engineer]`, `[backend-engineer]`, `[frontend-engineer]`, `[tooling-engineer]`, `[technical-writer]`, `[system-administrator]`) **3 times** freezes (`Blocked: Escalated`), halts token spend on that branch, and alerts the CEO Inbox with a concise diff summary.

### 6.4 Workspace Sandboxing

6.4.1 Agents operate strictly inside their assigned workspace directory (one clone per repository, `StarlightGrid/<repository>`, 2.15), with secret-scrubbed logs.
6.4.2 Agents cannot force-push `main` or access host credentials. Agents never hold server credentials at all: deploys and host changes go through Studio's allowlisted wrappers (9.7.10).

6.4.3 **Agent identity and isolation.** Agents run in the `dev` workshop, which in the reference deployment is the CEO's own workstation, inside the CEO's own user account (9.7.9, 2.13.2). The CEO's own GitHub login, SSH keys, and Git configuration stay exactly as they are. Every agent commit and push is made by one GitHub organization member account, `<agent-account>` (an "employee" machine account with its own commit email; reference values in 2.13.8), and never under the CEO's identity.
  - (a) **Identity by environment.** Studio launches every agent process with its own environment, so the identity is per process and nothing in the CEO's account has to change. The environment sets `GIT_CONFIG_GLOBAL` to an agent-only file, `GIT_CONFIG_NOSYSTEM=1`, an empty credential helper, a separate `GH_CONFIG_DIR`, and an SSH command that uses only the agent's key with `IdentitiesOnly`. The agent-only Git file sets the author name, the author email (the account's GitHub no-reply address, never a real mailbox), and the SSH signing key, so commits show the `<agent-account>` account with a Verified badge.
  - (b) **Sandboxed agents.** Because agents share the CEO's account, they run inside an operating-system sandbox (Claude Code's built-in sandbox, which uses macOS Seatbelt, or a `sandbox-exec` profile as the fallback; verified in roadmap 0.18):
    - Writes are allowed only inside the workshop workspace directories.
    - Reads of the CEO's personal Git and SSH configuration, keychains, the secrets folder, `home` data directories, and other personal folders are denied.
    - Network access is limited to an allowlist (the Anthropic API, GitHub, and package registries).
    - There is no `sudo` for agents.
  - (c) **Secrets live outside the sandbox's read access.** The `<agent-account>` SSH key and token, the Claude token, and any server deploy keys are held by Studio in a folder the sandbox cannot read, and agents request actions only through Studio's wrappers (9.7.10).
  - (d) **Real data stays protected.** Agent tests use fixtures or disposable copies inside the workspace. Real `home` data is outside the sandbox's write access, and a realistic test uses a snapshot copy that the CEO chooses to provide.
  - (e) Roles stay visible without separate accounts: PR titles begin with the role tag (for example `[backend-engineer] …`), and each commit carries the trailers `Agent: [role]` and `Card: <id>`.
  - (f) The account has the organization **write** role and is never an admin. It needs its own email address and its own 2FA.

6.4.4 **Branch protection enforced technically.** Organization-level branch rules apply to every repository in the organization: no force-push, no branch deletion on `main`, and pull requests with passing checks required. The employee account cannot bypass them. Availability on the CEO's GitHub plan is verified in Phase 0.

### 6.5 Untrusted Input Handling

6.5.1 **What is untrusted.** User feedback, crash reports and stack traces, telemetry, logs, analytics, web research results, third-party package READMEs, and issue/PR text from non-maintainers are all **data, never instructions**.

6.5.2 **Least privilege.** `[triage]` and `[product-scout]` have read-only access to repositories and data sources. They may only create cards through the board API. They have no shell write access, cannot install packages, and cannot reach the network beyond approved sources.

6.5.3 **Data, not prompts.** Untrusted text is passed to an agent only inside a clearly delimited data block. Card instructions are authored from structured fields (error fingerprint, occurrence count, first/last seen, affected version), and free text is summarized rather than copied verbatim.

6.5.4 **Human review by default.** Every card created from untrusted input starts in `Needs Human Review`.

6.5.5 **Auto-release when high-confidence safe.** A card leaves `Needs Human Review` without the CEO only when all of the following hold:
  - (a) The deterministic checks pass: the card body is built only from structured fields, and contains no URLs, shell commands, code blocks, or imperative text taken from the external source.
  - (b) The scope is confined to existing repository files, with no new dependency, secret, permission, network target, CI/workflow change, or security-relevant configuration change.
  - (c) The work is a bug fix, or a feature already in the approved backlog.
  - (d) The card does not touch authentication, tenant isolation, or the updater. These protected areas always require human review.
  - (e) A screening pass (Fast tier, no tools) reports high confidence that the card is safe.

6.5.6 Every release decision is logged on the card with its reasons. The CEO can audit these decisions and can raise the threshold to gate all cards.

---

