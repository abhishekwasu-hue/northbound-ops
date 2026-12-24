# Ops API contract — v1

Status: M0 draft. Owner: Northbound Ops console. Consumers: the console's adapters and agents (Brief, Support, Onboarding, Finance, Monitor, Marketing).
Each product (Kundli, BagMitra, ATP, Marketplace) exposes this API from its own backend. The console never connects to a product database; this API is the only data path.

## 1. Principles
1. Read-only by default. The only write is the kill-switch call (§6.12); `POST /ops/v1/users/lookup` is a read that uses POST to keep contacts out of URLs.
2. Minimum data: aggregates first; row-level data only where a console queue needs it; PII masked at the source (§4).
3. The product owns the data and the logic. The console stores only what it displays, under its own retention settings.
4. Additive evolution: new optional fields can appear in `v1` at any time; consumers ignore unknown fields. Removing or renaming a field, or changing its meaning, needs `/ops/v2/`, with `v1` kept for at least 90 days.

## 2. Transport
- Base path: `/ops/v1/` on the product's existing public API host, HTTPS only (TLS 1.2+). No ops route is listed in the product's public OpenAPI docs page or sitemap.
- JSON, UTF-8, `Content-Type: application/json`. Field names `snake_case`.
- Every response carries `X-Ops-Api-Version: 1.<minor>` and `X-Request-Id` (echoes the console's value when sent, else generated).
- Timestamps: ISO-8601 in UTC with `Z`, e.g. `2026-12-24T03:30:00Z`.
- Business dates (`date`, `from`, `to`, day buckets): `YYYY-MM-DD` in **Asia/Kolkata**. A "day" is 00:00–24:00 IST. Responses include `"timezone": "Asia/Kolkata"` where dates appear.
- Money: integer **paise** (`amount_paise`, `revenue_paise`), always with `"currency": "INR"`. Never floats, never rupees. Products that store floats convert with round-half-even at the boundary.
- IDs: opaque strings. The console never derives meaning from them.

## 3. Auth and access
### 3.1 API keys
- One key per product per environment (staging, production), sent as `X-Ops-Key: <key>`. Never in a query string, never logged by either side (log the key id only).
- Key format: `nbo_<key_id>_<secret>`; `key_id` is 8 chars and is public, the secret is ≥32 random bytes, base64url. The product stores only a hash of the secret (SHA-256 or Argon2) with the key id, scopes, created/expires times.
- The product reads its accepted key hashes from its own environment/secret store (e.g. `OPS_API_KEYS` as a JSON list of `{key_id, hash, scopes, not_after}`) or its own table seeded from env. Never hard-coded, never in the repo.
- Compare in constant time. Unknown or expired key → `401 unauthorized`.

### 3.2 Scopes
| Scope | Grants |
|---|---|
| `ops:read` | every GET endpoint in §6 |
| `ops:read:pii-min` | adds masked contact fields where an endpoint lists them (Support lookups, onboarding); required for `POST /ops/v1/users/lookup` |
| `ops:killswitch` | `POST /ops/v1/flags/{flag}/kill` only |
Missing scope → `403 forbidden`. The console holds two keys per product: a read key (`ops:read`, `ops:read:pii-min`) used by adapters and agents, and a separate kill-switch key (`ops:killswitch`) used only by the kill-switch service, never given to an agent.

### 3.3 IP allow-list
- The product accepts `/ops/v1/*` only from the console's egress addresses, configured in the product's env (`OPS_ALLOWED_CIDRS`). Default when unset: deny all `/ops/*` traffic (fail closed). Values are never committed to any repo.
- The check uses the real client address as set by the product's trusted reverse proxy only; `X-Forwarded-For` from untrusted hops is ignored.
- Rejected address → `403 forbidden` with code `ip_not_allowed`; both sides log it.

### 3.4 Key rotation (started from the console)
1. Owner clicks "Rotate key" for a product in the console (owner role + 2FA re-prompt; audit-logged).
2. The console generates the new key, stores it encrypted, and shows a one-time install packet: key id, hash, scopes, `not_after` of the old key. The secret itself is shown once for the product's secret store, or delivered via the product's `POST /ops/v1/keys/rotate` (optional, see below).
3. **Overlap window** (setting, default 7 days): the product accepts old and new keys. The console switches to the new key as soon as `GET /ops/v1/health` succeeds with it.
4. At window end the old key's `not_after` passes; the product rejects it. The console alerts the owner if the old key is still seen in the product's `auth` counter (§6.1) during the last 24 h of the window.
5. Emergency revoke: owner sets `not_after=now` in the product's env (or via the optional endpoint); no overlap.
- Optional `POST /ops/v1/keys/rotate` (scope `ops:keys`, held only by the console's key service): body `{ "new_key_id", "new_hash", "scopes", "old_key_id", "old_not_after" }`; same idempotency and audit rules as §6.12. Products may skip it in v1 (manual install). Default for v1: manual install.
- Offboarding a person who could see a key triggers rotation of every key they could see.

## 4. PII rules (all endpoints)
- Phone: `+91******3210` (country code + last 4). Email: `a***@g***.com` (first char of local part and domain, TLD kept). Names: first name + last initial (`Asha P.`) only under `ops:read:pii-min`; otherwise omitted.
- Never returned: birth date, birth time, birth place, kundli/chart data, vastu property details or photos, full address (city/district allowed), payment card data, UPI VPA, bank account/IFSC, PAN/Aadhaar numbers, passwords, OTPs, device tokens, session tokens, message bodies from consultations.
- Free text (ticket summaries, feedback) is scrubbed by the product of phone numbers, emails, card-like and Aadhaar-like numbers before it leaves; max 500 chars.
- User references are product user ids, or a per-console pseudonymous id (`HMAC(user_id, ops_salt)`) where an endpoint says so.
- Onboarding documents only as signed short-lived URLs (§6.6).
- ATP additionally: never positions, orders, trades, P&L, strategies, signals, watchlists, broker names or credentials, or any market data (see `docs/handoff/atp.md`).

## 5. Common behaviour
### 5.1 Rate limits
- Per key: 60 requests/min and 5,000/day for `ops:read`; 10/min for `ops:killswitch`. Burst ≤ 10.
- Headers on every response: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` (epoch seconds). Over limit → `429` with `Retry-After` seconds.
- The console caches responses (metrics 15 min, lists 2 min, health not cached) and backs off exponentially (1, 2, 4 … 60 s, jitter) on 429/5xx.
- Ops endpoints must not slow the live app: each query has a server-side timeout of 5 s and uses indexed columns or the product's existing read replica/summary tables; heavy aggregates are precomputed by the product.

### 5.2 Pagination (list endpoints)
- Cursor based: `?limit=` (default 50, max 200) and `?cursor=` (opaque). Response: `{ "items": [...], "next_cursor": "..." | null, "total_estimate": 123 }`.
- Order is stable (newest first unless stated). A cursor stays valid ≥ 10 min.

### 5.3 Errors
Every non-2xx response:
```json
{ "error": { "code": "invalid_param", "message": "from must be <= to", "request_id": "r-8f2c", "details": { "param": "from" } } }
```
| HTTP | code |
|---|---|
| 400 | `invalid_param`, `invalid_body` |
| 401 | `unauthorized` |
| 403 | `forbidden`, `ip_not_allowed` |
| 404 | `not_found`, `not_implemented` (endpoint N/A for this product) |
| 409 | `idempotency_conflict` |
| 422 | `flag_not_killable` |
| 429 | `rate_limited` |
| 500/503 | `internal`, `unavailable` |
`message` is English, safe to show staff, never contains PII, SQL or stack traces.

### 5.4 Common query params
`from`, `to` (IST dates, inclusive, max range 92 days), `limit`, `cursor`. Unknown params → `400 invalid_param`.

## 6. Endpoints
Applicability: K = Kundli (incl. Vastu, consult, store), B = BagMitra, A = ATP, M = Marketplace. "—" = N/A: the product returns `404 not_implemented` and the console hides that widget.

| # | Endpoint | K | B | A | M |
|---|---|---|---|---|---|
| 6.1 | `GET /ops/v1/health` | ✓ | ✓ | ✓ | ✓ |
| 6.2 | `GET /ops/v1/metrics/daily` | ✓ | ✓ | ✓ | ✓ |
| 6.3 | `GET /ops/v1/tickets` | ✓ | ✓ (feedback) | ✓ | ✓ |
| 6.4 | `GET /ops/v1/orders` | ✓ (wallet, store) | ✓ (Play purchases) | ✓ (subscriptions) | ✓ |
| 6.5 | `GET /ops/v1/refunds/pending` | ✓ | ✓ (Play cases) | ✓ | ✓ |
| 6.6 | `GET /ops/v1/onboarding/pending` | ✓ (astrologers, vastu experts, puja partners) | — | — | ✓ (sellers) |
| 6.7 | `GET /ops/v1/errors/summary` | ✓ | ✓ | ✓ | ✓ |
| 6.8 | `GET /ops/v1/payouts/due` | ✓ | — | — | ✓ |
| 6.9 | `GET /ops/v1/churn/candidates` | ✓ | ✓ | ✓ | ✓ |
| 6.10 | `GET /ops/v1/users/{ref}/summary`, `POST /ops/v1/users/lookup` | ✓ | ✓ | ✓ | ✓ |
| 6.11 | `GET /ops/v1/flags` | ✓ | ✓ | ✓ | ✓ |
| 6.12 | `POST /ops/v1/flags/{flag}/kill` | ✓ | ✓ | ✓ | ✓ |
| 6.13 | `GET /ops/v1/listings/pending` | — | — | — | ✓ |
| 6.14 | `GET /ops/v1/finance/daily` | ✓ | ✓ (Play) | ✓ (subscriptions) | ✓ |

### 6.1 Health — `GET /ops/v1/health`
No database-heavy work; ≤ 500 ms. Scope `ops:read`.
```json
{ "product": "kundli", "status": "ok", "version": "2026.12.20-3", "checked_at": "2026-12-24T03:30:00Z",
  "components": [ { "name": "database", "status": "ok", "latency_ms": 4 }, { "name": "queue", "status": "degraded", "detail": "backlog 1200" },
                  { "name": "payment_gateway", "status": "ok" } ],
  "uptime_24h_pct": 99.95, "auth": { "key_id": "a1b2c3d4", "key_expires_at": null, "old_key_seen_24h": false } }
```
`status`: `ok` | `degraded` | `down`. `components[].name` is a fixed vocabulary per product (no hostnames, ports, container names). `detail` ≤ 80 chars, no infrastructure details.

### 6.2 Daily metrics — `GET /ops/v1/metrics/daily?from=&to=`
One row per IST day. Fields a product cannot compute are `null` (not 0).
```json
{ "product": "bagmitra", "timezone": "Asia/Kolkata", "currency": "INR",
  "days": [ { "date": "2026-12-23", "new_users": 41, "active_users": 830, "paying_users": 12, "new_paying_users": 3,
              "revenue_paise": 1499700, "refunds_paise": 0, "refunds_count": 0, "active_subscriptions": 212,
              "subscriptions_started": 3, "subscriptions_cancelled": 1, "subscriptions_expired": 2,
              "orders_count": 15, "tickets_opened": 4, "tickets_closed": 6, "errors_5xx": 3,
              "extra": { "wallet_topups_paise": null } } ] }
```
Definitions: `active_users` = distinct users with ≥1 authenticated request that day; `paying_users` = distinct users with a captured payment that day; `revenue_paise` = gross captured payments that day (before fees, incl. GST) — products also send `revenue_net_paise` if they can; `refunds_paise` = refunds completed that day. `extra` holds product-specific numbers (documented in the handoff) and is shown as-is.

### 6.3 Tickets and feedback — `GET /ops/v1/tickets?status=open|pending|closed|all&kind=ticket|feedback|grievance|all&from=&to=`
```json
{ "items": [ { "id": "t_9f3", "kind": "ticket", "status": "open", "category": "payment", "priority": "high",
               "summary": "Paid but report not unlocked", "language": "mr", "user_ref": "u_7a1", "source": "app",
               "created_at": "2026-12-23T10:02:00Z", "updated_at": "2026-12-23T11:40:00Z", "sla_due_at": "2026-12-24T10:02:00Z",
               "rating": null, "app_version": "3.4.1" } ], "next_cursor": null, "total_estimate": 1 }
```
`summary` scrubbed (§4). Message threads are not exposed in v1; the Support agent works in Chatwoot. `grievance` = statutory grievance records (Kundli). Feedback with a star rating sets `rating` 1–5.

### 6.4 Orders — `GET /ops/v1/orders?status=&from=&to=&user_ref=`
```json
{ "items": [ { "id": "o_51c", "type": "subscription", "status": "paid", "amount_paise": 49900, "currency": "INR",
               "channel": "gateway", "plan": "pro_monthly", "user_ref": "u_7a1",
               "created_at": "2026-12-23T08:00:00Z", "paid_at": "2026-12-23T08:01:10Z", "refunded_paise": 0 } ],
  "next_cursor": "c2", "total_estimate": 340 }
```
`type`: `subscription` | `wallet_topup` | `store_item` | `consult` | `digital_product` | `iap`. `channel`: `gateway` | `play` | `wallet`. No gateway payment ids, card/UPI data or invoice PDFs.

### 6.5 Refunds pending — `GET /ops/v1/refunds/pending`
Refund requests not yet completed, oldest first.
```json
{ "items": [ { "id": "rf_12", "order_id": "o_51c", "amount_paise": 49900, "currency": "INR", "status": "requested",
               "reason_code": "not_delivered", "channel": "gateway", "handled_in": "product", "user_ref": "u_7a1",
               "requested_at": "2026-12-22T09:00:00Z", "age_hours": 42 } ], "next_cursor": null, "total_estimate": 1 }
```
`handled_in`: `product` (gateway via product's own flow after console approval) | `play_console` (human refunds in Play Console; BagMitra and Play IAP). The console never triggers a refund through this API.

### 6.6 Onboarding pending — `GET /ops/v1/onboarding/pending?role=astrologer|vastu_expert|puja_partner|seller`
Scope `ops:read:pii-min`.
```json
{ "items": [ { "id": "ap_88", "role": "astrologer", "status": "submitted", "display_name": "Ravi K.", "city": "Pune",
               "languages": ["mr", "hi"], "phone_masked": "+91******3210", "email_masked": "r***@g***.com",
               "submitted_at": "2026-12-21T05:00:00Z", "kyc_status": "pending", "checks": { "test_score_pct": 82, "agreement_signed": true },
               "documents": [ { "kind": "id_proof", "url": "https://<product-host>/ops/v1/doc/…?sig=…&exp=…", "expires_at": "2026-12-24T03:40:00Z", "mime": "application/pdf" } ] } ],
  "next_cursor": null, "total_estimate": 1 }
```
Document URLs: signed by the product (HMAC or storage presign), valid ≤ 10 min, single-purpose (GET), bound to the key id; not reusable after expiry. The console fetches on demand, never stores the file, and never sends it to an AI model (agents get `checks` and document `kind` only). ID numbers on documents are never extracted into JSON. `kyc_status` comes from the gateway's KYC result, not the documents.

### 6.7 Errors summary — `GET /ops/v1/errors/summary?from=&to=` (or `?hours=24`)
```json
{ "window": { "from": "2026-12-23T03:30:00Z", "to": "2026-12-24T03:30:00Z" },
  "totals": { "requests": 182000, "errors_5xx": 37, "errors_4xx": 2100, "p95_latency_ms": 420 },
  "groups": [ { "fingerprint": "e_4c1a", "type": "TimeoutError", "route": "/api/report/{id}", "count": 21,
                "first_seen": "2026-12-23T05:00:00Z", "last_seen": "2026-12-24T02:10:00Z", "release": "2026.12.20-3", "sample": "upstream timeout after 30s" } ] }
```
`route` is the route template (no ids). `sample` ≤ 200 chars, scrubbed, no stack traces, file paths, hostnames, SQL or user data. Max 50 groups.

### 6.8 Payouts due — `GET /ops/v1/payouts/due?before=YYYY-MM-DD`
```json
{ "currency": "INR", "items": [ { "id": "po_7", "payee_role": "astrologer", "payee_ref": "p_31", "payee_name": "Ravi K.",
  "period": { "from": "2026-12-01", "to": "2026-12-15" }, "gross_paise": 1250000, "commission_paise": 375000, "tds_paise": 12500,
  "net_paise": 862500, "status": "due", "due_date": "2026-12-26", "kyc_ok": true } ], "next_cursor": null, "total_estimate": 1 }
```
No bank or UPI details. Paying out happens in the gateway's own flow after approval in the console.

### 6.9 Churn candidates — `GET /ops/v1/churn/candidates?rule=expiring|usage_drop&days=7`
Only users with an active marketing opt-in on the product side (`marketing_opt_in = true` with a recorded consent time). Users without opt-in are never returned, not even masked.
```json
{ "rule": "expiring", "items": [ { "user_ref": "h_2b9e…", "segment": "pro_monthly", "language": "mr",
  "subscription_ends_on": "2026-12-30", "last_active_on": "2026-12-10", "usage_change_pct": -60,
  "opt_in": { "whatsapp": true, "email": false, "consented_at": "2026-06-01T10:00:00Z" } } ], "next_cursor": null, "total_estimate": 1 }
```
`user_ref` here is the pseudonymous HMAC id. No phone/email: the product sends approved messages itself, or the console sends through Chatwoot using a contact id the product resolves at send time (M5 decision). Rule thresholds are console settings passed as params (`days`, `drop_pct`).

### 6.10 User summary (Support lookup) — `GET /ops/v1/users/{ref}/summary`
`ref` = product user id or pseudonymous ref. Never put a phone or email in a URL path or query: to find a user by contact, `POST /ops/v1/users/lookup` with body `{ "phone": "+91XXXXXXXXXX" }` or `{ "email": "…" }` (exact match, hashed lookup on the product side, body never logged) returns `{ "user_ref": "u_7a1" }`. Scope `ops:read:pii-min`.
```json
{ "user_ref": "u_7a1", "display_name": "Asha P.", "phone_masked": "+91******3210", "language": "mr", "joined_on": "2025-03-02",
  "subscription": { "plan": "pro_monthly", "status": "active", "ends_on": "2027-01-23", "channel": "play" },
  "wallet_balance_paise": 12000, "last_orders": [ { "id": "o_51c", "type": "subscription", "status": "paid", "amount_paise": 49900, "paid_at": "2026-12-23T08:01:10Z" } ],
  "open_tickets": 1 }
```
Max 5 orders. 404 if not found (no hint whether the phone exists in another form).

### 6.11 Flags — `GET /ops/v1/flags`
```json
{ "flags": [ { "name": "payments_checkout", "enabled": true, "killable": true, "money": true,
               "description": "Accept new payments", "updated_at": "2026-12-01T00:00:00Z", "updated_by": "product-admin" } ] }
```
`killable: true` only for flags the product's owner has marked as safe to switch off from the console (money-taking features first). `updated_by` is a role or `ops-console`, never an email.

### 6.12 Kill switch — `POST /ops/v1/flags/{flag}/kill` (the ONLY write)
Scope `ops:killswitch`. Header `Idempotency-Key: <uuid>` required.
Request:
```json
{ "action": "disable", "reason": "Gateway mismatch spike, see console item AQ-1042", "requested_by": "owner", "console_audit_id": "au_5521", "expires_at": null }
```
`action`: `disable` | `enable` (re-enabling is allowed only for a flag the console itself disabled; otherwise `422 flag_not_killable`). The product may only flip the named flag; it must not run any other side effect (no refunds, no cancellations, no messages).
Response `200`:
```json
{ "flag": "payments_checkout", "enabled": false, "changed": true, "product_audit_id": "fa_903", "effective_at": "2026-12-24T03:31:02Z" }
```
Rules:
- Idempotency: same key + same body within 24 h returns the stored response with `changed: false` on replay; same key + different body → `409 idempotency_conflict`.
- Audited on both sides: the product writes its own audit row (flag, old → new, key id, console audit id, reason, time) in its existing flag/audit log; the console writes the approval/audit record before calling and stores `product_audit_id` after.
- Non-killable or unknown flag → `422 flag_not_killable` / `404 not_found`.
- The product alerts its own owner channel on every kill-switch call.
- Effect within 60 s on all app instances (cache TTL ≤ 60 s).

### 6.13 Listings pending — `GET /ops/v1/listings/pending`
Marketplace only. New or edited products awaiting QA, oldest first.
```json
{ "items": [ { "id": "ls_31", "change": "new", "seller_ref": "s_9", "title": "…", "description": "…", "category": "ebook",
               "price_paise": 19900, "currency": "INR", "language": "mr",
               "file": { "url": "https://<product-host>/ops/v1/file/…?sig=…&exp=…", "expires_at": "2026-12-24T03:40:00Z", "mime": "application/pdf", "size_bytes": 482000 },
               "submitted_at": "2026-12-23T06:00:00Z" } ], "next_cursor": null, "total_estimate": 1 }
```
`change`: `new` | `edited`. File URL rules as §6.6 (signed, ≤ 10 min, GET only). Title and description are untrusted seller content.

### 6.14 Finance daily — `GET /ops/v1/finance/daily?from=&to=`
One row per IST day; paise; a figure the product cannot compute is `null`.
```json
{ "timezone": "Asia/Kolkata", "currency": "INR",
  "days": [ { "date": "2026-12-23", "gateway_settled_paise": 1452000, "ledger_paise": 1499700, "refunds_paise": 0,
              "payouts_paise": 0, "fees_paise": 47700 } ] }
```
Totals only, no transaction rows. `gateway_settled_paise` is the gateway's (or Play's) settled amount; `ledger_paise` is the product ledger's captured amount.

## 7. Mock adapters (console side, until a product ships)
- Each product has an adapter interface (`OpsAdapter`) with `HttpOpsAdapter` (this contract) and `MockOpsAdapter`. Choice per product is a console setting: `mock` | `http`; default `mock`. The console header shows a "MOCK DATA" badge on every widget fed by a mock.
- Mock data: deterministic fixtures in `console/fixtures/ops/<product>/<endpoint>.json`, generated from a fixed seed; dates are shifted so "yesterday" is always yesterday (IST). Amounts in paise, PII already masked, realistic but obviously fake names (`Test User 01`) and `+91******0000`.
- Mocks follow the applicability table: N/A endpoints return `404 not_implemented`.
- Mocks validate requests the same way as the real API (params, scopes, pagination with cursors, 400/401/403/429 shapes) so the console's error handling is tested.
- Fault injection (test setting): `latency_ms`, `error_rate`, `force_status` per endpoint, for Monitor-agent and UI tests.
- Kill switch on a mock flips an in-memory flag, honours idempotency, returns a fake `product_audit_id`, and the console still writes a full audit record marked `mock: true`. Mock kill switches never alert the owner as real incidents.
- Contract tests: one JSON Schema per endpoint in `docs/contracts/schemas/ops-v1/` (to be generated from this document in M1); mocks and each product's tests validate against the same schemas. A product's adapter switches to `http` only after its contract test suite passes against staging.
- Agents get the same data from mock or real adapters; agent eval runs always use mocks.

## 8. Versioning and change control
- Changes to this contract go through a PR in the console repo, reviewed by the owner; each product's handoff file is updated in the same PR.
- `X-Ops-Api-Version` minor bumps for additive fields; the console logs unknown fields once per release.
