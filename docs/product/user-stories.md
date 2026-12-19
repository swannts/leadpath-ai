# User Stories

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-US` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [user-personas.md](./user-personas.md) · [acceptance-criteria.md](./acceptance-criteria.md) · [functional-requirements.md](./functional-requirements.md) |

> [!NOTE]
> All stories use the standard format (*As a / I want to / So that*) and link to canonical Given/When/Then acceptance criteria in [acceptance-criteria.md](./acceptance-criteria.md). Stories marked **`Proposed`** await stakeholder review.

## Core Identity & Multi-Tenancy (`US-IAM-*`, `US-ORG-*`)

- **`US-IAM-001`** *(M, R1, Proposed)* — As a **new user** (`PER-003`), I want to register an account, verify my email, and create my organization, So that my team can manage leads inside an isolated workspace. → *Refs:* `FR-IAM-001`, `FR-IAM-003`, `FR-ORG-001`, `AC-IAM-001`, `AC-ORG-001`.
- **`US-IAM-002`** *(M, R1, Proposed)* — As an **organization admin** (`PER-003`), I want to assign granular roles scoped to branches and teams, So that sales reps only see authorized customer data. → *Refs:* `FR-IAM-007`, `FR-IAM-008`, `AC-IAM-007`, `AC-IAM-008`.
- **`US-IAM-003`** *(M, R1, Proposed)* — As an **organization admin** (`PER-003`), I want to immediately suspend a departing employee's access and revoke active sessions, So that they cannot export or misuse company customer records. → *Refs:* `FR-IAM-009`, `FR-IAM-006`, `AC-IAM-009`, `PROC-014`.
- **`US-ORG-001`** *(M, R1, Proposed)* — As a **multi-organization user** (`PER-002`/`PER-003`), I want to switch cleanly between two organizations I belong to, So that I can work in each company without leaking or mixing data. → *Refs:* `FR-ORG-005`, `FR-ORG-006`, `AC-ORG-005`, `AC-ORG-006`.
- **`US-ORG-002`** *(M, R1, Proposed)* — As an **organization owner** (`PER-003`), I want to transfer ownership to another active leader before leaving, So that the organization is never orphaned without an accountable owner. → *Refs:* `FR-ORG-013`, `BR-ORG-004`, `AC-ORG-013`.
- **`US-ORG-003`** *(M, R1, Proposed)* — As an **organization admin** (`PER-003`), I want to create branches, departments, and teams where employees can belong to multiple branches, So that the CRM mirrors our real company structure. → *Refs:* `FR-ORG-007`–`FR-ORG-010`, `AC-ORG-007`, `AC-ORG-009`.

## Contact & Data Migration (`US-CRM-*`)

- **`US-CRM-001`** *(M, R1, Proposed)* — As an **organization admin** (`PER-003`), I want to import 100,000 existing Excel customer records with a dry-run preview and duplicate detection, So that we migrate cleanly off spreadsheets without multiplying duplicates. → *Refs:* `FR-CRM-008`, `FR-CRM-005`, `AC-CRM-005`, `AC-CRM-008`.
- **`US-CRM-002`** *(M, R1, Proposed)* — As a **sales manager** (`PER-002`), I want to merge two duplicate contact records while choosing the best value for each field, So that all leads, notes, and messages live in one unified timeline. → *Refs:* `FR-CRM-006`, `BR-CRM-002`, `AC-CRM-006`.
- **`US-CRM-003`** *(M, R1, Proposed)* — As a **marketing specialist** (`PER-004`), I want to record channel consent and honor opt-outs automatically, So that we comply with data privacy rules and avoid spamming buyers. → *Refs:* `FR-CRM-011`, `FR-COMM-011`, `AC-CRM-011`, `AC-COMM-011`.

## Lead Management (`US-LEAD-*`)

- **`US-LEAD-001` — Assign a lead** *(M, R1, Proposed)* — As a **sales manager** (`PER-002`), I want to assign a lead to an eligible sales representative, So that the customer receives timely assistance. → *Refs:* `FR-LEAD-004`, `FR-LEAD-013`, `BR-LEAD-001`, `BR-LEAD-006`, `AC-LEAD-004` *(covers unauthorized, cross-tenant, inactive employee, concurrent assignment, duplicate submission, and notification failure)*.
- **`US-LEAD-002`** *(M, R1, Proposed)* — As a **marketing specialist** (`PER-004`), I want website and digital inquiries captured automatically with source attribution and routed via round-robin within 60 seconds, So that zero customer inquiries are lost. → *Refs:* `FR-LEAD-002`, `FR-LEAD-005`, `SM-006`, `AC-LEAD-002`, `AC-LEAD-005`.
- **`US-LEAD-003`** *(M, R1, Proposed)* — As a **sales rep** (`PER-001`), I want to qualify a lead using a structured checklist and either convert it to a Deal or disqualify it with a reason code, So that I focus effort on real buyers and leadership sees why leads drop off. → *Refs:* `FR-LEAD-006`, `FR-LEAD-010`, `FR-LEAD-011`, `AC-LEAD-006`, `AC-LEAD-010`, `AC-LEAD-011`.
- **`US-LEAD-004`** *(M, R1, Proposed)* — As a **sales manager** (`PER-002`), I want to bulk-reassign a departing rep's open leads while keeping their closed-won credit intact, So that buyers are served immediately and historical reports stay accurate. → *Refs:* `FR-LEAD-008`, `BR-ANL-001`, `AC-LEAD-008`, `AC-ANL-004`.

## Sales Pipeline & Real Estate (`US-PIPE-*`, `US-RE-*`)

- **`US-PIPE-001`** *(M, R1, Proposed)* — As a **sales rep** (`PER-001`), I want to move my deals across customizable pipeline stages on a board or mobile list, So that I always know what needs attention next. → *Refs:* `FR-PIPE-001`–`FR-PIPE-003`, `AC-PIPE-003`.
- **`US-PIPE-002`** *(M, R1, Proposed)* — As a **sales manager** (`PER-002`), I want to view weighted revenue forecasts and won/lost reasons by branch and period, So that I can coach my team and report accurately to executives. → *Refs:* `FR-PIPE-009`, `FR-PIPE-010`, `AC-PIPE-009`, `AC-PIPE-010`.
- **`US-RE-001`** *(M, R1, Proposed)* — As a **property ops coordinator** (`PER-005`), I want to maintain property categories, pricing, and live availability statuses, So that sales reps never pitch already-sold apartments. → *Refs:* `FR-RE-001`–`FR-RE-003`, `AC-RE-001`, `AC-RE-003`.
- **`US-RE-002`** *(S, R1, Proposed)* — As a **sales rep** (`PER-001`), I want to match a buyer's budget and location preferences against available units and schedule a site visit, So that I close deals faster with relevant options. → *Refs:* `FR-RE-004`–`FR-RE-007`, `AC-RE-006`, `AC-RE-007`.
- **`US-RE-003`** *(M, R1, Proposed)* — As a **sales manager** (`PER-002`), I want unit holds/bookings to lock exclusively for one deal and auto-expire if unconfirmed, So that two reps never double-book the same unit. → *Refs:* `FR-RE-008`, `BR-RE-001`, `BR-RE-002`, `AC-RE-008`.

## Activities, Communication & Analytics (`US-ACT-*`, `US-COMM-*`, `US-ANL-*`)

- **`US-ACT-001`** *(M, R1, Proposed)* — As a **sales rep** (`PER-001`), I want to log a call outcome and schedule my next follow-up in under 20 seconds on mobile, So that I stay disciplined between site visits. → *Refs:* `FR-ACT-001`, `FR-ACT-003`, `FR-ACT-007`, `NFR-USE-001`, `AC-ACT-003`, `AC-ACT-007`.
- **`US-ACT-002`** *(S, R1/R3, Proposed)* — As a **sales manager** (`PER-002`), I want overdue follow-ups highlighted and escalated to me automatically, So that no hot buyer is forgotten. → *Refs:* `FR-ACT-005`, `FR-ACT-010`, `AC-ACT-010`.
- **`US-COMM-001`** *(M, R4, Proposed)* — As a **sales rep** (`PER-001`), I want a unified inbox showing WhatsApp, Facebook, email, and SMS conversations with template enforcement, So that I never lose buyer context across personal phones. → *Refs:* `FR-COMM-002`, `FR-COMM-003`, `FR-COMM-006`, `AC-COMM-002`, `AC-COMM-006`.
- **`US-ANL-001`** *(M, R1, Proposed)* — As a **sales manager** (`PER-002`), I want real-time lead, conversion, branch, and rep dashboards with clear metric definitions, So that I eliminate manual Friday Excel reporting. → *Refs:* `FR-ANL-001`–`FR-ANL-004`, `FR-ANL-012`, `AC-ANL-001`, `AC-ANL-010`.

## AI, Automation, Billing & Platform Ops (`US-AI-*`, `US-WF-*`, `US-BILL-*`, `US-ADM-*`)

- **`US-AI-001`** *(S, R2, Proposed)* — As a **sales rep** (`PER-001`), I want AI-drafted replies grounded in approved property docs that I review before sending, So that I reply faster without risking wrong prices. → *Refs:* `AI-REPLY-001`, `AI-GOV-003`, `AC-AI-001`.
- **`US-AI-002`** *(S, R2, Proposed)* — As a **sales rep** (`PER-001`), I want AI to extract budget/location preferences and summarize long chat threads, So that I cut manual data entry and get instant handoff context. → *Refs:* `AI-EXTRACT-001`, `AI-SUMM-001`, `AC-AI-002`.
- **`US-AI-003`** *(C, R2/R5, Proposed)* — As a **sales manager** (`PER-002`), I want to ask natural-language analytics questions limited strictly to my branch permissions, So that I get answers quickly without risking unauthorized data access. → *Refs:* `AI-ANL-001`, `AI-GOV-001`, `AC-AI-003`.
- **`US-WF-001`** *(S, R3, Proposed)* — As an **organization admin** (`PER-003`), I want to build versioned multi-step workflows with approval gates and execution logs, So that routine escalations and discount approvals run reliably. → *Refs:* `FR-WF-001`–`FR-WF-011`, `AC-WF-006`, `AC-WF-010`.
- **`US-BILL-001`** *(M, R5, Proposed)* — As an **organization owner** (`PER-003`), I want to manage my subscription plan, invoices, and cancellation with post-cancel read-only data export, So that my billing is predictable and my data is never held hostage. → *Refs:* `FR-BILL-005`–`FR-BILL-013`, `AC-BILL-012`, `AC-BILL-013`.
- **`US-ADM-001`** *(M, R1/R5, Proposed)* — As a **platform support engineer** (`PER-006`), I want time-bound, ticket-justified, audited access to troubleshoot a tenant issue, So that I solve incidents quickly without violating tenant privacy. → *Refs:* `FR-ADM-006`, `FR-ADM-007`, `BR-IAM-003`, `AC-ADM-007`.
