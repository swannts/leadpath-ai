# Stakeholder Analysis

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-SH` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [user-personas.md](./user-personas.md) · [business-requirements.md](./business-requirements.md) · [open-questions.md](./open-questions.md) |

## 1. Stakeholder Register (`SH-*`)

| ID | Stakeholder Group | Type | Primary Interest | Key Concerns | Power | Interest | Engagement Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `SH-001` | Tenant Executive / Managing Director (UrbanNest) | Internal (Customer) | Revenue lift, pipeline visibility, employee accountability, ROI | Cost predictability, data ownership, fast time-to-value | High | High | Manage closely; monthly executive reviews & sign-off on `BO-*` |
| `SH-002` | Organization Admin / IT Lead (UrbanNest) | Internal (Customer) | Smooth onboarding, user access, Excel migration, security | Low admin overhead, safe offboarding, integration reliability | High | High | Manage closely; involve in RBAC, migration, and SSO decisions |
| `SH-003` | Sales Managers (5 managers across 3 branches) | Internal (Customer) | Fair lead assignment, SLA adherence, coaching, automated reports | Adoption friction, rep gaming of metrics, cross-branch visibility | High | High | Manage closely; co-design assignment rules and dashboards |
| `SH-004` | Sales Representatives (50 reps) | Internal (Customer) | Closing more deals with less manual data entry | Big-brother micromanagement, slow mobile UX, losing commission credit | Medium | High | Keep informed & involve early; pilot with 5 champion reps first |
| `SH-005` | Marketing Team / Lead Gen Specialist | Internal (Customer) | Campaign attribution, FB/website lead capture, cost-per-qualified-lead | Duplicate leads distorting ad ROI, broken webhook alerts | Medium | Medium | Consult during integration discovery (`INT-META-*`, `INT-WEB-*`) |
| `SH-006` | Property Inventory / Operations Coordinator | Internal (Customer) | Accurate apartment/plot availability, preventing double-booking | Syncing offline reservation sheets with CRM bookings | Medium | Medium | Consult on `FR-RE-*` and booking lock rules |
| `SH-007` | End Customers / Property Buyers | External (Indirect) | Fast, accurate responses, relevant property options, privacy | Spam messages, repeated cold calls, wrong pricing from AI | Low | High | Indirectly protected via opt-out, dedupe, and AI approval rules |
| `SH-008` | LeadPath AI Project Owner / Founder | Internal (Product) | Commercially viable SaaS, clean domain model, FDE mastery | Over-scoping before PMF, infra cost blowup, security mistakes | High | High | Decision authority for all `OQ-*` and phase gates |
| `SH-009` | Platform Operations / Support Engineers | Internal (Vendor) | Reliable operations, fast incident triage, safe support access | Tenant leakage during debugging, noisy alerts, upgrade regressions | Medium | High | Define auditability, feature flags, and break-glass support rules |
| `SH-010` | Legal / Compliance Advisor (Bangladesh & Int'l) | External / Advisory | Compliance with Bangladesh Personal Data Protection Act, 2026 | Consent records, deletion requests, cross-border data residency | High | Low | Consult before production launch & international expansion |
| `SH-011` | External Platform Providers (Meta, Email, SMS, AI, Payment) | External (Vendor) | Policy compliance, valid verification, paid usage | App Review rejection, API deprecation, rate limits, billing failures | High | Low | Monitor policy changes and isolate behind adapter interfaces |

## 2. Power / Interest Matrix

```mermaid
flowchart LR
    subgraph HPI["High Power, High Interest (Manage Closely)"]
        SH001["SH-001 Tenant Executive"]
        SH002["SH-002 Org Admin / IT"]
        SH003["SH-003 Sales Managers"]
        SH008["SH-008 Project Owner"]
    end
    subgraph HLI["High Power, Low Interest (Keep Satisfied)"]
        SH010["SH-010 Legal / Compliance"]
        SH011["SH-011 External Platforms"]
    end
    subgraph LHI["Low/Med Power, High Interest (Keep Informed)"]
        SH004["SH-004 Sales Reps"]
        SH007["SH-007 Property Buyers"]
        SH009["SH-009 Platform Support"]
    end
    subgraph LLI["Low/Med Power, Med Interest (Monitor & Consult)"]
        SH005["SH-005 Marketing Team"]
        SH006["SH-006 Property Ops"]
    end
```

## 3. Stakeholder Conflict Analysis

| Conflict | Stakeholders Involved | Root Tension | Proposed Resolution Strategy |
| :--- | :--- | :--- | :--- |
| Speed vs. Control | `SH-003` (Managers) vs. `SH-004` (Reps) | Managers want full logging and strict SLA timers; reps want minimal clicks to stay productive in the field. | Automate capture (webhooks, one-tap call outcomes) and reward timely updates in commission visibility. |
| Privacy vs. Convenience | `SH-007` (Buyers) & `SH-010` (Legal) vs. `SH-005` (Marketing) | Marketing wants broad WhatsApp/SMS follow-ups; buyers and data law require explicit consent and opt-out respect. | Enforce hard consent checks (`BR-COMM-002`) before outbound campaigns; never allow AI to bypass opt-out. |
| Custom Vertical vs. SaaS Reuse | `SH-001`/`SH-006` (Real Estate) vs. `SH-008` (Product Owner) | Real estate buyers want deep booking/inventory features; SaaS founder wants a horizontal CRM core. | Decouple core CRM from the `RE` vertical module (`FR-RE-*`) gated by tenant entitlements. |
| Low Pilot Cost vs. Enterprise Scale | `SH-001` (\$100/mo budget) vs. `SH-008` (1,000-tenant vision) | Building full HA distributed infrastructure day one blows the budget; ignoring multi-tenancy blocks scale. | Enforce logical multi-tenant isolation from day one, while deploying on lean single-region pilot capacity first. |
| AI Autonomy vs. Brand Risk | `SH-004` (Reps) vs. `SH-001` (Execs) & `SH-007` (Buyers) | Reps want AI to auto-reply instantly; wrong apartment prices or availability cause legal/reputational harm. | Start with human-in-the-loop drafting (`AI-REPLY-001`) and block unapproved pricing/booking commitments. |

## 4. FDE Educational Note: Why Stakeholder Mapping Matters
In Forward Deployed Engineering, software rarely fails because of code quality—it fails because **an overlooked stakeholder blocks adoption**. For example, if `SH-006` (Property Ops Coordinator) continues updating an offline Excel sheet for sold apartments, sales reps will schedule site visits for unavailable units and immediately stop trusting LeadPath AI. Mapping conflicts early lets us design business rules and validation gates before writing code.
