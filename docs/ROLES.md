# Roles and permissions — Northbound Ops (M0)

## 1. Roles
| Role | Who | External | Login |
|---|---|---|---|
| owner | company owner | no | email one-time code (kundli `new_otp` pattern) + TOTP |
| employee | operations employee | no | same |
| ca | chartered accountant | yes | same; Finance + Compliance only; may edit compliance items and upload sheets (Q-022) |
| lawyer | legal counsel | yes | same; read-only Finance + Compliance |

No shared accounts. One user = one role. Matrix is editable by the owner only (setting `roles.matrix`, versioned, audit-logged).

## 2. Permissions
`home.view`, `approvals.view`, `approvals.decide.low`, `approvals.decide.high`, `support.view`, `support.reply_draft_edit`, `onboarding.view`, `onboarding.request_docs`, `content.view`, `content.edit`, `finance.view`, `finance.export`, `finance.upload_sheet`, `compliance.view`, `compliance.edit`, `compliance.mark_done`, `tasks.view`, `tasks.edit`, `tasks.close`, `agents.view`, `agents.run`, `agents.pause`, `agents.propose_change`, `agents.activate_version`, `agents.auto_switch`, `monitoring.view`, `kpi.view`, `audit.view`, `pnl.view`, `pnl.edit`, `churn.view`, `feedback.view`, `alerts.config`, `killswitch.use`, `settings.view`, `settings.edit`, `users.manage`, `keys.rotate`.

## 3. Default matrix
| Permission | owner | employee | ca | lawyer |
|---|---|---|---|---|
| home, tasks, support, onboarding, content, monitoring, kpi, churn, feedback (view) | ✓ | ✓ | – | – |
| approvals.view | ✓ | ✓ | – | – |
| approvals.decide.low | ✓ | ✓ | – | – |
| approvals.decide.high | ✓ | – | – | – |
| support.reply_draft_edit, content.edit, onboarding.request_docs | ✓ | ✓ | – | – |
| tasks.edit, tasks.close | ✓ | ✓ | – | – |
| finance.view, finance.export | ✓ | view only | ✓ | view only |
| finance.upload_sheet | ✓ | – | ✓ (audited) | – |
| compliance.view | ✓ | ✓ | ✓ | ✓ |
| compliance.edit (dates) | ✓ | – | ✓ (audited, Q-022) | – |
| compliance.mark_done | ✓ | ✓ | ✓ | ✓ (legal items) |
| agents.view, agents.run, agents.pause | ✓ | view + run Brief/Compliance | – | – |
| agents.propose_change | ✓ | ✓ | – | – |
| agents.activate_version, agents.auto_switch | ✓ | – | – | – |
| pnl.view / pnl.edit | ✓ / ✓ | – | ✓ / – | – |
| audit.view | ✓ | own actions | – | – |
| killswitch.use, settings.edit, users.manage, keys.rotate, alerts.config | ✓ | – | – | – |

## 4. Approval routing
Type names are the `approval_items.type` enum in DATA_MODEL.md. Rule: route by (type, risk, amount). Thresholds are settings (`approvals.threshold.<type>_paise`), not code.

| Type | Risk | Decider | SLA (setting default) |
|---|---|---|---|
| `support_reply` (non-money, not legal) | low | employee or owner | 2 h |
| `onboarding_doc_request` | low | employee or owner | 24 h |
| `content_schedule` (not a public post) | low | employee or owner | 48 h |
| `task_closure` (agent-created) | low | employee or owner | 72 h |
| `refund` / `credit` ≤ threshold (default ₹500 = 50 000 paise, **REQUIRES owner value**) | low | employee or owner | 4 h |
| `refund` / `credit` > threshold | high | owner | 4 h |
| `content_publish`, `bulk_message`, `wa_template` | high | owner | 24 h |
| `onboarding_decision` | high | owner (setting may lower to employee) | 48 h |
| `listing_publish` (when flagged) | high | owner | 24 h |
| `finance_send_ca`, `finance_correction` | high | owner | 24 h |
| `payout`, `ban`, `pricing`, `legal`, `deploy`, `monitor_restart`, `agent_instructions`, `issue_create` | high | owner | 24 h |

Unknown type → high. Amount missing on a money type → high. An item edited by the decider stores `edit_diff`. Expired SLA → Telegram alert to owner (high) / task for employee (low). Agent cannot approve its own item; a user cannot approve an item they created.

## 5. 2FA rules
- TOTP (RFC 6238, copied from kundli `totp.py`) mandatory for every account before first use; no SMS.
- Replay guard: `last_step` stored; a code is accepted once.
- Re-check TOTP (step-up) for: high-risk approval, kill switch, settings.edit, users.manage, keys.rotate, agent activation — if last TOTP > 10 min (setting).
- Session: 12 h idle / 7 d absolute (settings); `token_version` bump revokes all sessions.
- Login rate limit: 5 attempts / 15 min per account and per IP hash; lockout alert to owner.
- 10 one-time recovery codes (hashed). Owner reset of another user's TOTP is audit-logged and alerts.
- Optional IP allow-list per role (setting) — recommended on for ca/lawyer.

## 6. Offboarding ("offboard user" action, owner only)
1. Set status `offboarded`, bump `token_version` (all sessions die), delete TOTP + recovery codes.
2. List secrets the user could see (keys rotated/viewed per audit_log, role-based: employee → Chatwoot agent token; ca → export links) and open a rotation checklist; rotate product keys and bot tokens they saw.
3. Disable their Chatwoot agent account (API call or task).
4. Reassign their open tasks, approvals and compliance items to the owner.
5. Audit row + owner alert; data retained per retention settings, then anonymised.
