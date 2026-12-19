# Acceptance Criteria Catalog

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-AC` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Related Docs** | [functional-requirements.md](./functional-requirements.md) · [user-stories.md](./user-stories.md) · [requirements-traceability.md](./requirements-traceability.md) |

> [!NOTE]
> All acceptance criteria are written in testable **Given / When / Then** format and serve as the basis for future automated test scenarios. All criteria start as **`Proposed`**.

## Critical Domain Acceptance Criteria

### `AC-LEAD-004` — Assign a lead *(Full Enterprise Edge-Case Coverage — refs `US-LEAD-001`, `FR-LEAD-004`)*
- **Normal flow:**
  - **Given** an unassigned lead in Org A and an active sales rep in Org A
  - **When** an authorized sales manager in Org A assigns the lead to that rep
  - **Then** the lead ownership is updated, an immutable assignment history entry is recorded, and the assigned rep notification is queued asynchronously.
- **Unauthorized assignment:** **Given** a sales rep without `leads.assign` permission **When** they attempt to assign a lead to another rep **Then** the request is rejected with `403 Forbidden` and ownership remains unchanged.
- **Cross-tenant assignment:** **Given** a lead in Org A and a user belonging only to Org B **When** a manager in Org A attempts to assign the lead to Org B's user **Then** the request is rejected (`403/404`), no cross-tenant existence is revealed, and ownership remains unchanged.
- **Inactive employee assignment:** **Given** a suspended or removed employee in Org A **When** a manager tries to assign a lead to them **Then** the system rejects with `422 Unprocessable Entity` explaining the rep is inactive.
- **Concurrent assignment:** **Given** two managers load lead version `v3` simultaneously **When** Manager 1 assigns to Rep A (succeeds, now `v4`) and Manager 2 submits assignment to Rep B referencing `v3` **Then** Manager 2 receives `409 Conflict` and must refresh before retrying.
- **Duplicate submission:** **Given** a client retries the exact same assignment request with the same idempotency key after a timeout **When** the server processes the retry **Then** it returns the original success result without writing duplicate history entries or duplicate notifications.
- **Notification failure:** **Given** email/push notification provider is unreachable **When** an authorized manager assigns a lead **Then** the assignment **remains committed** in the CRM and the notification job retries asynchronously (`BR-COMM-003`).

### IAM & Multi-Tenancy (`AC-IAM-*`, `AC-ORG-*`)
- **`AC-IAM-001`** *(Registration)*: Given a new valid email When submitted Then an unverified user is created with a hashed password and a verification email is queued; duplicate email returns a safe non-enumerating response.
- **`AC-IAM-002`** *(Auth)*: Given verified valid credentials When submitted Then a session is issued scoped to the default/last org; repeated bad passwords trigger throttling.
- **`AC-IAM-003`** *(Email verify)*: Given a valid unexpired token When clicked Then email becomes verified; expired or reused token fails safely with resend option.
- **`AC-IAM-004`** *(Password reset)*: Given a valid reset token When new strong password submitted Then password updates and prior active sessions are revoked.
- **`AC-IAM-005`** *(MFA)*: Given MFA enabled When logging in with valid password Then access is denied until a valid unused TOTP or backup recovery code is supplied.
- **`AC-IAM-006`** *(Sessions)*: Given 3 active device sessions When user clicks "Sign out all devices" Then all 3 tokens fail on the next API request.
- **`AC-IAM-007`** *(RBAC)*: Given a built-in role is cloned and edited When assigned to a member Then only explicitly granted permissions are allowed (`BR-IAM-001`).
- **`AC-IAM-008`** *(Mid-session perm change)*: Given a logged-in user whose export permission is revoked mid-session When they immediately call the export endpoint Then the request fails with `403` without requiring logout.
- **`AC-IAM-009`** *(Suspension)*: Given an active member of Org A and Org B When suspended in Org A Then Org A sessions fail immediately while Org B sessions continue normally (`BR-ORG-005`).
- **`AC-IAM-010`** *(Recovery)*: Given a suspended member When reactivated with an available seat Then access restores without auto-returning previously reassigned leads.
- **`AC-IAM-011`** *(SSO)*: Given Enterprise SAML/OIDC configured When user logs in via corporate IdP Then valid signed assertion maps to org role; tampered assertion fails.
- **`AC-ORG-001`** *(Org creation)*: Given a verified user When creating an org with unique slug Then isolated tenant, default pipeline, roles, and Owner membership are provisioned atomically.
- **`AC-ORG-002`–`004`** *(Profile/Settings/Members)*: Given Org Admin When updating profile, `Asia/Dhaka` / `BDT` settings, or inviting a member within seat limit Then changes persist and are audit-logged; exceeding seat limit blocks invite.
- **`AC-ORG-005`–`006`** *(Multi-org & switch)*: Given User in Org A and Org B When switching from A to B Then cached UI state clears and API requests strictly reflect Org B permissions.
- **`AC-ORG-007`–`010`** *(Hierarchy)*: Given Org Admin When creating branches/teams and reporting lines Then circular manager chains are rejected and multi-branch reps see combined authorized scope.
- **`AC-ORG-011`** *(Isolation)*: Given Org A and Org B exist When any API endpoint, search, export, or AI query is invoked with Org A context referencing an Org B record ID Then access is denied (`403/404`) with zero data returned.
- **`AC-ORG-012`** *(Lifecycle)*: Given a tenant transitions to `Cancelled/Read-Only` When a user attempts a write mutation Then it is blocked while authorized exports remain allowed.
- **`AC-ORG-013`** *(Ownership transfer)*: Given a sole Owner When attempting to leave without transfer Then action is blocked; after transferring to an active member who accepts via confirmation, the original Owner can leave safely.

### Contacts, Leads & Pipeline (`AC-CRM-*`, `AC-LEAD-*`, `AC-PIPE-*`)
- **`AC-CRM-001`–`004`** *(Contacts/Accounts/Channels/Links)*: Given local BD phone `01711-000000` When saved Then it normalizes to `+8801711000000`; multiple phones/emails stored with primary flags; self-links rejected.
- **`AC-CRM-005`** *(Dedupe)*: Given existing contact `+8801711000000` When creating/importing same normalized phone Then high-confidence duplicate warning appears without checking other tenants.
- **`AC-CRM-006`** *(Merge)*: Given two duplicate contacts with separate leads and notes When merged Then all history moves atomically to the surviving ID and a merge audit log is written.
- **`AC-CRM-007`–`010`** *(Timeline/Import/Fields/Tags)*: Given a 100k-row CSV with mixed valid/invalid UTF-8 Bangla rows When imported Then processing runs asynchronously, valid rows import, invalid rows appear in downloadable error report, and interactive API stays responsive.
- **`AC-CRM-011`** *(Consent/DSR)*: Given a Data Deletion Request When executed Then personal identifiers are anonymized while non-PII financial aggregates remain intact and completion receipt is logged.
- **`AC-LEAD-001`–`003`** *(Capture & Source)*: Given identical webhook event delivered 3 times When ingested Then exactly 1 Lead is created with originating source attribution and HTTP 200 returned for duplicates.
- **`AC-LEAD-005`** *(Round-robin)*: Given 3 eligible active reps in a team pool When 6 leads arrive sequentially Then leads distribute evenly (2 each) within <= 60 seconds (`SM-006`); empty pool routes to manager fallback.
- **`AC-LEAD-006`–`009`** *(Qualify/Score/Reassign/Dup)*: Given existing Contact makes a new inquiry for a different project When captured Then a new Lead links to the existing Contact (`BR-LEAD-002`); disqualifying without a reason is blocked.
- **`AC-LEAD-010`** *(Conversion)*: Given a qualified Lead When two tabs click Convert simultaneously Then exactly one Deal is created, Lead becomes `Converted`, history transfers, and second tab gets `409 Conflict`.
- **`AC-LEAD-011`–`013`** *(Disqualify/Catalog/History)*: Given a Lead ownership change When viewed later Then immutable history shows old owner, new owner, actor, timestamp, and reason.
- **`AC-PIPE-001`–`008`** *(Pipelines/Stages/Deals/History)*: Given a stage containing active Deals When Admin tries to delete it Then deletion is blocked (`BR-PIPE-001`); negative deal value or probability outside 0–100 is rejected.
- **`AC-PIPE-009`–`011`** *(Close/Forecast/Targets)*: Given a Deal with value `10,000,000 BDT` at `40%` probability When forecast runs Then weighted value equals `4,000,000 BDT`; closing Lost without reason is blocked.

### Activities, Communication, Real Estate (`AC-ACT-*`, `AC-COMM-*`, `AC-RE-*`)
- **`AC-ACT-001`–`010`**: Given an active sales rep on 360px mobile viewport When logging a call outcome and scheduling tomorrow's follow-up Then it completes in <= 3 taps; overdue follow-ups appear flagged on manager view.
- **`AC-COMM-001`–`005`**: Given a WhatsApp Contact whose last inbound message was > 24 hours ago When a rep attempts free-form text Then dispatch is blocked and UI requires an approved template (`BR-COMM-001`).
- **`AC-COMM-006`–`011`**: Given a Contact marked `Opted Out` for marketing When a bulk/automated campaign targets them Then the message is hard-blocked (`BR-COMM-002`); out-of-order status webhooks never revert `Read` to `Sent`.
- **`AC-RE-001`–`005`**: Given `RE` entitlement disabled When tenant calls property endpoint Then `403` returned; given `RE` enabled and min budget > max budget Then rejected with validation error.
- **`AC-RE-006`–`007`**: Given buyer wants Gulshan, 3-bed, 1.5–2 Cr BDT When Match runs Then only `Available` units fitting criteria appear; scheduling site visit creates 24h/2h reminders.
- **`AC-RE-008`** *(Exclusive booking)*: Given an `Available` unit When Rep A and Rep B click Hold concurrently Then exactly one succeeds (`On Hold` with expiry TTL) and the other gets `409 Conflict`.
- **`AC-RE-009`**: Given seller payout fields on a property When viewed by a junior sales rep Then sensitive payout fields are hidden.

### Automation, Analytics, AI, Billing & Admin (`AC-WF-*`, `AC-ANL-*`, `AC-AI-*`, `AC-BILL-*`, `AC-ADM-*`)
- **`AC-WF-001`–`012`**: Given a published workflow with trigger `lead.created` When the same event fires twice Then dedupe key `(workflow_id, trigger_event_id)` prevents double execution; chained recursion > 3 halts safely; approval step pauses until authorized decision.
- **`AC-ANL-001`–`012`**: Given a former employee who closed 5 deals last quarter When manager views Q-report Then those 5 deals remain attributed to the former employee (`BR-ANL-001`); branch-scoped manager cannot view another branch's totals.
- **`AC-AI-001`** *(HITL reply)*: Given an incoming buyer message When Rep clicks "Draft Reply" Then draft cites approved KB/live unit data, never sends autonomously, and shows `[NEEDS HUMAN VERIFICATION]` if pricing/policy source missing.
- **`AC-AI-002`** *(Extract/Summarize)*: Given a Banglish chat mentioning "2 cr budget, Uttara 3 bed" When extraction runs Then structured draft fields appear requiring 1-click confirmation before saving.
- **`AC-AI-003`** *(AI Isolation)*: Given Org A user asks NL analytics about Org B or a restricted branch When AI executes Then query runs strictly under the user's Org A scoped permissions (`AI-GOV-001`, `AI-GOV-002`).
- **`AC-BILL-001`–`013`**: Given a failed renewal webhook delivered twice When received Then tenant enters Grace Period once (no duplicate spam emails); after grace expires, tenant enters Read-Only Export Mode with zero immediate data loss.
- **`AC-ADM-001`–`009`**: Given a support ticket When Platform Support requests break-glass access Then access is time-bound (<= 4h), read-only by default, and immutably logged visible to Tenant Owner (`BR-IAM-003`).
