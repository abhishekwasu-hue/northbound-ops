# Change order — BagMitra: ops API v1

For: BagMitra's own code session. Contract: `docs/contracts/ops-api.md` in the Northbound Ops repo (binding).
Goal: expose the read-only `/ops/v1/*` API from `api/src/bagmitra_api` so the console stops using mock data for BagMitra.

## Endpoints and where they come from
| Endpoint | Build from (existing modules) |
|---|---|
| `GET /ops/v1/health` | `routers/health.py` (`/health/live`, `/health/ready`) |
| `GET /ops/v1/metrics/daily` | `billing/purchases.py`, `billing/entitlements.py`, `billing/models.py`, `account/models.py`; farm/bahar counts in `extra` |
| `GET /ops/v1/tickets` | `feedback/models.py`, `routers/feedback.py` (as `kind=feedback`) |
| `GET /ops/v1/orders` | `billing/purchases.py` (Play purchases, `channel=play`) |
| `GET /ops/v1/refunds/pending` | `billing/rtdn.py`, `billing/play.py` (refund/void notifications); `handled_in=play_console` always |
| `GET /ops/v1/errors/summary` | the API's error logging/monitoring (add a counter if none) |
| `GET /ops/v1/churn/candidates` | `billing/entitlements.py` (expiry), push/opt-in data in `push/` and `routers/push_topics.py` |
| `GET /ops/v1/users/{ref}/summary` | `account/`, `billing/entitlements.py` |
| `POST /ops/v1/users/lookup` | `account/` (hashed match; body never logged) |
| `GET /ops/v1/finance/daily` | `billing/` totals (Play; unknown figures `null`) |
| `GET /ops/v1/flags` | `billing/switch.py` (`billing_settings`), relevant `core/settings.py` toggles |
| `POST /ops/v1/flags/{flag}/kill` | `billing/switch.py`: flip the subscription switch with a `billing_events` ledger entry (actor `ops-console`) |
N/A (return 404 `not_implemented`): `onboarding/pending`, `payouts/due`.
Market-link / mandi-trader registration (`market_link_registration.py`) is out of scope for v1; record it as an open question if it needs an onboarding queue.

Put the code in a new `routers/ops.py` + `ops/` package; reuse existing services.

## Rules
- Read-only except the kill switch, which may only flip a flag marked killable (default: the billing switch only).
- No console access to Supabase/Postgres; this API is the only path.
- Keys and allowed sources from env (`OPS_API_KEYS`, `OPS_ALLOWED_CIDRS`; empty = deny). Nothing in git or `product.env`.
- PII: mask phone/email; no farm GPS coordinates, photos, bills or bill photos, insurance documents; scrub feedback text.
- Refunds: BagMitra refunds happen only in Play Console. The API reports them; it never triggers one.
- Money in integer paise; days in Asia/Kolkata; timestamps UTC ISO-8601.
- Keep coverage gates (`make api-check`); add the routes to `docs/api/openapi.json` only if ops routes are hidden from public docs pages.

## Acceptance tests (pytest, fakes only)
1. 401 / 403 / `ip_not_allowed` cases as in the contract.
2. Each endpoint validates against the contract JSON Schema; N/A endpoints return 404 `not_implemented`.
3. No unmasked phone/email, GPS or photo URLs in any response (scan test).
4. IST day boundaries in `metrics/daily`; paise integers matching seeded Play purchases.
5. Refunds pending always `handled_in=play_console`.
6. Kill switch: scope, idempotency replay, 409 on changed body, 422 on non-killable, `billing_events` row written.
7. Churn candidates exclude users without opt-in.
8. Key rotation overlap: both keys accepted until `not_after`.
