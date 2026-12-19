# Requirements Traceability Matrix & Audit

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-RTM` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [business-requirements.md](./business-requirements.md) · [functional-requirements.md](./functional-requirements.md) · [acceptance-criteria.md](./acceptance-criteria.md) |

## 1. End-to-End Traceability Matrix

| Business Problem | Business Objective | Functional / AI / Int Requirements | Business Rules | User Story | Acceptance Criteria | Future Test Scenario |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `BP-001` Duplicate customer records | `BO-001` | `FR-CRM-001`, `003`, `005`, `006`, `008`; `FR-LEAD-009` | `BR-CRM-001`, `BR-CRM-002`, `BR-TENANT-002` | `US-CRM-001`, `US-CRM-002` | `AC-CRM-005`, `AC-CRM-006`, `AC-CRM-008` | Import 100k mixed phone formats; verify dedupe & atomic merge |
| `BP-002` Lost customer inquiries | `BO-002` | `FR-LEAD-001`, `002`; `FR-COMM-002`, `003`, `005`; `INT-WEB-001`, `INT-META-001`, `INT-WA-001` | `BR-LEAD-002`, `BR-LEAD-003` | `US-LEAD-002`, `US-COMM-001` | `AC-LEAD-002`, `AC-COMM-002`, `AC-COMM-005` | Replay duplicate webhooks 3x; verify 1 lead created & 0 silent drops |
| `BP-003` Manual lead assignment | `BO-002`, `BO-003` | `FR-LEAD-004`, `005`, `008`, `013`; `FR-WF-001` | `BR-LEAD-001`, `BR-LEAD-006`, `BR-COMM-003` | `US-LEAD-001`, `US-LEAD-004` | `AC-LEAD-004`, `AC-LEAD-005`, `AC-LEAD-008` | Concurrent assign version conflict; inactive/cross-tenant rejection |
| `BP-004` Missed follow-ups | `BO-003`, `BO-004` | `FR-ACT-001`, `002`, `005`, `007`, `010`; `FR-WF-002`; `AI-NBA-001` | `BR-COMM-003`, `BR-WF-001` | `US-ACT-001`, `US-ACT-002` | `AC-ACT-003`, `AC-ACT-007`, `AC-ACT-010` | Past-due escalation triggers alert without duplicate firing |
| `BP-005` Poor sales visibility | `BO-005` | `FR-PIPE-001`–`006`, `010`, `011`; `FR-ANL-001`–`006`, `010`–`012`; `AI-ANL-001` | `BR-PIPE-001`, `BR-PIPE-002`, `BR-ANL-001` | `US-PIPE-001`, `US-PIPE-002`, `US-ANL-001`, `US-AI-003` | `AC-PIPE-009`, `AC-PIPE-010`, `AC-ANL-001`, `AC-ANL-010`, `AC-AI-003` | Branch manager denied other branch roll-up; weighted forecast math check |
| `BP-006` Inconsistent communication | `BO-006` | `FR-COMM-001`–`004`, `006`–`011`; `AI-REPLY-001`, `AI-KB-001` | `BR-COMM-001`, `BR-COMM-002`, `BR-AI-001` | `US-COMM-001`, `US-AI-001`, `US-CRM-003` | `AC-COMM-002`, `AC-COMM-011`, `AC-AI-001` | Block free-form WA > 24h; block opted-out marketing send |
| `BP-007` Manual reporting | `BO-005` | `FR-ANL-001`–`009`, `FR-ANL-012` | `BR-ANL-001` | `US-ANL-001` | `AC-ANL-001`, `AC-ANL-009`, `AC-ANL-012` | Scheduled weekly report excludes suspended employee recipient |
| `BP-008` Inefficient lead qualification | `BO-004` | `FR-LEAD-006`, `007`, `010`, `011`; `FR-RE-001`–`008`; `AI-LEAD-001`, `AI-INTENT-001`, `AI-EXTRACT-001`, `AI-DOC-001` | `BR-LEAD-004`, `BR-LEAD-005`, `BR-RE-001`, `BR-RE-002` | `US-LEAD-003`, `US-RE-001`–`003`, `US-AI-002` | `AC-LEAD-010`, `AC-RE-006`, `AC-RE-008`, `AC-AI-002` | Concurrent unit hold lock (`409`); double convert blocked (`409`) |
| `BP-009` Lack of accountability | `BO-003`, `BO-007` | `FR-IAM-007`–`009`; `FR-LEAD-013`; `FR-PIPE-008`; `FR-WF-006`, `007`, `011`; `FR-ADM-006`, `007` | `BR-IAM-001`–`003`, `BR-ORG-003` | `US-IAM-002`, `US-WF-001`, `US-ADM-001` | `AC-IAM-008`, `AC-LEAD-013`, `AC-ADM-007` | Break-glass support session auto-expires & logs tenant-visible audit |
| `BP-010` Knowledge loss on turnover | `BO-001`, `BO-006`, `BO-007` | `FR-CRM-007`; `FR-COMM-007`; `FR-ACT-004`, `008`; `FR-IAM-006`, `009`; `FR-ORG-013`; `AI-SUMM-001` | `BR-ORG-004`, `BR-ORG-005`, `BR-ANL-001` | `US-IAM-003`, `US-ORG-002`, `US-LEAD-004` | `AC-IAM-009`, `AC-ORG-013`, `AC-ANL-004` | Sole owner exit blocked; departed rep's closed deals stay credited |
| *(SaaS Commercial)* | `BO-008` | `FR-BILL-001`–`013`; `FR-ADM-001`–`005`, `008`; `NFR-COST-001` | `BR-BILL-001`–`003` | `US-BILL-001` | `AC-BILL-001`–`013` | Failed renewal twice → single grace transition → read-only export |

## 2. Requirements Quality & Gap Audit

| Audit Check | Result | Notes / Action |
| :--- | :--- | :--- |
| **FRs without business justification (`BO-*`)** | **0 found** | All 135 FRs map to at least one `BO-001`–`BO-008`. |
| **Business Objectives without supporting FRs** | **0 found** | Every `BO-*` is backed by FRs, NFRs, and Success Metrics. |
| **FRs without Acceptance Criteria IDs** | **0 found** | All 135 FRs reference an `AC-*` ID in [acceptance-criteria.md](./acceptance-criteria.md). *(Note: several low-risk CRUD ACs are grouped concisely and should be expanded into full test cases during engineering sprint grooming.)* |
| **Minor Conflicting / Tension Requirements Identified** | **3 tensions documented** | 1. **\$100/mo budget (`SM-008`) vs. Tier 2 HA/scale (`NFR-SCAL-001`, `NFR-AVAIL-001`)** — resolved by separating Tier 1 pilot from Tier 2 long-term targets.<br>2. **Fast auto-assignment (`SM-006`: <= 60s) vs. non-working hours** — unresolved policy (`OQ-004`).<br>3. **Instant permission revocation (`BR-IAM-002`) vs. p95 < 300ms (`NFR-PERF-001`)** — resolve during architecture (`OQ-003`). |
| **Missing External Dependencies** | **3 tracked** | Meta Business Verification & App Review (`INT-META-001`), Bangladesh PDPA 2026 legal sign-off (`SH-010`), payment gateway merchant onboarding (`INT-PAY-001`). |
| **Unresolved High-Risk Assumptions** | **4 flagged** | `ASM-001` (simulated customer), `ASM-004` (R1 without live FB/WA), `ASM-007` (data residency), `ASM-008` (no installment accounting in R1). |
| **Typo / Cross-Ref Fix Noted** | **Clean (0 open)** | All FR/BR/NFR/AC counts verified by script against canonical files (`FR`: 135, `NFR`: 28, `BR`: 34, `US`: 28, `UC`: 14, `AI`: 16, `INT`: 9, `RISK`: 12, `ASM`: 8, `OQ`: 12). |
