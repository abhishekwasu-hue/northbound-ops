# Resource plan — Northbound Ops (M0)

Rule from §2: never risk the four live apps' performance. All numbers below marked *estimate* are to be **measured in M6**.

## 1. Existing server
Existing shared VPS: current figures live in the owner's private notes; measure with the procedure below.

## 2. Estimate (estimate — to be measured in M6)
| Component | RAM idle | RAM peak | CPU steady | Disk/month | Basis |
|---|---|---|---|---|---|
| api (FastAPI, 1 proc) | 120 MB | 250 MB | <5 % | — | kundli api without Chromium |
| worker (jobs + Messages runner) | 120 MB | 300 MB | <5 % | — | network-bound AI calls |
| Agent SDK run (Support, Dev-triage) | 0 | +300–600 MB per concurrent run | spikes | — | bundles a CLI runtime; concurrency 1 (setting) |
| web (nginx static) | 10 MB | 20 MB | ~0 | — | |
| console Postgres | 100 MB | 300 MB | <5 % | 0.2–1 GB | |
| *Separate Chatwoot server (rows below, not on the VPS)* | | | | | |
| Chatwoot web (Rails) | 600 MB | 1 GB | 5–10 % | — | official minimum for Chatwoot as a whole: 4 GB RAM, 4 cores (R-004) |
| Chatwoot Sidekiq | 400 MB | 800 MB | 5–10 % | — | same |
| Chatwoot Redis | 30 MB | 128 MB (capped) | ~0 | — | |
| Chatwoot Postgres | 100 MB | 300 MB | <5 % | 0.5–2 GB (attachments extra) | |
| backups (encrypted dumps) | — | — | burst nightly | 1–5 GB with retention 14 d | |
| **Console only (M1–M2)** | **~0.35 GB** | **~0.9 GB** | | | |
| **Console + 1 SDK run, VPS (M3+)** | **~0.35 GB** | **~1.5 GB** | | | |
| **Chatwoot, separate server (M3+)** | **~1.1 GB** | size to R-004 minimum | | | |

## 3. Measurement procedure (M6, owner runs commands; read-only on live apps)
1. Baseline 7 days before deploy: per-container `docker stats --no-stream` every 5 min via cron → CSV (memory used/limit, CPU %), plus `free -m`, `vmstat 5 12`, `df -h`, load average. Note peaks of the four live apps (esp. their busiest hours).
2. Deploy console stack with strict limits (`mem_limit`, `cpus`) first on a staging profile; repeat sampling 48 h.
3. Load test (off-market hours; from outside the VPS): k6/locust against console API — 2 users browsing, 50 approvals/h; replay 200 Chatwoot webhook messages/h with fake AI (no paid calls) + 20 real-AI runs within owner budget; run 3 Agent SDK runs back-to-back.
4. Record p95 latency of each live app's health endpoint before/during/after (must not rise > 20 %), OOM kills (`dmesg`, `docker inspect` restart counts), swap use.
5. Write results to `docs/RESOURCE_RESULTS.md` (no IPs, ports or container names).

## 4. Limits to set from day one
| Service group | mem_limit | cpus |
|---|---|---|
| api + worker + web + console db | 1.2 GB total | 0.75 |
Agent SDK concurrency = 1; Postgres `shared_buffers` 128 MB. Chatwoot is not limited here: it is its own compose project on a separate server, sized to R-004.

## 5. Decision rule: same VPS vs separate server
Stay on the existing VPS **only if all** hold during the M6 test:
| Check | Threshold |
|---|---|
| Free RAM (available) at peak, all stacks running | ≥ 1.5 GB |
| Swap in use at peak | < 256 MB, no OOM kill in 48 h |
| Total CPU (5-min avg) at peak | < 70 % of total vCPU |
| Live apps' health p95 latency change | ≤ +20 % |
| Disk free after 90-day projection (incl. growth of existing apps' data and backups) | ≥ 30 % |
Otherwise: **separate server** for the console too (default if any fails). Provisional default before measurement: console core on the existing VPS with limits. **Chatwoot runs on a separate server** as its own compose project (official minimum 4 GB RAM and 4 cores, R-004). Cost comparison of a separate server goes in `RESEARCH.md` with the provider's official price page and date.
