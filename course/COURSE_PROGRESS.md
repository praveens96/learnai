# Course Design and Publishing Tracker — Maintainers

Internal course-maintainer tracker for curriculum design, resource verification and publishing. It is not an individual learner progress tracker.

| Module | Design review | Resource verification | Implementation specs | Learning | Assessment |
|---|---|---|---|---|---|
| 1. Foundations | In review — learner-first pilot plus XOR/hidden-layer companion | Resources mapped; primary activation, linear-limit and backprop resources linked | 14 planned; 2 runnable notebooks clean-kernel executed; Lesson 02 companion deep dive added; 12 notebook specifications only | Learner review in progress | Not attempted |
| 2. Model engineering | Planned | Not started | Module overview only | Not started | Not attempted |
| 3. Data, knowledge, graphs and context | Planned | Not started | Module overview only | Not started | Not attempted |
| 4. Inference | Planned | Not started | Module overview only | Not started | Not attempted |
| 5. Evaluation | Planned | Not started | Module overview only | Not started | Not attempted |
| 6. Agent engineering | Planned | Not started | Module overview only | Not started | Not attempted |
| 7. Spec-driven development, harness and SDLC | Planned | Not started | Module overview only | Not started | Not attempted |
| 8. Multi-agent, interoperability and RL | Planned | Not started | Module overview only | Not started | Not attempted |
| 9. Infrastructure, agent security and governance | Planned | Not started | Module overview only | Not started | Not attempted |
| 10. Capstone | Planned | Not started | Module overview only | Not started | Not attempted |

## Post-core specialization tracker

| Track | Design | Resource verification | Implementation | Validation |
|---|---|---|---|---|
| Advanced AI Infrastructure Engineering (12 stages) | Curriculum blueprint created | Official documentation candidates linked; version/compatibility verification pending at lesson authoring | Stage labs and final platform project not yet authored | Not started |

## Status definitions

- Planned: included in course architecture; detailed design not approved.
- In review: draft is being checked.
- Approved: meets the learning standard and learner has accepted it.
- In progress: learning or implementation has started.
- Complete: exit assessment passed and evidence recorded.
- Needs revision: assessment or implementation requires further work.

## Evidence log

| Date | Module/assignment | Evidence | Result | Next action |
|---|---|---|---|---|
| 2026-12-25 | Course baseline | 10-module roadmap established | Course design review | Review module guides |
| 2026-12-25 | Module 1 first draft | Concept sequence, resource map and notebook outlines committed | Not accepted; cell specifications were too vague/ambiguous | Correct guide and review |
| 2026-12-25 | Repository audit | Recursive tree and module directories inspected | Six duplicate nested README files removed; duplicate directory gone | Continue Module 1 review |
| 2026-12-25 | Module 1 corrected draft | Fixed data, shapes, formulas, architecture choices, specific gradient check, tokenizer limitations, reusable Transformer source, EOS handling, resource chapters and time budget | Awaiting learner review; notebooks not generated or executed | Review corrected documents |
| 2026-12-27 | Module 1 learner-experience pilot | Added learner-first Lessons 01–02, runnable notebooks 01–02, course-level implementation index, direct roadmap module links and fork-and-learn instructions | Pilot notebooks executed from clean kernels; navigation links checked | Obtain learner and external reviewer feedback before scaling the lesson template |
| 2026-12-27 | Module 1 learner/maintainer separation | Revised module README, notebook inventory, linked two-week study plan, optional reference links, concise pilot specifications, and maintainer-only review records | Fourteen planned notebooks now distinguished from two runnable pilot files; workload and verification records separated from learner pages | Review updated module landing page and optional references |
| 2026-12-29 | Advanced AI Infrastructure Engineering | Added a separate post-core 12-stage specialization covering the complete AI infrastructure engineering path | Core 30-week plan unchanged; high-cost/hardware-specific labs are progressive and may be marked hardware-dependent | Author detailed stage lessons and lab specifications after core curriculum sequence |
| 2027-01-02 | Module 1 — non-linearity, hidden layers and XOR | Added a companion deep dive after Lesson 02; linked it from the module landing page, Lesson 02, concept sequence and resource map | Explains linear-model limitations, quadratic interaction features, a hand-designed two-neuron XOR construction, sigmoid activations, the learned two-neuron example, BCE gradients, chain rule and gradient descent | Learner-facing conceptual note added; no third notebook was created and no new code execution validation is claimed |
| 2026-12-27 | Curriculum scope refresh | Updated roadmap and module overviews 02–10 with task-aware model routing, Context Engineering/ContextOps, agent inference workloads, eval-driven development, proactive/event-driven agents, SDD, harness engineering, AI Software Factory, MCP/A2A interoperability, secure agent runtimes and the integrated capstone | Curriculum scope refreshed without changing the 30-week schedule or Module 1 pilot; implementation guides, lessons, and resources for later modules remain planned and unverified | Preserve Module 1 external review; author detailed later-module material in sequence |

## Notebook completion rule

A notebook is complete only when it runs top-to-bottom, expected outputs and assertions pass, experiments are recorded, and the learner can explain the implementation without merely copying it.
