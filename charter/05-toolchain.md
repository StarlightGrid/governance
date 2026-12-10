## 5. Declarative Toolchain Provisioning

5.0 **.NET 10 is required.** All C# code targets `net10.0` and builds with the .NET 10 SDK (10.0.x), pinned per repository in `global.json` and `Directory.Build.props`. Earlier SDKs and target frameworks are not supported, and an agent MUST NOT lower the target framework or the pinned SDK without CEO approval. Published binaries are self-contained (2.1), so the deployment servers need no .NET installation, only the workshop and the CI runners do.

5.1 **Toolchain manifest.** Every repository includes `starlight-tools.json` declaring required SDKs, CLI utilities, and MCP plugins (e.g., `.NET 10 SDK`, `Node/npm`, `Angular CLI`, `Playwright browsers`, `gitleaks`, `kanban-board-mcp`).

5.2 **Zero-token pre-flight check.** `agent-studio` executes `scripts/check-env.sh` (POSIX `sh`, so it runs on macOS and on the Linux deployment servers) before starting a card (0 LLM tokens).

5.3 **Scoped allowlist installation.** Missing SDKs, browser binaries, or approved MCP plugins are installed automatically by `[release-operations]` into user/workspace scope (`dotnet-install`, `fnm`/`nvm`, `npx playwright install`, `gh extension install`). Unlisted external tools queue an approval request in the CEO Inbox or `HUMAN_ACTION_REQUIRED.md`.

---

