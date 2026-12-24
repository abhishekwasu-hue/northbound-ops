# Open questions

Each question has a provisional default that the work follows until the owner answers.

| ID | Question | Provisional default | Status |
|---|---|---|---|
| Q-001 | The repo was created **public**. Company ops design should be private. | Owner switches it to private in GitHub settings; nothing secret is committed either way. | open |
| Q-002 | Separate server or the existing VPS? | Decide from measurements (`docs/RESOURCE_PLAN.md`); until then build to run on either. | open |
| Q-003 | Digital Product Marketplace has no repo yet. | Its handoff file is a "build from day one" spec; the console uses the mock adapter. | open |
| Q-004 | Console domain/subdomain and TLS. | A subdomain of the company domain chosen by the owner; reuse the kundli nginx/certbot pattern. | open |
| Q-005 | Ops employee identity and start date. | Role and SOPs ready; account created by the owner from the console. | open |
| Q-006 | AI key and monthly ₹ budget for agents. | Console works without a key ("paused — no key"); default cap set in settings, owner confirms. | open |
| Q-007 | WhatsApp Business account and verification status. | M3 builds email + web chat first; WhatsApp channel switched on after verification. | open |
| Q-008 | Job queue: the prompt says Redis; the kundli stack uses a Postgres queue. | Postgres `SKIP LOCKED` queue; Redis only inside the Chatwoot compose project (`docs/ARCHITECTURE.md`). | open |
| Q-009 | Refund/credit amount the employee may approve. | ₹500; above that, owner only (setting). | open |
| Q-010 | Where Chatwoot runs. | Separate server: Chatwoot alone needs ≥4 GB RAM and 4 cores (R-004), more than the existing VPS can spare. Console core may stay on the VPS if M6 measurement allows. | open |
| Q-011 | Final onboarding approve/reject. | Owner only. | open |
| Q-012 | When an output type may switch from draft to auto. | Error rate ≤2 % over ≥50 human-reviewed items. | open |
| Q-013 | Minimum eval pass rate to activate an agent version. | 90 %, and never lower than the active version. | open |
| Q-014 | Should products accept new keys through a rotate endpoint? | v1: the new key is installed manually from the product's env; a rotate endpoint is optional. | open |
| Q-015 | Key overlap window during rotation. | 7 days (console setting). | open |
| Q-016 | How churn/win-back messages reach users. | Console gets pseudonymous ids only; the contact is resolved at send time after approval (decided in M5). | open |
| Q-017 | Are kundli vastu experts a consult role? | Yes, role `vastu_expert`. | open |
| Q-018 | Queues for BagMitra market-link registrations / ATP strategy creators? | Out of scope for v1. | open |
| Q-019 | Which flags the console may kill. | Only money-taking flags each product marks `killable`; ATP trading controls never. | open |
| Q-020 | Ops-API rate limits. | 60/min, 5,000/day per key; kill switch 10/min. | open |
| Q-021 | Source of Play reviews. | Google Play Developer Reply-to-Reviews API, read-only service account, M5; research ID to be added. | open |
| Q-022 | May the CA edit compliance dates/finance sheets? | CA may edit compliance items and upload sheets; every edit audited; no approvals. | open |
| Q-023 | How long to retain finance, tax and audit records? | Keep (no purge) until the CA advises (REQUIRES CHECK). | open |
