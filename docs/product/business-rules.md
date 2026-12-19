# Business Rules

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-BRULE` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [functional-requirements.md](./functional-requirements.md) · [business-processes.md](./business-processes.md) · [ai-requirements.md](./ai-requirements.md) |

> [!NOTE]
> Rules tagged **`Recommended Policy`** represent proposed defaults that require project owner confirmation before becoming hard engineering contracts. Rules tagged **`Hard Invariant`** represent foundational security, legal, or multi-tenant correctness rules.

## 1. Multi-Tenancy & Organization Rules (`BR-TENANT-*`, `BR-ORG-*`)

| ID | Rule Statement | Enforcement Level | Classification | Linked FR / Process |
| :--- | :--- | :--- | :--- | :--- |
| `BR-TENANT-001` | Every tenant-owned record (contacts, leads, deals, activities, conversations, properties, workflows, reports, AI embeddings, audit logs) must belong to exactly one Organization (`tenant_id`). Cross-tenant reads, writes, merges, assignments, and AI retrievals are strictly prohibited. | Server-side hard block | Hard Invariant | `FR-ORG-011`, `AI-GOV-002` |
| `BR-TENANT-002` | The same real-world customer (same phone/email) may exist independently in multiple Organizations. Deduplication and merging must never leak or reveal existence across tenant boundaries. | Server-side hard block | Hard Invariant | `FR-CRM-005`, `FR-ORG-011` |
| `BR-ORG-001` | A single global User identity may hold Memberships in multiple Organizations simultaneously. Switching active organization must reset cached UI state and re-scope every API call and permission check to the newly active tenant. | Server-side + session context | Hard Invariant | `FR-ORG-005`, `FR-ORG-006` |
| `BR-ORG-002` | An employee may be assigned to multiple Branches and Teams within the same Organization; their visible data scope is the union of authorized scopes granted by their active roles. | Server-side RBAC | Recommended Policy | `FR-ORG-007`, `FR-ORG-009` |
| `BR-ORG-003` | A Sales Manager may supervise multiple Teams or Branches without gaining Organization Admin privileges (such as billing, ownership transfer, or global export). | Server-side RBAC | Recommended Policy | `FR-IAM-007`, `FR-ORG-009` |
| `BR-ORG-004` | An Organization must always have at least one active **Owner** Membership. Removing, suspending, or leaving by the sole Owner is blocked until ownership is explicitly transferred and accepted by another active member. | Server-side transaction | Hard Invariant | `FR-ORG-013`, `PROC-014` |
| `BR-ORG-005` | Suspending or removing a Membership immediately invalidates that member's tenant-scoped sessions and API tokens on the next request; any global User sessions for *other* Organizations remain unaffected. | Immediate revocation | Hard Invariant | `FR-IAM-006`, `FR-IAM-009` |

## 2. Identity & Access Control Rules (`BR-IAM-*`)

| ID | Rule Statement | Enforcement Level | Classification | Linked FR / Process |
| :--- | :--- | :--- | :--- | :--- |
| `BR-IAM-001` | Authorization follows **default-deny**: every action requires an explicit permission granted within the active Organization. | Server-side middleware | Hard Invariant | `FR-IAM-007`, `FR-IAM-008` |
| `BR-IAM-002` | Permission or role changes affecting an active user must take effect on the next authorized API call without requiring manual logout/login (or within <= 60s if short-lived claims are used; see `OQ-003`). | Policy check | Recommended Policy | `FR-IAM-008` |
| `BR-IAM-003` | Platform Support access to tenant data requires explicit ticket justification, time-bound approval (default <= 4 hours), read-only default, and immutable audit logging visible to the Tenant Owner. | Break-glass workflow | Hard Invariant | `FR-ADM-007` |
| `BR-IAM-004` | Unverified email accounts may not invite team members, export customer data, or configure external webhooks. | Server-side gate | Recommended Policy | `FR-IAM-003` |

## 3. Contact & Lead Rules (`BR-CRM-*`, `BR-LEAD-*`)

| ID | Rule Statement | Enforcement Level | Classification | Linked FR / Process |
| :--- | :--- | :--- | :--- | :--- |
| `BR-CRM-001` | Phone numbers are normalized to E.164 format (defaulting 11-digit local Bangladesh numbers starting with `01` to `+880`) and emails are trimmed/lowercased before duplicate matching. | Validation & normalization | Recommended Policy | `FR-CRM-005` |
| `BR-CRM-002` | Merging two Contacts preserves *all* historical leads, deals, activities, conversations, and source attributions under the surviving Contact, creates a merge audit record, and keeps an alias pointer from the merged ID. | Atomic transaction | Hard Invariant | `FR-CRM-006` |
| `BR-CRM-003` | Data deletion requests (per Bangladesh Personal Data Protection Act, 2026) must anonymize or erase personal identifiers while preserving non-PII financial/audit aggregates where legally required. | Compliance workflow | Hard Invariant | `FR-CRM-011`, `NFR-PRIV-002` |
| `BR-LEAD-001` | Only **Active** members with eligible sales roles in the same Organization may be assigned as a Lead or Deal owner. Assigning inactive, suspended, removed, or cross-tenant users is rejected. | Server-side hard block | Hard Invariant | `FR-LEAD-004`, `FR-LEAD-008` |
| `BR-LEAD-002` | When an existing Contact submits a new independent inquiry (different property/project or outside configurable dedupe window, default 30 days), the system links a **new Lead** to the existing Contact rather than silently discarding the inquiry. | Configurable rule | Recommended Policy (`OQ-002`) | `FR-LEAD-002`, `FR-LEAD-009` |
| `BR-LEAD-003` | Duplicate external webhook deliveries (matching provider event ID / idempotency key) must return success without creating duplicate Leads or firing duplicate assignments/notifications. | Idempotency constraint | Hard Invariant | `FR-LEAD-002`, `INT-META-001` |
| `BR-LEAD-004` | Transitioning a Lead to `Disqualified` or a Deal to `Lost` requires selecting a standardized reason code from the tenant's catalog. | Server-side validation | Recommended Policy | `FR-LEAD-011`, `FR-LEAD-012` |
| `BR-LEAD-005` | A Lead can be converted to a Deal at most once. Concurrent conversion attempts must allow exactly one to succeed and return a conflict error to others. | Optimistic lock / state guard | Hard Invariant | `FR-LEAD-010` |
| `BR-LEAD-006` | Concurrent edits to the same Lead ownership or stage must use version checking (optimistic concurrency) so silent last-write-wins overwrites never lose manager assignments. | Version check | Hard Invariant | `FR-LEAD-004`, `FR-LEAD-008` |

## 4. Pipeline, Real Estate & Communication Rules (`BR-PIPE-*`, `BR-RE-*`, `BR-COMM-*`)

| ID | Rule Statement | Enforcement Level | Classification | Linked FR / Process |
| :--- | :--- | :--- | :--- | :--- |
| `BR-PIPE-001` | Pipeline stages cannot be deleted while active Deals occupy them; admins must archive the stage or migrate existing Deals first. | Referential guard | Hard Invariant | `FR-PIPE-002` |
| `BR-PIPE-002` | Weighted forecast value equals `deal_value * stage_probability / 100`, where `deal_value >= 0` and `0 <= stage_probability <= 100`. | Derived calculation | Hard Invariant | `FR-PIPE-010` |
| `BR-RE-001` | A Property Unit may have at most **one** active `On Hold` or `Booked` reservation at any instant. Concurrent reservation attempts must fail cleanly for the second requester. | Exclusive state lock | Hard Invariant | `FR-RE-003`, `FR-RE-008` |
| `BR-RE-002` | Expired `On Hold` reservations (default 48 hours unless extended by Sales Manager / Property Ops) automatically revert the unit to `Available` and notify the Deal owner. | Scheduled policy | Recommended Policy (`OQ-006`) | `FR-RE-003`, `FR-RE-008` |
| `BR-COMM-001` | Outbound WhatsApp free-form messages are only permitted within Meta's active 24-hour customer service window; outside that window, only pre-approved templates may be dispatched. | Channel policy guard | Hard Invariant | `FR-COMM-002`, `INT-WA-001` |
| `BR-COMM-002` | Contacts marked `Opted Out` for a channel/purpose (e.g., WhatsApp marketing) must be hard-blocked from bulk/automated outbound messages on that channel/purpose. | Pre-send hard block | Hard Invariant | `FR-COMM-011`, `FR-CRM-011` |
| `BR-COMM-003` | Notification delivery failure (email/push/SMS) must never roll back a committed business mutation (such as Lead assignment or Deal closure); notifications execute asynchronously with retries. | Decoupled side effect | Hard Invariant | `FR-LEAD-004`, `FR-ACT-005` |

## 5. Automation, Analytics, Billing & AI Rules (`BR-WF-*`, `BR-ANL-*`, `BR-BILL-*`, `BR-AI-*`)

| ID | Rule Statement | Enforcement Level | Classification | Linked FR / Process |
| :--- | :--- | :--- | :--- | :--- |
| `BR-WF-001` | Workflow executions must carry a deduplication key `(workflow_id, trigger_event_id)` and a recursion depth cap (default max 3 chained triggers) to prevent infinite loops and duplicate execution. | Runtime guard | Hard Invariant | `FR-WF-010`, `FR-WF-012` |
| `BR-ANL-001` | Historical sales and activity metrics must retain original owner attribution even after an employee is suspended or removed from the Organization (`Former Employee` label supported). | Immutable history | Hard Invariant | `FR-ANL-004`, `PROC-014` |
| `BR-BILL-001` | Feature entitlements and usage limits (seats, contacts, monthly leads, AI credits, automation runs) must be checked server-side on every gated operation. | Server-side entitlement | Hard Invariant | `FR-BILL-003`, `FR-BILL-004` |
| `BR-BILL-002` | If a subscription expires or payment fails mid-operation, in-flight valid transactions complete, the tenant enters a configurable grace period (default 14 days), and then transitions to read-only export mode (`OQ-009`). | Graceful degradation | Recommended Policy | `FR-BILL-010`, `FR-BILL-012` |
| `BR-BILL-003` | Cancelling a subscription must never immediately delete tenant data; data remains exportable for at least 30–90 days post-cancellation (`OQ-009`) before scheduled archival/purge. | Retention policy | Recommended Policy | `FR-BILL-013`, `NFR-RET-001` |
| `BR-AI-001` | AI actions that communicate externally with customers, quote pricing, commit inventory, modify bulk records, or trigger workflows require explicit **human approval** by an authorized user (`HITL`). | Policy gate | Hard Invariant | `AI-GOV-003`, `AI-REPLY-001` |
| `BR-AI-002` | AI retrieval, summarization, analytics, and tool execution must run strictly under the **effective permissions and active tenant scope** of the invoking user. | Pre-retrieval filter | Hard Invariant | `AI-GOV-001`, `AI-GOV-002` |
