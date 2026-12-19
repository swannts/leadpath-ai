# Use Cases Specification

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-UC` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [business-processes.md](./business-processes.md) · [user-stories.md](./user-stories.md) · [acceptance-criteria.md](./acceptance-criteria.md) |

## Summary Table

| ID | Use Case Title | Primary Actor | Trigger | Key FRs |
| :--- | :--- | :--- | :--- | :--- |
| `UC-ORG-001` | Onboard new organization & import legacy Excel | Org Owner (`PER-003`) | Signup completed | `FR-ORG-001`, `FR-CRM-008` |
| `UC-CRM-001` | Detect & merge duplicate contacts | Sales Manager (`PER-002`) | Duplicate flag / review queue | `FR-CRM-005`, `FR-CRM-006` |
| `UC-LEAD-001` | Capture & auto-route external inquiry | External Webhook / System | Inquiry submitted | `FR-LEAD-002`, `FR-LEAD-005` |
| `UC-LEAD-002` | Manually assign or reassign a lead | Sales Manager (`PER-002`) | Assign button clicked | `FR-LEAD-004`, `FR-LEAD-008` |
| `UC-LEAD-003` | Qualify & convert lead to deal | Sales Rep (`PER-001`) | Convert action | `FR-LEAD-006`, `FR-LEAD-010` |
| `UC-RE-001` | Match properties & schedule site visit | Sales Rep (`PER-001`) | Match tab opened | `FR-RE-006`, `FR-RE-007` |
| `UC-RE-002` | Reserve / book a property unit safely | Rep / Manager / Ops | Request Hold / Book | `FR-RE-003`, `FR-RE-008` |
| `UC-PIPE-001` | Close a deal as Won or Lost | Sales Rep / Manager | Close Deal action | `FR-PIPE-009`, `FR-RE-003` |
| `UC-ACT-001` | Log call & schedule follow-up on mobile | Sales Rep (`PER-001`) | Call ended | `FR-ACT-003`, `FR-ACT-007` |
| `UC-COMM-001` | Handle WhatsApp message within/outside 24h window | Sales Rep (`PER-001`) | Inbound message | `FR-COMM-002`, `FR-COMM-008` |
| `UC-ORG-002` | Offboard employee & preserve history | Org Admin (`PER-003`) | Employee resignation | `FR-IAM-009`, `FR-LEAD-008` |
| `UC-WF-001` | Run approval workflow for discount/hold | Manager / System | Threshold exceeded | `FR-WF-006`, `FR-WF-010` |
| `UC-AI-001` | Generate & approve AI reply draft | Sales Rep (`PER-001`) | Draft Reply clicked | `AI-REPLY-001`, `AI-GOV-003` |
| `UC-BILL-001` | Recover from failed renewal payment | Org Owner / System | Renewal webhook fails | `FR-BILL-010`, `FR-BILL-012` |

## Detailed Core Use Cases

### `UC-LEAD-001` — Capture & Auto-Route External Inquiry
- **Primary Actor:** System (triggered by Website / Meta Lead Ads / WhatsApp)
- **Preconditions:** Active org; lead source enabled; at least one team routing rule configured.
- **Main Flow:** (1) External payload arrives; (2) Verify signature & idempotency key; (3) Normalize phone/email; (4) Match/create Contact (`BR-CRM-001`); (5) Create Lead with `captured_at` & source attribution; (6) Select eligible active rep via round-robin (`FR-LEAD-005`); (7) Record assignment history; (8) Dispatch async notification.
- **Alternate Flow:** Existing Contact outside dedupe window → link new Lead to existing Contact (`BR-LEAD-002`). Outside business hours → queue per org policy (`OQ-004`).
- **Exception Flows:** Duplicate webhook event ID → return 200 OK no-op. Graph API timeout fetching `leadgen_id` → enqueue backoff retry (`NFR-REL-001`). Empty rep pool → route to manager fallback queue + alert.
- **Postconditions:** Zero silent drops; eligible lead assigned <= 60s (`SM-006`).

### `UC-LEAD-002` — Manually Assign or Reassign a Lead
- **Primary Actor:** Sales Manager (`PER-002`)
- **Preconditions:** Manager authenticated with `leads.assign` permission; lead exists in active org.
- **Main Flow:** (1) Manager selects lead and active eligible rep in same org; (2) Server checks authorization, active status, tenant match, and optimistic version; (3) Updates owner & increments version; (4) Appends immutable ownership history; (5) Queues notification asynchronously.
- **Alternate Flow:** Bulk reassign N leads with shared reason code (`PROC-014`).
- **Exception Flows:** Unauthorized role → `403`. Cross-tenant rep ID → `403/404`. Inactive/suspended rep → `422`. Concurrent edit conflict → `409 Conflict` with prompt to refresh. Notification service down → assignment stays committed (`BR-COMM-003`).
- **Postconditions:** Ownership updated atomically; history logged.

### `UC-RE-002` — Reserve / Book a Property Unit Safely
- **Primary Actor:** Sales Rep (request) / Sales Manager or Property Ops (approve)
- **Preconditions:** `RE` module entitled; open Deal exists; Property Unit is `Available`.
- **Main Flow:** (1) Rep submits Hold request linked to Deal; (2) Approver reviews deposit ref / duration; (3) Server atomically locks unit (`On Hold` or `Booked`), sets expiry TTL (default 48h for holds), links Booking to Deal, logs audit entry.
- **Alternate Flow:** Auto-expire job reverts unconfirmed `On Hold` back to `Available` (`BR-RE-002`) and alerts rep.
- **Exception Flows:** Two reps request same unit simultaneously → only first transaction succeeds; second receives `409 Conflict` naming current lock state.
- **Postconditions:** At most one active reservation per unit (`BR-RE-001`).

### `UC-ORG-002` — Offboard Employee & Preserve History
- **Primary Actor:** Org Admin (`PER-003`)
- **Preconditions:** Employee holds active Membership in org.
- **Main Flow:** (1) Admin initiates offboarding; (2) System verifies target is not sole Owner (`BR-ORG-004`); (3) Suspends Membership & revokes active org sessions/tokens immediately; (4) Removes from round-robin pools; (5) Wizard lists open Leads, Deals, Tasks, and Site Visits; (6) Admin bulk-reassigns open items to replacement owner(s); (7) Marks Membership `Removed`.
- **Alternate Flow:** User also belongs to another LeadPath AI org → other org session stays intact (`BR-ORG-001`).
- **Exception Flows:** Target is sole Owner → blocked until ownership transfer completes (`FR-ORG-013`).
- **Postconditions:** Departed user locked out immediately; historical closed deals retain original owner attribution (`BR-ANL-001`).

### `UC-AI-001` — Generate & Approve AI Reply Draft
- **Primary Actor:** Sales Rep (`PER-001`)
- **Preconditions:** AI entitlement enabled; user authorized to view Conversation; Contact not opted out (`BR-COMM-002`).
- **Main Flow:** (1) Rep clicks "Draft Reply"; (2) System retrieves tenant-scoped thread + approved KB docs + live `Available` unit data; (3) AI generates draft with citations; (4) Policy check flags any pricing/legal claim; (5) Rep reviews, optionally edits, clicks "Approve & Send"; (6) Message dispatches via channel API and logs AI attribution.
- **Alternate Flow:** Rep rejects draft with feedback tag and writes manually.
- **Exception Flows:** AI provider timeout → shows manual reply composer immediately without blocking inbox (`AI-GOV-006`). Prompt injection inside buyer text → ignored by instruction separation (`AI-GOV-004`). Missing KB answer → draft states uncertainty instead of inventing facts (`AI-GOV-005`).
- **Postconditions:** No unapproved external message ever sent (`BR-AI-001`).

### `UC-BILL-001` — Recover from Failed Renewal Payment
- **Primary Actor:** Org Owner (`PER-003`) / System
- **Preconditions:** Active paid subscription reaches renewal date.
- **Main Flow:** (1) Gateway reports payment failure via signed webhook; (2) System transitions tenant to `Past Due / Grace Period` (default 14 days); (3) Sends dunning reminders with update-payment link; (4) Owner updates payment method and clears invoice; (5) Tenant returns cleanly to `Active`.
- **Alternate Flow:** Platform admin extends grace window for enterprise bank transfer delay.
- **Exception Flows:** Duplicate failure webhook → idempotently ignored (`NFR-REL-002`). Grace expires unpaid → transitions to Read-Only Export Mode; zero immediate data deletion (`BR-BILL-003`).
- **Postconditions:** Billing state consistent; tenant data never silently lost.
