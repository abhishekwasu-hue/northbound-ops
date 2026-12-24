# Northbound Ops — M0 Research

Status: research only, no decisions made here. Access date for every source: **2026-12-24** (UTC).
Rule: every fact has an ID (R-xxx) and an official source. Where the official source did not show a number, the cell says **UNKNOWN — needs check**. Prices exclude GST/taxes unless stated.

---

## 1. Chatwoot Community Edition (support inbox)

| ID | Fact | Source |
|---|---|---|
| R-001 | Everything outside `enterprise/` (and third-party components) is under the **MIT Expat** licence; `enterprise/` is under `enterprise/LICENSE`. | https://github.com/chatwoot/chatwoot/blob/develop/LICENSE |
| R-002 | `enterprise/LICENSE`: that code "may only be used in production" with agreement to Chatwoot Subscription Terms and a valid Enterprise License for the right number of seats; dev/test use is allowed without one. | https://github.com/chatwoot/chatwoot/blob/develop/enterprise/LICENSE |
| R-003 | Self-hosted plans: Community $0; Premium Support $19/agent/month; Enterprise $99/agent/month. **Captain AI, voice calls, custom branding, agent capacity, roles & permissions are not in Community**; SSO/SAML, SLA policies, audit logs are Enterprise only. | https://www.chatwoot.com/pricing/self-hosted-plans/ |
| R-004 | Requirements: **RAM 4 GB minimum** (≈10k conversations/day), 8 GB for ≈20k; add ≥1 GB swap for upgrades. **CPU 4 cores recommended minimum** (≈10k/day), 8 cores for ≈20k. Postgres needs ≥5–10 GB storage; Redis can start at 100 MB; S3-compatible storage suggested for attachments. | https://developers.chatwoot.com/self-hosted/deployment/requirements |
| R-005 | Required services: **PostgreSQL** (only supported DB), **Redis** (≥7.0 recommended; job queue + cache), **Sidekiq** (background jobs; can use 1 GB+ RAM on busy servers). | https://developers.chatwoot.com/self-hosted/deployment/requirements |
| R-006 | Docker: image `chatwoot/chatwoot`; services `rails` (port 3000) and `sidekiq`; Community Edition tags are `latest-ce` or `v*-ce`. | https://developers.chatwoot.com/self-hosted/deployment/docker |
| R-007 | Latest stable release: **v4.21.0**, published 17 Dec (page shows no year; it is the "latest" release as of the access date). | https://github.com/chatwoot/chatwoot/releases/latest |
| R-008 | **Agent Bots**: a connected inbox puts new conversations in `pending`; Chatwoot POSTs events (`widget_triggered`, `message_created`, `message_updated`) to the bot URL; the bot replies through the API and **hands off to a human by setting status `open`**; agents can return it to the bot with `pending`. A secret is generated to verify payloads. | https://www.chatwoot.com/hc/user-guide/articles/1677497472-how-to-use-agent-bots |
| R-009 | API: `POST /api/v1/accounts/{account_id}/agent_bots` (name, description, `outgoing_url`); platform-level `/platform/api/v1/agent_bots` also exists. | https://developers.chatwoot.com/api-reference/account-agentbots/create-an-agent-bot |
| R-010 | Whether Agent Bots are available in the CE build is not stated on the official page. **UNKNOWN — needs check** (test on a `-ce` image in M1). | R-008 page |

## 2. WhatsApp Cloud API (Meta)

| ID | Fact | Source |
|---|---|---|
| R-011 | Since **1 July 2025** Meta charges **per delivered message**, by category × market; user→business messages are free. | https://developers.facebook.com/docs/whatsapp/pricing |
| R-012 | Categories: templates = **Marketing, Utility, Authentication** (sendable anytime, with Authentication-International rates in some markets); non-template = **Service** (human or third-party AI replies) and Meta Business Agent; non-template only inside an open window. | same |
| R-013 | **24-hour customer service window**: when a user messages the business, a 24-hour timer starts; non-template messages can only be sent while it is open. | same |
| R-014 | **Change effective 1 Oct 2026**: Service messages are charged again. Each business phone number gets **1,000 free service messages/month** (no roll-over; charged from the 1,001st). **Utility templates inside an open window are no longer free** (pricing type changed from `free_customer_service` to `regular`). Without a payment method, service messages stop after the free tier. | same |
| R-015 | Free entry-point window (Click-to-WhatsApp ads / FB Page CTA): marketing, utility, authentication and service are free while open. | same |
| R-016 | **India rate card (INR, effective 1 Oct 2026)** per delivered message: Marketing **₹0.8631**; Utility **₹0.115**; Authentication **₹0.115**; Authentication-International **₹2.4971**; Service **₹0.115** (after free tier). USD card: 0.0118 / 0.0014 / 0.0014 / 0.0304 / 0.0014. Meta says INR rates for India are unchanged on the 1 Jan 2027 card. | Rate-card files linked from https://developers.facebook.com/docs/whatsapp/pricing (INR list-rate sheet) |
| R-017 | India volume tiers: utility list rate applies 0–25M messages/month; authentication list rate 0–750k/month (lower tiers above). | INR volume-tier sheet, same page |
| R-018 | A separate **"AI Providers" pricing policy** (effective 16 Feb 2026, updated 12 May 2026) applies to AI providers; the Oct 2026 service-message update does not apply to them. Whether our Support agent counts is **UNKNOWN — needs check**. | https://developers.facebook.com/docs/whatsapp/pricing |
| R-019 | Templates must be categorised authentication/marketing/utility; they are **reviewed automatically** on create/edit; WhatsApp Manager says review "can take up to 24 hours"; only `APPROVED` templates can be sent; status webhook `message_template_status_update`. | https://developers.facebook.com/docs/whatsapp/business-management-api/message-templates |
| R-020 | Template caps: 100 creations/hour per account; **250 templates** if the portfolio is unverified; **up to 6,000** if verified with ≥1 number with an approved display name. | same; https://developers.facebook.com/docs/whatsapp/overview/business-accounts |
| R-021 | Messaging limits (unique users outside a service window, moving 24 h): start **250**; **2,000** after a scaling path such as **business verification** (or 2,000 delivered unique messages in 30 days with high-quality templates); then 10k → 100k → unlimited automatically. | https://developers.facebook.com/docs/whatsapp/messaging-limits |
| R-022 | **Opt-in** required before messaging: must clearly say the person is opting in, name the business, and comply with law; any method (web, SMS, IVR, paper); separate opt-in per category recommended; clear opt-out must be provided and honoured. | https://developers.facebook.com/docs/whatsapp/overview/getting-opt-in |
| R-023 | Chatwoot connection (manual flow): needs a Meta app, **Phone Number ID**, **WhatsApp Business Account ID**, a **permanent System-User token** with `whatsapp_business_messaging` + `whatsapp_business_management`, and the **App Secret**; Chatwoot sets up the webhook (fallback: paste its Webhook URL + Verification Token in Meta, subscribe `messages`). Approved templates sync automatically (needs the management permission). A "Quick setup with Meta" (embedded signup) option also exists. | https://www.chatwoot.com/hc/user-guide/articles/1756799850-how-to-setup-a-whats_app-channel-manual-flow ; https://developers.chatwoot.com/self-hosted/configuration/features/integrations/whatsapp-embedded-signup |

## 3. Anthropic (models, API, Agent SDK)

| ID | Fact | Source |
|---|---|---|
| R-024 | Latest models and API IDs: **Claude Opus 5.6 `claude-opus-5-6`**, **Claude Sonnet 5.6 `claude-sonnet-5-6`**, **Claude Haiku 5.5 `claude-haiku-5-5`**; also Claude Fable 5.2 `claude-fable-5-2` (top tier). Dateless IDs are pinned snapshots. All: 1M context, 128K max output. | https://platform.claude.com/docs/en/about-claude/models/overview |
| R-025 | Base prices per million tokens (input / output): Opus 5.6 **$4 / $20**; Sonnet 5.6 **$2 / $10**; Haiku 5.5 **$0.10 / $0.50** for prompts ≤100k tokens (**$0.50 / $2.50** above 100k); Fable 5.2 $8 / $40. Batch API −50%. Cache reads 0.05× base on Opus/Sonnet 5.6, 0.1× on Haiku 5.5. | https://platform.claude.com/docs/en/about-claude/pricing |
| R-026 | `inference_geo: "us"` costs 1.1×; default global routing is standard price. No free tier; minimum credit purchase $5. | same |
| R-027 | Messages API tool use: define client tools with `name`, `description`, `input_schema`; model returns `stop_reason: "tool_use"` + `tool_use` blocks; app returns `tool_result`. `tool_choice` (auto / any / tool / none, `disable_parallel_tool_use`), `strict: true` for schema-exact calls. Tool definitions add input tokens (e.g. ~285 system tokens on Opus/Sonnet 5.6). | https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview |
| R-028 | Claude Agent SDK (Python): package **`claude-agent-sdk`** (`pip install claude-agent-sdk`), Python ≥3.10; current PyPI version **0.2.205** (uploaded 2026-12-24). | https://code.claude.com/docs/en/agent-sdk/quickstart ; https://pypi.org/project/claude-agent-sdk/ |
| R-029 | The SDK **runs the Claude Code binary**; platform wheels **bundle a native Claude Code binary**; a source-dist install has none and needs Claude Code on `PATH` (or `cli_path`). → pin the SDK version (and binary) in the container. | https://code.claude.com/docs/en/agent-sdk/overview ; quickstart |
| R-030 | Tool control in `ClaudeAgentOptions`: `tools` = which built-in tools exist; `allowed_tools` only **auto-approves** (does not restrict); `disallowed_tools` with a bare name (e.g. `"Bash"`) removes it from context; `setting_sources=[]` stops loading filesystem settings (Python SDK ≥0.1.60); `strict_mcp_config=True` ignores project/user MCP servers; custom tools via `@tool` + `create_sdk_mcp_server()`, named `mcp__<server>__<tool>`. Whether `tools=[]` disables all built-ins is not stated explicitly → **needs a test**; documented fallback is listing every built-in in `disallowed_tools`. | https://code.claude.com/docs/en/agent-sdk/python |
| R-031 | Terms: use of the Agent SDK is governed by **Anthropic's Commercial Terms of Service** (components may carry their own LICENSE; PyPI metadata says MIT). Auth must be by **API key**; third-party products may not offer claude.ai login/rate limits without approval. Branding: may not call the product "Claude Code". | https://code.claude.com/docs/en/agent-sdk/overview ; https://www.anthropic.com/legal/commercial-terms |

## 4. n8n Sustainable Use License

| ID | Fact | Source |
|---|---|---|
| R-032 | Allowed: use/modify "only for your own internal business purposes or for non-commercial or personal use"; distribute only free of charge for non-commercial purposes; must not remove licence notices. Files with `.ee.` need an n8n Enterprise License. | https://github.com/n8n-io/n8n/blob/master/LICENSE.md |
| R-033 | FAQ — **can**: run your business with it; build automations for clients on your instance if they cannot create/edit them; use it behind the scenes in your product; run several instances. **Cannot**: host n8n as a service for clients to build workflows; let external users build/configure workflows (UI, API, MCP or AI agent); fork into a competing product; white-label; use licence-key enterprise features without a licence. | https://docs.n8n.io/n8n-community-license/community-license/license-faq.md |

## 5. Transactional email providers (SPF/DKIM/DMARC)

| ID | Provider | Free tier | Paid price | Notes | Source |
|---|---|---|---|---|---|
| R-034 | Amazon SES | New AWS accounts: up to $200 Free Tier credits (6-month free plan) | **$0.10 / 1,000** à la carte; plans $0.16 (Essentials) / $0.22 / $0.23 per 1,000 | Dedicated IP $24.95/month | https://aws.amazon.com/ses/pricing/ |
| R-035 | Amazon SES | — | — | Available in **Asia Pacific (Mumbai) `ap-south-1`** incl. SMTP; Easy DKIM; new accounts start in sandbox: **200 emails/24 h, 1/s** (adjustable) | https://docs.aws.amazon.com/general/latest/gr/ses.html |
| R-036 | Resend | 3,000/month, 100/day, 3 domains | Pro $20/month for 50k; overage $0.90 / 1,000 | — | https://resend.com/pricing |
| R-037 | Postmark | 100/month (developer) | Basic $15/month for 10k; extra $1.80 / 1,000 | — | https://postmarkapp.com/pricing |
| R-038 | Zoho ZeptoMail | First credit free (1 credit = 10,000 emails) | Per-credit price **UNKNOWN — needs check** (official page loads it dynamically) | Credits valid 6 months; **India (IN) data centre** | https://www.zoho.com/zeptomail/pricing.html |

**Recommendation:** Amazon SES in `ap-south-1` (Mumbai) — lowest official price (R-034), Indian region (R-035), DKIM built in; request production access early (sandbox limit R-035). Fallback if AWS is not wanted: ZeptoMail (India DC, R-038) once its INR price is confirmed. SPF/DKIM/DMARC DNS records are set at our DNS provider either way.

## 6. Telegram Bot API (owner alerts)

| ID | Fact | Source |
|---|---|---|
| R-039 | Bots message users **at no cost** by default. Limits: ~**1 message/second per chat** (bursts then 429), **20 messages/minute in a group**, ~**30 messages/second** bulk overall (paid broadcasts above that). | https://core.telegram.org/bots/faq |
| R-040 | `sendMessage` text: **1–4096 characters** after entity parsing. Current version Bot API 10.5 (22 Nov 2026). | https://core.telegram.org/bots/api |

## 7. India rules affecting the console

| ID | Fact | Source |
|---|---|---|
| R-041 | DPDP Rules 2025 notified as **G.S.R. 846(E), 13 Nov 2025** (PIB says 14 Nov). Commencement: Rules 1, 2, 17–21 (Data Protection Board) immediately; **Rule 4 (Consent Managers) after one year** (Nov 2026); **Rules 3, 5–16, 22, 23 (notice, security, breach, retention, rights, children, transfers) after 18 months → ≈13 May 2027**. | https://static.pib.gov.in/WriteReadData/specificdocs/documents/2025/nov/doc20251117695301.pdf ; gazette text (mirror) https://dpdpa.com/DPDP_Rules_2025_English_only.pdf |
| R-042 | Obligations relevant to an ops tool (from May 2027): reasonable security incl. access control, **logs and monitoring**, and **retain logs/personal data one year** for breach investigation (Rule 6); breach: inform affected people without delay and the Board with a detailed report **within 72 hours** (Rule 7); separate, clear consent notice; published contact for data queries. | gazette text (R-041); PIB backgrounder (R-041) |
| R-043 | Penalties: up to **₹250 crore** (security safeguards failure); up to ₹200 crore (breach not notified / children); up to ₹50 crore (other). | PIB backgrounder (R-041) |
| R-044 | MeitY consulted in Jan 2026 on **shortening** the 18-month timeline (esp. Significant Data Fiduciaries); final status **UNKNOWN — needs check** in the official Gazette (meity.gov.in / egazette not reachable from this session). | https://chambers.com/articles/meity-plans-to-cut-short-dpdp-compliance-timeline-and-notify-cross-border-restrictions-for-sdfs (secondary) |
| R-045 | **GST TCS, CGST Act s.52**: an e-commerce operator (not acting as agent) collects TCS at a rate "not exceeding one per cent" on the **net value of taxable supplies** made through it by other suppliers where it collects the consideration (net = supplies in the month − returns in the month, excluding s.9(5) services); deposit within **10 days after month end**; monthly statement (GSTR-8) within 10 days. | https://taxinformation.cbic.gov.in/content/html/tax_repository/gst/acts/2017_CGST_act/active/chapter10/section52_v1.00.html |
| R-046 | Rate: Notification **15/2024-Central Tax (10 Jul 2024)** changed CGST TCS from "half per cent" to **0.25%** → total **0.5%** (0.25% CGST + 0.25% SGST/UTGST, or 0.5% IGST — the IGST/SGST notifications were not fetched: **needs check**). | https://gstcouncil.gov.in/sites/default/files/2024-09/central-tax-15-2024-11072024.pdf |
| R-047 | **Income-tax TDS on e-commerce (old s.194-O)**: under the Income-tax Act 2025 it sits in **s.393(1) Table Sl. 8(v) from 1 Apr 2026**; rate **0.1% of gross amount** of sale/service; 5% if the participant gives no PAN/Aadhaar; exemption for individual/HUF participants with gross amount ≤ ₹5 lakh who give PAN/Aadhaar. Official PDF blocked (403); facts from secondary summaries → **needs check** with the CA. | https://www.incometaxindia.gov.in/documents/d/guest/tds-tcs-recent-reforms-provisions-pdf (blocked); https://cleartax.in/s/section-393-of-income-tax-act (secondary) |
| R-048 | **Google Play refunds** for in-app purchases/subscriptions are issued in **Play Console → Order management** ("Refund orders"); partial refunds are web-only, for IAP/subscriptions; full refunds cannot be reversed; for subscriptions "refund and revoke" vs "refund only"; the Play Developer API has subscription revoke/refund endpoints. | https://support.google.com/googleplay/android-developer/answer/2741495 |

---

## Decisions this supports

- **Chatwoot CE (`v4.21.0-ce` image, pinned)** with our own Support agent via Agent Bot webhooks; no Captain AI, no `enterprise/` code in production (R-001–R-003, R-006–R-009). Budget **≥4 GB RAM + 4 cores for Chatwoot alone** plus Postgres/Redis/Sidekiq → likely a **separate server** from the four live apps unless M6 measurements say otherwise (R-004, R-005).
- **WhatsApp costs are now non-zero for support**: plan for 1,000 free service messages/number/month, then ₹0.115 each; utility in-window also ₹0.115; marketing ₹0.8631 (R-014, R-016). The console's cost meter must count by category; keep a payment method on file (R-014).
- **Business verification early** to reach 2,000/day and 6,000 templates; store opt-in proof per customer and category, and honour opt-outs (R-020–R-022).
- **Default models as settings**: Haiku 5.5 for routing/classification, Sonnet 5.6 for drafts/Support, Opus 5.6 only for hard reviews; use Batch for nightly jobs (R-024–R-026).
- **Agent SDK only for Support/Dev-triage**, pinned `claude-agent-sdk` version in the container, API-key auth, built-ins removed via `tools`/`disallowed_tools`, `setting_sources=[]`, `strict_mcp_config=True`, custom tools only; add a test proving no built-in tool is callable (R-028–R-031).
- **n8n allowed only for internal automations**; never expose workflow building to customers/sellers (R-032, R-033).
- **Email: Amazon SES Mumbai** with SPF/DKIM/DMARC; **alerts: Telegram bot** (free, rate-limit to ≤1 msg/s per chat, 4096-char cap) (R-034, R-035, R-039, R-040).
- **Finance module computes**: GST TCS 0.5% on net taxable supplies per seller per month (+ GSTR-8 data, deposit by the 10th) and income-tax TDS 0.1% on gross (5% without PAN/Aadhaar); **refunds of Play purchases are recorded, not executed** — staff do them in Play Console (R-045–R-048). DPDP: 1-year log retention, 72-hour breach workflow and masking are design requirements before May 2027 (R-041–R-043).

## Unknowns

- R-010: Agent Bot availability in the CE image — test in M1.
- R-018: whether Meta's "AI Providers" pricing policy applies to our AI-assisted support replies.
- R-030: whether `tools=[]` fully disables built-in tools in the pinned SDK version — test.
- R-038: ZeptoMail official per-credit price (INR).
- R-044: whether MeitY has shortened the DPDP 18-month timeline (one secondary source mentions 13 Mar 2027 for ss. 9–10; not verified).
- R-046: IGST/SGST TCS notifications for the 0.5% total — confirm with CA.
- R-047: exact text of Income-tax Act 2025 s.393 (e-commerce TDS), thresholds and whether TCS/TDS apply to astrologer/service payouts — confirm with CA.
- Chatwoot real RAM/CPU on our load, and Meta display-name review time: measure/observe in M1.
