# System Architecture Specification — Gokyo CMC Co-Scientist Platform (Phase 1: GxP & Submission Foundation)

## Overview

A modular monolith, deployed into container-based per-tenant isolation (shared or dedicated
cloud per client contract), fronted by an established external identity provider. The existing
Gokyo science modules (candidate selection, FMEA risk, predictive modelling, process design/DoE)
now compute through a new **AI/Agent Orchestration Layer** (MCP tool calls plus GenAI content
generation, hosted owner-side by default per Gokyo's Round 2 decision), organized by a new
**Workflow & Revision Engine** as a graph — not a strictly linear pipeline — so that downstream
data (DoE results, scale-up data) can trigger a governed re-assessment of an upstream decision
(CQA, control strategy). Every computation step's output is stored as a lineage-tracked, versioned
atomic record, feeding both the existing Reporting & Dashboard Engine (internal governance
reports) and a new **Module 3 / IND Authoring Assembler** that compiles those atomic records into
eCTD v4.0-compatible, submission-grade content for a regulatory-writing SME partner to review.
This is a materially larger Phase 1 than originally scoped, pulled forward from the original
Phase 2/3 plan per Gokyo's own architecture diagram and the four Round 2 decisions — but it still
excludes the most expensive, least-resolved items: the fuller AI/ML MLOps depth (drift
monitoring, confidence-threshold escalation), client-side/per-tenant LLM hosting, and the
Benchling/S3/Veeva integration layer, all of which remain deferred.

A modular monolith is still chosen over microservices: Phase 1 targets one or a few tenants with
no stated load requirement, and splitting into services now would be over-engineering for scale
that hasn't been requested. Internal module boundaries (especially the AI/Agent Orchestration
Layer and the Workflow & Revision Engine) are kept clean so they can be extracted into
independently scaled services later if real load or model-hosting diversity demands it.

## Context Diagram

```mermaid
graph TD
    Scientist[Biologics/CMC Scientist]
    Reviewer[QA Reviewer]
    ProcessOwner[Process Owner / QA<br/>pharma end-client]
    PlatformAdmin[Platform Administrator<br/>Gokyo]
    RegPartner[Regulatory-Writing<br/>SME Partner]

    IdP[(Identity Provider<br/>Auth0/Cognito/Azure AD)]

    subgraph Platform[Gokyo CMC Co-Scientist Platform — Phase 1]
        System[GxP & Submission Foundation Shell +<br/>Existing Science Modules +<br/>AI/Agent Orchestration]
    end

    Benchling[/Benchling ELN<br/>Phase 2 — deferred/]
    S3SP[/S3 / SharePoint<br/>Phase 2 — deferred/]
    Veeva[/Veeva / QMS<br/>Phase 2 — deferred/]
    ClientLLM[/Client-hosted LLM/MCP<br/>Phase 2 — deferred option/]

    Scientist -->|sign in, run science modules,<br/>generate & sign reports,<br/>assemble Module 3, trigger revisions| System
    Reviewer -->|review & sign reports/Module 3| System
    ProcessOwner -->|view audit trail & dashboard| System
    PlatformAdmin -->|provision tenants,<br/>license modules| System
    System -->|handoff assembled Module 3 draft| RegPartner
    RegPartner -->|reviewed/finalized content| System

    System <-->|AuthN/AuthZ, SSO/SAML| IdP
    System -.->|reserved interface, not built| Benchling
    System -.->|reserved interface, not built| S3SP
    System -.->|reserved interface, not built| Veeva
    System -.->|reserved interface, not built| ClientLLM
```

## Components

| Component | Responsibility | Technology | Why |
|---|---|---|---|
| Identity & Tenant Gateway | AuthN/AuthZ, SSO/SAML, RBAC, tenant resolution | External IdP (Auth0/Cognito/Azure AD) + thin resolution layer | Avoids building/validating a custom auth stack (FR-1/NFR-1) |
| Audit Trail & E-Signature Service | Immutable audit logging; hash-bound, individually attributable e-signatures; human-in-the-loop export gate covering all AI-derived content | Append-only event log over PostgreSQL | Satisfies FR-2–FR-5, FR-7 |
| **AI/Agent Orchestration Layer** *(new)* | Hosts/orchestrates MCP tool calls and GenAI content generation for the science modules (CQA, control-method selection, CPP, risk, control strategy, report narrative); records model/agent version and a prompt/tool-call log per invocation; owner-side hosted by default | MCP host/server + LLM runtime, deployed within the platform's own infrastructure | Satisfies FR-14 (minimum-viable AI governance) and reflects how Gokyo's own diagram places MCP/GenAI in the critical path of these modules |
| **Workflow & Revision Engine** *(new)* | Manages the CQA → CPP → Control Strategy → Scale-Up chain as a graph with defined re-entry points; on a downstream-triggered re-assessment, re-invokes the relevant AI/Agent Orchestration step and creates a new version of the affected record without mutating any prior signed version | Stateful workflow/orchestration service over the Tenant Data Store | Satisfies FR-15 (built-in feedback loop) — the highest-blast-radius Round 2 decision, since it turns a linear pipeline into a governed graph |
| Reporting & Dashboard Engine | Templated internal-report generation/export; operational KPI dashboard | Reuses SmartLab's KPI/table/chart component library | Satisfies FR-6, FR-11 |
| **Module 3 / IND Authoring Assembler** *(new)* | Compiles atomic, lineage-tracked records (FR-12) into eCTD v4.0-compatible Module 3 content; tracks traceability back to source records and model/agent versions; hands off drafts to the regulatory-writing SME partner | Document-assembly service consuming the Tenant Data Store's atomic records | Satisfies FR-13; scoped to assembly only — content correctness remains the partner's/Gokyo's responsibility |
| Science Modules Adapter | Hosts existing candidate-selection, FMEA risk, predictive-modelling, and process-design/DoE logic, now invoking the AI/Agent Orchestration Layer where the underlying logic is MCP/GenAI-driven | Existing Gokyo prototype code, wrapped, with new calls into the Orchestration Layer | Preserves FR-10 while reflecting the diagram's MCP-centric computation model |
| Tenant Data Store | Per-tenant logically isolated data, now including atomic/lineage-tracked records (FR-12) alongside existing candidate/report data | PostgreSQL, schema- or database-per-tenant | Satisfies FR-8, NFR-3, and FR-12's lineage requirement |
| Module License Registry | Tracks which licensed modules are enabled per tenant | Configuration table + admin UI | Satisfies FR-9 |
| Compliance Evidence Store | Holds test evidence, change-control logs, and security-control documentation | Versioned document store | Supports NFR-4 |

## Component Diagram

```mermaid
graph TD
    WebApp[Client Web App]
    APIGW[API Gateway /<br/>Tenant Resolver]
    IdGate[Identity & Tenant Gateway]
    Science[Science Modules Adapter]
    AIOrch[AI/Agent Orchestration Layer<br/>MCP + GenAI, owner-side hosted]
    Workflow[Workflow & Revision Engine]
    AuditSig[Audit Trail &<br/>E-Signature Service]
    Reporting[Reporting &<br/>Dashboard Engine]
    Module3[Module 3 / IND<br/>Authoring Assembler]
    LicenseReg[Module License Registry]
    TenantDB[(Tenant Data Store<br/>incl. atomic/lineage records)]
    ComplianceStore[(Compliance Evidence Store)]

    WebApp --> APIGW
    APIGW --> IdGate
    IdGate --> LicenseReg
    APIGW --> Science
    APIGW --> Reporting
    APIGW --> Module3
    Science --> AIOrch
    Science --> Workflow
    Workflow --> AIOrch
    Workflow --> AuditSig
    AIOrch --> TenantDB
    Science --> AuditSig
    Reporting --> AuditSig
    Module3 --> AuditSig
    Module3 --> TenantDB
    Science --> TenantDB
    Reporting --> TenantDB
    AuditSig --> TenantDB
    LicenseReg --> TenantDB
    AuditSig -.->|evidence artifacts, build-time| ComplianceStore
```

## Data Flow

For the primary Report Review & Sign-Off flow: the Scientist's session is authenticated and
tenant-scoped by the Identity & Tenant Gateway; the Science Modules Adapter invokes the AI/Agent
Orchestration Layer wherever a step is MCP/GenAI-driven (CQA, CPP, control-method selection, risk,
control strategy), which records its model/agent version and tool-call log against the resulting
atomic record in the Tenant Data Store. The Workflow & Revision Engine tracks these records as a
graph rather than a flat sequence, so a later downstream result (DoE, scale-up) can re-invoke an
earlier orchestration step and produce a new version without disturbing any already-signed
version. The Reporting Engine assembles internal reports from this same atomic data; the Module 3
Assembler separately compiles it into submission-grade content. Both hand off to the Audit Trail &
E-Signature Service, which enforces the human-in-the-loop export gate (FR-7) across all
AI-derived content and records every state transition (draft → under review → signed →
immutable) as an audit-trail entry, with each reviewer's approval written as a distinct, hash-bound
signature record rather than mutating the underlying row in place.

## Key Flow Sequence Diagrams

### UC-2 / UC-3: Report Review & Sign-Off (with broadened AI-content export gate)

```mermaid
sequenceDiagram
    participant Sci as Scientist
    participant Orch as AI/Agent Orchestration Layer
    participant Rep as Reporting Engine
    participant Sig as Audit/E-Signature Service
    participant Rev as QA Reviewer
    participant DB as Tenant Data Store

    Sci->>Orch: Run CQA/CPP/control-strategy/report computation
    Orch->>DB: Write atomic record + model/agent version + tool-call log
    Sci->>Rep: Generate report from atomic records
    Rep->>Sig: Register report version + flag all AI-derived sections
    Sig-->>Rep: Report in "pending review" state
    Rev->>Sig: Open report for review
    Rev->>Sig: Approve (sign)
    Sig->>Sig: Hash current data version, bind signature
    Sig->>DB: Write immutable signed version + audit entry
    Sci->>Sig: Request export
    Sig->>Sig: Check every AI-derived section is signed AND has a recorded model/agent version
    alt all required signatures + versions present
        Sig-->>Sci: Export allowed
    else missing signature or version record
        Sig-->>Sci: Export blocked, prompt for sign-off
    end
```

### UC-7: Downstream Data Triggers Upstream Revision (built-in feedback loop)

```mermaid
sequenceDiagram
    participant Sci as Scientist
    participant WF as Workflow & Revision Engine
    participant Orch as AI/Agent Orchestration Layer
    participant Sig as Audit/E-Signature Service
    participant DB as Tenant Data Store

    Sci->>WF: New downstream data available (DoE / scale-up / experiment)
    Sci->>WF: Trigger re-assessment of upstream record (e.g. CQA, control strategy)
    WF->>Orch: Re-invoke relevant MCP/GenAI step against new data
    Orch->>DB: Write NEW version of upstream record (prior signed version untouched)
    WF->>Sig: Log re-assessment event (triggered vs. original run)
    Note over Sig,DB: New version re-enters Report Review & Sign-Off flow at report generation
```

### UC-8: Module 3 Assembly From Signed Atomic Records

```mermaid
sequenceDiagram
    participant Sci as Scientist
    participant M3 as Module 3 / IND Authoring Assembler
    participant DB as Tenant Data Store
    participant Sig as Audit/E-Signature Service
    participant Partner as Regulatory-Writing SME Partner

    Sci->>M3: Initiate Module 3 assembly for candidate
    M3->>DB: Read signed atomic records (CQA, CPP, control strategy, risk)
    alt required record unsigned or missing
        M3-->>Sci: Assembly blocked for that section, prompt to complete record
    else all required records signed
        M3->>M3: Compile eCTD v4.0-compatible structure, trace to source records + model/agent versions
        M3-->>Partner: Export assembled draft for content review
        Partner-->>M3: Reviewed/finalized content
        M3->>Sig: Register final content for sign-off
        Sig->>DB: Write signed, immutable Module 3 content + audit entry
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
| Identity Provider (Auth0/Cognito/Azure AD) | OIDC/SAML | User identity, roles, SSO tokens | Required for Phase 1 (FR-1); final provider choice open |
| **LLM/MCP Runtime** | Internal (owner-side hosted) | Model/agent invocations, tool calls, generated content | Not an external client integration in Phase 1 — hosted and governed by the platform itself per Gokyo's Round 2 decision; a future model-abstraction layer would be needed if client-side hosting (Phase 2) is added |
| **Regulatory-Writing SME Partner** | Manual export/handoff (not an API in Phase 1) | Assembled Module 3 draft content, out; reviewed/finalized content, in | Human process dependency; engagement and turnaround process undefined (open item) |
| Benchling ELN | REST API (inbound) | Lab experiment/sample data | Phase 2 — deferred; API Gateway is the reserved integration seam |
| S3 / SharePoint | Object storage API | Bulk file ingestion | Phase 2 — deferred |
| Veeva Vault / QMS | REST API (outbound push) | Signed report/document push | Phase 2 — deferred; the Audit/E-Signature Service is the natural future source of these pushes |

## Non-Functional Requirements Mapping

- **NFR-1 (21 CFR Part 11 / ALCOA+)** — satisfied by the Audit Trail & E-Signature Service, now covering Module 3 content in addition to internal reports.
- **NFR-2 (GAMP 5 Category 4/5, risk-based agile delivery)** — satisfied by a documented URS/risk-assessment/traceability process; module boundaries (especially the two new components) are kept clean to keep test evidence tractable despite the larger Phase 1 scope.
- **NFR-3 (Provable multi-tenant isolation)** — satisfied by the Tenant Data Store's schema/database-per-tenant boundary plus container-level isolation.
- **NFR-4 (Compliance evidence, not certification)** — satisfied by the Compliance Evidence Store.
- **NFR-5 (Scale — no stated target)** — unchanged default assumption: sized for single-/few-tenant pilot volumes, decomposable later without redesign.
- **NFR-6 (Minimum-viable AI governance)** *(new)* — satisfied by the AI/Agent Orchestration Layer's model/agent version registry and prompt/tool-call log (FR-14). Explicitly does **not** yet satisfy a fuller AI/ML credibility posture (drift monitoring, confidence-threshold escalation, full context-of-use documentation) — that remains an open item pending Gokyo's decision, and this architecture's component boundaries are deliberately drawn so that fuller depth can be added inside the AI/Agent Orchestration Layer without restructuring the rest of the system.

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
        LLMRuntime[LLM/MCP Runtime<br/>owner-side, shared across tenants by default]
        IdPConn[Identity Provider connection]
        ComplianceArtifacts[(Compliance Evidence Store)]
    end

    ClientLLM[/Client-hosted LLM/MCP<br/>Phase 2 — deferred, per-tenant option/]

    SharedCluster --> LLMRuntime
    DedicatedA --> LLMRuntime
    SharedCluster --> IdPConn
    DedicatedA --> IdPConn
    SharedCluster --> ComplianceArtifacts
    DedicatedA --> ComplianceArtifacts
    LLMRuntime -.->|reserved, not built| ClientLLM
```

## Key Architectural Decisions & Tradeoffs

- **Pull Module 3 authoring and the atomic/lineage data model forward into Phase 1** (per Gokyo's
  Round 2 report-scope decision): gives up a smaller, cheaper Phase 1; gains avoiding a rebuild of
  the data model later once submission-grade content was confirmed in scope — the right tradeoff
  since redesigning the data model after Phase 1 ships would be far more expensive than building
  it correctly now.
- **Minimum-viable AI governance now, fuller MLOps depth deferred and left as an open decision**:
  gives up completeness of the AI-credibility story; gains a cheap, immediately buildable safety
  net (model/agent version registry + tool-call log) against the audit risk of building nothing,
  without over-investing in governance depth Gokyo hasn't yet committed to.
- **Owner-side LLM/MCP hosting by default, client-side deferred**: gives up per-tenant hosting
  flexibility in Phase 1; gains a single hosting/governance contract to build and validate, rather
  than a multi-provider abstraction layer before any client has asked for it.
- **Graph-based Workflow & Revision Engine instead of a linear pipeline**: gives up simplicity —
  more upfront engineering to define re-entry points and versioning-on-revision across every
  science-module record, not only reports; gains a defensible, designed answer to how CMC
  decisions actually get revised in practice (DoE/scale-up feedback), instead of an undocumented
  ad hoc process that would fail ALCOA+/GAMP 5 scrutiny later.
- **Reuse SmartLab/Data Vest component and audit-log patterns** where they still apply (dashboards,
  audit-log schema): keeps the parts of Phase 1 that didn't change from the original scoping as
  low-risk and low-cost as before.
- **Modular monolith over microservices for Phase 1**: unchanged rationale — appropriate for a
  single-/few-tenant pilot with no stated load target; module boundaries (now including the two
  new components) keep future decomposition possible.

## Cost & Complexity Notes

Phase 1 is now materially larger than its original "wrap the existing prototype in a compliant
shell" framing — it includes the atomic/lineage data model, the Module 3 assembly tooling, an
AI/Agent Orchestration Layer, and a graph-based Workflow & Revision Engine. The cost driver that
was always unavoidable (the Audit Trail & E-Signature Service's compliance rigor) is joined by a
second one: making every science-module computation step traceable to a model/agent version and
tool-call log, and making the CQA→CPP→Control Strategy chain revisable rather than linear. Both
are consequences of Gokyo's own confirmed decisions, not scope invented here. What still keeps
Phase 1 from being a full ground-up build: identity is still bought (external IdP), UI/reporting
patterns are still reused from SmartLab/Data Vest, the underlying science logic is still wrapped
rather than rewritten, LLM/MCP hosting is single-provider/owner-side only, and the fuller AI/ML
credibility depth, client-side hosting, and all external system integrations remain deferred.
