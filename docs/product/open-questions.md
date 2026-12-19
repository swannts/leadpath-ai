# Open Questions & Pending Decisions

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-OQ` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Decision Authority** | Project Owner (`SH-008`) with input from Legal/Sales stakeholders |
| **Related Docs** | [risks-and-assumptions.md](./risks-and-assumptions.md) · [product-roadmap.md](./product-roadmap.md) · [PRD.md](./PRD.md) |

> [!NOTE]
> Questions are grouped into **manageable decision batches**. Independent documentation proceeds while these remain open, and no default recommendation is treated as an approved requirement until signed off.

## Batch A — Scope & Release 1 Boundary *(Blocking Architecture)*

| ID | Question | Impact Area | Alternatives | Recommended Default | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-001` | Is Release 1 built strictly for real estate first (single pilot customer) while keeping `RE` decoupled, or are non-RE pilot industries expected in Year 1? | Scope, Roadmap | A: RE-first decoupled · B: Multi-vertical R1 | **A** — Fastest PMF with clean module seam (`FR-RE-*`). | Open |
| `OQ-005` | Are **live Facebook Lead Ads and WhatsApp Cloud API** mandatory blockers for Release 1 pilot go-live, or can R1 launch with Website Webhook + CSV Import + Manual logging while Meta App Review runs in parallel? | Timeline, Integrations | A: Defer FB/WA to R4/fast-follow · B: Pull FB/WA into R1 | **A** — De-risks Meta Business Verification/App Review delays (`RISK-004`). | Open |
| `OQ-006` | For Real Estate (`RE`), do we need **payment installment schedules / developer accounting** or strictly inventory, matching, site visits, and unit hold/booking status (default 48h TTL)? | Domain Scope | A: Hold/Booking only · B: Full installment ledger | **A** — Keep accounting/ERP out of CRM R1 (`ASM-008`). | Open |

## Batch B — Domain Rules & Operational Policies *(Affects Behavior)*

| ID | Question | Impact Area | Alternatives | Recommended Default | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-002` | What is the exact **duplicate lead window** when an existing Contact submits a new inquiry (e.g., always create new Lead per project, or suppress repeats within 30 days)? And how should shared family/corporate phone numbers behave? | Dedupe, Attribution | A: 30-day window + new project creates new Lead · B: Always merge into existing active Lead | **A** — Preserves multi-project buyer intent (`BR-LEAD-002`). | Open |
| `OQ-004` | Should **round-robin lead assignment** run 24/7 or pause outside branch business hours (e.g., 9 AM–7 PM `Asia/Dhaka`)? Does `SM-006` (<= 60s) exclude overnight leads? | Lead SLA, Routing | A: 24/7 auto-assign with morning reminder · B: Queue overnight until opening | **A** — Faster ownership visibility; start rep SLA timer at next business-hour start. | Open |
| `OQ-007` | Do field sales reps require an **offline-capable mobile experience / native app**, or is a fast responsive mobile web app sufficient for Releases 1–2? | UX, Cost | A: Responsive mobile web · B: PWA offline · C: Native iOS/Android | **A** — Lowest cost and fastest iteration for R1 (`NFR-USE-001`). | Open |

## Batch C — Security, Compliance & Localization *(High Risk)*

| ID | Question | Impact Area | Alternatives | Recommended Default | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-003` | Should **MFA** be mandatory for all Org Admins/Owners at Release 1 launch, and what is the maximum acceptable propagation delay for mid-session permission revocation (instant DB check vs. <= 60s token cache)? | Security, Perf | A: Instant check + mandatory MFA for Admins · B: <= 60s cache + optional MFA | **A** for Admin MFA; instant check for suspension/revocation (`BR-ORG-005`). | Open |
| `OQ-008` | Is an **English UI with full Bangla UTF-8 data support** acceptable for Release 1, or is full **Bangla (`bn-BD`) UI translation** mandatory for sales rep adoption? | L10N, UX | A: EN UI + BN data R1; BN UI R2 · B: Bilingual UI R1 | **A** — Externalize strings day one (`NFR-I18N-001`) so BN UI is low effort later. | Open |
| `OQ-010` | Do Bangladesh Personal Data Protection Act, 2026 rules or target enterprise clients mandate **in-country (Bangladesh) data residency** for production tenant databases and backups? | Legal, Infra, Cost | A: Single cost-effective region (verify w/ counsel) · B: BD local hosting | **Pending Legal Review (`SH-010`)** — Major cost impact on \$100/mo pilot budget (`ASM-007`). | Open |

## Batch D — Commercial Model, AI & Billing *(Affects Monetization)*

| ID | Question | Impact Area | Alternatives | Recommended Default | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `OQ-009` | What are the commercial SaaS policies for: (1) free trial length (14 vs 30 days, card-less?), (2) upgrade/downgrade proration, (3) grace period (default 14 days), (4) post-cancel data retention (30 vs 60 vs 90 days), and (5) pass-through billing for Meta WhatsApp/SMS/LLM credits? | Billing, Unit Econ | Standard B2B SaaS defaults vs. custom BD annual invoicing | 14-day card-less trial, immediate prorated upgrade, 14-day grace, 60-day read-only export, pass-through messaging fees. | Open |
| `OQ-011` | For Release 2 AI features, what monthly **AI token budget** per tenant (or per seat) is acceptable while protecting gross margins, and will tenants be allowed to bring their own API key (BYOK)? | AI, Cost | A: Platform-managed credits + hard cap · B: BYOK option for Enterprise | **A** for Starter/Growth; optional **B** for Enterprise R5. | Open |
| `OQ-012` | Which **initial payment gateway(s)** should Release 5 prioritize first: local Bangladesh (`SSLCommerz` / `bKash` / bank transfer) or international (`Stripe`)? | Billing, Market | A: Manual bank invoice for pilots + SSLCommerz/bKash · B: Stripe first | **A** — Matches initial Bangladesh beachhead market. | Open |
