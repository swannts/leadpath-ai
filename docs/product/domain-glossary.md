# Domain Glossary & Bounded Contexts

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-DOM` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [functional-requirements.md](./functional-requirements.md) · [business-rules.md](./business-rules.md) |

## 1. Purpose: Ubiquitous Language

In Domain-Driven Design (DDD), a **ubiquitous language** ensures business owners, analysts, and engineers use the exact same term for the exact same concept. Ambiguous words like "client," "customer," "user," or "deal" cause subtle bugs and broken reports when left undefined.

## 2. Bounded Context Map

LeadPath AI is organized into 12 functional domains grouped into **Generic Core CRM**, **Supporting SaaS**, **Intelligence/Automation**, and **Vertical Extensions**.

```mermaid
flowchart TB
    subgraph Core["Core CRM Domain (Industry-Independent)"]
        CRM["Contact Management"]
        LEAD["Lead Management"]
        PIPE["Sales Pipeline & Deals"]
        ACT["Activity & Task Management"]
        COMM["Communication Management"]
    end
    subgraph Platform["Identity, Multi-Tenancy & SaaS Foundation"]
        IAM["Identity & Access Management"]
        ORG["Organization & Multi-Tenancy"]
        BILL["Subscription & Billing"]
        ADM["Platform Administration"]
    end
    subgraph AutoAI["Automation & Intelligence"]
        WF["Workflow Automation"]
        ANL["Analytics & Reporting"]
        AI["AI Capabilities & Governance"]
    end
    subgraph Vertical["Industry Vertical Extension"]
        RE["Real Estate Module (RE)"]
    end

    IAM --> ORG
    ORG --> Core
    ORG --> BILL
    ADM --> ORG
    LEAD --> CRM
    LEAD --> PIPE
    PIPE --> ACT
    COMM --> CRM
    WF --> Core
    ANL --> Core
    AI --> Core
    AI --> RE
    RE --> CRM
    RE --> PIPE
```

## 3. Core vs. Vertical Separation Principle

| Layer | Examples | Reusability |
| :--- | :--- | :--- |
| **Platform Foundation** | User, Session, Role, Permission, Tenant/Organization, Branch, Department, Team, Membership, Subscription, Plan, Entitlement, Audit Log | 100% industry-independent |
| **Core CRM** | Contact, Company/Account, Lead, Lead Source, Pipeline, Stage, Deal/Opportunity, Activity, Task, Call, Meeting, Note, Conversation, Message, Template | 100% industry-independent |
| **Real Estate Vertical (`RE`)** | Project, Property/Unit, Category (Apartment/Plot/Commercial), Availability Status, Buyer Preference Profile, Property Match, Site Visit, Booking/Reservation | Real estate specific; enabled via feature entitlement |

## 4. Ubiquitous Language Glossary

| Term | Definition | Distinction / Not To Be Confused With |
| :--- | :--- | :--- |
| **Tenant / Organization** | An independent customer company (e.g., UrbanNest Properties) whose data, configuration, users, and billing are strictly isolated from all other tenants. | Not a **Branch** (a sub-unit inside one tenant). |
| **Membership** | The link associating a global **User** identity with a specific **Organization**, including status (active, invited, suspended, removed), assigned roles, and org-scoped hierarchy. | A single **User** may hold multiple **Memberships** across different organizations. |
| **Branch** | A physical or regional office within an Organization (e.g., Dhanmondi, Gulshan, Uttara). Users may be assigned to one or more branches. | Distinct from **Department** (function) and **Team** (reporting/sales group). |
| **Contact (Individual / Business)** | A canonical, deduplicated record representing a real person or business entity with whom the organization communicates or transacts. | Distinct from a **Lead** (an expression of sales interest / inquiry). One Contact may generate multiple Leads over time. |
| **Lead** | A specific, trackable sales inquiry or prospect record from a source (Facebook ad, website, call, walk-in) awaiting qualification and conversion. | A single person inquiring about two different projects creates two **Leads** linked to one **Contact** (configurable; see `BR-LEAD-002`). |
| **Lead Qualification** | The structured process of determining whether a Lead has sufficient intent, budget, authority, need, and timeline to advance to a Deal. | Distinct from **Lead Scoring** (a numeric/categorical ranking signal). |
| **Lead Conversion** | Promoting a qualified Lead into a Deal/Opportunity (and ensuring a linked canonical Contact exists) while preserving full interaction and source history. | Converting does not delete the original Lead; it marks it `Converted` for attribution integrity. |
| **Pipeline** | A tenant-configured sequence of ordered **Stages** modeling a sales process (e.g., Residential Sales, Commercial Leasing). | Tenants may have multiple pipelines with distinct stage probabilities. |
| **Deal / Opportunity** | A qualified revenue pursuit linked to a Contact, Pipeline, Stage, Owner, expected value, closing date, and probability. | Distinct from a **Booking** (a real estate unit hold/reservation). |
| **Activity** | Any tracked interaction or scheduled work item: Call, Meeting, Task, Note, Email, Message, or Site Visit. | Forms the chronological **Activity Timeline** on Contacts, Leads, and Deals. |
| **Conversation** | A threaded communication sequence between a Contact and the Organization on a specific channel (WhatsApp, Email, SMS, Facebook). | Contains ordered **Messages** with delivery status and opt-out awareness. |
| **Consent / Opt-Out** | Explicit, auditable record of whether a Contact permits communication on a given channel and purpose (transactional vs. marketing). | Opting out of marketing must not silently erase legally required transactional records. |
| **Property / Unit (`RE`)** | A real estate asset offered for sale or lease (e.g., Apartment 4B, 1,650 sq ft, Gulshan Tower). | May belong to a parent **Project** and has a strict **Availability Status** (`Available`, `On Hold`, `Booked`, `Sold`, `Archived`). |
| **Site Visit (`RE`)** | A scheduled in-person or virtual tour of one or more Properties by a Contact/Lead hosted by a Sales Rep. | Specialized Activity subtype tied to `RE` inventory. |
| **Booking / Reservation (`RE`)** | A time-bound or approved commitment reserving a specific Property Unit for a Contact/Deal. | Prevents double-booking; distinct from final legal title transfer. |
| **Workflow** | A tenant-configured automation rule consisting of a **Trigger**, optional **Conditions**, and ordered **Actions** (including approvals). | Deterministic rule engine; distinct from probabilistic **AI recommendations**. |
| **Entitlement** | A capability or usage quota granted to a Tenant by its active **Subscription Plan** (or explicit admin override/feature flag). | Checked server-side on every gated request. |
| **Idempotency Key** | A client- or webhook-provided unique identifier ensuring repeated identical requests produce the same effect at most once. | Essential for payment webhooks, lead capture retries, and mobile timeout recovery. |
| **Human-in-the-Loop (HITL)** | A governance gate requiring an authorized human user to review and approve an AI-generated output or action before execution or external delivery. | Mandatory for outbound customer messages, pricing quotes, and destructive changes. |
