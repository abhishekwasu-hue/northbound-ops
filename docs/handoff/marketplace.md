# Change order — Digital Product Marketplace: build the ops API from day one

For: the marketplace's code session (no repo yet). Contract: `docs/contracts/ops-api.md` in the Northbound Ops repo (binding).
Build `/ops/v1/*` as part of the first backend milestone, not later. Until then the console uses its mock adapter.

## Endpoints (all applicable)
| Endpoint | Data the marketplace must model from the start |
|---|---|
| `GET /ops/v1/health` | api, database, queue, storage, payment gateway components |
| `GET /ops/v1/metrics/daily` | users, buyers, sellers, GMV and revenue (commission) in paise; `extra`: new listings, listings pending QA |
| `GET /ops/v1/tickets` | buyer and seller tickets, product reviews as `kind=feedback` |
| `GET /ops/v1/orders` | orders of `type=digital_product`, with refunded amount |
| `GET /ops/v1/refunds/pending` | refund requests, `handled_in=product` (gateway flow after console approval) |
| `GET /ops/v1/onboarding/pending?role=seller` | seller applications: KYC status from the gateway, documents as signed URLs (≤ 10 min) |
| `GET /ops/v1/errors/summary` | grouped errors by route template |
| `GET /ops/v1/payouts/due` | seller payouts: gross, commission, TCS/TDS, net, due date (no bank data) |
| `GET /ops/v1/churn/candidates` | buyers/sellers with opt-in only |
| `GET /ops/v1/users/{ref}/summary` | buyer or seller summary, last 5 orders |
| `POST /ops/v1/users/lookup` | hashed contact match; body never logged |
| `GET /ops/v1/listings/pending` | new/edited listings, product file as a signed URL (≤ 10 min) |
| `GET /ops/v1/finance/daily` | daily gateway-settled, ledger, refunds, payouts, fees totals in paise |
| `GET /ops/v1/flags` | at least `checkout`, `new_listings`, `seller_payouts`, `seller_signup`, marked killable |
| `POST /ops/v1/flags/{flag}/kill` | flips only those flags; idempotent; audited |

## Design requirements
- Feature flags table with `killable` and an audit log from the first migration.
- Money columns as integer paise everywhere; IST business dates; UTC timestamps.
- Marketing opt-in with consent time per channel; no bought or scraped contact lists.
- Payouts and refunds only via the gateway's own flow after an approval recorded in the console.
- Seller documents in private storage; access only via signed short-lived URLs.

## Rules
- Read-only except the kill switch. No console DB access.
- Keys and allowed sources from env (`OPS_API_KEYS`, `OPS_ALLOWED_CIDRS`; empty = deny). No secrets or server details in git.
- PII: mask phone/email; no card/UPI/bank, PAN/Aadhaar numbers; scrub free text.

## Acceptance tests (pytest, fakes only)
1. Auth: 401 / 403 / `ip_not_allowed`.
2. Every endpoint validates against the contract JSON Schema (shared with the console's mocks).
3. PII scan over all responses.
4. Paise integers and IST day boundaries for GMV and commission.
5. Kill switch: scope, idempotency, 409, 422, audit row on both flips.
6. Signed document URLs expire and are bound to the key id.
7. Churn candidates exclude users without opt-in.
