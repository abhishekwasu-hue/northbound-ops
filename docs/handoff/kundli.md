# Change order — Kundli app (incl. Vastu, consult, store): ops API v1

For: the Kundli app's own code session. Contract: `docs/contracts/ops-api.md` in the Northbound Ops repo (binding; copy the version you implement into this repo's docs).
Goal: expose the read-only `/ops/v1/*` API so the ops console stops using mock data for Kundli.

## Endpoints and where they come from
| Endpoint | Build from (existing modules) |
|---|---|
| `GET /ops/v1/health` | `monitoring.py` (`/api/health/ready`, `_database_up`); add queue + gateway components |
| `GET /ops/v1/metrics/daily` | `money/reports.py`, `money/ledger.py`, `money/models.py` (Payment, Refund), `accounts.py`; wallet top-ups in `extra` |
| `GET /ops/v1/tickets` | `staff/support.py` + `staff/models.py` (Ticket, Grievance → `kind=grievance`) |
| `GET /ops/v1/orders` | `money/models.py` (Payment), `store/orders.py` (StoreOrder), `consult/billing.py` |
| `GET /ops/v1/refunds/pending` | `money/models.py` (Refund), `money/core.py` (`refunded_total`); Play refunds → `handled_in=play_console` (`money/play.py`) |
| `GET /ops/v1/onboarding/pending` | `consult/onboarding.py`, `consult/models.py` (AstrologerApplication), `store/partners.py` (puja partners); vastu experts if they are a consult role |
| `GET /ops/v1/errors/summary` | `monitoring.py` (`record_error`, metrics) |
| `GET /ops/v1/payouts/due` | `consult/earnings.py`, `consult/models.py` (Payout, PayoutItem), `store/payouts.py` (PartnerPayout) |
| `GET /ops/v1/churn/candidates` | subscriptions in `money/billing.py`; opt-in from `engagement.py`/`notify.py` consent records |
| `GET /ops/v1/users/{ref}/summary` | `accounts.py`, wallet in `money/ledger.py` |
| `POST /ops/v1/users/lookup` | `accounts.py` (hashed match; body never logged) |
| `GET /ops/v1/finance/daily` | `money/reports.py`, `money/ledger.py` totals |
| `GET /ops/v1/flags` | `flags.py` (`flags()`; file defaults + `feature_flags` table) |
| `POST /ops/v1/flags/{flag}/kill` | `flags.py` table override; audit via the existing staff audit log |

Put the code in a new `backend/app/ops/` package (router + key/IP dependency + one service per endpoint); reuse existing queries, do not duplicate money logic.

## Rules
- Read-only: no endpoint may write except the kill switch, which may only flip a flag marked killable.
- The console never gets DB access; this API is the only path.
- Keys: hashes and scopes from env (`OPS_API_KEYS`), allowed sources from env (`OPS_ALLOWED_CIDRS`, empty = deny). Nothing in git.
- PII: never birth date/time/place, chart or vastu data, consultation messages, card/UPI/bank, ID numbers. Mask phone/email; scrub free text (reuse `monitoring.scrub_logs` logic where it fits).
- Money in integer paise; days in Asia/Kolkata; timestamps UTC ISO-8601.
- Mark killable flags in `config/features.yaml` (new `killable: true` key); default: only money-taking flags (wallet top-up, consult billing, store checkout).
- Onboarding documents: signed URLs valid ≤ 10 min; no document content in JSON.
- Ops queries must not slow the app: indexed columns, 5 s timeout, rate limit per key.

## Acceptance tests (pytest, fakes only)
1. Missing/invalid key → 401; valid key without scope → 403; source not allow-listed → 403 `ip_not_allowed`.
2. Each endpoint's response validates against the contract JSON Schema.
3. Responses contain no birth fields, no unmasked phone/email, no card/UPI data (scan test over fixtures).
4. `metrics/daily` day boundaries follow IST (payment at 23:50 IST lands on that IST day).
5. Amounts are integers in paise and match the ledger for a seeded day.
6. Kill switch: needs `ops:killswitch`; same Idempotency-Key replays without a second change; different body → 409; non-killable → 422; audit row written.
7. Churn candidates exclude users without marketing opt-in.
8. Document URL expires after its TTL and fails for another key id.
9. Rotation: old and new keys both work inside the overlap window; old key fails after `not_after`.
