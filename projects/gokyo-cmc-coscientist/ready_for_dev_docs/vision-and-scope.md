# Vision and Scope — Gokyo CMC Co-Scientist Platform (Phase 1: GxP Foundation)

## Purpose

Gokyo's CMC Co-Scientist is a "co-scientist" software platform that guides a biologics
(initially antibody) candidate from candidate selection through IND submission (CTD Module 3),
combining candidate-selection tooling, FMEA-style risk assessment, predictive modelling, and
configurable process design in one tool. Today it exists only as a personal, localhost prototype
built by the founder — no authentication, no reporting, no audit trail, and predictive models
trained on roughly 25 published data points. It cannot be sold to a single regulated pharma
client in its current form: nothing in it is provably GxP-compliant, and there is no way for a
client's QA function to qualify it as a supplier.

This document defines the boundary of the first buildable, sellable release — the **GxP
Foundation** — the production shell (identity, audit trail, e-signature, tenant isolation,
reporting) that must exist around Gokyo's existing science modules before any pharma client can
use the platform in a regulated context. It also records, as deferred scope, the roadmap items
that extend the platform toward full competitiveness with QbDVision and Genedata Vico, so the
architecture is not redone when that work begins.

This document is a reading of Intetics' own consolidated presale analysis
(`Gokyo_Intetics_Consolidated_Report_EN.pdf`, September 2026) plus its supporting prototype
documentation (`Smartlab_Prototype_overview.pdf`, `DataVest_UX_Implementation_Summary__1_.pdf`).
It is a proposed boundary and architecture, not yet confirmed by Gokyo — the open items in
Section 10 of the source report remain genuinely open and are carried forward below rather than
silently resolved.

## Scope & Boundaries

### In Scope (Phase 1 — GxP Foundation)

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
  container-based sandboxing, with shared or dedicated cloud per client requirement (per the
  discovery-call agreement), and isolation that is demonstrable/provable to a client's QA
  function, not merely asserted.
- **Reporting and dashboard engine**: templated report export with multi-reviewer review and
  built-in e-signature and audit trail — the "one-button" CMC Module 3 assembly vision — reusing
  SmartLab's KPI/table/chart component library and its "reconcile KPI totals before ship"
  discipline. Covers risk-assessment/FMEA reports, justification-of-specifications reports, and
  process-development reports; full CTD Module 3/IND structured authoring is out of scope (see
  below).
- **Human-in-the-loop enforcement on AI-assisted content**: an AI-informed report (risk score,
  literature interpolation, kinetic/PLS prediction) cannot be exported or treated as final without
  an explicit scientist sign-off through the e-signature engine above. This is an access-control
  rule enforced by the reporting/e-signature engine; it does not require the full AI/ML
  credibility and MLOps layer (deferred, see below).
- **Initial GAMP 5 / SOC 2 / ISO 27001 evidence production**: Intetics produces the technical
  evidence a validation package requires (test protocols, security controls, GxP risk assessment
  input) for Gokyo to assemble and sign its own validation package and compliance statements.
  Formal certification/attestation itself is out of scope (see below).
- **Continued operation of Gokyo's existing science modules** — candidate selection, target
  product profile and sequence-derived calculations, FMEA-style risk assessment, the predictive
  modelling mix (LLM literature interpolation, kinetic bioreactor models, PLS regression,
  AbDev-based developability screening), and configurable process design/DoE — hosted inside the
  new identity/tenant/audit shell exactly as they exist today. Rebuilding or materially extending
  the science itself is not part of this scope; only wrapping it in the GxP foundation is.
- **White-label modular licensing mechanics**: per-tenant module enable/disable driven by
  contract, consistent with the discovery call's agreed commercial model.

### Out of Scope (deferred to later phases — remains in-scope for the product, not built here)

**Phase 2 — Competitiveness** (deferred; architecture below is designed not to require rework
when this phase begins):
- Integration layer: Benchling API (inbound, industry-standard ELN), S3/SharePoint ingestion,
  Veeva/QMS push (outbound).
- AI/ML credibility and MLOps layer: model versioning, documented context-of-use, credibility
  assessment per model, drift monitoring, data-use governance — extending SmartLab's existing
  "model version + training-data count" disclosure pattern from a demo string into a governed,
  auditable record.
- Structured, atomized CMC data model with lineage (replacing the current document-first
  orientation), needed ahead of ICH M4Q(R2) finalization (targeted June 2027).
- Expansion of predictive models beyond the current ~25 published data points, and the hybrid
  mechanistic + ML bioprocess ("digital twin") trajectory, extending SmartLab's CPP-timeline
  what-if/recalculation pattern.

**Phase 3 — Differentiators** (deferred):
- Natural-language / GenAI query layer with an agentic assistant, extending Data Vest's scoped
  "Analyze Data with AI" contextual-bridge pattern (fixed suggested prompts, not a full chatbot).
- Management-facing progress dashboard (% development complete, scientist activity) — distinct
  from the Phase 1 reporting/dashboard engine above, adapted from SmartLab's Plant Overview
  template.
- Module 3 / IND structured-authoring generator (the one gap where Genedata Vico has no answer
  and QbDVision does) — requires a regulatory-writing subject-matter-expert partnership alongside
  engineering; not started until that partnership is in place.

**Out of scope regardless of phase** (belongs to Gokyo or a third party, not to this platform's
build):
- Formal GAMP 5 / SOC 2 / ISO 27001 certification and attestation — a compliance program
  requiring an external auditor, and Gokyo's legal responsibility to hold (Intetics produces
  underlying technical evidence only).
- Any validation package, 21 CFR Part 11/Annex 11 compliance statement, or Validation Summary
  Report issued externally to a pharma client — Gokyo is the sole signatory; Intetics is never a
  party to that declaration.
- Regulatory-affairs correctness of Module 3/IND content — owned by a future regulatory-writing
  partner, not this platform's engineering.
- Equipment control/actuation, setpoint changes, or release-approval automation — the platform
  remains advisory (monitoring, data visibility, reports, analytics/AI insights), never a
  control/actuation console, per the Data Vest UX guardrails carried over into this product.

## Business Requirements

- **BR-1** (partially satisfied in Phase 1): Guide a biologics candidate from candidate selection
  through IND submission in one tool. Phase 1 hosts the existing candidate-selection-through-
  process-design modules inside a compliant shell; it does not extend the science or add Module 3
  authoring — those are Phase 2/3.
- **BR-2** (fully satisfied in Phase 1): Provide built-in governance — audit trail, e-signature,
  multi-reviewer review — sufficient that a separate validated system (e.g., Veeva) is not
  required for CMC report governance. This is the core of the Phase 1 scope.
- **BR-3** (partially satisfied in Phase 1): Deliver as a white-label, modular, multi-tenant SaaS
  product with per-contract module activation. Phase 1 delivers the identity/tenant/licensing
  mechanics; it does not yet deliver the full module catalog (Phase 2/3 modules remain
  unactivatable until built).
- **BR-4** (not satisfied in Phase 1 — explicitly deferred): Per-tenant AI fine-tuning on each
  client's own data. This requires the AI/ML credibility and MLOps layer (Phase 2, gap #7) and
  real client data (open item, see below); Phase 1 does not implement per-tenant training.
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
- **FR-7** — The system SHALL block export or finalization of a report containing AI-assisted
  content (risk score, literature interpolation, kinetic/PLS prediction) unless an authorized
  scientist has signed it per FR-4.
- **FR-8** — The system SHALL logically isolate each tenant's data and configuration, with
  encryption at rest and in transit, deployable to either a shared or a dedicated cloud
  environment per client contract.
- **FR-9** — The system SHALL allow a platform administrator to enable or disable a licensed
  module per tenant, consistent with that tenant's contract.
- **FR-10** — The system SHALL continue to expose the existing candidate-selection, FMEA risk
  assessment, predictive-modelling (LLM interpolation, kinetic, PLS, AbDev developability), and
  process-design/DoE functionality unchanged, now behind FR-1 authentication and within FR-8
  tenant boundaries.
- **FR-11** — The system SHALL provide a management-facing dashboard summarizing report/review
  throughput and audit activity, adapted from SmartLab's Plant Overview KPI/table/chart pattern
  (scope: operational reporting only — the broader Phase 3 "development-progress" dashboard is
  deferred).

## Non-Functional Requirements

- **NFR-1** (21 CFR Part 11 / EU GMP Annex 11): Audit trail and e-signature behavior must satisfy
  §11.10(e) (audit trail), §11.70 (signature-to-record binding), and §11.100 (unique,
  non-reassignable signatures), and reinforce ALCOA+ (Attributable, Legible, Contemporaneous,
  Original, Accurate, Complete, Consistent, Enduring, Available) for every record field.
- **NFR-2** (GAMP 5, 2nd Edition): The platform is classified as GAMP 5 Category 4/5 (configured/
  custom) software; delivery follows a documented, risk-based agile approach rather than a rigid
  waterfall CSV process, per the Second Edition's cloud/agile/AI guidance.
- **NFR-3** (Multi-tenant isolation): Tenant isolation must be demonstrable to a client's QA
  function via isolation testing/evidence produced during this phase, not asserted after the
  fact.
- **NFR-4** (Compliance evidence, not certification): Intetics produces test evidence,
  change-control logs, and security-control documentation sufficient to support Gokyo's own
  GAMP 5/SOC 2/ISO 27001 posture; formal attestation is explicitly out of scope for this phase
  (see Out of Scope).
- **NFR-5** (Scale): No specific load/throughput target was stated in the source material for
  Phase 1. Default assumption: single- or few-tenant deployment sized for design-partner pilot
  volumes, architected so tenant count and per-tenant data volume can scale up without rework —
  not engineered for large-scale multi-tenant load until real client counts are known (tracked as
  an open item below).

## Modules

- **Identity & Tenant Management**: authentication, RBAC, SSO, tenant provisioning and
  per-tenant module licensing.
- **Audit Trail & E-Signature Engine**: immutable audit logging, cryptographically bound
  multi-reviewer e-signature, human-in-the-loop export gate.
- **Reporting & Dashboard Engine**: templated report generation/export and the operational
  management dashboard.
- **Existing Science Modules** (inherited, unchanged in this phase): Candidate Selection & TPP,
  FMEA Risk Assessment, Predictive Modelling Mix, Process Design & DoE.
- **Compliance Evidence Coordination**: internal process (not a software module) for producing
  GAMP 5/SOC 2/ISO 27001 technical evidence Gokyo assembles into its client-facing validation
  package.

## Use Cases

### UC-1: Scientist Signs In and Runs an Existing Risk Assessment Inside the New Platform Shell
**Description:** As a biologics/CMC scientist, when I sign in via SSO, then I can open a
candidate's FMEA-style risk assessment exactly as it works in today's prototype, so that my
existing workflow continues without relearning the science tooling.
**Roles:** Biologics/CMC Scientist
**Pre-conditions:** The scientist's account has been provisioned for their tenant (see UC-4);
the candidate/product record already exists.
**Main scenario:**
1. Scientist authenticates via SSO/SAML (FR-1).
2. Platform resolves the scientist's tenant and role, and loads only that tenant's data (FR-8).
3. Scientist opens the FMEA risk-assessment module and works with it as in the current prototype
   (FR-10).
4. Every create/edit action the scientist makes is recorded in the audit trail (FR-2).
**Alternative scenario:**
1. Authentication fails (invalid credentials/SSO error) → access is denied and no tenant data is
   loaded.
**Post-conditions:** The scientist's session is scoped to their tenant; all actions taken are
audit-logged.
**Assumptions:** The FMEA module's internal logic is unchanged from the existing prototype; only
its hosting context (identity, tenancy, audit) is new.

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

### UC-3: Report Containing AI-Assisted Content Is Blocked From Export Without Sign-Off
**Description:** As the system, when a report includes AI-generated content (a risk score,
literature-interpolated value, or kinetic/PLS prediction) and no authorized scientist has signed
it, then I reject the export/finalize action, so that no AI-informed report can reach a client or
regulator without a documented human decision.
**Roles:** Biologics/CMC Scientist, System (automated gate)
**Pre-conditions:** The report contains at least one field sourced from an AI/predictive module
(FR-10).
**Main scenario:**
1. Scientist attempts to export or finalize the report.
2. System checks whether every AI-sourced field is covered by a valid signature per FR-4.
3. If yes, export proceeds.
**Alternative scenario:**
1. If no valid signature covers the AI-sourced content, the system blocks the export and prompts
   the scientist to complete sign-off first (FR-7).
**Post-conditions:** No AI-assisted report leaves the system unsigned.
**Assumptions:** This is an access-control rule only; it does not depend on the Phase 2 AI/ML
credibility/MLOps layer (model versioning, context-of-use documentation) being built yet — that
richer credibility record is out of scope for this phase (see Out of Scope) and is a known
limitation while ~25-data-point models remain in use (tracked as a risk, see Vision & Scope
follow-on architecture document).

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
1. Process owner opens the audit log for the report (extending SmartLab's existing audit-log
   table: timestamp, user, role, action, entity type/ID, details).
2. Every action — creation, edits, review, signature — is listed in order, each individually
   attributable (FR-2, FR-5).
**Alternative scenario:** None identified.
**Post-conditions:** The process owner can independently confirm ALCOA+ integrity for the record
(NFR-1).
**Assumptions:** None beyond FR-2 as stated.

### UC-6: Head of Manufacturing Views the Operational Reporting Dashboard
**Description:** As a head of manufacturing (or equivalent client-side management role), when I
open the platform's dashboard, then I see an aggregate view of report/review throughput and audit
activity across my tenant's candidates, so that I can track operational progress without opening
each report individually.
**Roles:** Head of Manufacturing / management role (pharma end-client)
**Pre-conditions:** Reports exist for the tenant (UC-1/UC-2/UC-6 have occurred for at least one
candidate).
**Main scenario:**
1. User opens the dashboard; it loads only their tenant's data (FR-8).
2. Dashboard renders KPI cards and tables adapted from SmartLab's Plant Overview pattern (FR-11),
   reconciled so displayed totals match underlying report/audit data.
**Alternative scenario:** None identified.
**Post-conditions:** None beyond viewing.
**Assumptions:** This is the Phase 1 operational dashboard (report/review/audit activity) — not
the Phase 3 "% development complete, scientist activity" progress dashboard, which is a distinct,
deferred deliverable (see Out of Scope).

## User Flows

### Report Review & Sign-Off Flow (main flow)
1. Scientist completes work in a science module (candidate selection, risk assessment,
   predictive modelling, or process design).
2. Scientist generates a report from that data via the Reporting Engine (FR-6).
3. If the report contains AI-assisted content, the system flags it as requiring sign-off before
   export (FR-7).
4. Reviewer(s) open the report; each records an individually attributable, hash-bound signature
   (FR-4, FR-5).
5. Once all required signatures are present, the report becomes immutable and exportable.
6. Every step is recorded in the audit trail (FR-2).

### Report Revision Flow (alternative flow)
1. A reviewer rejects the report during step 4 of the main flow above.
2. Report returns to draft state; the rejection and reason are audit-logged.
3. Scientist revises the underlying data in the relevant science module.
4. Flow restarts at step 2 of the main flow, producing a new report version (any prior signed
   version, if one exists, remains immutable per FR-3).

### Tenant Provisioning Flow (main flow)
1. Platform administrator creates a new tenant (FR-8) per the signed contract.
2. Administrator enables the contracted module set (FR-9).
3. Administrator provisions initial users and roles for the tenant (FR-1).
4. Tenant's users can now sign in and are scoped exclusively to their tenant's data and enabled
   modules.

## Presumed Architecture Direction

A modular-monolith backend, deployed per-tenant into container-based isolation (shared or
dedicated cloud, per client contract), fronted by an established identity provider rather than a
custom auth stack. The existing science modules are hosted behind this new shell largely as-is;
the new engineering surface is identity/tenancy, the audit-trail/e-signature engine, and the
reporting/dashboard layer — all designed to reuse SmartLab/Data Vest's already-reviewed
component patterns (KPI cards, tables, charts, audit-log schema, e-signature acceptance flow)
rather than invent new UI/data patterns. The architecture is deliberately left extensible at its
integration and data-model boundaries so that Phase 2 (Benchling/S3/Veeva integrations, AI/ML
credibility layer, atomic data model) and Phase 3 (NL query layer, progress dashboard, Module 3
authoring) can be added without restructuring Phase 1.

## Required Integrations

- **Identity Provider (Auth0 / Cognito / Azure AD — exact choice open, see below)**: required for
  FR-1 SSO/SAML and RBAC; no existing integration precedent in the sample prototypes, so this is
  new integration work, not reuse.
- **Benchling API (inbound ELN import)** — Phase 2, deferred: named by the discovery call as the
  priority lab-data integration; not required for the Phase 1 GxP Foundation boundary.
- **S3/SharePoint ingestion** and **Veeva/QMS push (outbound)** — Phase 2, deferred: Gokyo
  explicitly wants to interoperate with, not replace, these systems; out of scope until Phase 2.

## Open Items Carried Forward (from the source report's own Section 10 — not yet resolved by Gokyo)

- Target go-to-market timeline, and whether it assumes the full feature list or the narrower
  Phase 1 MVP scoped here.
- Which pharma design partner(s), if any, will provide real data first, and on what timeline
  (affects when Phase 2 items 8–9 can realistically start).
- Whether any near-term prospect requires single-tenant dedicated cloud (this document assumes
  Phase 1 must support either, per the discovery-call agreement, without assuming which is more
  common).
- Who within Gokyo formally holds the Process Owner / final sign-off role (GAMP 5 role mapping) —
  needed before validation documentation work can be finalized.
- Whether there is budget/timeline appetite for a regulatory-affairs partner for Module 3/IND
  authoring, or whether that should be deferred entirely to Phase 3 as assumed here.
- Expected cloud provider and region(s) — AWS was mentioned informally during the discovery call
  but is not confirmed; this affects the Identity Provider and deployment choices in the
  architecture that follows.

These items do not block defining the Phase 1 boundary and architecture below, because the source
report's own recommended defaults (lock Phase 1 now, revisit the rest as answers arrive) are
sufficient to proceed — but they are called out explicitly rather than silently assumed away, and
should be confirmed with Gokyo before contractual commitment to the architecture's specific
technology choices (identity provider, cloud region).
