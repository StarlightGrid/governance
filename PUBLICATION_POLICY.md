# Publication Policy: What Must Never Be Pushed

Every Starlight Grid repository is public, and **history on a public repository cannot be recalled**: forks, clones, caches, and search indexes keep what was once visible, even after a force-push or deletion. This policy lists what must never reach any repository, and where each kind of thing lives instead. It is enforced by the identity and privacy scan (Charter 2.13.9, roadmap 0.20) and by the first-push procedure below.

This file names categories only. It never contains the values themselves.

## 1. Never commit

| Category | Examples | Where it lives instead |
| :--- | :--- | :--- |
| **Credentials and keys** | API tokens, GitHub tokens, npm tokens, passwords, SSH or signing private keys, certificates, `.env` files | The secrets file and the password manager (Charter 9.7.14) |
| **Personal identifiers** | Real email addresses, names, phone numbers, account IDs, recovery codes | The secrets file (`AGENT_EMAIL`, `NPM_EMAIL`, and so on) and the password manager |
| **Personal paths and machine details** | `/Users/<name>`, home folders, hostnames, usernames, hardware, and which security features a specific machine has | `starlight.config.json` (git-ignored) or private notes |
| **Network details** | Private IP addresses, internal hostnames, open ports on real hosts, DNS tokens | The secrets file and `infrastructure` private config |
| **The real data** | Contents of the `home` folder, databases, backups, exports, logs from real use | Never leaves the operator's machine |
| **Per-operator configuration** | `starlight.config.json`, `progress.json`, `nodes.local.json` | Git-ignored in every repository |
| **Security-weakening specifics** | Anything that reveals how to reach the operator's own machines or accounts, such as an attack surface not meant to be published | Private notes |
| **Business-private information** | Pricing plans, cost figures, revenue, customer data, legal advice | A private location outside every repository |
| **Third-party confidential content** | Anything received under confidentiality, other people's personal data, licensed material you may not redistribute | Not stored here |
| **The scan's own denylist** | The list of private strings the scan blocks | The secrets file (`SCAN_DENYLIST`) |

Public by design, and fine to commit: the organization name, the domain name, the agent account's username, the npm scope, vendor names such as DigitalOcean, `127.0.0.1`, and local port ranges.

## 2. Before the first push of any repository

1. Create the repository **private**, empty.
2. Run the scan on the working tree **and on the full history**, using the operator's private denylist.
3. Run `gitleaks` over the full history.
4. Read the final `README` and every new file once, with the categories above in mind.
5. Only then change the repository to **public**. A private repository can be deleted cleanly; a public one cannot be recalled.

## 3. After publication

- Pre-commit and CI run the scan on every change (roadmap 0.20).
- If something sensitive reaches a public repository, treat it as exposed: rotate the credential at once (roadmap 6.15), then clean history if needed. Rotation comes first because cleaning cannot undo copies.
- Agents never create or edit this policy without the CEO's approval, because it defines what protects the CEO.
