# Course Development Log — Maintainers

Internal course-maintainer log for design decisions, publishing changes, validation evidence and curriculum reviews. Learners do not need to edit this file.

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


## 2026-12-25 — Final Module 1 cell-spec refinement

- Pinned the exact toy corpus for the bigram notebook and clarified train/validation pair construction.
- Specified the exact W2[0,0] finite-difference check for the XOR MLP. A separate NumPy sanity check produced matching analytical and numerical gradients within the prescribed tolerance.
- Clarified stable sigmoid implementation for the XOR exercise.
- Made EOS handling optional for character-level generation; max_new_tokens is always available as the stopping condition.
- Defined one canonical reusable Transformer source module under experiments/03-transformers/ and made Notebook 14 import it rather than relying on hidden notebook execution state.
- Clarified the TinyGPT model composition, batch sampling and optimizer training loop.
- Re-checked the recursive Git tree: no nested course/modules/modules path remains and one README exists for each module 01–10.
- Module 1 remains a draft; notebook files still need to be generated and run from clean kernels.


## 2026-12-27 — Learner-first publishing and repository onboarding

- Added direct links from the roadmap's module table and module detail headings to the corresponding module README pages.
- Rewrote the public Start Here page as a learner guide: course flow, recommended fork-and-clone workflow, first-notebook setup, study loop and optional personal progress notes.
- Removed maintainer resume/status files from the learner's required path and labelled them as internal course-maintainer records.
- Updated the repository front page so new learners are directed to the learner guide rather than the maintainer's current development status.
- Module 1 remains in review; only the first two lessons and notebooks are the current learner-facing pilot.


## 2026-12-27 — Module 1 learner and maintainer material separated

- Clarified that Module 1 contains 14 planned notebooks but only notebooks 01 and 02 are published as runnable files.
- Replaced the unlinked notebook inventory with a status-aware map: runnable links for 01–02 and specification links for 03–14.
- Rewrote the Module 1 two-week schedule so each day points to the actual lesson, runnable notebook or planned specification.
- Replaced the duplicated cell tables for notebooks 01–02 in the implementation guide with short technical summaries; learner explanations remain beside the code cells in each notebook.
- Retained cell-level specifications for notebooks 03–14 as temporary authoring documents until runnable notebooks are published.
- Moved workload arithmetic, course-design approval checks, execution evidence and resource provenance into the maintainer design-review record.
- Reframed concept-sequence completion guidance as learner outcomes rather than module-design approval.
- Marked concept sequence, resource catalogue and implementation specifications as optional references rather than required learner reading.


## 2026-12-27 — Curriculum scope refresh and Jupyter onboarding

- Refreshed the 30-week roadmap and module overviews 02–10 without changing the ten-module structure or the overall schedule.
- Added task-aware model selection/routing and local-versus-hosted model trade-offs to Module 2.
- Expanded Module 3 into Data, Knowledge and Context Architecture, including runtime context assembly, provenance, freshness, permissions, memory and ContextOps.
- Added agent-workload economics and task-aware routing to Module 4.
- Expanded Module 5 around eval-driven development, CI quality gates and continuous evaluation/assurance.
- Added event-driven, proactive agent workflows to Module 6. “Zero-prompt” is documented as a working label for proactive interaction, not a claim that the system has no instructions or policies; no-op is a valid decision.
- Reframed Module 7 around the full SDD lifecycle, harness engineering and an AI Software Factory, including brownfield and greenfield workflows.
- Added MCP/A2A interoperability concepts to Module 8 and secure agent sandboxes, policy gateways and durable execution to Module 9.
- Expanded the capstone to one shared platform with the Enterprise Knowledge Assistant and Agentic SDLC applications, including a review-gated proactive workflow.
- Updated the public learner guide with a macOS uv/JupyterLab setup that separates the JupyterLab tool environment from the project notebook kernel. Added root ignore entries for local virtual environments and notebook caches.
- Checked internal relative links in the updated roadmap, implementation index and module overviews; no broken relative links were found.
- This was a curriculum-scope update only. It does not mean later-module resources have been verified or that their detailed implementation guides, lessons, notebooks or projects are complete.


## 2026-12-27 — Knowledge graphs and GraphRAG added to Module 3

- Made graph-based knowledge representation explicit in the core curriculum rather than leaving it as a passing mention.
- Added graph fundamentals, schemas/ontologies, entity and relationship extraction, entity resolution, provenance and graph database trade-offs to Module 3.
- Added GraphRAG patterns: vector/lexical entry-point retrieval plus graph traversal, multi-hop and community/global retrieval, and safe structured graph queries.
- Added a comparison against vector/hybrid RAG so graph complexity is justified by evaluated task needs, not adopted by default.
- Added Microsoft GraphRAG, Neo4j GraphRAG and Neo4j GraphAcademy as resource candidates; they are not yet a verified/approved reading list.
- Distinguished Knowledge Graphs/GraphRAG from Graph Neural Networks. GNNs remain an optional advanced topic because they address graph-structured prediction/representation rather than graph-based retrieval.
- Updated the roadmap, master implementation index and capstone scope to carry graph knowledge into the Enterprise Knowledge Assistant.


## 2026-12-29 — Advanced AI Infrastructure Engineering post-core track

- Added a separate 12-stage post-core specialization so the AI Architect core remains focused and the overall 30-week schedule is not stretched or overloaded.
- Preserved all twelve requested domains: GPU cluster orchestration/provisioning; distributed training; high-performance networking; vector database scaling/sharding; model registry/artifact caching; LLMOps/serving platforms; data pipelines/feature stores; AI FinOps/GPU multiplexing; observability/silicon tracing; CI/CD and continuous training; multi-tenancy/security isolation; and internal developer platforms.
- Added stage goals, concepts, progressive labs and evidence/exit criteria, plus an integrated self-service AI Platform final project.
- Set the Mac as the development/control-plane environment and temporary AWS GPU/EKS environments for CUDA, MIG, NCCL and multi-node labs.
- Reframed hyperscale examples as scale illustrations rather than mandatory first-pass lab sizes; require measurements and progressive scale-up instead.
- Linked official documentation candidates for NVIDIA, Kubernetes, Ray, PyTorch, Slurm, Milvus, MLflow, KServe, Karpenter, KEDA, Spark, Feast, DVC, DCGM, OpenTelemetry and Backstage. These candidates still require compatibility/version checks when each stage is authored.
- Added the track to the roadmap, course README, repository home page and master implementation index.
- The new track is a curriculum blueprint only: detailed lessons and hands-on labs have not yet been authored or validated.


## 2027-01-02 — Module 1 non-linearity, hidden layers and XOR companion

- Added `lessons/02-forward-propagation/hidden-layers-and-xor.md` as a learner-facing deep dive following Lesson 02.
- Captured the distinction between a layer and its neurons; why stacked affine transformations remain affine; and why XOR cannot be separated by one linear decision boundary.
- Included the quadratic XOR interaction term to connect non-linearity with explicit feature engineering.
- Included a hand-designed two-hidden-neuron threshold construction, clearly labelled as an illustration rather than a learned solution.
- Explained why the trainable example uses smooth sigmoid activations, why the output sigmoid suits binary classification, and why hidden units in the trained network need not correspond to the hand-designed conditions.
- Derived the simplified training example's gradients from binary cross-entropy plus sigmoid and the chain rule, then connected gradient descent to Transformer/LLM training at a high level.
- Linked the companion from the Module 1 landing page, Lesson 02, concept sequence and resource catalogue; added the University of Toronto reading and Michael Nielsen's backpropagation chapter.
- Checked all relative Markdown links in the five changed Module 1 learner documents against the recursive repository tree; no broken relative links were found.
- This adds explanatory reading material only. The runnable notebook count remains two; no new notebook execution or full Module 1 validation is claimed.
