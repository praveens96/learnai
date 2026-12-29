# Course Implementation Guide — Master Index

Course-level directory of practical implementation work. It identifies each module's guide; it does not duplicate notebook instructions.

For learning, start at the module README and follow its lesson pages. Open an implementation guide only when a lesson sends you there.

## How the documents fit together

1. Course roadmap — the full 30-week programme.
2. Module README — outcomes, lesson order and where to begin.
3. Lesson pages — concept explanations, vocabulary and resource guidance.
4. Module implementation guide — notebook and project build specifications.
5. Notebooks and projects — runnable hands-on work.

The master index is a directory, not another reading assignment.

## Module implementation guides

| Module | Focus | Guide | Practical work |
|---|---|---|---|
| 01 | Neural Networks and LLM Foundations | [Module 1 guide](modules/01-foundations/implementation-guide.md) | 14 planned notebooks; 2 runnable pilot notebooks and 12 specifications |
| 02 | Model Engineering and Selection | Planned | Local model runs, quantisation, fine-tuning and task/model routing |
| 03 | Data, Knowledge and Context Architecture | Planned | Ingestion, vector/hybrid retrieval, knowledge graph/GraphRAG, permission-aware context assembly, memory and ContextOps |
| 04 | Inference Engineering | Planned | Serving, batching, caching, agent workload routing and capacity |
| 05 | Evaluation and AI Reliability | Planned | Retrieval/generation/trajectory evaluation, CI quality gates and continuous assurance |
| 06 | Agent Engineering | Planned | Tool-using agent, MCP integration and bounded event-driven proactive workflow |
| 07 | Spec-Driven Development, Harness Engineering and AI-native SDLC | Planned | Specification lifecycle, coding-agent harness and governed issue-to-PR workflow |
| 08 | Multi-agent Systems and Reinforcement Learning | Planned | Multi-agent comparison, MCP/A2A interoperability and small RL experiments |
| 09 | AI Infrastructure, Security and Governance | Planned | Containerisation, secure agent runtime, policy controls, deployment and observability |
| 10 | Enterprise AI Architecture and Capstone | Planned | Shared AI Engineering Platform, Knowledge Assistant and Agentic SDLC applications |

"Planned" means the module-level implementation guide has not yet been authored and reviewed. The updated roadmap records curriculum scope; it does not imply that future lessons, notebooks or projects are already implemented.

## Post-core specialization

| Track | Guide | Practical scope |
|---|---|---|
| Advanced AI Infrastructure Engineering | [12-stage post-core specialization](advanced-tracks/ai-infrastructure-engineering/README.md) | GPU orchestration, distributed training/networking, vector DB scale, model artifact caching, serving, data pipelines, FinOps, observability, CT/CD, multi-tenancy and internal developer platforms |

This is additional to the 30-week core and is not required to complete the ten modules.

## Module 1 pilot: lessons, notebooks and specifications

| Lesson | Notebook | Implementation specification |
|---|---|---|
| [Lesson 01 — Understand a Neuron](modules/01-foundations/lessons/01-neuron/README.md) | [Notebook 01](modules/01-foundations/notebooks/01_neuron_from_scratch.ipynb) | [Notebook 01 spec](modules/01-foundations/implementation-guide.md#notebook-01-neuron) |
| [Lesson 02 — From One Neuron to a Network](modules/01-foundations/lessons/02-forward-propagation/README.md) | [Notebook 02](modules/01-foundations/notebooks/02_forward_propagation_numpy.ipynb) | [Notebook 02 spec](modules/01-foundations/implementation-guide.md#notebook-02-forward-propagation) |

## Shared implementation standards

Every module guide should state objectives and prerequisites; language and environment assumptions; inputs, equations and dimensions; ordered steps; expected outputs; assertions and acceptance criteria; useful experiments and limitations; and validation status with the exact environment used.

For agentic and AI-native SDLC work, additionally specify trust boundaries, tool contracts, context provenance, permission checks, idempotency, failure/recovery semantics, approval points, trace fields and evaluation criteria. For SDD exercises, identify the artefacts that are the source of truth and define how changes are clarified, planned, implemented and validated.

A specification is not a validation result. A notebook is marked validated only after it runs from a clean environment and its checks pass.

## Course navigation

- [Start here](START_HERE.md)
- [Course roadmap](ROADMAP.md)
- [Current course position](CURRENT.md)
- [Course progress](COURSE_PROGRESS.md)
