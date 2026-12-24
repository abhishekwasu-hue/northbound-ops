# Data model — Northbound Ops (M0)

Conventions: Postgres 16, SQLAlchemy 2 + Alembic. `id` = `text` 32-hex (`security.new_id`), `ts` = `timestamptz` (UTC).
Money = `bigint` **paise** (never float). `product` = enum `kundli|bagmitra|atp|marketplace|company`.
PII columns marked (E) are encrypted with `security.encrypt`; (H) keyed hash for lookup. Every table has `created_at ts not null default now()`; mutable tables add `updated_at`.
Retention values are defaults stored as settings `retention.<table>`; a daily purge job applies them. "keep" = no automatic purge.

## Identity and access

| Table | Columns | Indexes | Retention |
|---|---|---|---|
| users | id, email (E), email_hash (H) unique, display_name, locale (`mr|hi|en`), role_id → roles, status (`active|disabled|offboarded`), token_version int, last_login_at, offboarded_at, offboarded_by | email_hash uniq, role_id | keep; offboarded rows anonymised after 3 y |
| roles | id, code unique (`owner|employee|ca|lawyer`), name_mr, name_hi, name_en, is_external bool | code uniq | keep |
| role_permissions | role_id, permission (text, see ROLES.md), granted_by, granted_at | PK(role_id, permission) | keep (history in audit_log) |
| sessions | id, user_id, token_hash, created_at, last_seen_at, expires_at, ip_hash, user_agent_short, revoked_at, totp_verified_at | user_id, token_hash uniq, expires_at | delete 30 d after expiry |
| totp | user_id PK, secret (E), last_step bigint, enrolled_at, recovery_codes_hash text[] | — | delete on offboard |
| product_keys | id, product, direction (`console_to_product|product_to_console`), scopes text[] (`ops:read`, `ops:read:pii-min`, `ops:killswitch`, `ops:keys`; see ops-api.md §3.2), key_hash, key_value (E), ip_allow cidr[], created_by, created_at, rotated_at, revoked_at, last_used_at | (product, revoked_at) | revoked rows 1 y |

## Audit and settings

| Table | Columns | Indexes | Retention |
|---|---|---|---|
| audit_log | seq bigserial PK, at ts, actor_type (`user|agent|system`), actor_id, action (e.g. `login.ok`, `approval.decide`, `setting.change`, `agent.run`, `killswitch.use`), object_type, object_id, product, summary (masked), detail jsonb (masked), ip_hash, prev_hash bytea, hash bytea | at, (object_type, object_id), actor_id | keep; retention per CA advice (REQUIRES CHECK, Q-023); **append-only** |
| settings | key, version int, value jsonb (secret values stored as `{"enc": "..."}`), value_type, changed_by, changed_at, reason, approved_by | PK(key, version); partial uniq on key where is_current | keep all versions |

audit_log rules: DB role used by the app has `INSERT, SELECT` only (no UPDATE/DELETE); trigger rejects update/delete. `hash = sha256(prev_hash || canonical_json(row without hash))`; nightly job verifies chain and writes the head hash to the off-site backup; break → owner alert.
settings: `is_current bool`; changing = insert new version + flip previous in one transaction.

## Work queues

| Table | Columns | Indexes | Retention |
|---|---|---|---|
| approval_items | id, type enum (the single list; ROLES.md uses these names): `support_reply`, `refund`, `credit`, `onboarding_doc_request`, `onboarding_decision`, `listing_publish`, `content_schedule`, `content_publish`, `bulk_message`, `wa_template`, `task_closure`, `finance_send_ca`, `finance_correction`, `payout`, `ban`, `pricing`, `legal`, `monitor_restart`, `deploy`, `agent_instructions`, `issue_create`, risk (`low|high`), product, amount_paise bigint null, title, payload jsonb (masked view) + payload_enc (E, full), source_agent_run_id, created_by, assigned_role, status (`pending|approved|edited_approved|rejected|expired|executed|failed`), sla_due ts, decided_by, decided_at, reason, edit_diff text (unified diff original→final), executed_at, execution_ref | (status, sla_due), (product, type, status), assigned_role | 3 y, then payload_enc nulled; money types per CA advice (Q-023) |
| tasks | id, title, body, product, status (`todo|doing|done`), assignee_id, due_date, created_by (user or agent run), recurrence (`none|daily|weekly|monthly`), recurrence_rule jsonb (weekday/day-of-month), parent_recurring_id, closed_at, closed_by | (assignee_id, status), due_date | done tasks 2 y |
| compliance_items | id, title, kind (`roc|gst|tds|tcs|dpdp|licence|domain|ssl|app_store|other`), product, due_date (entered by owner/CA), recurrence, owner_user_id, ca_user_id, status (`upcoming|due|done|missed`), reminder_days int[], evidence_ref, done_at, done_by | due_date, status | per CA advice (Q-023) |
| onboarding_cases | id, product, applicant_type (`seller|astrologer|vastu_expert|puja_partner`), applicant_ref (product id), name (E), contact (E), documents jsonb (refs only), checks jsonb (completeness, kyc_status, rubric scores, risk flags), agent_run_id, status (`new|checking|needs_docs|ready|approved|rejected`), decided_by/at, reason | (product, status) | rejected 1 y; approved while active + 3 y |
| content_items | id, product, channel (`post|article|email|wa_template`), language (`mr|hi|en`), topic, body, facts_refs jsonb, agent_run_id, status (`draft|approved|scheduled|published|rejected`), scheduled_at, published_at, publish_ref, approval_item_id | (status, scheduled_at), product | 3 y |
| checklist_items | id, role (`employee|owner`), title, frequency (`daily|weekly|monthly`), sort, active | (role, frequency) | keep |
| checklist_runs | id, item_id → checklist_items, period_start date, user_id, status (`pending|done|skipped`), done_at, note | (item_id, period_start, user_id) uniq | 2 y |
| notes | id, object_type, object_id, product, body (masked), author_type (`user|agent`), author_id | (object_type, object_id) | 2 y |
| kb_articles | id, product, slug, version int, language (`mr|hi|en`), title, body, status (`draft|active|retired`), approved_by, approved_at | (product, slug, language, version) uniq | keep all versions |
| dpdp_requests | id, product, kind (`access|correction|deletion`), requester_ref, contact (E), received_at, due_date (entered or from settings), status (`new|in_progress|done|rejected`), handled_by, closed_at, evidence_ref | (status, due_date) | per legal advice (REQUIRES CHECK) |
| brief_snapshots | id, day date, product (or `company`), kpis jsonb (daily brief + KPI snapshot), narrative, agent_run_id | (day, product) uniq | 2 y |
| feedback_items | id, product, source (`play_review|ticket|in_app`), source_ref, text_masked, language, topic, sentiment, week, rank, handoff_file | (product, week, topic) | 2 y |

## Agents

| Table | Columns | Indexes | Retention |
|---|---|---|---|
| agents | id, name unique (`brief|support|onboarding|listing_qa|marketing|finance|compliance|monitor|dev_triage`), runtime (`messages|agent_sdk`), status (`active|paused|paused_no_key|paused_cap|killed`), active_version_id, auto_outputs text[] (output types switched to auto), sample_pct int | name uniq | keep |
| agent_versions | id, agent_id, version int, instructions_sha256, tools_sha256, instructions_text, tools_yaml, data_sharing jsonb, proposed_by, proposed_at, eval_pass_rate numeric(5,2), eval_run_id, status (`draft|active|retired|rejected`), approved_by, approved_at | (agent_id, version) uniq | keep |
| agent_runs | id, agent_id, version_id, trigger (`schedule|event|manual`), trigger_ref, started_at, finished_at, duration_ms, input_summary (masked), tools_called jsonb [{name, args_masked, ok, ms}], output_ref (approval_item / content_item / note id), output_masked text, model, input_tokens, output_tokens, cache_read_tokens, cache_write_tokens, cost_paise bigint, result (`ok|escalated|rejected|error|cap_stopped|no_key|injection_flagged`), error_masked, approver_id, sampled bool, sample_verdict | (agent_id, started_at), result | 1 y full; aggregates kept |
| eval_cases | id, agent_id, case_key, language, input jsonb, expected (`answer|escalate|reject|...`), expected_detail jsonb, tags text[] (`injection`, `pii`, …), source (`seed|sampling_error`), added_by | (agent_id, case_key) uniq | keep |
| eval_runs | id, agent_id, version_id, trigger, started_at, finished_at, cases_total, cases_passed, pass_rate numeric(5,2), cost_paise, result (`ok|error|cap_stopped`) | (agent_id, started_at) | keep 2 y |
| eval_results | id, eval_run_id, agent_version_id, case_id, passed bool, actual jsonb, cost_paise, ran_at | (eval_run_id), (agent_version_id) | keep 2 y |
| cost_caps | id, scope (`agent|global`), agent_id null, period (`day|month`), max_tokens bigint, max_paise bigint, warn_pct int default 80, set_by, set_at | (scope, agent_id, period) uniq | keep (history in settings/audit) |
| jobs | see ARCHITECTURE §4 | (status, run_at) | done 30 d, failed 90 d |

## Finance, KPIs, monitoring

| Table | Columns | Indexes | Retention |
|---|---|---|---|
| finance_recon | id, product, day date, gateway_paise, ledger_paise, payouts_paise, refunds_paise, diff_paise, status (`match|mismatch|explained`), lines jsonb (masked refs), explained_by, explanation, agent_run_id | (product, day) uniq | per CA advice (Q-023) |
| invoices | id, product (or `company`), direction (`issued|received`), number, party_name (E), invoice_date, amount_paise, tax_paise, file_ref, uploaded_by | (product, invoice_date), number | per CA advice (Q-023) |
| kpi_weekly | product, week_start date, new_users, paying_users, conversion_bp int (basis points), retention_7d_bp, retention_30d_bp, churn_bp, tickets_ai_resolved, tickets_escalated, cost_per_customer_paise, source (`ops_api|mock`) | PK(product, week_start) | keep |
| pnl_lines | id, month date, product (or `company`), kind (`income|cost`), category (`gateway|play|refund|vps|ai_tokens|whatsapp|salary|ca_fee|legal_fee|other`), amount_paise, source (`invoice|entered|agent_runs|ops_api`), evidence_ref, entered_by | (month, product) | per CA advice (Q-023) |
| churn_segments | id, product, rule_key (settings key), segment_name, user_count, users_ref (product-side ids, no PII), computed_at, draft_content_item_id | (product, computed_at) | 180 d |
| alerts | id, kind (`outage|error_spike|money_mismatch|cap_hit|high_risk_approval|killswitch|audit_chain`), product, severity, title, detail_masked, dedupe_key, channel, sent_at, ack_by, ack_at, object_ref | (kind, sent_at), dedupe_key | 1 y |
| kill_switch_events | id, target_type (`agent|product_feature`), target (agent name or `product:flag`), action (`off|on`), reason, actor_id, at, product_call_status (`ok|failed|n/a`), readback_state | at | keep |

## Masking rules (apply before any `*_masked`, log line or AI call)
Phone, email and names: the single format in `contracts/ops-api.md` §4. In addition: card/UPI/bank → last 4; birth date/time/place → removed unless the agent's contract lists it; names kept only where the contract allows.
