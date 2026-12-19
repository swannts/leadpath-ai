# Business Requirements

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-BR` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [PRD.md](./PRD.md) · [stakeholder-analysis.md](./stakeholder-analysis.md) · [requirements-traceability.md](./requirements-traceability.md) |

## 1. Purpose & Discovery Context

This document captures **why** LeadPath AI must exist by linking simulated customer pain points (`BP-*`) to measurable business objectives (`BO-*`) and operational success metrics (`SM-*`).

> [!IMPORTANT]
> **Simulated Discovery Input:** The initial customer profile (**UrbanNest Properties**, Dhaka, Bangladesh — 120 employees, 50 sales reps, 5 sales managers, 3 branches, 5,000 monthly leads, 100,000 legacy customer records, \$100/month initial infra budget) is a simulated enterprise scenario used to ground requirements discovery. All baseline metrics are currently `TBD (Unmeasured)`.

### FDE Concept Note: Outcome-First Requirements
- **What it is:** Separating business problems and measurable outcomes from software features.
- **Why it matters:** Stakeholders often ask for solutions ("build us an AI chatbot") instead of describing the pain ("we lose inquiries after 7 PM on Facebook"). Anchoring every feature to a `BP-*` and `BO-*` prevents scope bloat.
- **How it applies here:** Every functional requirement in [functional-requirements.md](./functional-requirements.md) traces back to at least one objective below.
- **Alternatives considered:** Feature-list backlog (faster to write, high risk of building unused features) vs. OKR-driven discovery (slower upfront, directly testable ROI).
- **Trade-off:** Requires upfront alignment with business owners before technical design begins.
- **How to validate:** Review each `BP-*` and `BO-*` with real estate sales leaders during customer discovery interviews and collect 30 days of pre-launch baseline data.

## 2. Business Problems (`BP-*`)

| ID | Problem Title | Current-State Impact (UrbanNest Scenario) | Severity | Primary Evidence Type |
| :--- | :--- | :--- | :--- | :--- |
| `BP-001` | Duplicate customer records | Same buyer exists across Excel sheets, Facebook, WhatsApp, and branch lists; reps waste calls and create conflicting quotes. | Critical | Simulated input (`ASM-001`) |
| `BP-002` | Lost customer inquiries | Messages arriving via Facebook, WhatsApp, email, phone, and website are tracked manually and frequently dropped. | Critical | Simulated input (`ASM-001`) |
| `BP-003` | Manual lead assignment | Managers distribute 5,000 monthly leads via spreadsheets/chat, causing slow response times and perceived unfairness. | High | Simulated input (`ASM-001`) |
| `BP-004` | Missed follow-ups | No systematic reminders or overdue escalation; hot buyers go cold without scheduled callbacks or site visits. | Critical | Simulated input (`ASM-001`) |
| `BP-005` | Poor sales visibility | Leadership cannot see real-time pipeline value, conversion bottlenecks, or branch performance across 3 locations. | High | Simulated input (`ASM-001`) |
| `BP-006` | Inconsistent customer communication | Reps use ad-hoc personal WhatsApp/phone scripts with no shared history, templates, or compliance tracking. | High | Simulated input (`ASM-001`) |
| `BP-007` | Manual reporting | Sales managers spend hours consolidating Excel sheets each week for executive updates. | Medium | Simulated input (`ASM-001`) |
| `BP-008` | Inefficient lead qualification | 50 reps spend equal time on low-intent inquiries and high-budget ready buyers due to lack of structured qualification. | High | Simulated input (`ASM-001`) |
| `BP-009` | Lack of employee accountability | Ownership changes, call logs, and missed SLAs have no immutable audit trail, limiting fair coaching and incentives. | High | Simulated input (`ASM-001`) |
| `BP-010` | Institutional knowledge loss on turnover | When a sales rep resigns, their personal phone contacts, chat history, and buyer preferences leave the company. | Critical | Simulated input (`ASM-001`) |

## 3. Business Objectives (`BO-*`)

| ID | Objective Statement | Addresses | Target Release | Priority |
| :--- | :--- | :--- | :--- | :--- |
| `BO-001` | Establish a single, multi-tenant, deduplicated system of record for contacts, leads, deals, and interaction history. | `BP-001`, `BP-006`, `BP-010` | Release 1 | Must Have |
| `BO-002` | Capture and automatically route incoming leads from core digital channels within 60 seconds with zero silent drops. | `BP-002`, `BP-003` | Release 1 (core/web/import), Release 4 (FB/WA full) | Must Have |
| `BO-003` | Enforce follow-up discipline through activities, reminders, SLA timers, and overdue manager escalation. | `BP-004`, `BP-009` | Release 1 (tasks/reminders), Release 3 (auto escalation) | Must Have |
| `BO-004` | Improve sales conversion and rep productivity via structured pipelines, real estate property matching, and AI-assisted qualification. | `BP-008`, `BP-004` | Release 1 (pipelines/RE), Release 2 (AI) | Must Have |
| `BO-005` | Deliver real-time, role-scoped pipeline, conversion, branch, and rep performance analytics without manual spreadsheets. | `BP-005`, `BP-007` | Release 1 (core), Release 2 (NL analytics) | Should Have |
| `BO-006` | Centralize multi-channel communication history and opt-out governance so customer knowledge stays inside the organization. | `BP-006`, `BP-010` | Release 1 (log/email), Release 4 (WA/FB/SMS) | Should Have |
| `BO-007` | Operate safely as a commercially viable B2B SaaS with strict tenant isolation, RBAC, auditability, and Bangladesh data protection readiness. | `BP-009`, `BP-010` | Release 1 (isolation/RBAC/audit), Release 5 (billing/SSO) | Must Have |
| `BO-008` | Maintain an economically viable infrastructure footprint (initially near \$100/month for pilot) with clear scaling tiers. | All | Release 1–5 | Must Have |

## 4. Success Metrics (`SM-*`)

> [!WARNING]
> All baseline figures below are **unmeasured** (`TBD`). Do not report targets as achieved results or use invented baselines in executive decks.

| ID | Metric Name | Mathematical Definition | Required Data | Baseline | Proposed Target | Measurement Period | Owner | Linked BO | Known Limitations |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SM-001` | Duplicate record reduction | `1 - (Duplicate_Rate_Post / Duplicate_Rate_Pre)` where `Duplicate_Rate = duplicate_contact_pairs / total_contacts` | Pre-migration Excel audit; post-launch dedupe detection log | `TBD` | **90% reduction** | 90 days post-Release 1 go-live | CRM Operations Lead | `BO-001` | Different spellings of Bangla/English names or shared family phone numbers may inflate false positives/negatives. |
| `SM-002` | Manual data entry reduction | `1 - (Avg_Manual_Minutes_Per_Lead_Post / Avg_Manual_Minutes_Per_Lead_Pre)` | Time-motion study (sample of 10 reps) + UI telemetry | `TBD` | **80% reduction** | 60 days post-Release 2 | Sales Ops Manager | `BO-002`, `BO-004` | Phone-first leads still require brief manual call notes unless call transcription is enabled. |
| `SM-003` | Follow-up completion rate | `(Follow_Up_Activities_Completed_On_Time / Total_Due_Follow_Up_Activities) * 100` | Activity table timestamps (`due_at`, `completed_at`, `status`) | `TBD` | **>= 95%** | Rolling 30 days | Sales Managers | `BO-003` | Reps may game metrics by marking tasks complete without meaningful outreach unless paired with outcome verification. |
| `SM-004` | Relative sales conversion lift | `((Conversion_Rate_Post - Conversion_Rate_Pre) / Conversion_Rate_Pre) * 100` where `Conversion_Rate = won_deals / qualified_leads` | Historical deal closures (6–12 mo) vs. CRM won deals | `TBD` | **+15% relative** | 180 days post-launch | Head of Sales | `BO-004` | Real estate sales cycles in Dhaka often span 3–9 months; seasonality and ad spend changes confound attribution. |
| `SM-005` | Reporting effort reduction | `1 - (Manager_Hours_Reporting_Per_Week_Post / Manager_Hours_Reporting_Per_Week_Pre)` | Weekly manager time survey + scheduled report logs | `TBD` | **90% reduction** | 30 days post-Release 1 | Head of Sales | `BO-005` | Ad-hoc executive questions outside standard dashboards may still require manual export. |
| `SM-006` | Lead assignment latency | `median & p95 (assigned_at - captured_at)` for eligible incoming leads | Lead event timestamps (`captured_at`, `assigned_at`) | `TBD` | **p95 <= 60 seconds** | Continuous (24h rolling) | Platform Operations | `BO-002` | Excludes leads captured outside business hours if tenant policy pauses assignment overnight (see `OQ-004`). |
| `SM-007` | Zero cross-tenant leakage | Count of verified unauthorized cross-tenant read/write/AI-retrieval events | Security audits, automated isolation tests, incident log | `0` (design goal) | **0 incidents** | Continuous | Security Owner | `BO-007` | Detection requires comprehensive audit logging and adversarial testing. |
| `SM-008` | Pilot infra cost ratio | Total monthly cloud + third-party infra spend (excluding pass-through WhatsApp/SMS fees) for 1 pilot tenant | Cloud billing exports | `N/A` (greenfield) | **<= \$100/month** *(pilot target)* | Monthly | Engineering Owner | `BO-008` | Excludes LLM API token overages and Meta WhatsApp per-message charges unless capped. See `RISK-001`. |

## 5. Core Domain vs. Real Estate Vertical Separation

LeadPath AI separates **industry-independent CRM capabilities** from the **real estate vertical extension**:

- **Core CRM (reusable across B2B/B2C industries):** Identity & Access Management, Organization & Multi-Tenancy, Contact Management, Lead Management, Sales Pipeline & Deals, Activity & Task Management, Communication Management, Workflow Automation, Analytics & Reporting, Subscription & Billing, Platform Administration, and generic AI assistant/summarization patterns.
- **Real Estate Vertical Module (`RE`):** Property catalog & inventory categories, unit availability status, buyer budget & location/size preferences, automated property-to-lead matching, site visit scheduling, unit booking/reservation management, and property ownership/listing relationships.

**Justification:** Real estate is the initial beachhead market (Dhaka, Bangladesh), but keeping `RE` decoupled via module entitlements allows future verticals (e.g., education admissions, automotive, healthcare clinics) without rewriting core CRM workflows.

## 6. Commercial & Budget Constraint Reality Check

UrbanNest's simulated **\$100/month initial infrastructure budget** is realistic for a single-tenant-equivalent **pilot / Release 1 MVP** (120 employees, 5,000 leads/month, 100,000 contacts). It is **not** sufficient for:
- Long-term multi-tenant targets (1,000 organizations, 50,000 users, 10M contacts, 1M monthly leads, 99.9% HA multi-region availability).
- Uncapped LLM token usage or Meta WhatsApp per-message delivery charges.

See [non-functional-requirements.md](./non-functional-requirements.md) for the explicit separation between **Initial Deployment Capacity** and **Long-Term Target Capacity**.
