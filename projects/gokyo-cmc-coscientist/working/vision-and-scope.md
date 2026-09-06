# Vision and Scope — Gokyo CMC Co-Scientist Platform (Phase 1: GxP & Submission Foundation)

## Purpose

Gokyo's CMC Co-Scientist is a "co-scientist" software platform that guides a biologics
(initially antibody) candidate from candidate selection through IND submission (CTD Module 3),
combining candidate-selection tooling, FMEA-style risk assessment, predictive modelling, and
configurable process design in one tool. Today it exists only as a personal, localhost prototype
built by the founder — no authentication, no reporting, no audit trail, and predictive models
trained on roughly 25 published data points. It cannot be sold to a single regulated pharma
client in its current form: nothing in it is provably GxP-compliant, and there is no way for a
client's QA function to qualify it as a supplier.

This document defines the boundary of the first buildable, sellable release. It was originally
scoped as a pure **GxP Foundation** (identity, audit trail, e-signature, tenant isolation,
reporting) wrapped around Gokyo's existing science modules unchanged. A subsequent review of
Gokyo's own architecture diagram ("Gokyo CMC BioMolecule App") and four resulting clarifying
decisions (recorded in `00-request.md`, Round 2) materially widened this boundary:

- Gokyo confirmed the platform's report-generation capability must already target **submission-
  grade CTD Module 3 content** (eCTD v4.0-compatible), not only internal governance reports.
- Gokyo confirmed the science modules (CQA, CPP, control-method selection, control strategy,
  report generation) compute through an **MCP/agentic AI layer**, hosted **owner-side by default**.
- Gokyo confirmed the CQA → CPP → Control Strategy → Scale-Up chain needs a **built-in feedback
  loop** — downstream data can trigger a defined revision of an upstream decision — rather than a
  purely linear, one-way pipeline.
- Gokyo has **not yet decided** how deep the AI/ML credibility governance layer needs to be; a
  minimum-viable default (model/agent version registry + prompt/tool-call audit log) is adopted
  here as a disclosed assumption, cheap relative to the audit risk of building nothing, while the
  fuller depth (drift monitoring, confidence-threshold escalation, full context-of-use
  documentation) remains an open item.

Phase 1 is therefore larger than originally scoped — it now includes the atomic/lineage-aware
data model and Module 3 assembly foundation that would otherwise have waited for Phase 2/3 — but
still excludes the most expensive, least-resolved items (full AI/ML MLOps depth, per-tenant model
fine-tuning, client-side LLM hosting, Benchling/S3/Veeva integrations), which remain deferred.

This document is a reading of Intetics' own consolidated presale analysis
(`Gokyo_Intetics_Consolidated_Report_EN.pdf`, September 2026), its supporting prototype
documentation (`Smartlab_Prototype_overview.pdf`, `DataVest_UX_Implementation_Summary__1_.pdf`),
Gokyo's own "Gokyo CMC BioMolecule App" architecture diagram, and the Round 2 clarifying answers
in `00-request.md`. Several items remain genuinely open — see Open Items below.

## Scope & Boundaries

### In Scope (Phase 1 — GxP & Submission Foundation)

- **Identity foundation**: user management, role-based access control, SSO/SAML, and tenant
  provisioning, built on an established identity provider rather than a custom auth stack.
- **21 CFR Part 11 audit trail + e-signature + ALCOA+ data integrity**, extending SmartLab's
  existing audit-log schema (timestamp, user, role, action, entity type/ID, details) and demo
  e-signature flow from a display-only prototype into a functionally enforced engine: immutable
  records after signing (append-only / new-version-on-change), signatures cryptographically bound
  to the hash of the specific data version being signed, unique non-shareable signatures with
  identity verification before issuance, and separate individually attributable signatures per
  reviewer for multi-level review (not a single shared "approved" flag).
- **Multi-tenant architecture**: strict logical isolation, encryption, and per-tenant
  container-based sandboxing, with shared or dedicated cloud per client requirement, and
  isolation that is demonstrable/provable to a client's QA function, not merely asserted.
- **Reporting and dashboard engine**: templated report export with multi-reviewer review and
  built-in e-signature and audit trail. Covers risk-assessment/FMEA reports,
  justification-of-specifications reports, and process-development reports.
- **Structured, atomized CMC data model with lineage** (pulled forward from the original Phase 2
  plan): every science-module output (CQA list, CPP set, control-strategy element, report
  paragraph) is stored as a reusable, lineage-tracked atomic record — linked to its inputs and to
  the model/agent version that produced it — not as template-filled prose. This is now required
  in Phase 1 because Module 3 assembly (below) depends on it; it is not the fuller Phase 2 data-
  model ambition of ingesting arbitrary external client data at scale, which remains deferred.
- **Module 3 / IND structured-authoring foundation** (pulled forward from the original Phase 3
  plan): the Reporting Engine's output includes eCTD v4.0-compatible, submission-grade CTD
  Module 3 content, assembled from the atomic data model above. This requires a
  regulatory-writing subject-matter-expert partnership engaged from the start of Phase 1, not
  deferred — Intetics' engineering scope is the assembly/authoring tooling itself; content
  correctness remains the partner's and Gokyo's responsibility (unchanged from the
  non-delegation principle governing validation statements).
- **Minimum-viable AI/agent governance**: every MCP/agentic computation step (CQA defining,
  control-method selection, CPP defining, risk defining, control-strategy/report generation) is
  wrapped by a model/agent version registry (which model+version produced this output) and a
  persisted prompt/tool-call audit log (what was invoked, with what inputs, what came back) — the
  smallest governance layer that keeps AI-derived, Module-3-bound content traceable and
  auditable. This is a disclosed minimum, not the full AI/ML credibility and MLOps layer (drift
  monitoring, confidence-threshold escalation, full context-of-use documentation per model) —
  the extent of that fuller layer is an open item pending Gokyo's decision (see Open Items).
- **Owner-side LLM/MCP hosting by default**: the platform hosts its own MCP/agent orchestration
  and LLM runtime; per-tenant client-side hosting is a deferred, future/premium option, not
  required in Phase 1. This keeps the AI-governance and hosting surface to one contract rather
  than many from day one.
- **Human-in-the-loop enforcement on all MCP/GenAI-derived content**: no report or Module 3
  section containing MCP/GenAI-derived material (CQA list, CPP set, control-strategy text, report
  narrative — not only numeric predictive-model fields) can be exported or treated as final
  without an explicit scientist sign-off through the e-signature engine.
- **Built-in feedback loop across the science workflow**: downstream results (DoE outcomes,
  scale-up data, new experimental data) can trigger a defined re-assessment of an upstream
  decision (CQA, control strategy) rather than requiring an undefined ad hoc process. A triggered
  re-assessment produces a new version of the affected record; any prior signed version remains
  immutable (per the append-only/new-version-on-change rule above).
- **Initial GAMP 5 / SOC 2 / ISO 27001 evidence production**: Intetics produces the technical
  evidence a validation package requires (test protocols, security controls, GxP risk assessment
  input) for Gokyo to assemble and sign its own validation package and compliance statements.
  Formal certification/attestation itself is out of scope (see below).
- **Continued operation of Gokyo's existing science modules** — candidate selection, target
  product profile and sequence-derived calculations, FMEA-style risk assessment, the predictive
  modelling mix (LLM literature interpolation, kinetic bioreactor models, PLS regression,
  AbDev-based developability screening), and configurable process design/DoE — now computing
  through the MCP/agentic orchestration layer above rather than as standalone logic, and hosted
  inside the new identity/tenant/audit shell. The underlying science logic itself is not being
  rebuilt or materially extended; what's new is the orchestration, versioning, and governance
  wrapped around it.
- **White-label modular licensing mechanics**: per-tenant module enable/disable driven by
  contract.

### Out of Scope (deferred to later phases — remains in-scope for the product, not built here)

**Phase 2 — Competitiveness** (deferred):
- Integration layer: Benchling API (inbound, industry-standard ELN), S3/SharePoint ingestion,
  Veeva/QMS push (outbound).
- The **fuller** AI/ML credibility and MLOps layer beyond the Phase 1 minimum-viable governance:
  drift monitoring, confidence-threshold escalation, full per-model context-of-use documentation,
  and a formal model-abstraction layer supporting multiple LLM providers consistently. How much
  of this is actually needed is an open item pending Gokyo's decision (see Open Items) — this is
  not yet scoped as "definitely Phase 2," only "definitely not Phase 1's minimum."
- Expansion of the atomic CMC data model to ingest arbitrary external/client data at scale
  (Phase 1's atomic data model covers only what Module 3 assembly requires).
- Expansion of predictive models beyond the current ~25 published data points, and the hybrid
  mechanistic + ML bioprocess ("digital twin") trajectory, extending SmartLab's CPP-timeline
  what-if/recalculation pattern.
- **Client-side / per-tenant LLM and MCP hosting** (as opposed to the Phase 1 owner-side default),
  and any resulting per-tenant AI fine-tuning.

**Phase 3 — Differentiators** (deferred):
- Natural-language / GenAI query layer with an agentic assistant for ad hoc user queries,
  extending Data Vest's scoped "Analyze Data with AI" contextual-bridge pattern — distinct from
  the Phase 1 MCP/agentic layer, which drives the science modules' own computation, not free-form
  user queries.
- Management-facing progress dashboard (% development complete, scientist activity) — distinct
  from the Phase 1 reporting/dashboard engine, adapted from SmartLab's Plant Overview template.

**Out of scope regardless of phase** (belongs to Gokyo or a third party, not to this platform's
build):
- Formal GAMP 5 / SOC 2 / ISO 27001 certification and attestation — a compliance program
  requiring an external auditor, and Gokyo's legal responsibility to hold (Intetics produces
  underlying technical evidence only).
- Any validation package, 21 CFR Part 11/Annex 11 compliance statement, or Validation Summary
  Report issued externally to a pharma client — Gokyo is the sole signatory; Intetics is never a
  party to that declaration.
- **Regulatory-writing correctness of Module 3/IND content** — Intetics builds the assembly
  tooling; a regulatory-writing SME partner (engaged by Gokyo, not Intetics) is responsible for
  the content being correct and submission-ready. This partnership's onboarding timeline is an
  open item (see below).
- Equipment control/actuation, setpoint changes, or release-approval automation — the platform
  remains advisory (monitoring, data visibility, reports, analytics/AI insights), never a
  control/actuation console, per the Data Vest UX guardrails carried over into this product.

## Business Requirements

- **BR-1** (more fully satisfied in Phase 1 than originally scoped): Guide a biologics candidate
  from candidate selection through IND submission in one tool. Phase 1 now includes the Module 3
  assembly foundation, so this requirement is satisfied further than the original GxP-only scope
  — though the science itself is not extended, and Module 3 *content correctness* depends on the
  (not-yet-onboarded) regulatory-writing partner.
- **BR-2** (fully satisfied in Phase 1): Provide built-in governance — audit trail, e-signature,
  multi-reviewer review — sufficient that a separate validated system (e.g., Veeva) is not
  required for CMC report governance.
- **BR-3** (partially satisfied in Phase 1): Deliver as a white-label, modular, multi-tenant SaaS
  product with per-contract module activation. Phase 1 delivers the identity/tenant/licensing
  mechanics; it does not yet deliver the full module catalog (Phase 2/3 modules remain
  unactivatable until built).
- **BR-4** (not satisfied in Phase 1 — explicitly deferred, and now deferred by design, not just
  by omission): Per-tenant AI fine-tuning on each client's own data. Owner-side LLM/MCP hosting
  is the Phase 1 default; client-side hosting and any resulting per-tenant fine-tuning are
  deferred to Phase 2/3.
- **BR-5** (fully satisfied in Phase 1): Be provably GxP-compliant enough for a pharma client's QA
  function to qualify Intetics'/Gokyo's platform as a supplier, via demonstrable (not merely
  asserted) audit trail, e-signature, and tenant isolation, plus GAMP 5/SOC 2/ISO 27001 evidence
  Intetics supplies for Gokyo to assemble into its validation package.

## Functional Requirements

- **FR-1** — The system SHALL support user registration/provisioning, role-based access control,
  and SSO/SAML login via an established identity provider, with per-tenant user provisioning.
- **FR-2** — The system SHALL record an immutable audit-trail entry (user ID, server-side
  timestamp, action, entity type/ID, old→new value) for every creation, modification, and
  deletion action on a GxP record.
- **FR-3** — The system SHALL make a record append-only / new-version-on-change once it has been
  signed; it SHALL NOT allow in-place edits to a signed record.
- **FR-4** — The system SHALL bind an electronic signature cryptographically to the hash of the
  specific data version being signed, and SHALL require a unique, non-shareable signature per
  user with identity verification before a signature is issued.
- **FR-5** — The system SHALL support multi-level review, recording each reviewer's approval as
  a separate, individually attributable signature rather than one shared "approved" flag.
- **FR-6** — The system SHALL provide a templated report export (risk-assessment/FMEA,
  justification-of-specifications, process-development report types) driven by the existing
  science modules' data, reviewable and signable through FR-4/FR-5.
- **FR-7** — The system SHALL block export or finalization of any report or Module 3 section
  containing MCP/GenAI-derived content — a CQA list, CPP set, risk score, control-strategy text,
  or report narrative, not only numeric predictive-model fields — unless every such field is
  covered by a valid signature per FR-4. *(revised — originally scoped only to numeric
  predictive-model fields; broadened per Round 2 decision on feedback-loop/report-scope.)*
- **FR-8** — The system SHALL logically isolate each tenant's data and configuration, with
  encryption at rest and in transit, deployable to either a shared or a dedicated cloud
  environment per client contract.
- **FR-9** — The system SHALL allow a platform administrator to enable or disable a licensed
  module per tenant, consistent with that tenant's contract.
- **FR-10** — The system SHALL continue to expose the existing candidate-selection, FMEA risk
  assessment, predictive-modelling (LLM interpolation, kinetic, PLS, AbDev developability), and
  process-design/DoE functionality, now computing through the MCP/agentic orchestration layer
  (FR-14) rather than as standalone logic, behind FR-1 authentication and within FR-8 tenant
  boundaries. *(revised — originally scoped as "unchanged," now explicitly runs through the new
  orchestration layer per the diagram review.)*
- **FR-11** — The system SHALL provide a management-facing dashboard summarizing report/review
  throughput and audit activity, adapted from SmartLab's Plant Overview KPI/table/chart pattern.
- **FR-12** *(new)* — The system SHALL store every science-module output as an atomic,
  lineage-tracked record, linked to its input records and to the model/agent version (FR-14)
  that produced it.
- **FR-13** *(new)* — The system SHALL assemble CTD Module 3 content, in an eCTD v4.0-compatible
  structure, from FR-12's atomic records, reviewable and signable per FR-4/FR-5, for handoff to
  the regulatory-writing SME partner.
- **FR-14** *(new)* — The system SHALL record, for every MCP/agentic computation step, the
  model/agent version that produced the output and a log of the tool calls and inputs involved
  (minimum-viable AI governance).
- **FR-15** *(new)* — The system SHALL support a defined re-assessment trigger, initiated from
  downstream data (DoE results, scale-up data, new experimental data), that creates a new version
  of an affected upstream record (CQA, control strategy) without altering any prior signed
  version (built-in feedback loop).

## Non-Functional Requirements

- **NFR-1** (21 CFR Part 11 / EU GMP Annex 11): Audit trail and e-signature behavior must satisfy
  §11.10(e) (audit trail), §11.70 (signature-to-record binding), and §11.100 (unique,
  non-reassignable signatures), and reinforce ALCOA+ for every record field.
- **NFR-2** (GAMP 5, 2nd Edition): The platform is classified as GAMP 5 Category 4/5 (configured/
  custom) software; delivery follows a documented, risk-based agile approach.
- **NFR-3** (Multi-tenant isolation): Tenant isolation must be demonstrable to a client's QA
  function via isolation testing/evidence, not asserted after the fact.
- **NFR-4** (Compliance evidence, not certification): Intetics produces test evidence,
  change-control logs, and security-control documentation; formal attestation is out of scope.
- **NFR-5** (Scale): No specific load/throughput target was stated. Default assumption:
  single-/few-tenant deployment sized for design-partner pilot volumes, architected so tenant
  count and per-tenant data volume can scale up without rework.
- **NFR-6** *(new)* (Minimum-viable AI governance): Every MCP/agentic computation step must be
  traceable to a specific model/agent version and a logged tool-call history (FR-14). This is a
  disclosed minimum; the fuller AI/ML credibility depth (drift monitoring, confidence-threshold
  escalation, full context-of-use documentation) is an open item pending Gokyo's decision — not
  yet a committed NFR.

## Modules

- **Identity & Tenant Management**: authentication, RBAC, SSO, tenant provisioning and
  per-tenant module licensing.
- **Audit Trail & E-Signature Engine**: immutable audit logging, cryptographically bound
  multi-reviewer e-signature, human-in-the-loop export gate covering all MCP/GenAI-derived
  content.
- **AI/Agent Orchestration Layer** *(new)*: hosts and orchestrates MCP tool calls and GenAI
  content generation for the science modules (CQA, control-method selection, CPP, risk, control
  strategy, report narrative); owner-side hosted by default; records model/agent version and
  tool-call logs per invocation (minimum-viable AI governance).
- **Workflow & Revision Engine** *(new)*: manages the CQA → CPP → Control Strategy → Scale-Up
  chain as a graph with defined re-entry points, so downstream data can trigger a governed
  re-assessment of an upstream decision (built-in feedback loop), always producing a new version
  rather than mutating a signed record.
- **Reporting & Dashboard Engine**: templated report generation/export and the operational
  management dashboard.
- **Module 3 / IND Authoring Assembler** *(new)*: assembles atomic, lineage-tracked records into
  eCTD v4.0-compatible Module 3 content for regulatory-writing partner review and Gokyo sign-off.
- **Existing Science Modules** (inherited, now orchestrated via the AI/Agent Orchestration
  Layer): Candidate Selection & TPP, FMEA Risk Assessment, Predictive Modelling Mix, Process
  Design & DoE.
- **Compliance Evidence Coordination**: internal process (not a software module) for producing
  GAMP 5/SOC 2/ISO 27001 technical evidence.

## Use Cases

### UC-1: Scientist Signs In and Runs an Existing Risk Assessment Inside the New Platform Shell
**Description:** As a biologics/CMC scientist, when I sign in via SSO, then I can open a
candidate's FMEA-style risk assessment exactly as it works in today's prototype, so that my
existing workflow continues without relearning the science tooling.
**Roles:** Biologics/CMC Scientist
**Pre-conditions:** The scientist's account has been provisioned for their tenant; the
candidate/product record already exists.
**Main scenario:**
1. Scientist authenticates via SSO/SAML (FR-1).
2. Platform resolves the scientist's tenant and role, and loads only that tenant's data (FR-8).
3. Scientist opens the FMEA risk-assessment module; it computes via the AI/Agent Orchestration
   Layer as needed (FR-10, FR-14).
4. Every create/edit action the scientist makes is recorded in the audit trail (FR-2).
**Alternative scenario:**
1. Authentication fails → access is denied and no tenant data is loaded.
**Post-conditions:** The scientist's session is scoped to their tenant; all actions taken are
audit-logged, and any AI-assisted computation is recorded with its model/agent version (FR-14).
**Assumptions:** The FMEA module's underlying science logic is unchanged; only its hosting
context (identity, tenancy, audit, AI orchestration) is new.

### UC-2: QA Reviewer Signs a CMC Report With a Bound Electronic Signature
**Description:** As a QA reviewer, when I approve a completed risk-assessment or
process-development report, then my approval is recorded as a signature cryptographically bound
to that exact version of the report, so that the signature cannot later be transferred to a
different or modified version of the record.
**Roles:** QA Reviewer, (implicitly) Biologics/CMC Scientist as report author
**Pre-conditions:** A report has been generated by the Reporting Engine (FR-6) and is in a
reviewable state; the reviewer has a unique, verified identity (FR-4).
**Main scenario:**
1. Reviewer opens the report for review.
2. Reviewer approves; the system computes a hash of the current report data version and binds
   the reviewer's signature to that hash (FR-4).
3. The signature and the underlying report data become append-only (FR-3); any subsequent change
   requires a new version and a new signature.
4. The approval is logged in the audit trail as an individually attributable entry (FR-5, FR-2).
**Alternative scenario:**
1. Reviewer rejects the report → report returns to draft/author for revision; no signature is
   recorded; the rejection itself is audit-logged.
**Post-conditions:** The signed report version is immutable; the signature is traceable to the
specific reviewer, timestamp, and data hash.
**Assumptions:** None beyond FR-3/FR-4/FR-5 as stated.

### UC-3: Report or Module 3 Content Containing AI-Derived Material Is Blocked From Export Without Sign-Off
**Description:** As the system, when a report or Module 3 section includes MCP/GenAI-derived
content (a CQA list, CPP set, risk score, control-strategy text, or report narrative) and no
authorized scientist has signed it, then I reject the export/finalize action, so that no
AI-derived content can reach a client, partner, or regulator without a documented human decision.
**Roles:** Biologics/CMC Scientist, System (automated gate)
**Pre-conditions:** The content contains at least one field or section sourced from the AI/Agent
Orchestration Layer (FR-14).
**Main scenario:**
1. Scientist attempts to export or finalize the report or Module 3 content.
2. System checks whether every MCP/GenAI-derived field or section is covered by a valid
   signature per FR-4, and that its model/agent version is recorded (FR-14).
3. If yes, export proceeds.
**Alternative scenario:**
1. If any AI-derived content lacks a valid signature or a recorded model/agent version, the
   system blocks the export and prompts for sign-off first (FR-7).
**Post-conditions:** No AI-derived report or Module 3 content leaves the system unsigned or
untraceable to its producing model/agent version.
**Assumptions:** This use case now depends on the Phase 1 minimum-viable AI governance layer
(FR-14: model/agent version + tool-call log) — unlike the original scoping, it is no longer
independent of that layer, since Module 3 content is now in scope and carries materially higher
regulatory scrutiny than an internal report. The fuller AI/ML credibility depth (drift
monitoring, confidence thresholds) is not required for this gate to function and remains a
separate open item.

### UC-4: Platform Administrator Provisions a New Tenant and Enables Licensed Modules
**Description:** As a Gokyo platform administrator, when a new pharma client contract is signed,
then I provision a new tenant with the modules that contract licenses, so that the client's users
see only the functionality (and only the data) their contract covers.
**Roles:** Platform Administrator (Gokyo)
**Pre-conditions:** A client contract specifying licensed modules and cloud requirement
(shared/dedicated) exists.
**Main scenario:**
1. Administrator creates a new tenant record, selecting shared or dedicated cloud per the
   contract (FR-8).
2. Administrator enables the modules the contract licenses (FR-9); all other modules remain
   disabled for that tenant.
3. Administrator provisions the client's initial users and roles (FR-1).
**Alternative scenario:**
1. Contract is later amended to add/remove a module → administrator repeats step 2 for the
   affected module only.
**Post-conditions:** The tenant exists, is isolated from all other tenants (FR-8), and exposes
exactly its contracted module set.
**Assumptions:** None beyond FR-1/FR-8/FR-9 as stated.

### UC-5: Process Owner Reviews the Immutable Audit Trail for a Report
**Description:** As a client-side process owner (or their QA function), when I need to verify how
a specific report reached its final signed state, then I can review a complete, tamper-evident
audit trail of every action taken on it, so that I can satisfy my own GxP audit obligations
without relying on Gokyo's or Intetics' assurances alone.
**Roles:** Process Owner / QA (pharma end-client)
**Pre-conditions:** The report and its audit trail exist (UC-1/UC-2 have occurred).
**Main scenario:**
1. Process owner opens the audit log for the report.
2. Every action — creation, edits, review, signature, and any AI-assisted computation step with
   its model/agent version (FR-14) — is listed in order, each individually attributable (FR-2,
   FR-5).
**Alternative scenario:** None identified.
**Post-conditions:** The process owner can independently confirm ALCOA+ integrity for the record.
**Assumptions:** None beyond FR-2/FR-14 as stated.

### UC-6: Head of Manufacturing Views the Operational Reporting Dashboard
**Description:** As a head of manufacturing (or equivalent client-side management role), when I
open the platform's dashboard, then I see an aggregate view of report/review throughput and audit
activity across my tenant's candidates, so that I can track operational progress without opening
each report individually.
**Roles:** Head of Manufacturing / management role (pharma end-client)
**Pre-conditions:** Reports exist for the tenant.
**Main scenario:**
1. User opens the dashboard; it loads only their tenant's data (FR-8).
2. Dashboard renders KPI cards and tables adapted from SmartLab's Plant Overview pattern (FR-11).
**Alternative scenario:** None identified.
**Post-conditions:** None beyond viewing.
**Assumptions:** This is the Phase 1 operational dashboard — not the Phase 3 "% development
complete, scientist activity" progress dashboard, which remains deferred.

### UC-7: Downstream Data Triggers Upstream Revision *(new)*
**Description:** As a biologics/CMC scientist, when new downstream data (a DoE result, a
scale-up run, or new experimental data) contradicts or refines an upstream decision, then I can
trigger a defined re-assessment of that upstream record (a CQA, a control-strategy element), so
that the platform's decisions stay current without an undefined, ad hoc revision process.
**Roles:** Biologics/CMC Scientist
**Pre-conditions:** The upstream record being revised exists and may already be signed (UC-2).
**Main scenario:**
1. Scientist reviews new downstream data and identifies an upstream record it affects.
2. Scientist triggers a re-assessment via the Workflow & Revision Engine, which re-invokes the
   relevant AI/Agent Orchestration step (FR-15, FR-14) against the new data.
3. The re-assessment produces a new version of the upstream record; the prior signed version, if
   any, remains immutable (FR-3, FR-15).
4. The new version enters review/sign-off as usual (UC-2, UC-3).
**Alternative scenario:**
1. Scientist determines the downstream data does not warrant a revision → no new version is
   created; the review is still logged in the audit trail as a considered-but-not-triggered event.
**Post-conditions:** Both the prior and the new version of the upstream record exist,
individually traceable; only the new version is active going forward.
**Assumptions:** The specific set of "upstream record types" a given downstream data type is
allowed to trigger a re-assessment on is a configuration/business-rule detail not yet specified
by Gokyo — assumed to be at minimum CQA and control-strategy records, per the Round 2 decision.

### UC-8: Scientist Assembles CTD Module 3 Content From Signed Atomic Records *(new)*
**Description:** As a biologics/CMC scientist, when a candidate's signed atomic records (CQA,
CPP, control strategy, risk assessment) are ready, then I can assemble them into eCTD
v4.0-compatible CTD Module 3 content, so that a regulatory-writing partner can review and finalize
it for submission rather than starting from a blank document.
**Roles:** Biologics/CMC Scientist, Regulatory-Writing SME Partner (external, human-in-the-loop)
**Pre-conditions:** The relevant atomic records (FR-12) exist and are signed (UC-2).
**Main scenario:**
1. Scientist initiates Module 3 assembly for a candidate via the Module 3 / IND Authoring
   Assembler.
2. The Assembler compiles the relevant atomic records into eCTD v4.0-compatible structure
   (FR-13), tracing each assembled element back to its source record and model/agent version.
3. Assembled content is exported/handed off to the regulatory-writing SME partner for content
   review.
4. Partner's confirmed content is signed per FR-4/FR-5 before being treated as final.
**Alternative scenario:**
1. An atomic record required for assembly is unsigned or missing → assembly is blocked for that
   section, consistent with FR-7's export gate, and the scientist is prompted to complete the
   missing record first.
**Post-conditions:** Module 3 content exists, fully traceable to its atomic source records, and
is either pending partner review or signed as final.
**Assumptions:** The regulatory-writing SME partner's engagement, tooling access, and turnaround
process are not yet defined by Gokyo — this use case assumes a manual export/handoff in Phase 1
(not an automated integration with the partner's own systems).

## User Flows

### Report Review & Sign-Off Flow (main flow)
1. Scientist completes work in a science module (candidate selection, risk assessment,
   predictive modelling, or process design), computed via the AI/Agent Orchestration Layer as
   needed (FR-10, FR-14).
2. Scientist generates a report from that data via the Reporting Engine (FR-6).
3. The system flags any MCP/GenAI-derived content within it as requiring sign-off before export
   (FR-7).
4. Reviewer(s) open the report; each records an individually attributable, hash-bound signature
   (FR-4, FR-5).
5. Once all required signatures are present, the report becomes immutable and exportable.
6. Every step is recorded in the audit trail (FR-2).

### Report Revision Flow (alternative flow — reviewer-triggered)
1. A reviewer rejects the report during step 4 of the main flow above.
2. Report returns to draft state; the rejection and reason are audit-logged.
3. Scientist revises the underlying data in the relevant science module.
4. Flow restarts at step 2 of the main flow, producing a new report version (any prior signed
   version, if one exists, remains immutable per FR-3).

### Downstream Feedback / Revision Flow (alternative flow — data-triggered) *(new)*
1. New downstream data (DoE result, scale-up run, new experimental data) becomes available.
2. Scientist identifies an upstream record the data affects and triggers a re-assessment via the
   Workflow & Revision Engine (FR-15).
3. The relevant AI/Agent Orchestration step re-runs against the new data (FR-14); a new version
   of the upstream record is produced (any prior signed version remains immutable, FR-3).
4. The new version re-enters the Report Review & Sign-Off Flow above at step 2.

### Tenant Provisioning Flow (main flow)
1. Platform administrator creates a new tenant (FR-8) per the signed contract.
2. Administrator enables the contracted module set (FR-9).
3. Administrator provisions initial users and roles for the tenant (FR-1).
4. Tenant's users can now sign in and are scoped exclusively to their tenant's data and enabled
   modules.

## Presumed Architecture Direction

A modular-monolith backend, deployed per-tenant into container-based isolation (shared or
dedicated cloud per client contract), fronted by an established identity provider. The existing
science modules now compute through a new AI/Agent Orchestration Layer (MCP tool calls + GenAI
content generation, owner-side hosted by default), organized as a graph — not a strictly linear
pipeline — via a Workflow & Revision Engine that supports defined re-entry points for
downstream-triggered revisions. Every computation step and every record produced is
lineage-tracked and versioned, feeding both the Reporting Engine (internal reports) and the new
Module 3 / IND Authoring Assembler (submission-grade content, handed off to a regulatory-writing
SME partner). All of this reuses SmartLab/Data Vest's already-reviewed UI/data component patterns
where applicable. The architecture is left extensible at its integration boundary (Benchling/S3/
Veeva) and at its AI-governance boundary (fuller MLOps depth, client-side hosting) so that Phase 2/
3 work can be added without restructuring Phase 1.

## Required Integrations

- **Identity Provider (Auth0 / Cognito / Azure AD — exact choice open)**: required for FR-1
  SSO/SAML and RBAC.
- **LLM/MCP Runtime (owner-side hosted)**: not an external client integration, but an internal
  AI-hosting dependency — see architecture specification for its deployment treatment.
- **Benchling API (inbound ELN import)**, **S3/SharePoint ingestion**, **Veeva/QMS push
  (outbound)** — Phase 2, deferred.
- **Regulatory-Writing SME Partner** — human process handoff (manual export/review in Phase 1,
  not an automated integration); engagement timeline is an open item.

## Open Items Carried Forward

**Resolved in Round 2** (see `00-request.md`) — reflected throughout this document: Module 3
report scope, LLM/MCP hosting default, built-in feedback loop.

**Still open:**
- **Fuller AI/ML credibility governance depth** — how much beyond the Phase 1 minimum (model/
  agent registry + tool-call log) is needed: drift monitoring, confidence-threshold escalation,
  full per-model context-of-use documentation, and a formal multi-provider model-abstraction
  layer. This is now the single highest-priority open item, since Module 3-bound AI content faces
  materially more regulatory scrutiny than an internal report.
- **Regulatory-writing SME partner** — selection, onboarding timeline, and whether their review
  process will ever be integrated (vs. remaining a manual handoff) is undefined.
- **User Lab Profile (equipment) module**, seen on Gokyo's own architecture diagram — no
  equivalent capability is defined anywhere in this document; scope and data ownership unclear.
- **Instant Import Hub (Benchling/LabArchives/Softmax) phase** — Gokyo's diagram places it as a
  foundational module; this document still treats ELN integration as Phase 2. Needs explicit
  reconciliation.
- **Document & Data Import (Public API)** — shown on Gokyo's diagram as distinct from the Instant
  Import Hub; its purpose (public reference-database import vs. another client integration path)
  is undefined here.
- **Outbound Veeva/QMS push** — confirmed deferred to Phase 2, but not confirmed whether it is
  intentionally excluded from the product entirely or simply not yet designed.
- Target go-to-market timeline and whether it assumes the full feature list or this Phase 1 scope.
- Which pharma design partner(s), if any, will provide real data first, and on what timeline.
- Whether any near-term prospect requires single-tenant dedicated cloud.
- Who within Gokyo formally holds the Process Owner / final sign-off role (GAMP 5 role mapping).
- Expected cloud provider and region(s) — AWS was mentioned informally but is not confirmed.

These items do not block the boundary and architecture defined here, because the underlying
reasoning (and, for four of them, Gokyo's own Round 2 answers) is sufficient to proceed — but
they remain explicitly disclosed rather than silently assumed, and should be confirmed with
Gokyo before contractual commitment to the remaining technology and process choices.
