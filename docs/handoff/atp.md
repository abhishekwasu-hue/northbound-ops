# Change order — AdvanceTradingPlatform (ATP): ops API v1 (business data only)

For: ATP's own code session. Contract: `docs/contracts/ops-api.md` in the Northbound Ops repo (binding).
ATP is a live trading app. The ops console is a business console only: it may see health, users/subscriptions, revenue, tickets and errors — nothing about trading.

## Forbidden (hard rule, test-enforced)
Never expose through `/ops/*`: positions, orders, trades, fills, P&L, portfolio, strategies or strategy configs, signals, scanner/watchlist data, backtests, risk settings, broker names, broker accounts or credentials, API keys of users, market data, journal entries, Telegram bot content. "Orders" in the contract means **subscription purchases only**.
The console's kill switch must never touch trading: it cannot engage/disengage the trading kill switch, maintenance mode, disabled brokers, live/paper switches or deployment phase. ATP's trading controls (kill switch, live switch, broker controls) are never exposed or killable. Only billing/checkout flags are killable.

## Endpoints and where they come from
| Endpoint | Build from (existing modules) |
|---|---|
| `GET /ops/v1/health` | `platform/health_routes.py` (`/api/system/health`), `observability/slo.py`; components limited to api, database, cache, queue, billing gateway |
| `GET /ops/v1/metrics/daily` | `billing/service.py` (subscriptions, transactions), `plans/registry.py`, `accounts/`; convert float amounts to integer paise |
| `GET /ops/v1/tickets` | `support/desk.py`, `support/desk_routes.py` (`/report`), `observability/ticket_routes.py` |
| `GET /ops/v1/orders` | `billing/service.py` transactions (type `subscription` only) |
| `GET /ops/v1/refunds/pending` | `billing/service.py`, `billing/razorpay.py`, `billing/webhooks.py` |
| `GET /ops/v1/errors/summary` | `observability/error_tracker.py`, `observability/recent_errors.py`, `incidents/` (route templates only) |
| `GET /ops/v1/churn/candidates` | `billing/service.py` (`get_subscription` ends), `retention/`, opt-in from `notifications/` |
| `GET /ops/v1/users/{ref}/summary` | `accounts/`, `billing/service.py` (plan, status, last 5 subscription payments) |
| `POST /ops/v1/users/lookup` | `accounts/` (hashed match; body never logged) |
| `GET /ops/v1/finance/daily` | `billing/` totals (subscription money only) |
| `GET /ops/v1/flags` | ATP's feature-flag system — list only billing/business flags |
| `POST /ops/v1/flags/{flag}/kill` | ATP's feature-flag system, billing/checkout flags only; audit via `audit/` |
N/A (404 `not_implemented`): `onboarding/pending`, `payouts/due` (ATP's strategy `marketplace/` is out of scope; record an open question if it pays creators).

Implement as a new `app/ops_api/` package with an explicit allow-list of response models; do not reuse `public_api/` keys (separate key store and scopes).

## Rules
- Read-only except the kill switch on allow-listed billing flags.
- No console DB access; keys and allowed sources from env (`OPS_API_KEYS`, `OPS_ALLOWED_CIDRS`; empty = deny).
- Follow `docs/PUBLIC_REPO_POLICY.md`: no real data, keys or server details in the repo or fixtures.
- PII: mask phone/email; tenant/user ids only as opaque refs.
- Ticket and error text is scrubbed of symbols, quantities, prices, order ids and broker names before it leaves ATP.
- Ops queries must not compete with trading paths: read replica or summary tables if available, 5 s timeout, never on the order/execution workers.
- Money in integer paise; days in Asia/Kolkata; timestamps UTC ISO-8601.

## Acceptance tests (pytest, fakes only)
1. 401 / 403 / `ip_not_allowed` cases as in the contract.
2. Each endpoint validates against the contract JSON Schema; N/A endpoints return 404.
3. Forbidden-data scan: responses for seeded users with positions, orders, strategies and brokers contain none of those fields or values (key-name and value scan).
4. Kill switch refuses every trading/broker/maintenance/live flag with 422; works for a billing flag with idempotency and audit.
5. Float → paise conversion exact for seeded amounts (e.g. 499.00 → 49900).
6. Ops endpoints never import from `execution/`, `brokers/`, `strategy_*`, `portfolio/` (import-lint test).
7. Churn candidates exclude users without opt-in.
