# APEX — Request

## Request

Produce a Vision & Scope document and a System Architecture Specification for the whole APEX product: the contact-lens fitting, visualization and ordering platform for Hecht Contactlinsen (internal code CU-0976, Jira project CAH).

_Wording prepared by Claude from the APEX context pack; the user chose "Whole APEX product" as the coverage on 2026-12-28._

## Supporting documents

Folder: `C:\Users\d.komashko\OneDrive - Intetics Inc\The APEX project\specs\context\` (snapshot 2026-11-30)

- `README.md` — source register and known gaps
- `project-overview.md` — product summary, scope, current state, contradictions, glossary
- `jira-index.md` — all CAH issues and business rules
- `confluence-digest.md` — per-page digest of the Confluence space
- `figma-designs.md` — Figma pages, sections and flows

Source precedence: Jira (CAH) is primary and overrides Confluence, specs and Figma where they disagree. Items marked `STALE?` or *(inferred)* in the pack are not confirmed facts. Never record credentials, logins, keys or tokens from any source.

## Q&A Transcript

**Q:** Jira project CAH holds the APEX desktop app and also a WebShop feedback epic (CAH-205). What should the two documents cover? → **A:** APEX and WebShop — both specified as products, including the CAH-205 backlog, with a two-application architecture.

**Q:** What state of the products should the documents describe? → **A:** As built + roadmap — Done items as requirements; all open items in a separate phased roadmap section.

**Q:** What should the System Architecture Specification do? → **A:** As-is plus changes — existing architecture, then the changes needed for open work (order path, updates, second measurement system).

**Q:** Which order hand-off should be the baseline? → **A:** Direct now, Look4 next — direct submission to the HECHT microservice is current; Look4 via WebShop is the planned cutover.

**Q:** How should licensing and permissions be treated? → **A:** Out of scope — one line noting that dormant logic exists.

**Q:** Are the Compare Screen and saved Drafts existing, required features? → **A:** Both planned — both appear only as future items.

**Q:** Which measurement systems are in current scope? → **A:** Oculus + Bon now — Pentacam is being added.

**Q:** How should non-functional targets be handled? → **A:** Qualitative only — record the constraints found in the sources and mark numeric targets as to be confirmed.

**Q:** What should the documents say about personal data? → **A:** Deletion required — a GDPR-style deletion requirement and data-handling rules are included.

**Q:** Which UI languages are required? → **A:** EN + DE now — IT, PL and ES are future.

**Q:** Review 1 — how does sending an order work today? → **A:** Place, then send — the order is stored unsent in the orders table and sent from there.

**Q:** Review 2 — which products must support personal-data deletion? → **A:** APEX only — drop the "Both" tag; WebShop deletion becomes an open point.

**Q:** Review 3 — keep WebShop cart, history, returns, care products and credit check as unconfirmed? → **A:** Keep as is — WebShop stays thin; discovery noted as needed.

**Q:** Review 4 — keep the proposed offline failure behaviour? → **A:** Remove it — offline behaviour stays "to be confirmed".

**Q:** Review 5 — keep the proposed update design (CAH-286)? → **A:** Keep as Proposed — to be checked against the existing update logic.

**Q:** Review 6 — where is the FLUO image made? → **A:** Inside APEX — rendered in the app; remove the remote FLUO service from both documents.

**Q:** Review 7 — keep CAH-96 (roles and permissions) under roadmap "Undecided ideas"? → **A:** Move it — mention CAH-96 only in the out-of-scope line about licensing and permissions.
