# Business Process Analysis (As-Is & To-Be)

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-PROC` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [business-requirements.md](./business-requirements.md) · [functional-requirements.md](./functional-requirements.md) · [use-cases.md](./use-cases.md) |

## 1. Current-State Overview (UrbanNest Properties — Simulated)

Today, UrbanNest Properties operates across 3 branches with disconnected tools (Excel, Facebook, WhatsApp, email, phone, website). Inquiries arrive in silos, managers manually assign leads in chat groups, reps maintain private spreadsheets and personal WhatsApp histories, and reporting is manually compiled once a week.

```mermaid
flowchart LR
    FB["Facebook Ads / Inbox"] --> MGR["Sales Manager (Manual Check)"]
    WA["WhatsApp Business / Personal"] --> REP["Sales Rep (Personal Phone)"]
    WEB["Website Form / Email"] --> MGR
    PH["Phone / Walk-in"] --> REP
    MGR --> XLS["Branch Excel Sheets"]
    REP --> XLS
    XLS --> DUP["Duplicates & Dropped Leads"]
    XLS --> RPT["Manual Weekly Executive Report"]
```

**Observed Pain Points:** `BP-001` (duplicates), `BP-002` (lost inquiries), `BP-003` (manual assignment), `BP-004` (missed follow-ups), `BP-005` (poor visibility), `BP-006` (inconsistent communication), `BP-007` (manual reporting), `BP-008` (inefficient qualification), `BP-009` (no accountability), `BP-010` (knowledge loss on exit).

## 2. Target-State Core Lead-to-Close Workflow

```mermaid
flowchart TD
    A["Incoming Inquiry (Web/FB/WA/Email/Phone/Manual)"] --> B["Capture & Idempotency Check"]
    B --> C["Normalize Phone/Email & Deduplicate Contact"]
    C --> D{"Existing Contact?"}
    D -- "Yes" --> E["Link New Lead to Existing Contact"]
    D -- "No" --> F["Create Canonical Contact + Lead"]
    E --> G["Auto-Assign (Round-Robin / Rule) <= 60s"]
    F --> G
    G --> H["Notify Rep & Start SLA Timer"]
    H --> I["Qualify Lead (Manual or AI-Assisted)"]
    I --> J{"Qualified?"}
    J -- "No" --> K["Disqualify with Reason Code"]
    J -- "Yes" --> L["Match Properties (RE) & Schedule Site Visit"]
    L --> M["Convert Lead to Deal"]
    M --> N["Negotiation & Unit Hold/Booking"]
    N --> O{"Outcome?"}
    O -- "Won" --> P["Mark Won, Confirm Booking, Update Analytics"]
    O -- "Lost" --> Q["Record Lost Reason, Release Unit Hold"]
```

## 3. Process Catalog (All 16 Required Workflows)

### `PROC-001` — Organization Onboarding
- **As-Is:** New branches or sales setups are copied manually across folders and spreadsheets with no standard permissions or templates.
- **To-Be (Normal):** Owner registers account → verifies email → creates Organization → configures default timezone (`Asia/Dhaka`), currency (`BDT`), business hours, branches, teams, default pipeline, and initial roles → imports legacy Excel contacts via dry-run preview → confirms import.
- **Alternatives:** Tenant skips sample data; imports contacts later in batches.
- **Exceptions:** Duplicate org slug; invalid Excel columns (routed to downloadable error report); import exceeds plan contact quota (blocked with upgrade prompt).

### `PROC-002` — Employee Invitation & Onboarding
- **As-Is:** Manager shares a spreadsheet link over chat; no role scoping or verification.
- **To-Be (Normal):** Org Admin invites employee by email with assigned Role(s), Branch(es), and Team(s) → system sends expiring single-use invite token → user accepts (new account or links existing account for multi-org membership) → MFA prompt if required by org policy → user enters org workspace.
- **Alternatives:** User already has a LeadPath AI account in another org and accepts membership without resetting password.
- **Exceptions:** Invite expired (admin resends); seat limit reached on subscription plan; user suspended globally by platform admin.

### `PROC-003` — Customer Acquisition
- **As-Is:** Facebook ads, website forms, phone calls, and walk-ins feed separate unattributed lists.
- **To-Be (Normal):** Marketing configures tagged lead sources and campaign IDs → external inquiries arrive with UTM/campaign/form metadata → system attributes every Lead and downstream Deal to its originating source/campaign.
- **Alternatives:** Walk-in or referral manually entered with required `lead_source`.
- **Exceptions:** Unknown campaign tag stored under `Unmapped` source without dropping the lead.

### `PROC-004` — Lead Capture
- **As-Is:** Staff copy-paste messages from Facebook/email/website into Excel once or twice a day.
- **To-Be (Normal):** Webhook/API/form/manual capture validates payload, enforces idempotency key, stores raw source reference (`captured_at`), creates Lead, triggers dedupe and assignment pipeline (`SM-006`: <= 60s).
- **Alternatives:** Batch CSV/Excel import creates leads with batch tracking ID.
- **Exceptions:** Malformed webhook signature (rejected & logged); downstream Graph API fetch timeout (queued for exponential backoff retry; never silently dropped); duplicate webhook delivery (returns 200 OK idempotently without creating duplicate Lead).

### `PROC-005` — Duplicate Detection & Contact Resolution
- **As-Is:** Reps create separate rows for `+8801711-000000`, `01711000000`, and `880171100000`.
- **To-Be (Normal):** Normalize phone numbers to E.164 and lowercase emails → run exact match (phone/email) and fuzzy match (name + secondary phone) → auto-link high-confidence exact match to existing Contact while opening a *new Lead* if it is a distinct inquiry (`BR-LEAD-002`) → queue medium-confidence matches for manual manager/admin merge review.
- **Alternatives:** Rep explicitly clicks "Create separate contact (shared family/office phone)" with reason logged.
- **Exceptions:** Concurrent creation of same phone triggers unique conflict guard and links cleanly; merge conflict on differing custom fields requires user selection of surviving value.

### `PROC-006` — Lead Assignment
- **As-Is:** Sales managers manually post leads to WhatsApp groups.
- **To-Be (Normal):** Assignment engine checks eligibility (active membership, branch/source/project routing rule, capacity cap, business-hours calendar) → assigns via round-robin cursor or weighted rule → records immutable ownership history → notifies assigned rep.
- **Alternatives:** Manager performs manual assignment or bulk reassignment.
- **Exceptions:** No eligible rep available (routes to manager fallback queue + alert); concurrent manual + auto assignment (optimistic locking ensures single winner; loser receives conflict message); notification failure does not roll back assignment.

### `PROC-007` — Lead Qualification
- **As-Is:** Reps call blindly without standard discovery questions; notes stay in memory.
- **To-Be (Normal):** Rep contacts buyer, completes configurable qualification checklist (budget, location, timeline, property type, decision authority) → lead status updates (`New` → `Contacted` → `Qualified` or `Disqualified` with mandatory reason) → lead score updates deterministically (R1) or with AI-assisted explanation (R2).
- **Alternatives:** Buyer asks for callback later → schedule follow-up task and keep in `Contacted` / `Nurture`.
- **Exceptions:** Rep attempts to disqualify without reason code (blocked by `BR-LEAD-004`).

### `PROC-008` — Lead Conversion
- **As-Is:** Interested buyer gets copied into a second "Hot Prospects" spreadsheet, losing prior history.
- **To-Be (Normal):** Rep triggers "Convert Lead" → system verifies Lead is not already converted → links/creates canonical Contact → creates Deal in target Pipeline & Stage with owner and initial value → preserves full Activity/Conversation timeline and original Lead record (`status = Converted`).
- **Alternatives:** Create Deal under existing Business Account/Contact without overwriting primary contact info.
- **Exceptions:** Concurrent double-click conversion prevented by idempotency and state lock (`BR-LEAD-005`).

### `PROC-009` — Property Matching (`RE`)
- **As-Is:** Reps scan PDF price lists and call Property Ops to guess which units fit the buyer.
- **To-Be (Normal):** Rep captures buyer preferences (min/max budget, preferred areas, bedrooms/sq ft, category, handover window) → system returns ranked `Available` units matching criteria → rep attaches shortlisted units to Lead/Deal and shares approved summary.
- **Alternatives:** Expand filters (+/- 10% budget or nearby area) when exact matches return empty.
- **Exceptions:** Unit flips to `Booked` or `Sold` mid-pitch → UI flags status change immediately so rep never promises unavailable inventory.

### `PROC-010` — Site Visit Scheduling (`RE`)
- **As-Is:** Coordinated over phone calls; reps forget dates or arrive to find unit locked.
- **To-Be (Normal):** Rep picks shortlisted property(ies), date/time, and host → system checks rep & property slot conflicts → creates Site Visit activity + reminders (24h and 2h prior) → optional customer confirmation message (if opted in) → post-visit outcome logged (`Completed`, `No Show`, `Rescheduled`, `Cancelled`).
- **Alternatives:** Virtual video tour recorded as Site Visit type `Virtual`.
- **Exceptions:** Property becomes unavailable before visit → alert host & manager to reschedule or substitute unit.

### `PROC-011` — Deal Negotiation & Unit Hold (`RE`)
- **As-Is:** Informal discounts promised in chat; two reps verbally promise the same flat.
- **To-Be (Normal):** Deal moves through negotiation stages → rep requests time-bound Unit Hold (`On Hold`, e.g., 48h) or discount approval → manager/Property Ops approves (`BR-RE-001`) → Deal value, stage probability, and expected close date update.
- **Alternatives:** Hold expires automatically if booking deposit is not recorded, returning unit to `Available` (`BR-RE-002`).
- **Exceptions:** Second rep requests hold on already-held unit → blocked atomically with owner name and expiry time.

### `PROC-012` — Deal Closure (Won / Lost)
- **As-Is:** Final bookings tracked only in accounting/paper files; CRM never updated.
- **To-Be (Normal):** On `Won`, Deal requires final value, close date, and (for `RE`) linked Booking confirmation → Unit moves to `Booked`/`Sold`. On `Lost`, Deal requires standardized Lost Reason code and optional competitor note → any active Unit Hold is released.
- **Alternatives:** Re-open mistakenly closed Deal (restricted to Sales Manager+ with audit reason).
- **Exceptions:** Attempt to close Won without required booking fields or approval threshold (blocked).

### `PROC-013` — Follow-Up Management & Escalation
- **As-Is:** Relies on human memory; cold leads forgotten.
- **To-Be (Normal):** Every active Lead/Deal enforces a "next scheduled follow-up" expectation → system sends reminder before `due_at` → if overdue past SLA grace window, flags `Overdue`, notifies rep, and escalates to manager (automated in R3).
- **Alternatives:** Rep reschedules follow-up with reason code (repeat reschedules remain visible to manager).
- **Exceptions:** Rep is marked inactive/on leave → follow-ups automatically rerouted to backup owner or manager.

### `PROC-014` — Employee Offboarding
```mermaid
flowchart TD
    A["Admin Initiates Offboarding"] --> B["Suspend Org Membership & Revoke Active Sessions"]
    B --> C["Block Data Export & API Tokens Immediately"]
    C --> D["Remove from Round-Robin & Active Lead Queues"]
    D --> E["List Open Leads, Deals, Tasks & Site Visits"]
    E --> F["Bulk Reassign Ownership to Target Rep(s) / Manager"]
    F --> G["Preserve Historical Attribution & Audit Logs"]
    G --> H{"Was User the Sole Org Owner?"}
    H -- "Yes" --> I["Force Ownership Transfer Before Removal (BR-ORG-004)"]
    H -- "No" --> J["Mark Membership Removed"]
    I --> J
```
- **Exceptions:** Attempt to delete/remove sole Owner without transferring ownership is blocked (`BR-ORG-004`). Historical deals closed by the departed rep remain credited to them in reports (`BR-ANL-001`).

### `PROC-015` — Subscription Lifecycle
- **As-Is:** Not applicable (new SaaS capability).
- **To-Be (Normal):** Trial start → active paid plan → upgrade/downgrade (prorated or next-cycle per `OQ-009`) → renewal invoice → payment confirmation → optional cancellation (access retained until period end).
- **Exceptions:** Failed renewal payment → enter Grace Period (read/write limited per `BR-BILL-002`) → retry dunning notifications → after grace expiry, transition to Restricted Read-Only Export Mode (never immediately delete tenant data; `BR-BILL-003`).

### `PROC-016` — AI-Assisted Customer Communication
```mermaid
flowchart TD
    A["Incoming Buyer Message"] --> B["Check Tenant AI Entitlement & Opt-Out Status"]
    B --> C["Retrieve Tenant-Scoped Context + Approved Property KB"]
    C --> D["AI Classifies Intent & Drafts Response with Citations"]
    D --> E["Confidence & Policy Guardrail Check"]
    E --> F["Present Draft to Authorized Rep (HITL Gate)"]
    F --> G{"Rep Action"}
    G -- "Approve / Edit & Send" --> H["Send via Channel API & Log AI Attribution"]
    G -- "Reject" --> I["Discard Draft & Record Feedback Signal"]
    H --> J["Track Delivery Status & Conversation Timeline"]
```
- **Exceptions:** Low confidence, pricing/legal commitment detected, or missing KB source → draft flags `[NEEDS HUMAN VERIFICATION]` and never auto-sends. AI provider outage falls back cleanly to standard manual reply composer without blocking the inbox.
