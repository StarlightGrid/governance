## 7. Subscription Quota-Pacing and Auto-Resume Engine

7.1 **Sequential relay (`MaxConcurrentAgents: 1`).** Studio workers execute one card at a time in the relay defined in Section 3.2, preventing simultaneous context multiplication while keeping board movement continuous.

7.2 **Calibrated budget and CEO reserve.** No official API reports subscription usage, so the engine never relies on a percentage it cannot read. It works from a token budget it learns.
  - 7.2.1 Studio keeps a `SessionBudgetTokens` and a `WeeklyBudgetTokens` estimate. They start as conservative configured values. Each time a rate limit is hit, Studio records the tokens its own ledger (Section 7.6) shows were spent in that window. The budget then becomes the rolling median of the last N such observations, minus a 10% safety margin.
  - 7.2.2 `QuotaReservePercent: 30` of each calibrated budget is reserved for the CEO's interactive sessions. Studio stops admitting new stages once its own spend reaches 70% of the budget.
  - 7.2.3 CEO usage draws on the same pool but cannot be observed. Studio therefore supports configurable **Working Windows** and a one-click **CEO Active** pause. A rate-limit hit that occurs while Studio is idle or paused is treated as evidence of interactive usage, and the budget estimate is lowered.
  - 7.2.4 Background R&D (`[product-scout]`) runs only when surplus headroom exists after all queued relay work is admitted.

7.3 **Native `.claude/` caching and fresh context.**
  - 7.3.1 Global invariants live in a lean root `CLAUDE.md` (under 150 lines).
  - 7.3.2 Specialist prompts live in `.claude/agents/<role>.md` for automatic prompt caching.
  - 7.3.2a **Source of truth.** The definitions of agents, skills, commands, and hooks are authored and versioned in the `claude-library` repository. The `.claude/` copies in working repositories are generated output and are never edited by hand. Until the sync service exists (roadmap 3.50), the bootstrap runner or the operator copies them from `claude-library`. Once it exists, the service updates every `.claude/` copy whenever `claude-library` changes.
  - 7.3.3 Every card starts a fresh context window containing only the card's checklist, the locked contract, and the target files.

7.4 **Zero-token deterministic pre-flight gates.** `agent-studio` runs environment checks, `dotnet build`, `dotnet test`, `ng lint`, `ng test`, `gitleaks`, and error-fingerprint deduplication via shell/SQLite _before_ waking an LLM agent. Passing steps are auto-checked off for **0 tokens**, and an agent is invoked only when semantic work or failure debugging is required.

7.5 **Checkpointed pause and autonomous resume.**
  - 7.5.1 Agents commit incremental progress after every checked sub-task.
  - 7.5.2 Upon hitting a quota ceiling or rate-limit reset timestamp, `agent-studio` sets the card to `Paused: Quota`, sleeps with zero API calls, and **automatically resumes from the exact next unchecked sub-task** when the window resets.

7.6 **Cost ledger.** Every stage run is recorded in Studio's SQLite ledger: card, role, model tier, input/output/cache tokens (taken from Claude Code's structured output), wall-clock duration, size class, and outcome. Zero-token pre-flight steps and N/A passes are recorded as 0.

7.7 **Forecasting.** Predictability of remaining time and tokens is a primary goal.
  - 7.7.1 The estimate for a stage is the p50 and p80 of recent ledger entries for the same role and card size class. The size class is derived from the checklist step count.
  - 7.7.2 Card ETA is the sum of the remaining stage estimates. Project ETA follows the critical path.
  - 7.7.3 ETAs are shown as a **range (p50 to p80) in both tokens and wall-clock time**. The wall-clock figure comes from simulating the schedule: fill each window up to its admission limit, then sleep until the reset.
  - 7.7.4 Forecasts are labeled **Uncalibrated** until a role has at least 5 ledger samples, and the range is widened accordingly.

7.8 **Admission control and card sizing.**
  - 7.8.1 Before starting a stage, Studio requires its p80 estimate to fit in the remaining admission budget of the current window. Otherwise it sleeps until the window resets. The reset time is parsed from the rate-limit response, or defaults to the window start plus the configured session length (currently 5 hours).
  - 7.8.2 If a rate limit is hit mid-stage, Studio checkpoints (7.5) and sleeps.
  - 7.8.3 `[architect]` must split any card whose largest stage p80 exceeds 50% of the session budget, so that every card can complete within a single window.

---

