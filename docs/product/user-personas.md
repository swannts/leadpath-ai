# User Personas

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-PER` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [stakeholder-analysis.md](./stakeholder-analysis.md) · [user-stories.md](./user-stories.md) |

> [!NOTE]
> Personas below represent **composite archetypes** derived from the simulated UrbanNest Properties scenario and standard B2B SaaS platform operations. Validate with real user interviews before finalizing UX designs.

## Summary Table

| ID | Persona Name | Role | Scope | Primary Goal | Primary Release |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `PER-001` | Tanvir Ahmed | Sales Representative | Own leads/deals, assigned branch | Close more property deals faster with less admin work | Release 1 |
| `PER-002` | Nusrat Jahan | Sales Manager | Assigned team(s) / branch(es) | Hit monthly sales target through fair routing and coaching | Release 1 |
| `PER-003` | Rafiqul Islam | Organization Admin / Owner | Entire tenant organization | Protect customer data, onboard teams, control access & billing | Release 1 |
| `PER-004` | Farhana Karim | Marketing Specialist | Lead sources & campaigns | Capture every digital lead cleanly and measure campaign ROI | Release 1 / 4 |
| `PER-005` | Mahmud Hasan | Property Ops Coordinator | Real estate inventory (`RE`) | Keep unit availability accurate and coordinate site visits | Release 1 |
| `PER-006` | Ayesha Siddiqui | Platform Super Admin / Support | Multi-tenant platform | Keep SaaS healthy, enforce limits, resolve incidents safely | Release 5 (basics R1) |

## Detailed Personas

### `PER-001` — Tanvir Ahmed (Sales Representative)
- **Context:** 27 years old, Dhaka. Works across field site visits and branch desk; handles ~100 new leads/month. Heavy smartphone user (WhatsApp, Facebook Messenger, phone calls). Comfortable with basic apps, dislikes complex spreadsheet forms.
- **Goals:** Receive hot leads fast, know what the buyer already asked before calling, schedule site visits in seconds, never miss a follow-up.
- **Pain Points:** Accidentally calls someone another rep already pitched; scrolls through hundreds of WhatsApp chats to find a buyer's budget; forgets callbacks after busy site visits; spends Fridays typing Excel updates.
- **Key Workflows:** Lead qualification, call/note logging, property matching, site visit booking, AI draft replies (R2).
- **Success Indicator:** Spends < 1 minute logging each interaction and completes >= 95% of scheduled follow-ups.

### `PER-002` — Nusrat Jahan (Sales Manager)
- **Context:** 34 years old, manages 10 sales reps across 1–2 branches (potentially supervising multiple teams). Reviews pipeline daily, reports weekly to the Managing Director.
- **Goals:** Assign incoming leads equitably within 60 seconds, spot stalled deals early, reassign leads cleanly when a rep is absent or leaves, forecast monthly closings.
- **Pain Points:** Manually copy-pasting Facebook leads to WhatsApp groups; discovers missed follow-ups only at month-end; builds executive reports from 10 inconsistent Excel sheets.
- **Key Workflows:** Round-robin & manual assignment, overdue escalation handling, pipeline review, employee offboarding handover, weekly analytics.
- **Success Indicator:** Cuts weekly reporting from ~6 hours to < 30 minutes and sees live conversion by rep and source.

### `PER-003` — Rafiqul Islam (Organization Admin / Executive Owner)
- **Context:** 45 years old, COO/IT Head/Owner sponsor at UrbanNest Properties (120 staff, 3 branches). Focused on revenue protection, staff accountability, and predictable SaaS cost.
- **Goals:** Ensure customer data stays inside the company when reps resign, enforce role permissions, monitor branch performance, control subscription billing.
- **Pain Points:** Zero visibility into whether departing reps exported Excel customer lists; slow onboarding for new branches; fear of paying for unused tools.
- **Key Workflows:** Organization setup, branch/team hierarchy, user invitation & suspension, ownership transfer, audit log review, billing & plan upgrades.
- **Success Indicator:** 100% of departing staff accounts revoked and leads reassigned within 15 minutes with zero lost history.

### `PER-004` — Farhana Karim (Marketing Specialist)
- **Context:** 29 years old, manages Facebook Lead Ads, website inquiry forms, and WhatsApp click-to-chat campaigns.
- **Goals:** Verify every campaign lead lands in the CRM with accurate source attribution and measure which ads produce *qualified* buyers, not just cheap clicks.
- **Pain Points:** Lead ads get dropped when spreadsheets lag; cannot tie closed deals back to specific campaigns; duplicate submissions skew cost-per-lead reports.
- **Key Workflows:** Lead source configuration, campaign analytics, opt-out compliance monitoring, webhook health checks.
- **Success Indicator:** 100% automated source attribution and clear lead-to-won-deal funnel per campaign.

### `PER-005` — Mahmud Hasan (Property Operations Coordinator)
- **Context:** 31 years old, maintains the inventory of apartments, commercial spaces, and plots across multiple real estate projects.
- **Goals:** Keep unit pricing, floor plans, and availability accurate; prevent two reps from promising the same unit; confirm site visit logistics.
- **Pain Points:** Double-booking complaints when reps promise reserved apartments; sending outdated PDF brochures.
- **Key Workflows:** Property catalog updates, availability status transitions, booking approvals, site visit coordination.
- **Success Indicator:** Zero double-booked units and up-to-date inventory visibility for all 50 reps.

### `PER-006` — Ayesha Siddiqui (Platform Super Admin / Support Engineer)
- **Context:** Internal LeadPath AI operations team member supporting multiple independent tenant organizations.
- **Goals:** Monitor system health, manage feature flags, handle failed billing/webhooks, assist tenants safely without violating tenant isolation.
- **Pain Points:** Ambiguous tenant complaints ("my lead disappeared"), unsafe manual database edits, noisy operational alerts.
- **Key Workflows:** Tenant lifecycle monitoring, time-bound support impersonation/access requests (with consent & audit), feature flag toggles, usage/quota monitoring.
- **Success Indicator:** Incident triage without unlogged tenant data access and zero cross-tenant exposure incidents.
