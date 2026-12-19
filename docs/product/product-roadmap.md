# Product Roadmap & Prioritization

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-MAP` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [functional-requirements.md](./functional-requirements.md) · [business-requirements.md](./business-requirements.md) · [PRD.md](./PRD.md) |

## 1. Prioritization Framework (MoSCoW)

- **Must Have (M):** Non-negotiable for the target release; without it, the product fails security, core value, or tenant isolation.
- **Should Have (S):** High-value capability expected soon; temporary manual workaround exists if slipped.
- **Could Have (C):** Desirable differentiator included only if time and budget permit.
- **Won't Have (W):** Explicitly excluded from the current release to prevent scope creep.

## 2. Recommended Release 1 Vertical Slice *(End-to-End Customer Value First)*

Before building all of Release 1 broadly, validate one thin **end-to-end vertical slice** that solves UrbanNest's highest-pain daily loop:

```mermaid
flowchart LR
    VS1["Website / Manual Lead Capture"] --> VS2["Normalize Phone & Dedupe Contact"]
    VS2 --> VS3["Round-Robin Auto-Assign <= 60s"]
    VS3 --> VS4["Mobile Call Log + Next Follow-Up"]
    VS4 --> VS5["Match Available Property & Schedule Site Visit"]
    VS5 --> VS6["Convert to Deal & Exclusive Unit Hold"]
    VS6 --> VS7["Live Manager Pipeline & Lead Dashboard"]
```

**Why this slice matters (FDE Principle):** Shipping this loop end-to-end to 5 champion sales reps proves the core value proposition (*zero lost inquiries, no duplicates, faster assignment, no double-booked units, live manager visibility*) within weeks rather than months—before spending engineering cycles on complex workflow builders or AI features.

## 3. Five-Stage Delivery Roadmap

| Release | Theme | Key Capabilities Included | Exit Criteria / Business Outcome | Explicit Out-of-Scope (W) |
| :--- | :--- | :--- | :--- | :--- |
| **Release 1** | **Core CRM Foundation** | Multi-tenant orgs, branches/teams, RBAC, IAM (auth/verify/reset/sessions/suspend/ownership transfer), Contacts (dedupe, merge, CSV 100k import, consent/opt-out), Leads (manual, web webhook, sources, round-robin, qualification, convert, disqualify, history), Pipelines & Deals (Kanban, forecast), Activities (tasks, meetings, mobile call log, notes, reminders, overdue flags), Basic Real Estate module (`FR-RE-001`–`008`), Core Analytics (`FR-ANL-001`–`004`, `010`–`012`), Audit logs, Feature flags, Tier 1 infra (<= \$100/mo). | Pilot tenant migrated off Excel; `SM-001` (dedupe), `SM-003` (follow-ups), `SM-005` (reporting), `SM-006` (<= 60s routing) actively measured; **0** cross-tenant leaks (`SM-007`). | Full workflow builder, LLM AI features, Meta FB/WA live sync, automated billing/Stripe/bKash, Enterprise SSO, native mobile apps. |
| **Release 2** | **AI-Assisted CRM** | AI Lead Qualification (`AI-LEAD-001`), Intent Classification (`AI-INTENT-001`), Structured Extraction (`AI-EXTRACT-001`), Reply Drafting with HITL (`AI-REPLY-001`), Conversation Summarization (`AI-SUMM-001`), Knowledge Assistant (`AI-KB-001`), Document Intelligence (`AI-DOC-001`), Next-Best-Action (`AI-NBA-001`), Full AI Governance (`AI-GOV-001`–`006`), Sales Targets (`FR-PIPE-011`), Bangla UI localization (`NFR-I18N-001`), MFA rollout. | Measured drop in manual entry (`SM-002`); 0% ungrounded pricing/unit claims; golden EN/BN/Banglish eval suite passing. | Autonomous AI sending messages or changing prices; fine-tuning models on tenant data. |
| **Release 3** | **Workflow Automation** | Event & scheduled triggers (`FR-WF-001`–`002`), condition builder, multi-step workflows, approval workflows (discounts/holds), execution logs, retries/DLQ, dedupe & loop caps, versioning, quotas (`FR-WF-003`–`012`), automated overdue escalations (`FR-ACT-010`), scheduled email reports (`FR-ANL-009`), AI workflow draft helper (`AI-WF-001`). | Repetitive manual manager escalations and approval threads eliminated with full audit history. | Arbitrary custom code execution inside workflows; external marketplace plugins. |
| **Release 4** | **Enterprise Integrations** | Official WhatsApp Cloud API (24h window + templates + delivery tracking), Facebook Lead Ads `leadgen` webhook + Graph fetch, unified inbox (`FR-COMM-006`), email two-way sync, SMS gateway adapter (Bangladesh + Bangla Unicode cost tracking), Google/Microsoft Calendar sync, optional telephony click-to-call (`INT-TEL-001`). | Unified omnichannel inbox live; Meta App Review approved; zero lost social inquiries (`BP-002`). | Unofficial/scraping WhatsApp bots (violates Meta ToS). |
| **Release 5** | **Advanced SaaS & Enterprise Capabilities** | Commercial Subscription & Billing (`FR-BILL-001`–`013`: plans, trials, upgrades/downgrades, local BD + Stripe gateways, invoices, refunds, dunning/grace, read-only post-cancel export), Enterprise SSO (`FR-IAM-011`), NL Business Analytics (`AI-ANL-001`), full Platform Admin & Incident Console (`FR-ADM-001`–`009`), Tier 2 horizontal scale hardening (1,000 orgs, 99.9% HA). | Self-serve commercial onboarding, automated recurring billing, enterprise security sign-off, Tier 2 readiness validated. | Real estate ERP accounting, tax filing, payroll, legal deed management. |

## 4. Roadmap Dependency Visualization

```mermaid
flowchart LR
    R1["Release 1: Core CRM + RE + Multi-Tenancy"] --> R2["Release 2: AI-Assisted CRM (HITL)"]
    R1 --> R3["Release 3: Workflow Automation"]
    R1 --> R4["Release 4: Omnichannel Integrations (WA/FB/Email)"]
    R2 --> R4
    R3 --> R5["Release 5: Billing, SSO & Tier 2 Scale"]
    R4 --> R5
```

> [!TIP]
> **Parallel Track Note:** Start **Meta Business Verification & App Review** (`INT-META-001`, `INT-WA-001`) and **Bangladesh legal review** (`SH-010`) during Release 1 so external bureaucratic lead times do not stall Release 4 or commercial launch.
