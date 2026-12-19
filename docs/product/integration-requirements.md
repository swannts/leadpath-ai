# External Integration Requirements

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-INT` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [functional-requirements.md](./functional-requirements.md) · [business-rules.md](./business-rules.md) · [risks-and-assumptions.md](./risks-and-assumptions.md) |

## 1. Integration Architecture Principle

All external vendors must sit behind **provider-agnostic adapters** so LeadPath AI avoids vendor lock-in, isolates tenant API credentials securely, handles retries/rate limits centrally, and degrades gracefully during third-party outages.

## 2. Integration Register (`INT-*`)

| ID | External System | Purpose | Direction | Target Release | Key Verified Platform Constraints *(Checked Dec 2026)* | Auth / Security | Failure & Retry Policy | Cost Impact | Linked FR |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `INT-WEB-001` | Website Inquiry Forms / REST Webhook | Capture buyer inquiries directly from tenant websites & landing pages | Inbound | R1 (Must) | Must support CORS/origin controls, anti-spam verification, and idempotency keys | Tenant-scoped API key / HMAC signature | Queue async; reject malformed payloads with 4xx; return 200 on duplicate event ID | Minimal (infra only) | `FR-COMM-005`, `FR-LEAD-002` |
| `INT-EMAIL-001` | Email Provider (SMTP / API / IMAP sync) | Transactional emails (invites, resets, reminders, invoices) + optional customer mailbox sync | Bidirectional | R1 (out) / R4 (sync) | SPF/DKIM/DMARC verification required for tenant domains to prevent spam foldering | Encrypted API key / OAuth 2.0 | Exponential backoff on 429/5xx; hard bounce marks contact email invalid | Low (free tier available for pilot) | `FR-COMM-001`, `FR-ACT-005` |
| `INT-WA-001` | WhatsApp Cloud API (Meta Business Platform) | Real-time inbound/outbound customer messaging & template alerts | Bidirectional | R4 (Must for WA) | **Per-message billing** model (replaced conversation billing). **24-hour customer service window** for free-form replies; **first 1,000 service messages/phone/month free**, then market-based rate. **Utility templates billable from message #1** even inside the 24h window. Marketing & auth templates always billed on delivery. Click-to-WhatsApp ads open a **72-hour free entry point window**. | Meta Business Verification, system user token, webhook `X-Hub-Signature-256` | Verify HMAC; ack webhook <= 500ms; handle out-of-order status callbacks; block free-form outside 24h (`BR-COMM-001`) | Pass-through per-message fees billed by Meta (or BSP markup) | `FR-COMM-002`, `FR-COMM-010` |
| `INT-META-001` | Meta / Facebook Lead Ads API & Webhooks | Real-time capture of Facebook/Instagram Lead Gen form submissions | Inbound | R4 (Must for FB) | `leadgen` webhook sends **only `leadgen_id`, page ID, form ID** (no PII). Must immediately call Graph API `GET /{leadgen_id}` with Page Access Token. **Meta deletes lead data after 90 days.** Required permissions: `leads_retrieval`, `pages_show_list`, `pages_read_engagement`, `pages_manage_ads`, `pages_manage_metadata`. Production access requires **Business Verification + App Review + Privacy Policy & Data Deletion callback URLs**. | OAuth 2.0 + Page Access Token + webhook signature | Queue `leadgen_id` immediately; retry Graph fetch with backoff; alert admin on expired token or missed webhook | No direct Meta API fee for Lead Ads retrieval (ad spend separate) | `FR-COMM-003`, `FR-LEAD-002` |
| `INT-SMS-001` | Bangladesh / Int'l SMS Gateway | Transactional OTP/site-visit reminders & opted-in promotional SMS | Outbound (+ DLR webhook) | R4 (Could) | Local Bangladesh A2P SMS requires sender ID masking/registration per BTRC norms; Bangla Unicode SMS uses fewer chars per segment (~70 vs 160 GSM-7), increasing cost | Encrypted API key + sender ID | Retry transient gateway timeouts; never retry opt-out or invalid-number rejections | Per-SMS segment fee (pass-through or quota) | `FR-COMM-004` |
| `INT-CAL-001` | External Calendars (Google / Microsoft) | Two-way sync for meetings and site visits | Bidirectional | R4 (Could) | Requires OAuth scopes, incremental sync tokens, and conflict resolution rules | OAuth 2.0 | On revoked token, pause sync and prompt user reconnect; never delete CRM events silently | Free API quotas (standard use) | `FR-ACT-002`, `FR-ACT-009` |
| `INT-TEL-001` | Telephony / Click-to-Call | Auto-dial from browser/mobile and auto-log call duration/outcome | Bidirectional | R4/R5 (Could) | Local BD VoIP/IPTSP integration varies by vendor; call recording requires explicit consent disclosure | Webhook secret + API key | Fallback to manual call logging (`FR-ACT-003`) if provider offline | Vendor per-minute fees | `FR-ACT-003` |
| `INT-PAY-001` | Payment Gateways (Local BD e.g. SSLCommerz/bKash + Int'l e.g. Stripe) | SaaS subscription checkout, recurring billing, refunds, webhooks | Bidirectional | R5 (Must for commercial) | Never store raw card PANs; verify webhook authenticity cryptographically; handle async IPN callbacks idempotently | Signed webhooks + merchant credentials | Reconcile stuck payments via polling job; duplicate IPN returns 200 OK once (`NFR-REL-002`) | Gateway % transaction fees | `FR-BILL-007`, `FR-BILL-009` |
| `INT-AI-001` | LLM Model Provider API(s) | Power AI drafting, extraction, summarization, KB RAG, NL analytics | Outbound | R2 | Model version deprecations, rate limits, regional latency, token pricing changes | Encrypted API key, zero-data-retention / no-training terms | Timeout + bounded retry + circuit breaker; graceful fallback to non-AI CRM UI | Variable per-token spend (`NFR-COST-001`) | `AI-*` |

## 3. Compliance & Regulatory Verification Notes

- **Bangladesh Personal Data Protection Act, 2026 (Act No. 63 of 2026):** Gazetted April 10, 2026 (replacing Ordinance No. 61 of 2025, retroactively effective Nov 6, 2025). Core data fiduciary obligations—lawful consent, data subject rights (access, correction, deletion), security safeguards, processing records, and breach notification—are **currently active**. Provisions for mandatory Chief Data Officer appointment (Section 23) and formal complaints/administrative fines (Sections 31–35) follow a staged 18-month readiness window from Nov 2025 (earliest enforcement window around **May 2027**).
- **International Readiness:** Future international markets (e.g., EU/UK GDPR, UAE/India frameworks) reinforce the same design choices: explicit consent audit trail (`FR-CRM-011`), data deletion workflows (`BR-CRM-003`), cross-tenant isolation (`BR-TENANT-001`), and configurable regional data residency options.
- **Disclaimer:** This document is a product requirements summary, **not legal advice**. Confirm production compliance obligations with qualified Bangladesh legal counsel (`SH-010`) before public commercial launch.

## 4. Partial Failure & Outage Handling Checklist

- **Webhook replay safety:** Deduplicate every inbound event using provider event ID.
- **Out-of-order delivery:** Message statuses (`Sent` < `Delivered` < `Read`) must only advance forward unless marked `Failed`.
- **Expired OAuth tokens:** Surface clear banner in Admin Settings with 1-click reconnect; queue recoverable IDs where possible.
- **Third-party outage:** Core CRM (contacts, leads, pipeline, tasks, notes) must remain 100% operational even if Meta, SMS, or LLM providers are completely unreachable.
