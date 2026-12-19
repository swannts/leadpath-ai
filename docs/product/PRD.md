# LeadPath AI — Product Requirements Document (PRD)

## 1. Document Metadata

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-PRD-001` |
| **Product Name** | LeadPath AI |
| **Product Type** | B2B Multi-Tenant SaaS — AI-Powered Enterprise CRM & Business Automation |
| **Initial Vertical / Market** | Real Estate — Dhaka, Bangladesh *(Future: International)* |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Last Updated** | 2026-12-19 |
| **Navigation Index** | [README.md](./README.md) |

## 2. Executive Summary

LeadPath AI is a multi-tenant B2B SaaS platform combining core CRM, omnichannel communication tracking, workflow automation, analytics, and governed AI assistance. Its initial vertical beachhead is **real estate** in **Dhaka, Bangladesh** (modeled via the simulated **UrbanNest Properties** discovery scenario: 120 employees, 50 sales reps, 5 managers, 3 branches, 5,000 monthly leads, 100,000 legacy records, \$100/month initial infra budget). The platform keeps its **core CRM industry-independent** while isolating real estate features (`RE`) into a decoupled module.

This PRD (`v0.1.0`, `Draft`) defines scope, requirements, business rules, AI guardrails, integration constraints, and a 5-release roadmap. **No implementation or final technology selection is included in this phase.**

## 3. Product Vision

Help sales-driven organizations replace disconnected spreadsheets, personal messaging apps, and manual reporting with a single, secure, AI-assisted customer system of record where every inquiry is captured, every follow-up is accountable, institutional knowledge survives employee turnover, and multiple independent organizations coexist with strict tenant isolation.

## 4. Problem Statement

Real estate and high-touch sales organizations using Excel, Facebook, WhatsApp, email, and phone suffer from `BP-001`–`BP-010`: duplicate customer records, lost inquiries, slow manual lead assignment, missed follow-ups, poor pipeline visibility, inconsistent communication, hours of manual weekly reporting, inefficient qualification, weak accountability, and loss of buyer history when staff resign. See [business-requirements.md](./business-requirements.md).

## 5. Business Objectives

Eight objectives (`BO-001`–`BO-008`) drive product scope: deduplicated system of record, <= 60s automated lead routing, enforced follow-up discipline, higher conversion via structured pipelines/`RE`/AI, real-time role-scoped analytics, centralized communication & opt-out governance, commercially viable multi-tenant security & compliance, and lean pilot unit economics. Full definitions live in [business-requirements.md](./business-requirements.md).

## 6. Target Market

- **Initial Beachhead:** Mid-to-large real estate developers, brokerages, and property marketers in Dhaka, Bangladesh (20–300 employees, high digital inquiry volume from Facebook/WhatsApp/website).
- **Future Expansion:** Multi-industry B2B/B2C sales teams (education, automotive, healthcare clinics, financial services) across South Asia, Middle East, and global markets—enabled by separating Core CRM from the `RE` vertical module.

## 7. Stakeholders

Primary stakeholders include Tenant Executives (`SH-001`), Org Admins/IT (`SH-002`), Sales Managers (`SH-003`), Sales Reps (`SH-004`), Marketing (`SH-005`), Property Ops (`SH-006`), End Buyers (`SH-007`), LeadPath AI Project Owner (`SH-008`), Platform Support (`SH-009`), Legal/Compliance (`SH-010`), and External Providers (`SH-011`). See [stakeholder-analysis.md](./stakeholder-analysis.md).

## 8. User Personas

Six personas (`PER-001`–`PER-006`): Sales Rep (*Tanvir*), Sales Manager (*Nusrat*), Org Admin/Owner (*Rafiqul*), Marketing Specialist (*Farhana*), Property Ops Coordinator (*Mahmud*), and Platform Support Admin (*Ayesha*). See [user-personas.md](./user-personas.md).

## 9. Existing Business Processes

Current-state workflows rely on manual copy-pasting from Facebook/website/email into branch Excel sheets, personal WhatsApp threads on employee phones, ad-hoc verbal unit checks, and manual Friday report consolidation. See Section 1 of [business-processes.md](./business-processes.md).

## 10. Proposed Business Processes

Sixteen future-state workflows (`PROC-001`–`PROC-016`) standardize onboarding, invitations, lead capture, dedupe, assignment, qualification, conversion, property matching, site visits, negotiation/unit holds, deal closure, follow-up escalation, offboarding, subscription lifecycle, and AI-assisted replies. See [business-processes.md](./business-processes.md).

## 11. Product Capabilities

Twelve functional domains organized into:
- **Platform Foundation:** Identity & Access Management (`FR-IAM-*`), Organization & Multi-Tenancy (`FR-ORG-*`), Subscription & Billing (`FR-BILL-*`), Platform Administration (`FR-ADM-*`).
- **Core CRM (Industry-Independent):** Contact Management (`FR-CRM-*`), Lead Management (`FR-LEAD-*`), Sales Pipeline & Deals (`FR-PIPE-*`), Activity & Task Management (`FR-ACT-*`), Communication Management (`FR-COMM-*`).
- **Automation & Intelligence:** Workflow Automation (`FR-WF-*`), Analytics & Reporting (`FR-ANL-*`), AI Capabilities & Governance (`AI-*`).
- **Vertical Extension:** Real Estate Module (`FR-RE-*`).

## 12. Product Scope (Release 1 — Core CRM Foundation)

Multi-tenant workspaces, branches/teams, RBAC, core IAM, Contact management (dedupe, merge, 100k CSV import, consent/opt-out), Lead management (manual, website webhook, round-robin <= 60s, qualification, conversion, disqualification, history), customizable Pipelines & Deals, Activities & mobile-first call logging, core Real Estate inventory/matching/site visits/exclusive unit holds, operational Analytics dashboards, immutable audit logs, and feature flags. See [product-roadmap.md](./product-roadmap.md).

## 13. Out-of-Scope Capabilities *(For Release 1 / Entire Product)*

- **Deferred from R1 (targeted R2–R5):** LLM AI drafting/extraction/RAG (R2), multi-step workflow builder (R3), live Meta Facebook/WhatsApp API sync & SMS (R4), automated billing/SSO/Tier 2 HA scale (R5).
- **Explicitly Won't Have (Product Boundary):** Real estate ERP accounting, installment/mortgage ledger, payroll/HRMS, legal deed management, unofficial WhatsApp scraping bots, autonomous AI sending unapproved customer messages, or training shared AI models on tenant data.

## 14. Functional Requirements Summary

**135 testable functional requirements** across 12 domains (`FR-IAM`: 11, `FR-ORG`: 13, `FR-CRM`: 11, `FR-LEAD`: 13, `FR-PIPE`: 11, `FR-ACT`: 10, `FR-COMM`: 11, `FR-RE`: 9, `FR-WF`: 12, `FR-ANL`: 12, `FR-BILL`: 13, `FR-ADM`: 9). Complete specifications live in [functional-requirements.md](./functional-requirements.md).

## 15. Non-Functional Requirements Summary

**28 measurable NFRs** spanning 19 categories, explicitly separating **Tier 1 Initial Pilot Capacity** (1–5 orgs, 100k–250k contacts, <= \$100/mo infra) from **Tier 2 Long-Term SaaS Target** (1,000 orgs, 50,000 users, 10M contacts, 1M monthly leads, 99.9% availability, core CRUD p95 < 300 ms). See [non-functional-requirements.md](./non-functional-requirements.md).

## 16. Business Rules Summary

**34 business rules** (hard invariants and recommended policies) governing tenant isolation, multi-org membership, sole-owner protection, phone normalization, atomic merging, idempotent webhooks, optimistic locking, exclusive unit holds, WhatsApp 24-hour window, opt-out enforcement, historical employee attribution, workflow loop caps, subscription grace periods, and AI HITL gates. See [business-rules.md](./business-rules.md).

## 17. AI Capabilities

Ten AI capabilities (`AI-LEAD-001`, `AI-INTENT-001`, `AI-EXTRACT-001`, `AI-REPLY-001`, `AI-SUMM-001`, `AI-KB-001`, `AI-DOC-001`, `AI-ANL-001`, `AI-WF-001`, `AI-NBA-001`) governed by six security rules (`AI-GOV-001`–`006`), guided by **deterministic automation first, AI second**. See [ai-requirements.md](./ai-requirements.md).

## 18. External Integrations

Provider-agnostic adapters for Website Forms/Webhooks (`INT-WEB-001`), Email (`INT-EMAIL-001`), WhatsApp Cloud API (`INT-WA-001`), Meta Lead Ads (`INT-META-001`), SMS (`INT-SMS-001`), Calendars (`INT-CAL-001`), Telephony (`INT-TEL-001`), Payment Gateways (`INT-PAY-001`), and LLM Providers (`INT-AI-001`). Includes verified 2026 platform and Bangladesh PDPA 2026 notes in [integration-requirements.md](./integration-requirements.md).

## 19. Success Metrics

Target outcomes (baselines currently `TBD`): 90% duplicate reduction (`SM-001`), 80% manual entry reduction (`SM-002`), >= 95% follow-up completion (`SM-003`), +15% relative conversion lift (`SM-004`), 90% reporting effort reduction (`SM-005`), <= 60s eligible lead assignment (`SM-006`), 0 cross-tenant leaks (`SM-007`), and <= \$100/mo pilot infra (`SM-008`). See [business-requirements.md](./business-requirements.md).

## 20. Dependencies

- Meta Business Verification & App Review (`INT-META-001`, `INT-WA-001`).
- Bangladesh Personal Data Protection Act, 2026 legal review (`SH-010`).
- Local/international payment gateway merchant onboarding (`INT-PAY-001`).
- Real customer discovery interviews to validate simulated UrbanNest assumptions (`ASM-001`).

## 21. Risks and Assumptions

12 tracked risks (`RISK-001`–`RISK-012`; top critical risks: budget-vs-scale mismatch and cross-tenant leakage) and 8 unverified assumptions (`ASM-001`–`ASM-008`). See [risks-and-assumptions.md](./risks-and-assumptions.md).

## 22. Release Strategy

Five incremental releases: **R1** Core CRM Foundation (starting with a thin vertical slice), **R2** AI-Assisted CRM, **R3** Workflow Automation, **R4** Enterprise Integrations, **R5** Advanced SaaS & Enterprise Capabilities. See [product-roadmap.md](./product-roadmap.md).

## 23. Open Questions

12 open questions (`OQ-001`–`OQ-012`) organized into 4 decision batches (Scope, Domain Rules, Security/Compliance/L10N, Commercial/AI/Billing). See [open-questions.md](./open-questions.md).

## 24. Approval Status

| Role | Name | Decision | Date | Notes |
| :--- | :--- | :--- | :--- | :--- |
| Project Owner (`SH-008`) | `TBD` | **Pending Review** | — | Do not proceed to architecture or coding until `OQ-001`–`OQ-012` (Batches A–C) are resolved. |
| Legal / Compliance (`SH-010`) | `TBD` | **Pending Review** | — | Required before production launch / PDPA 2026 sign-off. |
| Pilot Customer Sponsor (`SH-001`) | `TBD (Simulated)` | **Unverified** | — | Replace simulated inputs with real discovery interviews. |
