# Roadmap: agent teams

> Companion to the [roadmap](roadmap/README.md). These deliverables follow Charter 3.2.6 (subagents, not agent teams). They use the same format and rules as the main roadmap: one card each, with a "Done when" that `[test-engineer]` writes as a failing test first. Numbers use the prefix `T` so they do not collide with the main roadmap.

| # | Deliverable | Depends on | Done when |
| :--- | :--- | :--- | :--- |
| T.1 | **Turn agent teams off in the agents' environment.** Add `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=0` to the per-process environment that gives agents their identity (main roadmap 0.13), and make the setting win over a user-level value by also writing it to the project settings the agents load | 0.13 | A test run with the flag set to `1` in the operator's own environment still starts named subagents as ordinary subagents, and the test records that no team was created |
| T.2 | **Guard the pipeline against teams.** The orchestration service refuses to start a stage if the flag is on in the environment it would pass to the agent, and records the refusal in the ledger | T.1, 3.x orchestration | A stage started with the flag on fails before any agent call and names the flag in its message |
| T.3 | **Revisit agent teams.** Re-read the Claude Code agent teams documentation. If the feature is no longer experimental and supports a permission mode and git isolation per teammate, write an amendment proposal for Charter 3.2.6 with a cost comparison against the relay; otherwise record the date and the reason it stays out | Phase 3 complete | A dated note on the board, and either a proposed amendment or a recorded "not yet" |

## Notes

- Interactive use by an operator (3.2.6 c) needs no deliverable. The setting in T.1 applies to the agents' process, not to the operator's own terminal.
- The documentation says teammates run under the lead's permission mode and that their permission prompts go to the lead, which is why an unattended pipeline cannot use them today.
