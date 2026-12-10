## Phase 6 — Public Readiness

**Purpose:** everything public-facing: the droplet, domains, landing pages, and launch. **This phase begins only on an explicit CEO instruction** and only after the Core Complete Report (Charter 1.1.3). It starts on **one shared droplet** hosting `qa` and `prod`, and splits into two droplets when load or budget requires (Charter 9.7.1).

| ID | Deliverable | Depends on | Done when |
| :-- | :--- | :--- | :--- |
| 6.0 | **CEO inputs:** the droplet's region and size, the Spaces buckets, Namecheap nameservers delegated to DigitalOcean DNS, and DigitalOcean API tokens | CEO instruction | Recorded in `HUMAN_ACTION_REQUIRED.md` as names only |
| 6.9 | **Hosting provider adapter:** DigitalOcean (droplet, Spaces, DNS) behind one thin adapter interface, with generic scripts for any Linux VPS (Charter 2.13.5) | 6.0 | Swapping the adapter for a stub changes no other script; docs list what another provider must implement |
| 6.10 | **SEO and AEO assets:** generated `sitemap.xml`, `robots.txt`, JSON-LD structured data, `llms.txt`, Open Graph images, favicon, and image optimization in the landing-page template | 6.6 | A validator run passes and the files are served correctly on `qa` |
| 6.11 | **Email deliverability and inbound mail:** recreate the inbound forwarding in DigitalOcean DNS before delegating nameservers (Namecheap forwarding stops working once nameservers move, so the `agent@` and role addresses would go dark), then SPF, DKIM, and DMARC records (automated through the DNS adapter), bounce and complaint handling | 6.3, 6.9 | A mail-tester check passes and the `agent@` and sign-up mail reach a major inbox |
| 6.12 | **Legal pages:** privacy policy and terms from reviewed templates, a cookie notice only if a non-essential cookie exists (Charter 10.12). *Templates are not legal advice; the CEO decides whether to have them reviewed.* | 6.6 | Pages are linked in the footer and sign-up, and the CEO has approved the text |
| 6.13 | **Alerting and monitoring rules:** alert thresholds and a named recipient and channel, external uptime monitoring, and performance dashboards from Core `Observability` | 6.4 | A forced failure produces an alert within the target time |
| 6.14 | **Spend caps and billing alerts:** DigitalOcean and Spaces billing alerts and usage limits, with a monthly cost line in the CEO report | 6.0 | An alert fires at a test threshold; the report shows the cost |
| 6.15 | **Key rotation, leak response, and secret backup:** the two-place backup of irreplaceable secrets (Charter 9.7.14 c), a runbook and schedule for the agent token, SSH keys, DigitalOcean tokens, and the Claude token, plus a tested leaked-key procedure | 6.8 | A rotation drill completes with no downtime and the old key is rejected |
| 6.16 | **Device and slow-network launch pass:** Playwright device and throttled profiles on the live `qa` site, plus a CEO pass on a real phone | 6.4 | Results are attached to the Launch Dossier |
| 6.17 | **Caching and static delivery:** `nginx` cache headers and compression for static assets, with a documented CDN trigger (Charter 9.7.13) | 6.3 | Repeat loads are served from cache; headers verified |
| 6.18 | **Launch checklist run:** verify Charter 10.14 and the full Production and Launch Checklist, with evidence per item | 6.10 to 6.17 | Every item passes or has a recorded, CEO-approved exception |
| 6.1 | **Extend `infrastructure`:** Linux `systemd` unit templates, `nginx` and `certbot` templates, per-environment `ports.json`, and resource limits that keep `qa` from starving `prod` | 6.0, 6.9 | Dry-run output reviewed; scripts pass `gitleaks` |
| 6.2 | **Host hardening and tool installation** on the droplet | 6.1 | Firewall, key-only SSH, updates, and tools verified |
| 6.3 | **`nginx` and `certbot`** with generated config and validated reload | 6.2 | Valid wildcard certificates for `*.qa.<domain>` and `*.<domain>`; `nginx -t` gates every reload |
| 6.4 | **QA deploy** of release candidates (`-rc.N`) with health-watchdog rollback | 6.3, 6.8 | A forced bad deploy rolls back |
| 6.5 | **Backups:** nightly copy to Spaces and monthly restore test | 6.4 | A restore from Spaces passes |
| 6.6 | **Hosted-mode landing page and sign-up** (`[product-marketing]` copy) | 6.4 | E2E sign-up with real email delivery on `qa` |
| 6.7 | **Launch Dossier** and **Gate 2** | 6.5, 6.6, 6.18 | CEO replies "Approve Launch"; promotion to `prod` follows |
| 6.8 | **Studio deploy wrapper:** allowlisted deploy and host-change actions with the droplet's SSH key held by Studio, never by agents (Charter 9.7.10) | 6.2, 2.18 | An agent cannot read the key; each call is audit-logged; the `prod` path is refused without an "Approve Launch" record |
