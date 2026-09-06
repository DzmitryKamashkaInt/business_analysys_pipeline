# Standalone Gap Analysis — "Gokyo CMC BioMolecule App" Diagram

**Method:** this review evaluates the diagram on its own terms — against regulatory requirements
(21 CFR Part 11, GAMP 5, ALCOA+, ICH Q8–Q12/M4Q(R2), FDA/EMA AI guidance) and general
architectural soundness for a GxP-grade, multi-tenant, AI-driven SaaS platform — not against any
previously produced project document. Findings are argued from first principles; the four
genuinely open questions are listed at the end for a decision, each with options.

---

## 1. GxP Compliance Engineering (Audit Trail & Electronic Signature)

**What's missing:** "Validation Reporting Module" is drawn as a single box covering "External and
Internal Audits" and "App Validation." Nothing in the diagram distinguishes the specific,
individually mandatory controls 21 CFR Part 11 requires:
- An electronic signature cryptographically/logically bound to the **hash of the exact data
  version** signed (§11.70) — not to "the report" as a loose, mutable concept.
- A **unique, non-shareable signature per user**, issued only after documented identity
  verification (§11.100).
- **Append-only / new-version-on-change** storage once a record is signed — no in-place edits to
  signed data.
- **Multi-reviewer approval as separate, individually attributable signatures**, not one shared
  "approved" flag.
- Mandatory audit-trail fields: who, what, when (server-side timestamp), old→new value —
  recorded for every create/modify/delete action, not just for final sign-off.

**Why it matters:** these are not stylistic details — each is independently auditable by an FDA
inspector or a client's QA function, and a system that satisfies "we log actions and validate the
app" in general terms but can't demonstrate hash-binding, append-only enforcement, or per-reviewer
signature distinctness will fail a Part 11 gap assessment even if it "has an audit trail."

**What to add:** decompose "Validation Reporting Module" into at least two explicit, separately
testable capabilities — an **Audit Trail service** (immutable event log) and an **E-Signature
service** (identity-bound, hash-bound signing, multi-reviewer support) — plus a **Traceability
Matrix** artifact (requirement → test case → result) and a stated **data retention policy**
(e.g., years retained for GMP records), none of which are visible today.

---

## 2. Identity, Access & Multi-Tenancy

**What's missing:** "IAM Module" is one box with no visible role model (Scientist / Reviewer / QA
/ Admin), no SSO/SAML federation detail, and — more importantly — **no tenant-isolation boundary
anywhere in the diagram**. For a white-label, multi-tenant SaaS product, "which tenant does this
data belong to" has to be a structural property enforced at the data-access layer, not an
assumption. Nor is there a visible mechanism for **per-tenant module activation** (which modules
a given client's contract has licensed).

**Why it matters:** without an explicit isolation boundary, there is no way to *prove* — to a
pharma client's own QA function or auditor — that tenant A's data cannot leak into tenant B's
view. "We use one shared database" is exactly the kind of assertion the industry's own SaaS
validation guidance says must be demonstrated, not just claimed.

**What to add:** an explicit tenant-boundary component (whether schema-per-tenant, database-per-
tenant, or fully separate deployment per tenant) drawn as a first-class part of the architecture,
plus a licensing/module-activation record tied to IAM so a tenant only ever sees contracted
modules.

---

## 3. AI/MCP/GenAI Governance — the largest gap

The diagram puts four "MCP Layer" boxes and one "GenAI Layer" directly in the critical path of
nearly every scientific output: CQA list, control-method selection, CPP list and its
interrelation with CQA, risk score, control strategy text, and report narrative. This is an
architecturally ambitious, agent-first design (comparable to what a competitor already ships via
a GxP-grade MCP server) — but the diagram shows none of the governance machinery that pattern
requires once regulated content depends on it:

- **No model/agent registry or versioning.** There is no visible record of *which* model/agent
  version produced a given CQA list, CPP set, or report paragraph. Without this, a report
  generated today cannot be traced back to a reproducible computational state if the underlying
  model is later updated or retrained — a direct requirement from the FDA's AI-credibility
  framework and a named checklist item in the regulatory source material (model version as
  report metadata).
- **No context-of-use / credibility documentation per MCP layer.** Each MCP layer performs a
  different kind of judgment (attribute criticality vs. control-method selection vs. process-
  parameter interrelation vs. risk scoring) — each needs its own stated purpose (advisory vs.
  decision-making), training/validation basis, and known limitations, not one blanket assumption
  that "the AI layer is trustworthy."
- **No prompt/tool-call audit log.** For an MCP-based agent, the actual audit-relevant unit of
  work is not just "final output" but *which tools were invoked, with what inputs, and what the
  agent did with the results.* Without logging this, a reviewer signing off on an AI-assisted
  output cannot reconstruct how it was reached, which undermines both ALCOA+ ("original,"
  "complete") and basic debuggability.
- **No drift/performance monitoring.** Nothing tracks whether an MCP layer's output quality is
  degrading over time (e.g., as underlying reference databases change) — needed for GAMP 5's
  ongoing-validated-state expectation in a continuously deployed system.
- **No confidence/fallback path.** If an MCP layer produces a low-confidence or out-of-range
  result (e.g., a CPP interrelation that contradicts established science), there's no visible
  mechanism to flag it for mandatory human escalation rather than silently passing it downstream
  to the next MCP layer in the chain.
- **No model-abstraction layer despite dual hosting modes.** The "client or owner side" hosting
  annotation on both MCP and LLM boxes implies the underlying model/provider can differ per
  tenant. Without a governance/abstraction layer enforcing a consistent input/output contract and
  consistent credibility documentation regardless of which LLM a given client's MCP server
  actually calls, quality and compliance posture could vary silently between tenants.

**Why it matters most:** because MCP/GenAI sits in the critical path of *almost every* scientific
conclusion in this design (not just the predictive models), any AI-credibility gap here is not a
contained risk to one feature — it's systemic to the whole product's regulatory defensibility.

**What to add:** a governance layer wrapping every MCP/GenAI box: model/agent version registry,
per-layer context-of-use and credibility record, a persisted prompt/tool-call log, confidence
thresholds with mandatory escalation, and a model-abstraction contract that holds regardless of
hosting location.

---

## 4. Data Architecture & Lineage

**What's missing:** the diagram shows only four coarse data stores (Users DB, Projects DB,
Incoming Data, Obtained Data). There is no visible distinction between **raw/original data**
(what came in from an import or manual entry) and **derived/computed data** (what an MCP layer or
predictive model produced from it), no **lineage** connecting a report's conclusion back through
every MCP layer and input record that contributed to it, and no versioning strategy for
**external reference data** (e.g., a public sequence database used in a Bio Molecule calculation
today may be revised tomorrow — is last year's calculation still reproducible against the version
of the database it actually used?).

**Why it matters:** ALCOA+ requires records to be attributable and original; a data model that
can't distinguish "this number was typed in by a scientist" from "this number was computed by an
LLM from three other numbers three months ago, using a reference database that has since changed"
cannot support a credible audit. This is also the specific technical debt ICH M4Q(R2) is pushing
the industry away from — reusable, modular, atomic content beats a document-first, "who knows how
we got this number" data model.

**What to add:** an explicit raw-vs-derived data distinction, a lineage graph (or at minimum a
lineage field set) tying every derived value to its inputs and to the MCP/model version that
produced it, and versioned snapshots of any external reference data consumed by a calculation.

---

## 5. Integration Layer (Inbound & Outbound)

**What's missing:** "Instant Import Module (Hub)" bundles Benchling, LabArchives, and Softmax
into one box with no visible schema-mapping/validation layer per source system (each ELN has its
own data shape), and no error-handling/reconciliation path for partial or failed imports.
"Document & Data Import (Public API)" is a second, separate import path with no visible
authentication/rate-limiting/versioning strategy of its own. And — most notably — **there is no
outbound integration at all**: nothing pushes a signed report or document to Veeva Vault or an
equivalent QMS, even though interoperating with (not replacing) exactly those systems is a stated
product goal.

**Why it matters:** without a mapping/validation layer, every new ELN integration becomes a
one-off, tightly coupled build against that vendor's current API shape, with import failures that
are invisible until someone notices missing data downstream. Without an outbound path, "we
integrate with Veeva" remains a slide, not a capability.

**What to add:** a shared integration-gateway pattern (schema mapping + validation + retry/
reconciliation, common to all inbound sources) sitting between external systems and the internal
data model, and — even if built later — an explicit outbound integration component so it's
designed for now rather than retrofitted.

---

## 6. Workflow Orchestration & Feedback Loops

**What's missing:** the diagram's arrows describe a strictly top-down, linear flow — Bio Molecule
→ TPP → CQA/Risk → CPP → Process Design → Control Strategy → Scale-Up → Release Control — with no
feedback arrows back up the chain. Yet CMC development is not linear in practice: DoE results
should be able to trigger a revision of the control strategy; new experimental data should be able
to trigger re-assessment of a CQA; scale-up findings should be able to feed back into process
design. This is also explicitly part of the product's own stated ambition ("next-experiment
recommendations, a feedback loop").

**Why it matters:** a linear diagram risks becoming a linear implementation — one where revising
an earlier decision after later stages have already produced signed output requires an undefined,
ad hoc process rather than a designed one. ICH Q12's lifecycle-management philosophy expects
exactly this kind of iterative change to be a normal, controlled event, not an exception.

**What to add:** either explicit feedback arrows with a defined "revision triggers re-entry at
stage X, prior signed outputs remain immutable, a new version is created" rule (consistent with
append-only signing from Section 1), or an explicit statement that revisions are handled only
through a separate formal change-control process outside this diagram — either is workable, but
one needs to be chosen and shown.

---

## 7. Reporting Scope — Internal Governance vs. Regulatory Submission

**What's missing:** it's not clear whether "Validation Reporting Module" and "GenAI Layer for
Strategy and Report Generation" together are meant to produce only internal governance artifacts
(signed risk assessments, justification-of-specifications reports) or whether they are also meant
to produce the actual regulatory-submission content — a CTD Module 3-ready, eCTD v4.0-compatible
document, per the product's own stated "one-click assembly" end goal.

**Why it matters:** these are very different maturity bars. An internal report needs to be
accurate and signed; a regulatory submission needs to additionally satisfy ICH M4Q(R2)'s modular,
reusable content structure, and its correctness is a regulatory-writing discipline distinct from
software engineering. Conflating the two in one box risks either under-building the internal
reporting capability (over-engineering it for submission-grade rigor too early) or over-promising
submission-readiness the module was never designed to deliver.

**What to add:** an explicit statement of which of the two this module targets now, and — if both
— a visible separation between the internal-report path and the submission-content-assembly path,
since they have different consumers, different rigor requirements, and (per the source material)
likely different owners (engineering vs. a regulatory-writing partner).

---

## 8. Operational & Security Foundations

**What's missing, briefly** (lower material impact than 1–7, but worth naming): no visible
encryption-at-rest/in-transit component; no key/secrets management for whatever performs the
signature hash-binding in Section 1; no environment separation (dev/test/staging/production) —
needed to run IQ/OQ/PQ validation activities without touching production data; no backup/
disaster-recovery component; no operational monitoring/alerting distinct from the GxP audit
trail (system health vs. compliance logging are different concerns and are often confused).

**What to add:** these don't need their own diagram necessarily, but should be explicitly
confirmed as covered somewhere (infrastructure runbook, deployment view, etc.) rather than left
implicit.

---

## Genuinely Open Questions

The items below cannot be resolved by architectural reasoning alone — they depend on decisions
only Gokyo (or you, on Gokyo's behalf) can make. Answers below will directly shape which of the
gaps above get closed first and how.

## Resolutions (2026-09-06)

| Question | Answer | Implication |
|---|---|---|
| Report scope (Section 7) | **Already includes Module 3** — the reporting module targets submission-grade, eCTD v4.0-compatible CTD Module 3 content from the outset, not only internal governance reports. | This **raises**, not lowers, the bar closed by Section 1 (audit/e-signature) and Section 4 (data lineage): submission-grade content needs the atomic/reusable-block data model and full traceability *now*, not deferred. It also means a regulatory-writing subject-matter-expert partnership is needed from the outset — the report-generation path cannot be engineering-only. Recommend treating "internal report" and "Module 3 assembly" as two capabilities sharing the same signed, versioned data (Section 1/4), rather than two unrelated efforts, since both now exist in the same critical path. |
| LLM/MCP hosting (Section 3) | **Owner-side by default**; client-side hosting deferred as a future/premium option. | Simplifies the immediate governance surface: one model-abstraction contract to maintain (Section 3's "model-abstraction layer" item), not N per-tenant variants, for the first iteration. The abstraction layer is still worth designing for from the start (so client-side hosting can be added later without rework), but does not need to be *built* now. |
| Control-strategy feedback loop (Section 6) | **Built-in feedback loop required** — downstream data (DoE, scale-up, new experimental results) must be able to revise upstream decisions (CQA, control strategy) as a designed capability. | This is the single change with the widest blast radius: it means the linear top-down flow in the diagram must become a **graph with defined re-entry points**, each governed by the same append-only/new-version-on-change rule from Section 1 (a revision creates a new signed version; the prior signed version stays immutable). It also means the MCP/GenAI layers in Section 3 need to support being *re-invoked* on a subset of prior decisions, with the prompt/tool-call log distinguishing an original run from a triggered re-assessment. This should be treated as a first-class workflow-engine concern, not an incidental one. |
| AI/MCP governance depth (Section 3) | **Not yet decided by Gokyo** — remains open. | Because this is unresolved while the report-scope answer above just *raised* the stakes of getting AI-credibility governance right (Module 3-bound AI content faces more regulatory scrutiny than an internal report), this is now the single highest-priority open question to take back to Gokyo. Recommend proposing a minimum viable default (model/agent version registry + prompt/tool-call log, at minimum, since both are cheap relative to the audit risk of having neither) rather than leaving the whole governance layer unbuilt while awaiting Gokyo's answer. |
