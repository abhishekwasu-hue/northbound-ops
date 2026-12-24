# Architecture — Northbound Ops (M0)

Status: M0 design. Binding source: `docs/owner/MASTER_PROMPT.md` (§ numbers below refer to it).
Related: `DATA_MODEL.md`, `ROLES.md`, `AGENT_FRAMEWORK.md`, `RESOURCE_PLAN.md`, `contracts/ops-api.md`.

## 1. Components

```
 phone/desktop browser (Flutter web, mr/hi/en)
        |
   reverse proxy (TLS; optional IP allow-list)            existing shared proxy on the VPS, one site block
        |
   web (static Flutter build)    api (FastAPI)  <---- Chatwoot webhooks (signed)
                                   |   ^
                                   |   '---- worker (jobs, schedules, agent runner)
                                   v
                               Postgres 16 (console DB)
   worker --> ops adapters --> product ops APIs (read-only, per-product key)   [mock until each product ships]
   worker --> Anthropic API (Messages / Agent SDK)          worker --> Telegram Bot API (owner alerts)
   worker --> Chatwoot API over HTTPS (private notes / draft replies)

 separate server (own compose project):
   Chatwoot (Rails + Sidekiq) --> its own Postgres DB + its own Redis
   console <--> Chatwoot over HTTPS only (API calls out, signed webhooks in)
```

## 2. Compose services

| Service | Image / build | Profile | Notes |
|---|---|---|---|
| `db` | postgres:16-alpine | default | console DB only |
| `api` | `deploy/Dockerfile.api` | default | FastAPI + uvicorn, 1 process; health `/api/health` |
| `worker` | same image as api, `python -m backend.app.worker` | default | job loop, scheduler, agent runner; separate container (not a thread) so agent memory spikes cannot stall the API |
| `web` | `deploy/Dockerfile.web` | default | nginx serving Flutter web build; no secrets |
| `backup` | api image + cron script | default | `pg_dump` of the console DB, encrypted, offsite copy, retention setting |

Chatwoot is **not** in this compose project. It runs as its own compose project on a separate server (added in M3; R-004), with its pinned image, Sidekiq, Redis, Postgres and its own backup job.

Every service: `mem_limit`, `cpus`, json-file log rotation (10 MB x 3), healthcheck, `restart: unless-stopped`.
Shared-proxy mode copies kundli's `docker-compose.shared.yml` pattern: nothing published on the host, only the gate joins the proxy network.

## 3. Modules (§3) to backend packages

| # | Module | Package `backend/app/…` | Main tables | Milestone |
|---|---|---|---|---|
| — | auth, users, roles, sessions, 2FA | `auth/`, `security.py` | users, roles, role_permissions, sessions, totp | M1 |
| — | settings store | `settings/` | settings | M1 |
| 1 | Home / daily brief | `brief/` | agent_runs, brief_snapshots | M2 |
| 2 | Approval queue | `approvals/` | approval_items | M1 |
| 3 | Support | `support/` (Chatwoot client + webhook) | approval_items, agent_runs, kb_articles, notes, dpdp_requests | M3 |
| 4 | Onboarding queues | `onboarding/` | onboarding_cases | M4 |
| 5 | Content calendar | `content/` | content_items | M4 |
| 6 | Finance | `finance/` | finance_recon, invoices | M5 |
| 7 | Compliance calendar | `compliance/` | compliance_items, dpdp_requests | M1 |
| 8 | Tasks | `tasks/` | tasks, checklist_items, checklist_runs, notes | M1 |
| 9 | Agents | `agents/` (registry, runner, evals, caps) | agents, agent_versions, agent_runs, eval_cases, eval_runs, eval_results, cost_caps | M2 |
| 10 | Monitoring | `monitoring/` | alerts | M2 |
| 11 | KPIs | `kpi/` | kpi_weekly | M5 |
| 12 | Audit log | `audit/` | audit_log | M1 |
| 13 | Company P&L | `pnl/` | pnl_lines | M5 |
| 14 | Churn alerts | `churn/` | churn_segments | M5 |
| 15 | Feedback analysis | `feedback/` | feedback_items | M5 |
| 16 | Owner phone alerts | `alerts/` (Telegram, optional WA template) | alerts | M5 |
| 17 | Kill switches | `killswitch/` | kill_switch_events | M5 |
| — | product connections | `adapters/` | product_keys | M1 (mock) |
| — | jobs | `jobs/` | jobs | M1 |

## 4. Job queue — decision: Postgres (`FOR UPDATE SKIP LOCKED`), not Redis+arq

| Criterion | Postgres queue | Redis + arq |
|---|---|---|
| Extra service for console | none | one more container + memory + backup question |
| Durability / audit | job rows are transactional with the approval/audit rows they create | separate store; job lost on Redis flush unless AOF |
| Load | tens of jobs/hour (9 agents, schedules) — trivial for Postgres | built for far higher throughput than needed |
| Reuse | kundli `worker.py` pattern (`_step`, `run_one`) copies directly | new code path |
| Console works without Chatwoot | yes (M1/M2 ship before Chatwoot) | would pull Redis in early |
| Chatwoot needs Redis anyway | its Redis stays private to Chatwoot (separate server); sharing it couples console jobs to Chatwoot's memory evictions | could share, but eviction/`maxmemory` policy conflicts |

Deviation from §2 ("Redis (job queue)") is logged in `OPEN_QUESTIONS.md` with this default; switching later is contained in `jobs/` (one interface: `enqueue(kind, payload, run_at)`, `claim_one()`, `finish()`).

`jobs` table: id, kind, payload jsonb, run_at, attempts, max_attempts, locked_by, locked_until, status (queued/running/done/failed/dead), last_error (masked), created_at. Back-off `2^attempts` min, cap 6 h. Scheduler = rows in `settings` (`schedule.<agent>`) evaluated each loop; next run inserted as a job (idempotency key `kind:scheduled_for`).

## 5. Adapters (product connections)

One `OpsAdapter` interface (`adapters/`), implemented by `HttpOpsAdapter` and `MockOpsAdapter`, instantiated per product. One method per `ops-api.md` endpoint: `health()`, `metrics_daily(from, to)`, `tickets(...)`, `orders(...)`, `refunds_pending()`, `onboarding_pending(role)`, `errors_summary(...)`, `payouts_due(before)`, `churn_candidates(rule, days)`, `user_lookup(phone|email)`, `user_summary(ref)`, `flags()`, `kill_flag(flag, action, reason)` (kill-switch service only), `listings_pending()`, `finance_totals(from, to)`, `rotate_key(...)` (optional endpoint).

| Product | Mode at M1 | `http` when | Auth |
|---|---|---|---|
| Kundli (+Vastu) | mock | product ships `ops-api` endpoints (`handoff/kundli.md`) | per-product keys: `ops:read`, `ops:read:pii-min`; separate `ops:killswitch` key |
| BagMitra | mock | `handoff/bagmitra.md` | same |
| ATP | mock | `handoff/atp.md` | same |
| Marketplace | mock | `handoff/marketplace.md` | same |

Setting `adapter.<product>.mode` = `mock|http`. Mock data = deterministic fixtures in `console/fixtures/ops/<product>/<endpoint>.json` (ops-api.md §7). `HttpOpsAdapter`: timeout 5 s, 2 retries, response validated against the contract schema; on failure the brief shows "data unavailable" for that product (never zero). Keys in `product_keys` (hash + encrypted value), rotated from the console; the console never connects to product databases.

## 6. Chatwoot connection (M3)

- Chatwoot CE self-hosted as its own compose project on a separate server (own Rails + Sidekiq + Postgres DB + Redis); the console reaches it only over HTTPS API and webhooks. Captain AI not used.
- Inbound: Chatwoot webhook (`message_created`, `conversation_status_changed`) → `POST /api/v1/support/webhook` → verify signature/secret → insert job `support.reply` → return 200 fast.
- Outbound: Support agent posts a private note with its draft, or (only for output types switched to auto) a public reply via Chatwoot API with an agent-bot token stored in `settings` (encrypted).
- Escalation: agent assigns conversation to the human team and creates an `approval_items` row (refund/credit/uncertain). Console Support module reads conversation + history via Chatwoot API; refund buttons create approval items, never call money APIs.
- Backups: the Chatwoot DB is dumped by a backup job on the Chatwoot server (encrypted, offsite).

## 7. Telegram alerts (§3.16)

`alerts/telegram.py`: bot token + owner chat id in settings (encrypted). Events: high-risk approval created, outage, money mismatch, cost-cap hit, kill-switch use. Message = short text + console URL of the item. No approve-by-link: the URL opens the console, which requires login + TOTP. Rate limit + dedupe key per event (setting). Channel setting `alerts.channel = telegram|whatsapp_template`.

## 8. Kill switches (§3.17)

```
owner clicks "off" (product feature or agent) → confirm + reason → re-auth TOTP if last check > 10 min
 → agent: agents.status = paused; runner refuses new runs; running run cancelled at next tool step
 → product feature: adapter.kill_flag(name, disable) via ops API (`ops:killswitch`)
 → kill_switch_events row + audit_log row → Telegram alert to owner
 → console shows state from product's flag read-back (not from our own assumption)
```
If the product call fails: event recorded as `failed`, alert says so, owner told to use the product's own admin.

## 9. Settings store

Typed keys in a registry (`settings/registry.py`: key, type, default, scope, risk, who may edit). Values versioned in `settings` (DATA_MODEL). High-risk keys (model names, caps, role matrix, approval thresholds, auto-switches) need owner + TOTP and are audit-logged with old/new. Secrets (API keys, bot tokens) stored encrypted (Fernet via `security.encrypt`), shown masked, never sent to the browser in clear, never put in prompts. Server env holds only bootstrap secrets (`SECRET_KEY`, `DATA_ENCRYPTION_KEY`, DB URL).

## 10. Reuse from the kundli app

Recommendation: **copy with attribution** (header comment `# Adapted from kundali_mba <path> @ <commit>`), not a shared package — separate repos, separate release cycles, no private package index. Re-sync manually when kundli fixes a security bug (listed in `docs/REUSE.md` table in M1).

| Kundli source | Use here | How |
|---|---|---|
| `backend/app/security.py` (encrypt/decrypt, keyed hash, signed tokens with version, RateLimiter) | auth, settings secrets | copy; drop download keys |
| `backend/app/staff/totp.py` (RFC 6238, replay guard via last step) | 2FA | copy as is |
| `backend/app/worker.py` loop pattern (`_step`, `run_forever`, outbox loop) | `jobs/` worker | copy pattern; run as own container |
| `docker-compose.yml` + `deploy/docker-compose.shared.yml` (limits, log rotation, shared proxy) | compose | copy and edit |
| `deploy/` (`Dockerfile.api`, `Dockerfile.web`, `backup.sh`, `restore.sh`, `setup_shared.sh`, `watch.sh`, `env.sh`, nginx) | deploy | copy and edit |
| `docs/DESIGN_SYSTEM.md` tokens, fonts (Mukta, Tiro Devanagari, Inter), spacing, a11y rules | Flutter UI | copy; **change** "no red" rule: ops console uses red for danger/money mismatch (colours by meaning), always with icon + text |
| Stack: FastAPI, SQLAlchemy 2, Alembic, pg8000, pydantic-settings, cryptography, anthropic | backend | same pins policy |

Not reused: engine, narrator, PDF/Chromium, LiveKit/coturn.
