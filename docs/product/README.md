# LeadPath AI — Product Discovery & Requirements Documentation

| Field | Value |
| :--- | :--- |
| **Product Name** | LeadPath AI |
| **Repository** | `https://github.com/swannts/leadpath-ai` |
| **Product Type** | B2B Multi-Tenant SaaS |
| **Product Category** | AI-Powered Enterprise CRM and Business Automation |
| **Initial Vertical / Market** | Real Estate — Dhaka, Bangladesh (Future: International) |
| **Initial Reference Scenario** | UrbanNest Properties *(simulated discovery input)* |
| **Document Status** | `Draft` |
| **Version** | `0.1.0` |
| **Last Updated** | 2026-12-19 |

> [!NOTE]
> This documentation suite covers **product discovery and requirements engineering only**. No application code, database schemas, infrastructure configurations, or final technology choices are included in version `0.1.0`. All customer details for **UrbanNest Properties** are simulated discovery inputs and must not be treated as verified field research or approved commitments.

## Documentation Navigation Index

| # | Document | Purpose | Key IDs Defined |
| :--- | :--- | :--- | :--- |
| 1 | [PRD.md](./PRD.md) | Master Product Requirements Document (24 sections) | References all IDs |
| 2 | [business-requirements.md](./business-requirements.md) | Business problems, objectives, success metrics, and scope | `BP-*`, `BO-*`, `SM-*` |
| 3 | [stakeholder-analysis.md](./stakeholder-analysis.md) | Stakeholder map, power/interest matrix, and FDE engagement plan | `SH-*` |
| 4 | [user-personas.md](./user-personas.md) | Primary and secondary user personas across tenant & platform roles | `PER-*` |
| 5 | [business-processes.md](./business-processes.md) | As-is and to-be workflows with GitHub-compatible Mermaid diagrams | `PROC-*` |
| 6 | [domain-glossary.md](./domain-glossary.md) | Bounded contexts, ubiquitous language, and core vs. vertical separation | Domain terms |
| 7 | [functional-requirements.md](./functional-requirements.md) | Detailed, testable functional requirements across 12 domains | `FR-*` |
| 8 | [non-functional-requirements.md](./non-functional-requirements.md) | Measurable quality attributes, initial vs. long-term capacity | `NFR-*` |
| 9 | [business-rules.md](./business-rules.md) | Domain policies, invariants, and enterprise edge-case rules | `BR-*` |
| 10 | [user-stories.md](./user-stories.md) | Agile user stories linked to personas, rules, and acceptance criteria | `US-*` |
| 11 | [use-cases.md](./use-cases.md) | Step-by-step use cases with main, alternate, and exception flows | `UC-*` |
| 12 | [acceptance-criteria.md](./acceptance-criteria.md) | Single source of truth for Given/When/Then acceptance criteria | `AC-*` |
| 13 | [requirements-traceability.md](./requirements-traceability.md) | End-to-end traceability matrix and gap/conflict audit | Matrix & audit |
| 14 | [ai-requirements.md](./ai-requirements.md) | AI capabilities, deterministic vs. AI matrix, and safety guardrails | `AI-*` |
| 15 | [integration-requirements.md](./integration-requirements.md) | External channels, webhooks, APIs, and compliance constraints | `INT-*` |
| 16 | [risks-and-assumptions.md](./risks-and-assumptions.md) | Risk register, mitigation plans, and unverified assumptions | `RISK-*`, `ASM-*` |
| 17 | [open-questions.md](./open-questions.md) | Batched unresolved decisions requiring project owner input | `OQ-*` |
| 18 | [product-roadmap.md](./product-roadmap.md) | MoSCoW prioritization, Releases 1–5, and vertical slice | Release plan |
| 19 | [changelog.md](./changelog.md) | Revision history for the requirements documentation suite | Version log |

## Requirement Identifier Standards

Every requirement is defined **once** in its canonical document and referenced elsewhere by ID. Identifiers are permanent and must never be reused for a different requirement.

| Prefix | Meaning | Canonical Document |
| :--- | :--- | :--- |
| `BP-NNN` | Business Problem | [business-requirements.md](./business-requirements.md) |
| `BO-NNN` | Business Objective | [business-requirements.md](./business-requirements.md) |
| `SM-NNN` | Success Metric | [business-requirements.md](./business-requirements.md) |
| `FR-<DOMAIN>-NNN` | Functional Requirement | [functional-requirements.md](./functional-requirements.md) |
| `NFR-<CAT>-NNN` | Non-Functional Requirement | [non-functional-requirements.md](./non-functional-requirements.md) |
| `BR-<DOMAIN>-NNN` | Business Rule | [business-rules.md](./business-rules.md) |
| `US-<DOMAIN>-NNN` | User Story | [user-stories.md](./user-stories.md) |
| `UC-<DOMAIN>-NNN` | Use Case | [use-cases.md](./use-cases.md) |
| `AC-<DOMAIN>-NNN` | Acceptance Criterion | [acceptance-criteria.md](./acceptance-criteria.md) |
| `AI-<AREA>-NNN` | AI Capability / Governance Requirement | [ai-requirements.md](./ai-requirements.md) |
| `INT-<SYS>-NNN` | Integration Requirement | [integration-requirements.md](./integration-requirements.md) |
| `RISK-NNN` | Project / Product Risk | [risks-and-assumptions.md](./risks-and-assumptions.md) |
| `ASM-NNN` | Unverified Assumption | [risks-and-assumptions.md](./risks-and-assumptions.md) |
| `OQ-NNN` | Open Question | [open-questions.md](./open-questions.md) |

## Reading Guide by Role

- **Project Owner / Executive**: Start with [PRD.md](./PRD.md), [business-requirements.md](./business-requirements.md), [product-roadmap.md](./product-roadmap.md), and [open-questions.md](./open-questions.md).
- **Forward Deployed Engineer (FDE)**: Read [stakeholder-analysis.md](./stakeholder-analysis.md), [business-processes.md](./business-processes.md), [integration-requirements.md](./integration-requirements.md), and [risks-and-assumptions.md](./risks-and-assumptions.md).
- **Product Manager / Business Analyst**: Focus on [domain-glossary.md](./domain-glossary.md), [functional-requirements.md](./functional-requirements.md), [business-rules.md](./business-rules.md), and [requirements-traceability.md](./requirements-traceability.md).
- **Solution Architect / Engineering Lead** *(next phase)*: Review [non-functional-requirements.md](./non-functional-requirements.md), [ai-requirements.md](./ai-requirements.md), [business-rules.md](./business-rules.md), and [acceptance-criteria.md](./acceptance-criteria.md).

## Current Status & Next Gate

This documentation set is **Draft v0.1.0**. Documentation completeness does **not** equal business approval. Do not begin system architecture, database schema design, or application coding until the project owner reviews the batch of unresolved questions in [open-questions.md](./open-questions.md) and formally signs off on Release 1 scope in [PRD.md](./PRD.md).
