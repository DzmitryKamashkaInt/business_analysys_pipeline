# System Architecture Specification — Gokyo CMC Co-Scientist Platform (Phase 1: GxP Foundation)

## Overview

A modular monolith, deployed into container-based per-tenant isolation (shared or dedicated
cloud per client contract), fronted by an established external identity provider rather than a
custom auth stack. The existing Gokyo science modules (candidate selection, FMEA risk, predictive
modelling, process design/DoE) are wrapped behind a new Identity/Tenant layer and a new Audit
Trail & E-Signature engine, and their outputs are surfaced through a Reporting & Dashboard Engine
that reuses SmartLab/Data Vest's already-reviewed component patterns rather than a new UI
architecture. A modular monolith is chosen over microservices because Phase 1 targets one or a
few tenants with no stated load requirement (NFR-5) — splitting into services now would be
over-engineering for scale that hasn't been requested; internal module boundaries are kept clean
so specific pieces (e.g., the Audit/E-Signature engine) can be extracted later if real load
demands it.

## Context Diagram

```mermaid
graph TD
    Scientist[Biologics/CMC Scientist]
    Reviewer[QA Reviewer]
    ProcessOwner[Process Owner / QA<br/>pharma end-client]
    PlatformAdmin[Platform Administrator<br/>Gokyo]

    IdP[(Identity Provider<br/>Auth0/Cognito/Azure AD)]

    subgraph Platform[Gokyo CMC Co-Scientist Platform — Phase 1]
        System[GxP Foundation Shell +<br/>Existing Science Modules]
    end

    Benchling[/Benchling ELN<br/>Phase 2 — deferred/]
    S3SP[/S3 / SharePoint<br/>Phase 2 — deferred/]
    Veeva[/Veeva / QMS<br/>Phase 2 — deferred/]

    Scientist -->|sign in, run science modules,<br/>generate & sign reports| System
    Reviewer -->|review & sign reports| System
    ProcessOwner -->|view audit trail & dashboard| System
    PlatformAdmin -->|provision tenants,<br/>license modules| System

    System <-->|AuthN/AuthZ, SSO/SAML| IdP
    System -.->|reserved interface, not built| Benchling
    System -.->|reserved interface, not built| S3SP
    System -.->|reserved interface, not built| Veeva
```

## Components

| Component | Responsibility | Technology | Why |
|---|---|---|---|
| Identity & Tenant Gateway | AuthN/AuthZ, SSO/SAML, RBAC, tenant resolution for every request | External IdP (Auth0/Cognito/Azure AD — final choice open, see Vision & Scope open items) + a thin resolution layer | Avoids building/validating a custom auth stack; fastest, lowest-risk path to FR-1/NFR-1 |
| Audit Trail & E-Signature Service | Immutable audit logging; hash-bound, individually attributable e-signatures; human-in-the-loop export gate | Append-only event log (insert-only tables) over PostgreSQL | Directly extends SmartLab's existing audit-log schema and demo e-signature flow (gap #2 evidence) into a functionally enforced engine — satisfies FR-2–FR-5, FR-7 |
| Reporting & Dashboard Engine | Templated report generation/export; operational KPI dashboard | Reuses SmartLab's KPI/table/chart component library | High-confidence, directly transferable per the capability mapping — satisfies FR-6, FR-11 |
| Science Modules Adapter | Hosts existing candidate-selection, FMEA risk, predictive-modelling, and process-design/DoE logic, unmodified, behind the new shell | Existing Gokyo prototype code, wrapped (not rewritten) | Preserves FR-10 without incurring new science-engineering risk in this phase |
| Tenant Data Store | Per-tenant logically isolated data | PostgreSQL, schema- or database-per-tenant depending on shared/dedicated choice | Matches the discovery call's agreed container-based isolation + encryption (FR-8, NFR-3) |
| Module License Registry | Tracks which licensed modules are enabled per tenant, per contract | Configuration table + admin UI | Satisfies FR-9 (white-label modular licensing) |
| Compliance Evidence Store | Holds test evidence, change-control logs, and security-control documentation Intetics produces for Gokyo | Versioned document store (not a public-facing component) | Supports NFR-4 without implying Intetics performs or owns certification |

## Component Diagram

```mermaid
graph TD
    WebApp[Client Web App]
    APIGW[API Gateway /<br/>Tenant Resolver]
    IdGate[Identity & Tenant Gateway]
    Science[Science Modules Adapter]
    AuditSig[Audit Trail &<br/>E-Signature Service]
    Reporting[Reporting &<br/>Dashboard Engine]
    LicenseReg[Module License Registry]
    TenantDB[(Tenant Data Store)]
    ComplianceStore[(Compliance Evidence Store)]

    WebApp --> APIGW
    APIGW --> IdGate
    IdGate --> LicenseReg
    APIGW --> Science
    APIGW --> Reporting
    Science --> AuditSig
    Reporting --> AuditSig
    Science --> TenantDB
    Reporting --> TenantDB
    AuditSig --> TenantDB
    LicenseReg --> TenantDB
    AuditSig -.->|evidence artifacts, build-time| ComplianceStore
```

## Data Flow

For the primary Report Review & Sign-Off flow: the Scientist's session is authenticated and
tenant-scoped by the Identity & Tenant Gateway; the Science Modules Adapter reads/writes candidate
data in the Tenant Data Store as today; the Reporting Engine assembles a report from that tenant
data and hands it to the Audit Trail & E-Signature Service, which enforces the human-in-the-loop
export gate (FR-7) and records every state transition (draft → under review → signed → immutable)
as an audit-trail entry; each reviewer's approval is written as a distinct, hash-bound signature
record rather than mutating the report row in place. Once fully signed, the report becomes
read-only in the Tenant Data Store and is available to the Reporting Engine for export and to the
Process Owner/QA persona for read-only audit-trail review.

## Key Flow Sequence Diagrams

### UC-2 / UC-3: Report Review & Sign-Off (with AI-content export gate)

```mermaid
sequenceDiagram
    participant Sci as Scientist
    participant Rep as Reporting Engine
    participant Sig as Audit/E-Signature Service
    participant Rev as QA Reviewer
    participant DB as Tenant Data Store

    Sci->>Rep: Generate report from science module data
    Rep->>DB: Read candidate/report source data
    Rep->>Sig: Register report version + flag AI-sourced fields
    Sig-->>Rep: Report in "pending review" state
    Rev->>Sig: Open report for review
    Rev->>Sig: Approve (sign)
    Sig->>Sig: Hash current data version, bind signature
    Sig->>DB: Write immutable signed version + audit entry
    Sci->>Sig: Request export
    Sig->>Sig: Check all AI-sourced fields covered by valid signature
    alt all required signatures present
        Sig-->>Sci: Export allowed
    else missing signature
        Sig-->>Sci: Export blocked, prompt for sign-off
    end
```

### UC-4: Tenant Provisioning & Module Licensing

```mermaid
sequenceDiagram
    participant Admin as Platform Administrator
    participant IdGate as Identity & Tenant Gateway
    participant Lic as Module License Registry
    participant DB as Tenant Data Store

    Admin->>IdGate: Create tenant (shared or dedicated cloud)
    IdGate->>DB: Provision isolated tenant data boundary
    Admin->>Lic: Enable contracted modules for tenant
    Lic->>DB: Persist tenant module configuration
    Admin->>IdGate: Provision initial users + roles
    IdGate-->>Admin: Tenant ready
```

## Integrations

| System | Protocol/Method | Data Exchanged | Notes |
|---|---|---|---|
| Identity Provider (Auth0/Cognito/Azure AD) | OIDC/SAML | User identity, roles, SSO tokens | Required for Phase 1 (FR-1); final provider choice is an open item |
| Benchling ELN | REST API (inbound) | Lab experiment/sample data | Phase 2 — deferred; not built in this phase, but the API Gateway is the reserved integration seam |
| S3 / SharePoint | Object storage API | Bulk file ingestion | Phase 2 — deferred |
| Veeva Vault / QMS | REST API (outbound push) | Signed report/document push | Phase 2 — deferred; the Audit/E-Signature Service is the natural future source of these pushes, since it already holds the immutable signed record |

## Non-Functional Requirements Mapping

- **NFR-1 (21 CFR Part 11 / ALCOA+)** — satisfied by the Audit Trail & E-Signature Service: append-only storage, hash-bound signatures, mandatory audit fields (who/what/when/old→new), individually attributable multi-reviewer signatures.
- **NFR-2 (GAMP 5 Category 4/5, risk-based agile delivery)** — satisfied by scoping this phase's delivery around a documented URS/risk-assessment/traceability process (see Vision & Scope Modules → Compliance Evidence Coordination), not a specific component; architecture keeps module boundaries clean to keep test evidence tractable.
- **NFR-3 (Provable multi-tenant isolation)** — satisfied by the Tenant Data Store's schema/database-per-tenant boundary plus container-level isolation, with isolation test evidence produced as part of this phase's deliverables (per the Vision & Scope's risk register carry-over).
- **NFR-4 (Compliance evidence, not certification)** — satisfied by the Compliance Evidence Store holding Intetics-produced test/security artifacts; no component in this architecture claims to issue a certification or compliance statement.
- **NFR-5 (Scale — no stated target)** — default assumption made explicit here: the modular monolith is sized for single-/few-tenant pilot volumes; the internal module boundaries (Identity/Tenant Gateway, Audit/E-Signature Service, Reporting Engine as separable modules) mean it can be decomposed into independently scaled services later without a redesign, but that decomposition is not done now.

## Deployment View

```mermaid
graph TD
    subgraph Cloud[Cloud Provider — assumed AWS, region TBD — open item]
        subgraph SharedCluster[Shared Cluster]
            TA[Tenant A containers]
            TB[Tenant B containers]
        end
        subgraph DedicatedA[Dedicated Cluster — Tenant C]
            TC[Tenant C containers]
        end
        IdPConn[Identity Provider connection]
        ComplianceArtifacts[(Compliance Evidence Store)]
    end

    SharedCluster --> IdPConn
    DedicatedA --> IdPConn
    SharedCluster --> ComplianceArtifacts
    DedicatedA --> ComplianceArtifacts
```

## Key Architectural Decisions & Tradeoffs

- **Reuse SmartLab/Data Vest component and audit-log patterns rather than design new ones:** what
  is given up is a from-scratch UI/data-shape review cycle; what is gained is a pattern already
  validated through real consultant review (terminology discipline, KPI reconciliation, alert/
  chart-narrative consistency), which is the right tradeoff given Phase 1's exit criteria is a
  mock Part 11 audit and design-level GAMP 5 review, not a novel UX.
- **Modular monolith over microservices for Phase 1:** gives up independent per-component scaling
  and deployment; gains a much smaller operational/compliance surface (fewer deployable units to
  validate and audit) appropriate for a single-/few-tenant pilot with no stated load target
  (NFR-5) — the right tradeoff until real tenant volume says otherwise.
- **External identity provider over custom auth:** gives up some control over the exact login UX;
  gains SSO/SAML/RBAC that's already been through security scrutiny elsewhere, directly reducing
  the audit surface for NFR-1/NFR-2.
- **Container-based tenant isolation (shared cluster with per-tenant DB boundary, or dedicated
  cluster) rather than a single default:** matches the discovery call's explicit agreement, and
  keeps infrastructure cost proportional to which clients actually require dedicated cloud, rather
  than defaulting every tenant to the most expensive option.
- **Integration, AI/ML credibility, and NL-query layers deliberately deferred, but seams reserved:**
  the API Gateway and Audit/E-Signature Service are the natural integration points for Phase 2/3
  work (Benchling/S3/Veeva, model-version metadata, NL query bridge) — nothing in Phase 1 needs to
  be undone to add them, but they add no cost or complexity to Phase 1 itself.

## Cost & Complexity Notes

The real cost driver in this phase is the Audit Trail & E-Signature Service's compliance rigor
(append-only storage, cryptographic hash-binding, per-reviewer distinct signatures) — this is
unavoidable given NFR-1 and cannot be simplified further without failing 21 CFR Part 11. Everywhere
else, the architecture deliberately minimizes new engineering: identity is bought (external IdP),
UI/reporting patterns are reused from SmartLab/Data Vest rather than redesigned, and the science
modules are wrapped rather than rewritten. This keeps Phase 1 closer in cost to "add a compliant
shell around an existing prototype" than to "build a CMC platform from zero," which is the
intended framing per the source report's own capability mapping.
