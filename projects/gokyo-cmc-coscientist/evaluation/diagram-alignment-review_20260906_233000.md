# Diagram Alignment Review — "Gokyo CMC BioMolecule App" (founder/Gokyo-supplied diagram)

**Mode:** ad hoc cross-check (replicating `system-architect` MODE: ADHOC / `reasoning-evaluator`
traceability logic) against the finalized `ready_for_dev_docs/vision-and-scope.md` and
`architecture-specification.md` for Phase 1 (GxP Foundation), plus the full Phase 2/3 roadmap
from the source consolidated report.

**New input:** a diagram titled "Gokyo CMC BioMolecule App", supplied by the user after
finalization, not previously part of `00-request.md`. It appears to be Gokyo's own full-feature
functional/domain architecture — consistent with the discovery call's decision #6 ("design for
the full feature list from day one"), not scoped to Phase 1 specifically.

## What the diagram adds that was not in the source report

The diagram is more detailed than the consolidated report on the **science/domain layer**
(Bio Molecule properties, Target Product Profile, CQA/risk assessment broken out by mechanism —
glycosylation, aggregation/HMW species, charge variants —, Vector & Cell Line Design, Upstream/
Downstream Process Design, Control Strategy per ICH Q11, Scale-Up Analysis, Release Control), and
introduces **one architectural concept absent from the report and from both finalized documents:
MCP (Model Context Protocol) as the core computation substrate**, not just an optional NL query
add-on. Four "MCP Layer" boxes sit directly in the critical path of CQA defining, control-method
selection, CPP defining, and risk defining, and a "GenAI Layer for Strategy and Report Generation"
sits directly in the critical path of Control Strategy and report output. Each has an annotation —
"MCP host & server (client or owner side)" / "LLM hosting server (client or owner side)" —
indicating the LLM/MCP hosting can live on the *client's* infrastructure, not only Gokyo's.

## Alignment Assessment

| Diagram element | Status vs. finalized documents | Notes |
|---|---|---|
| IAM Module | **Aligned** | Matches Identity & Tenant Gateway / FR-1. Diagram doesn't show tenant isolation explicitly — expected, since this is a functional diagram, not the deployment view where that lives. |
| General Dashboard / Project Dashboard | **Aligned, richer** | Matches Reporting & Dashboard Engine / FR-11; diagram adds detail (bookmarks, review status, readiness scores, logs) not previously specified — worth folding back in as a rework, not a conflict. |
| Vector/Cell Line Design, Upstream/Downstream Process Design, Bio Molecule, TPP, Control Strategy (ICH Q11), Scale-Up, Release Control | **Aligned** | These are the "existing science modules" our documents deliberately carry forward unchanged (FR-10) — this diagram is consistent detail on what those modules actually contain. |
| Validation Reporting Module (audits, App Validation) | **Partially aligned — thinner than our spec** | Merges audit trail + validation evidence + external/internal audit into one box. It does **not** visibly distinguish the specific Part 11 controls our Audit Trail & E-Signature Service names explicitly: hash-bound signatures, append-only/new-version-on-change, unique non-shareable per-user signatures, individually attributable multi-reviewer signatures (FR-2–FR-5). **Gap: the diagram doesn't demonstrate these controls are understood as distinct engineering requirements, not one "reporting" box.** |
| Instant Import Module (Hub: Benchling, LabArchives, Softmax, etc.) | **Scope mismatch** | Our documents place Benchling/ELN integration in **Phase 2 (deferred)**. This diagram places it as a "basic module" (marked with `*`, per the diagram's own legend) directly wired into the top-level app — i.e. Gokyo may consider it foundational, not deferred. **Needs explicit reconciliation: is this a day-one build, or "designed for, enabled later" per the modular-licensing model?** |
| Document & Data Import (Public API) | **New / underspecified** | Shown as separate from the Instant Import Hub. Unclear whether this is public reference-database import (UniProt/PDB-style, feeding Bio Molecule) or another client-integration path. **Gap: not distinguished anywhere in our documents; needs a clarifying question to Gokyo.** |
| User Lab Profile (equipment) | **Missing from our documents** | No equivalent module in the finalized Vision & Scope. This is also the one place with a strong, currently-undocumented reuse opportunity: SmartLab/Data Vest's Equipment Dashboard and CPP-timeline modules are functionally adjacent to this concept and were never mapped against it in the source report's capability mapping (Section 7.3) — worth adding as a **positive gap** (an opportunity, not just a missing requirement) in a future rework. |
| MCP Layers (CQA, control-method selection, CPP, risk) + GenAI Layer (strategy/report generation) | **Major architectural gap** | Nothing in `architecture-specification.md` treats MCP/agentic-AI as the computation substrate for the science modules — it only defers "AI/ML credibility and MLOps" and "NL/agentic query layer" to Phase 2/3 as bolt-on capabilities. This diagram implies nearly every scientific output (CQA list, control method choice, CPP list, risk score, control strategy text, report narrative) is AI/LLM-derived, which changes the risk profile materially: **the FDA AI-credibility framework and human-in-the-loop enforcement (our FR-7) stop being a Phase 2 concern and become foundational to almost the entire product**, not just to the ~25-point predictive models called out in the source report. This is consistent with the report's own Decision Trigger #3 ("if FDA finalizes stricter AI guidance, gap #7 moves P1→P0") but is now also an *architectural* trigger, independent of regulatory timing. |
| Client-/owner-side LLM & MCP hosting annotation | **New — resolves an open item positively** | This is a plausible answer to our own "BR-4 (per-tenant AI fine-tuning) — not satisfied in Phase 1" and to multi-tenant data-segregation concerns: if each client can host their own LLM/MCP server, per-tenant model isolation and data segregation are solved architecturally rather than by building a shared MLOps platform. **Should be captured as a candidate Phase 1/Phase 2 architectural decision, not left implicit.** |
| Multi-tenant isolation, atomic/lineage CMC data model (gap #3, #8) | **Not shown — likely a diagram-layer omission, not a real gap** | This diagram is a functional/domain decomposition, not a deployment or data-model view; our `architecture-specification.md`'s Deployment View and NFR-3 mapping already cover tenant isolation at the layer this diagram doesn't address. Flagged for completeness, not treated as a genuine conflict. |
| Veeva/QMS outbound push (gap #6) | **Absent from diagram** | Only inbound import paths are shown (Instant Import Hub, Document & Data Import). Consistent with our Phase 2 deferral, but confirm this isn't an intentional descoping of the outbound path entirely. |

## Net Conclusion

The diagram and the finalized documents describe **two different, complementary layers** of the
same system — the diagram is Gokyo's full-feature science/domain functional map, ours is the
Phase 1 GxP-compliance shell and phased roadmap — and where they overlap (identity, dashboards,
audit/validation, existing science modules) they are consistent. The one finding material enough
to warrant a rework, rather than just a note, is the **MCP/GenAI-as-core-substrate pattern**: it
suggests gap #7 (AI/ML credibility and MLOps) should be pulled into Phase 1 scope, or at minimum
that Phase 1's human-in-the-loop export gate (FR-7) needs to cover every MCP/GenAI-derived
section of a report, not only the predictive-modelling fields it was originally scoped around.

## Recommended Next Step

Treat this diagram as new discovered information (per the pipeline's rework mechanism) and run
one rework cycle:
- **For business-analyst:** add User Lab Profile and Document & Data Import as either in-scope
  Phase 1 modules or explicitly deferred items; reconsider whether gap #7 (AI/ML credibility)
  belongs in Phase 1 given how central MCP/GenAI appears to be to the product; add a clarifying
  question to Gokyo on the Instant Import Hub's phase and on client-/owner-side LLM hosting as a
  BR-4 resolution path.
- **For system-architect:** add an MCP/Agent Gateway component to the architecture (even if only
  as a Phase 1 seam with Phase 2 depth), and extend the human-in-the-loop export gate (FR-7) to
  cover all MCP/GenAI-derived report sections, not only predictive-model fields.

This has not been applied automatically — it is offered as the next pipeline step, pending
confirmation.
