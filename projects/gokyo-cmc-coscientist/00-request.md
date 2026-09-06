# Original Request

> С помощью business analysis pipeline проанализируй прикрепленные файлы, определив, границы и
> архитектуру возможного решения.
>
> (Using the business analysis pipeline, analyze the attached files, defining the boundaries and
> architecture of the possible solution.)

## Supporting Documents (content read and inlined into the pipeline agents' input)

1. **Gokyo_Intetics_Consolidated_Report_EN.pdf** — "Gokyo CMC Co-Scientist Platform — Presale
   Analysis, Regulatory Requirements & Intetics Delivery Roadmap" (Intetics Presale & Solution
   Architecture, September 2026). Covers: discovery-call findings, market/competitive landscape
   (Genedata Vico, QbDVision), a prioritized 12-item capability/gap roadmap, regulatory/compliance
   requirements (21 CFR Part 11, EU GMP Annex 11/22, GAMP 5, ICH M4Q(R2), FDA/EMA AI guidance),
   the Gokyo/Intetics/pharma-end-client responsibility split, a capability mapping of Intetics'
   existing SmartLab/Data Vest prototype onto the 12 gaps, a phased delivery plan, risk register,
   and open questions for Gokyo.
2. **DataVest_UX_Implementation_Summary__1_.pdf** — consolidated UX/flow review of the Data Vest /
   SmartLab prototype: product guardrails, accepted page-by-page implementation changes
   (Equipment Dashboard, Equipment Drawer, Active Monitoring, Metadata Constructor, CHO Production
   Line/Material Balance), and design discipline (state-aware components, alert/chart-narrative
   consistency, non-actuation boundary, contextual AI bridge pattern).
3. **Smartlab_Prototype_overview.pdf** — functional overview of the SmartLab prototype: personas
   (Head of Manufacturing, R&D Scientist), global filter inputs/outputs, and page-level input/output
   contracts for Plant Overview Dashboard, Batch Detail View, Analytics & Variability Dashboard,
   Experiments/DoE Dashboard, and Admin/Audit & GxP Readiness.

## How this run was executed

This project was analyzed by manually replicating the `/ba-analyze` pipeline
(`business-analyst` → `system-architect` → `reasoning-evaluator` roles, as defined in
`~/CLAUDE/.claude/agents/business-analysis-pipeline/`), because those custom subagents are
registered in a different Claude Code project (`~/CLAUDE`) and were not loadable as invocable
subagent types in this session (running from the `business-analysis-pipeline` storage repo
itself). The same document templates, mode semantics, and traceability rules defined by those
agents were followed directly.

**Discovery:** No `AskUserQuestion` round was run. The source material is not a blank request —
it is Intetics' own finished presale/delivery-roadmap analysis, which already resolves scope,
priority, phasing, and architecture direction in detail (Sections 4 and 8 of the consolidated
report). The handful of items the report itself leaves open for Gokyo (Section 10) are carried
into the Vision & Scope document as explicit open items/assumptions rather than as blocking
questions, consistent with the report's own recommendation to lock Phase 1 (GxP Foundation) now
and revisit the rest as those answers arrive.

## Q&A Transcript

None from the initial run — see "How this run was executed" above.

**Round 2 — standalone gap analysis of the "Gokyo CMC BioMolecule App" diagram**
(`evaluation/diagram-standalone-gap-analysis_20260906_234500.md`):

- **Q: Report scope** — Is "Validation Reporting Module" + "GenAI Layer for Strategy and Report
  Generation" meant to produce only internal governance reports, or already submission-grade
  CTD Module 3 (eCTD-compatible) content?
  → **A: Already includes Module 3.** The module must be designed for submission-grade,
  eCTD v4.0-compatible structure from the outset — a materially higher rigor bar than an internal
  report, and per the source report's own framing, this requires a regulatory-writing
  subject-matter-expert partnership from the outset, not deferred to a later phase.

- **Q: LLM/MCP hosting model** — Is "client or owner side" hosting a deliberate per-tenant option
  from day one, or a future/premium variant?
  → **A: Owner-side by default.** Client-side hosting is not required in the first iteration;
  it remains a future/premium option, not an immediate architectural obligation.

- **Q: Control-strategy workflow** — Does the CQA → CPP → Control Strategy → Scale-Up chain need
  built-in feedback loops (downstream data revising upstream decisions), or only formal
  change-control revisions outside the chain?
  → **A: Built-in feedback loop is required.** Downstream data (DoE, scale-up, new experimental
  results) must be able to trigger revision of upstream decisions (CQA, control strategy) as a
  designed capability, consistent with Gokyo's own "next-experiment recommendations" feedback-loop
  vision — not left to an undefined, ad hoc process.

- **Q: AI/MCP governance depth** — How much AI-credibility governance (model/agent version
  registry, per-layer context-of-use documentation, prompt/tool-call log, confidence thresholds
  with escalation) should be built now, given MCP/GenAI is the computational core of nearly every
  module?
  → **A: Not yet decided by Gokyo.** Remains an open, unresolved question — flagged as a risk
  requiring direct confirmation from Gokyo before the AI-governance scope/timeline can be locked.
