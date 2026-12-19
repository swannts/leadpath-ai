# AI Requirements & Governance Specification

| Field | Value |
| :--- | :--- |
| **Document ID** | `LP-DOC-AI` |
| **Version** | `0.1.0` |
| **Status** | `Draft` |
| **Target Release** | Release 2 (Core AI Assist) · Release 3 (AI-assisted workflows) · Release 5 (Advanced analytics) |
| **Related Docs** | [business-rules.md](./business-rules.md) · [non-functional-requirements.md](./non-functional-requirements.md) · [risks-and-assumptions.md](./risks-and-assumptions.md) |

## 1. Guiding Principle: Deterministic Automation First, AI Second

> [!IMPORTANT]
> Not every business problem requires an LLM. Calling an LLM for work that deterministic rules handle reliably adds latency, token cost, hallucination risk, and audit complexity.

### Deterministic vs. AI Decision Matrix

| Business Process | Deterministic Option | AI Option | Recommended Approach | Justification |
| :--- | :--- | :--- | :--- | :--- |
| Phone/email duplicate matching | E.164 normalization + exact/fuzzy rule | LLM name similarity | **Deterministic first** | Faster, zero token cost, 100% reproducible (`FR-CRM-005`). |
| Lead assignment routing | Round-robin + branch/budget rules | AI-predicted rep match | **Deterministic (R1)** | Fair, auditable, sub-second, avoids hidden rep bias (`FR-LEAD-005`). |
| Overdue follow-up escalation | Timer + reporting hierarchy rule | AI reminder generator | **Deterministic** | SLA enforcement must never miss or hallucinate (`FR-ACT-010`). |
| Lead qualification & scoring | Weighted checklist rubric | AI narrative scoring from chats | **Hybrid (Det R1 + AI R2)** | Structured checklist handles core facts; AI reads unstructured WhatsApp/FB text. |
| Intent classification (free text) | Keyword regex | LLM/classifier intent tagging | **AI** | Bangla/Banglish/English phrasing breaks rigid keyword lists (`AI-INTENT-001`). |
| Unstructured preference extraction | Manual form entry | LLM structured extraction | **AI with human review** | Saves ~80% manual typing from messy chat messages (`AI-EXTRACT-001`). |
| Property price/availability lookup | Direct inventory query | LLM answering from memory | **Deterministic query** | AI **must never** invent prices or unit availability; RAG/tool fetches live DB truth. |
| Customer reply drafting | Static templates | Context-aware AI draft | **Hybrid (Templates + AI Draft HITL)** | Templates for standard updates; AI drafts nuanced replies for rep approval (`AI-REPLY-001`). |
| Conversation summarization | None (manual reading) | LLM summary | **AI** | Huge time saver on handoffs and manager reviews (`AI-SUMM-001`). |
| Approval workflows | Deterministic rule engine | AI approving discounts | **Deterministic + Human** | Financial/legal approvals must never be delegated to probabilistic models. |

## 2. AI Capability Specifications (`AI-*`)

All capabilities below carry validation status **`Proposed`** and are gated by tenant entitlement (`BR-BILL-001`) and feature flags (`FR-ADM-005`).

| ID | Capability | Business Problem | Intended User | Expected Business Value | Required Input | Expected Output | Authorized Sources | Permission Boundary | Human Approval | Failure Scenarios | Fallback Behavior | Eval Method | Accuracy Target *(Proposed)* | Latency Target *(p95)* | Cost Control | Audit Req |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `AI-LEAD-001` | AI lead qualification | `BP-008` | Rep, Manager | Prioritize high-intent buyers faster | Lead fields, notes, message history | Structured BANT/budget signals, band (`Hot`/`Warm`/`Cold`), rationale | Tenant-scoped lead & convo | Active user's lead read scope | Suggested only; rep confirms status | Sarcasm, sparse chat, Banglish misread | Fall back to deterministic rule score (`FR-LEAD-007`) | Golden set (200 labeled leads EN+BN) | >= 80% agreement with senior manager | <= 4s async | Per-lead token cap; run only on new meaningful info | Log model version, inputs ref, output, override |
| `AI-INTENT-001` | Customer intent classification | `BP-002`, `BP-008` | Rep, Marketing | Route inquiries accurately (buying, pricing, visit, support, spam) | Latest inbound message + brief thread context | Intent label + confidence (0–1) | Current conversation | User/system queue scope | Auto-tag only above threshold; else `Unclassified` | Multi-intent message, meme/image-only | Mark `Needs Review` in inbox | Labeled test set (EN+BN+Banglish) | >= 85% macro-F1 | <= 2.5s async | Lightweight model tier / caching | Log label, confidence, model ID |
| `AI-EXTRACT-001` | Structured information extraction | `BP-001`, `BP-008` | Rep | Cut manual typing (`SM-002`) from unstructured chats/notes | Free-text chat/call note | JSON draft: budget range, area, bedrooms, timeline, financing | Active lead/convo text | User write scope on target record | **Mandatory** 1-click accept/edit before saving | Ambiguous numbers ("2 cr" vs "20 lac"), stale info | Empty form fields; manual entry | Exact/range match eval on 200 notes | >= 85% field precision | <= 3.5s | Trigger on-demand or new inbound batch | Audit who accepted extracted fields |
| `AI-REPLY-001` | AI-generated responses | `BP-006`, `BP-004` | Rep | Faster, consistent replies in EN/BN | Thread history + contact prefs + verified KB/live unit info | Draft reply with source citations & tone toggle | Tenant KB + live `Available` properties | Active user's read scope; respects `BR-COMM-002` | **Mandatory HITL** before send (`BR-AI-001`) | Hallucinated price/handover date, off-brand tone | Manual composer + static template picker | Human rubric + policy violation rate | 0% ungrounded price/unit claims; >= 80% usable draft | <= 4s | Max drafts/user/day + tenant monthly cap | Store draft, final edited text, approver ID |
| `AI-SUMM-001` | Conversation summarization | `BP-010`, `BP-005` | Rep, Manager | Instant handoff context on reassignment/review | Conversation + recent activities | Concise bullet summary: buyer goals, objections, commitments, next step | Selected record timeline | Viewer's record read scope | Read-only helper (no external effect) | Omitting key objection or deadline | Full chronological timeline always accessible | ROUGE/LLM-judge + human spot check | >= 85% faithfulness (no invented facts) | <= 5s | Cache summary until N new messages | Log generation event & version |
| `AI-KB-001` | AI knowledge assistant | `BP-006`, `BP-010` | Rep, Ops, Mgr | Instant grounded answers on brochures, policies, FAQs | User question + active org/role | Answer strictly grounded in cited tenant docs + "Not found" fallback | Tenant-approved KB docs only | Doc-level RBAC + tenant filter pre-retrieval | Read-only internal answer | Cross-tenant bleed, citing outdated PDF | Direct KB search link + "No verified source" | Retrieval recall@5 + groundedness test | >= 90% citation accuracy | <= 4s | Chunk/embedding budget; cache top FAQs | Log query metadata (redacted), cited doc IDs |
| `AI-DOC-001` | Document intelligence | `BP-007`, `BP-008` | Property Ops, Admin | Extract structured inventory/terms from property brochures & specs | Uploaded PDF/image brochure | Draft property attributes + confidence flags | Uploaded tenant file | Property Ops / Admin upload scope | **Mandatory** human review before publishing to catalog | OCR errors in Bangla tables, misread sq ft/price | Manual property entry form | Field accuracy test on 30 real-style brochures | >= 90% numeric accuracy after check | <= 15s async | Page limit per file; plan quota | Retain source file link + reviewer approval |
| `AI-ANL-001` | Natural-language business analytics | `BP-005`, `BP-007` | Manager, Exec | Answer ad-hoc questions ("Top lost reasons in Gulshan last month?") | Natural-language question | Structured query explanation + chart/table + exact SQL/metric definition used | Read-only tenant-scoped analytics views | **Strict** viewer RBAC (never escalates scope) | Read-only; warns on small sample sizes | Misinterpreted date range, wrong KPI formula | Link to standard dashboard (`FR-ANL-*`) | Eval suite of 100 business questions | >= 90% query equivalence | <= 6s | Rate limit per user; query timeout | Log question, generated query/view, row count |
| `AI-WF-001` | AI-assisted workflow automation | `BP-003`, `BP-004` | Org Admin | Draft deterministic workflow rules from plain English | Admin description ("Escalate hot Gulshan leads unpaid after 2h") | Proposed workflow JSON **draft** for visual review | Tenant field/stage schema | Org Admin+ only | **Mandatory** review, test, and manual Publish | Invalid stage name, unintended mass messaging | Manual workflow builder (`FR-WF-*`) | Schema validity + dry-run test pass rate | 100% schema-validated before save | <= 5s | Low-volume admin feature | Audit AI-drafted vs. published version |
| `AI-NBA-001` | Next-best-action recommendations | `BP-004`, `BP-008` | Rep, Manager | Surface timely nudges ("Call Rahim—site visit was 2 days ago, no follow-up") | Open lead/deal state, activities, stage age | Ranked 1–3 concrete actions with rationale & 1-click shortcut | Tenant-scoped deal/activity data | User's own/team scope | Rep chooses whether to act | Stale/noisy suggestions causing alert fatigue | Standard overdue task list | Click-through & conversion lift A/B | >= 70% rep helpfulness rating | <= 3s cached | Daily/event batch refresh, not every page load | Log suggestion shown, accepted, dismissed |

## 3. Cross-Cutting AI Governance & Security Requirements (`AI-GOV-*`)

| ID | Governance Requirement | Threats Addressed | Requirement Specification | Verification Method |
| :--- | :--- | :--- | :--- | :--- |
| `AI-GOV-001` | Effective-permission execution | Unauthorized tool execution, privilege escalation | Every AI retrieval, analytics query, and tool call executes strictly under the **invoking user's active role and data scope**—never with a super-admin service token. | Cross-role negative test suite |
| `AI-GOV-002` | Cross-tenant isolation in AI | Cross-tenant information leakage | Tenant ID filtering must be enforced **before** vector/document retrieval, inside prompt context assembly, conversation history storage, caches, and tool execution. | Adversarial 2-tenant canary test |
| `AI-GOV-003` | Human-in-the-loop (HITL) & restricted external actions | Wrong recommendations, hallucinated commitments, unauthorized actions | AI is **hard-blocked** from autonomously sending external customer messages, quoting/changing prices, reserving units, issuing refunds, merging/deleting contacts, or changing permissions. | Tool allow-list + approval-gate test |
| `AI-GOV-004` | Prompt injection & sensitive data defense | Prompt injection, sensitive data exposure | Treat all customer messages, emails, and uploaded PDFs as **untrusted data**. Separate system instructions from untrusted content, restrict output to allowed schemas, redact secrets/API keys/passwords before model calls, and never echo system prompts. | Red-team injection prompt suite |
| `AI-GOV-005` | Source attribution & hallucination handling | Hallucination, model version changes | Internal KB and reply drafts must include **source citations** (doc title / live property ID + updated date). When grounded context is missing, AI must explicitly state uncertainty rather than fabricating details. Pin model versions and re-run eval sets before upgrades. | Citation faithfulness evaluation |
| `AI-GOV-006` | Provider resilience, cost caps & kill switch | Model provider downtime, runaway token consumption | Isolate LLM providers behind an adapter supporting fallback/graceful degradation to deterministic CRM UI. Enforce per-tenant daily/monthly token caps (`NFR-COST-001`), track model usage without logging raw PII, and provide a platform-level kill switch (`FR-ADM-005`). | Fault-injection + quota cap test |

## 4. AI Evaluation & Continuous Validation Strategy

- **Evaluation Datasets:** Maintain a versioned, anonymized, tenant-consented test corpus covering **English, Bangla (`bn-BD`), and Romanized Bangla ("Banglish")** inquiries, edge cases (ambiguous budgets like "1.5 cr" / "85 lac"), and adversarial prompt-injection attempts.
- **No Unconsented Training:** Tenant CRM data and customer conversations **must never** be used to train shared foundation models or leak into other tenants' prompts/indexes.
- **Human Override Feedback:** Whenever a rep edits or rejects an AI draft, record structured feedback (`tone`, `wrong fact`, `outdated price`, `wrong language`) to improve prompts and KB hygiene.
