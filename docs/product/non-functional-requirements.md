# Non-Functional Requirements

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-NFR` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [PRD.md](./PRD.md) · [business-requirements.md](./business-requirements.md) · [risks-and-assumptions.md](./risks-and-assumptions.md) |

## 1. Capacity Tiers: Initial Pilot vs. Long-Term Target

> [!IMPORTANT]
> **Critical Reality Check:** UrbanNest's **\$100/month initial infrastructure budget** applies **only** to **Tier 1 (Initial Pilot Capacity)**. It **cannot** satisfy Tier 2 long-term multi-tenant targets (1,000 orgs, 50,000 users, 10M contacts, 1M monthly leads, 99.9% HA). Architecture in the next phase must design logical boundaries for Tier 2 while deploying physically at Tier 1 to preserve unit economics.

| Dimension | Tier 1: Initial Pilot Capacity *(Proposed)* | Tier 2: Long-Term SaaS Target *(Proposed — Requires Validation)* |
| :--- | :--- | :--- |
| Active Organizations | 1–5 (UrbanNest anchor tenant) | 1,000 organizations |
| Total Registered Users | 120–500 (50–200 concurrent peak) | 50,000 users (~5,000 concurrent peak) |
| Stored Contact Records | 100,000 – 250,000 | 10,000,000 contacts |
| Incoming Monthly Leads | 5,000 – 20,000 / month | 1,000,000 leads / month (~23/min avg, ~150/min peak) |
| Availability Target | 99.0% – 99.5% (single-region, planned maintenance window) | **99.9%** (~43.8 min max unplanned downtime/month) |
| Core CRUD API Latency | p95 <= 400 ms (p50 <= 120 ms) | **p95 < 300 ms** (excluding third-party APIs & AI calls) |
| Target Monthly Infra Budget | **<= \$100/month** *(excl. LLM tokens & WA/SMS pass-through)* | Unit-economics driven (scaled by tenant revenue) |

## 2. Measurable Non-Functional Requirements (`NFR-*`)

| ID | Category | Requirement Statement (Measurable) | Measurement Condition / Acceptance Method | Tier | Priority | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `NFR-PERF-001` | Performance | Core CRUD API endpoints (contacts, leads, deals, tasks) must achieve **p95 response time < 300 ms** at Tier 2 target load (<= 400 ms at Tier 1). | Automated load test over 15-min sustained run, single-region network, excluding external webhooks & LLM calls | T1/T2 | Must Have | Proposed |
| `NFR-PERF-002` | Performance | Lead capture webhook ingestion must acknowledge receipt with HTTP 2xx in **p95 < 500 ms** by decoupling heavy processing asynchronously. | Synthetic webhook burst test (100 req/s for 60s) | T1/T2 | Must Have | Proposed |
| `NFR-PERF-003` | Performance | Standard list/filter queries on a tenant with 100,000 contacts (T1) or 1,000,000 contacts (T2) must return page 1 (50 rows) in **p95 < 600 ms**. | Benchmarked with realistic multi-column filters & search | T1/T2 | Must Have | Proposed |
| `NFR-SCAL-001` | Scalability | Stateless application layer and background workers must scale horizontally to support **1,000 orgs, 50,000 users, 10M contacts, and 1M monthly leads** without re-architecting domain boundaries. | Architecture review + progressive load testing | T2 | Should Have | Proposed |
| `NFR-SCAL-002` | Scalability | Bulk CSV/Excel imports of up to 100,000 rows must execute asynchronously in chunked batches without degrading interactive UI p95 latency beyond 25%. | Concurrent import + interactive load test | T1/T2 | Must Have | Proposed |
| `NFR-AVAIL-001` | Availability | Tier 2 production must achieve **99.9% monthly uptime** (Tier 1 pilot: 99.5% excluding announced off-peak maintenance). | External synthetic health probe every 60s | T1/T2 | Must Have | Proposed |
| `NFR-REL-001` | Reliability | Incoming webhook/event pipelines must achieve **0% silent message loss**; transient failures retry with exponential backoff and dead-letter queue visibility after max retries. | Chaos test simulating 5-min downstream failure | T1/T2 | Must Have | Proposed |
| `NFR-REL-002` | Reliability | Mutating lead-capture, assignment, conversion, and billing endpoints must support **idempotency keys** so retried requests after network timeouts do not duplicate records. | Automated replay test sending identical keys 5x | T1/T2 | Must Have | Proposed |
| `NFR-SEC-001` | Security | All traffic in transit must use TLS 1.2+ and sensitive data at rest (PII backups, secrets, API tokens, integration credentials) must be encrypted. | Security configuration audit & scan | T1/T2 | Must Have | Proposed |
| `NFR-SEC-002` | Security | Tenant isolation must be enforced at **both** application authorization and data-access layers (e.g., scoped queries/policies) and verified with automated cross-tenant negative tests covering 100% of API resources. | CI security test suite with 2 synthetic tenants | T1/T2 | Must Have | Proposed |
| `NFR-SEC-003` | Security | Passwords must be hashed with a modern memory-hard algorithm; auth/login endpoints must enforce rate limiting and account lockout/throttling against brute force. | Security review & penetration test checklist | T1/T2 | Must Have | Proposed |
| `NFR-SEC-004` | Security | Zero unauthenticated endpoints may expose tenant PII; webhook endpoints must verify cryptographic provider signatures (e.g., HMAC) before processing payloads. | Negative auth & tampered-signature test | T1/T2 | Must Have | Proposed |
| `NFR-SEC-005` | Security | AI endpoints must enforce prompt-injection mitigation, output validation, and strict tool allow-lists per `AI-GOV-*`. | Adversarial prompt evaluation suite | R2 | Must Have | Proposed |
| `NFR-PRIV-001` | Privacy | System must record verifiable consent timestamps, channel, purpose, and opt-out state to support **Bangladesh Personal Data Protection Act, 2026** obligations. | Compliance walkthrough & schema review | T1/T2 | Must Have | Proposed |
| `NFR-PRIV-002` | Privacy | Data subject access, correction, and deletion/anonymization requests must be completable within **30 calendar days** (target: <= 7 days) with an auditable completion record. | Simulated DSR drill | T1/T2 | Must Have | Proposed |
| `NFR-MAINT-001` | Maintainability | Core CRM domain rules must remain decoupled from the Real Estate vertical module (`RE`) and external vendor adapters (Meta, SMS, LLM, Payments) behind clear interfaces. | Architecture & dependency boundary review | T1/T2 | Must Have | Proposed |
| `NFR-MAINT-002` | Maintainability | Critical domain invariants (`BR-TENANT-*`, `BR-LEAD-*`, `BR-RE-001`, `BR-BILL-*`) must have automated unit/integration test coverage >= 85%. | Automated test coverage gate (next phase) | T1/T2 | Should Have | Proposed |
| `NFR-OBS-001` | Observability | Every API request, background job, webhook, and AI invocation must emit structured logs with correlation ID, tenant ID (anonymized where needed), user ID, latency, and outcome—**never logging raw passwords, tokens, or unredacted PII**. | Log sampling & secret-scrubbing audit | T1/T2 | Must Have | Proposed |
| `NFR-OBS-002` | Observability | Platform ops must have automated alerts for: error rate > 2% over 5 min, webhook queue lag > 2 min, p95 latency breach > 15 min, failed billing webhook, and backup failure. | Alerting runbook & synthetic fire drill | T1/T2 | Must Have | Proposed |
| `NFR-ACC-001` | Accessibility | Primary web application workflows (login, lead list, detail, task creation, pipeline board) must target **WCAG 2.1 Level AA** (keyboard navigation, contrast >= 4.5:1, semantic labels). | Automated accessibility audit + keyboard test | T1/T2 | Should Have | Proposed |
| `NFR-USE-001` | Usability | Field sales reps on mobile viewports (360px+) must be able to log a call outcome or schedule a follow-up in **<= 3 taps / < 20 seconds** on typical 4G mobile networks in Bangladesh. | Usability test with 5 target reps | T1/T2 | Must Have | Proposed |
| `NFR-I18N-001` | Internationalization | All UI strings, date/time formats, phone formats, and currency codes must be externalized to support multiple locales without code forks (initial: English; next: Bangla `bn-BD`). | Locale switching smoke test (`en-US`, `bn-BD`) | T1/T2 | Should Have | Proposed |
| `NFR-L10N-001` | Localization | Default tenant localization for Bangladesh must support **BDT (`৳`)** currency formatting, **Asia/Dhaka (UTC+6)** timezone, **`+880`** phone normalization, and UTF-8 **Bangla text** storage/search (including AI queries & PDF exports). | Bangla UTF-8 round-trip test | T1/T2 | Must Have | Proposed |
| `NFR-DATA-001` | Data Integrity | Multi-step business transitions (lead conversion, contact merge, unit booking, ownership transfer) must execute atomically—no partial/corrupted states on failure. | Fault-injection integration test | T1/T2 | Must Have | Proposed |
| `NFR-BKP-001` | Backup & Recovery | Automated encrypted database backups must run at least daily (T1) with point-in-time recovery (T2), and backup **restore drills** must be tested at least quarterly. | Documented restore drill with checksum verification | T1/T2 | Must Have | Proposed |
| `NFR-DR-001` | Disaster Recovery | Recovery targets — **Tier 1:** RPO <= 24h, RTO <= 4h. **Tier 2:** RPO <= 15 min, RTO <= 1h. | DR tabletop & restore exercise | T1/T2 | Must Have | Proposed |
| `NFR-RET-001` | Data Retention | Default proposed retention: active CRM data for life of active subscription; cancelled tenant data retained read-only for 60 days (`OQ-009`); immutable security/audit logs >= 365 days; webhook raw payloads 30 days. | Retention policy job verification | T1/T2 | Should Have | Proposed |
| `NFR-AUD-001` | Auditability | Security-sensitive and business-critical mutations (role changes, logins, exports, lead/deal reassignment, merges, bookings, billing events, support access, AI actions) must write **append-only** audit logs recording who, what, when, tenant, before/after summary, and correlation ID. | Tamper-resistance & completeness review | T1/T2 | Must Have | Proposed |
| `NFR-API-001` | API Compatibility | Public/external REST APIs and webhooks must be explicitly versioned, document deprecation windows (>= 90 days for breaking changes), and avoid breaking existing tenant integrations silently. | API contract check | T2 | Should Have | Proposed |
| `NFR-COST-001` | Operational Costs | Platform must enforce per-tenant spend visibility and configurable hard/soft caps on variable cost drivers (LLM tokens, outbound SMS/WA templates, file storage) to protect pilot \$100/month budget and SaaS gross margin. | Cost simulation + cap enforcement test | T1/T2 | Must Have | Proposed |

## 3. FDE Educational Note: Designing for Tier 2, Deploying at Tier 1
A common early-stage mistake is either:
1. **Over-engineering day one** (Kubernetes, microservices, multi-region Kafka) → burns the \$100/month budget and stalls delivery for months.
2. **Under-engineering boundaries** (hard-coding single tenant or mixing real estate tables into core lead code) → forces an expensive rewrite at customer #10.

The pragmatic FDE path is **strong logical boundaries, simple physical deployment**: build strict tenant scoping, modular domain seams, and async event contracts now, while running Tier 1 on modest managed infrastructure.
