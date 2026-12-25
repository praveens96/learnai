# Course Progress Log

Record design decisions, study sessions, experiment outcomes and assessment evidence here.

## 2026-12-25 — Course baseline

- Established a 30-week, 10-module AI Architect roadmap.
- Confirmed workload: 20 hours per week for Weeks 1–2, then 5–7 hours per week.
- Agreed to build the capstone from Day 1.
- Agreed that each resource must map to a learning objective and every coding assignment needs implementation instructions and validation.
- Module 1 is under review; learning execution has not started.


## 2026-12-25 — Module 1 learning documents committed

- Added concept-sequence.md with prerequisites, dependency order, weekly learning path and mastery checkpoints.
- Updated resources.md with source-checked resource types, concept mapping, lecture chapters where verified, limitations and verification status.
- Added implementation-guide.md with a Day 1 Knowledge Assistant vertical-slice specification and cell-by-cell plans for notebooks 01–14.
- Updated the Module 1 README to link the three learning documents.
- Code remains a specification; the notebooks have not yet been generated and executed as a complete module.
- Module 1 remains in review pending learner feedback.


## 2026-12-25 — Repository audit and Module 1 correction

- Inspected the recursive repository tree and module directories.
- Found six duplicate module README files under the accidental path course/modules/modules/ for Modules 05–10.
- Deleted the six misplaced duplicate files. Confirmed course/modules/modules/ no longer exists and exactly one module README remains for each module 01–10.
- Rewrote Module 1 implementation-guide.md because the first version used vague cell labels and contained ambiguous implementation choices.
- Fixed Notebook 06 to an exact 2→4→1 XOR MLP with tanh hidden activation, BCE-with-logits and explicit vectorised gradient equations.
- Fixed framework choices in Notebooks 11–12, added top-p to Notebook 13, made the bigram sample/split reproducible, and specified the shifted next-token target for Notebook 10.
- Updated Module 1 resources with published lecture chapter lists, more precise resource roles and the Tiny Shakespeare dataset source.
- Made the Notebook 01 assignment a pointer to the authoritative cell specification to avoid keeping two divergent versions.
- The corrected guide remains a draft. Only the XOR equations/configuration were sanity-checked in a separate NumPy run; the Jupyter notebooks have not yet been generated or run end-to-end.
