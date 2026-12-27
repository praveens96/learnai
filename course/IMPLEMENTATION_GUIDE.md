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
| 01 | Neural Networks and LLM Foundations | [Module 1 guide](modules/01-foundations/implementation-guide.md) | 14 notebooks; first two pilot notebooks linked below |
| 02 | Model Engineering and Selection | Planned | Local model runs, quantisation and fine-tuning |
| 03 | Data and Knowledge Architecture | Planned | Ingestion, chunking, embeddings, hybrid retrieval and reranking |
| 04 | Inference Engineering | Planned | Serving, batching, caching, latency and throughput |
| 05 | Evaluation and AI Reliability | Planned | Retrieval and generation evaluation system |
| 06 | Agent Engineering | Planned | Tool-using agent, MCP integration and recovery |
| 07 | Harness Engineering and AI-native SDLC | Planned | Sandboxed coding-agent harness and trajectory evaluation |
| 08 | Multi-agent Systems and Reinforcement Learning | Planned | Multi-agent comparison and small RL experiments |
| 09 | AI Infrastructure, Security and Governance | Planned | Containerisation, deployment, observability and controls |
| 10 | Enterprise AI Architecture and Capstone | Planned | Shared AI Engineering Platform and two applications |

"Planned" means the module-level implementation guide has not yet been authored and reviewed.

## Module 1 pilot: lessons, notebooks and specifications

| Lesson | Notebook | Implementation specification |
|---|---|---|
| [Lesson 01 — Understand a Neuron](modules/01-foundations/lessons/01-neuron/README.md) | [Notebook 01](modules/01-foundations/notebooks/01_neuron_from_scratch.ipynb) | [Notebook 01 spec](modules/01-foundations/implementation-guide.md#notebook-01--neuron_from_scratchipynb) |
| [Lesson 02 — From One Neuron to a Network](modules/01-foundations/lessons/02-forward-propagation/README.md) | [Notebook 02](modules/01-foundations/notebooks/02_forward_propagation_numpy.ipynb) | [Notebook 02 spec](modules/01-foundations/implementation-guide.md#notebook-02--forward_propagation_numpyipynb) |

## Shared implementation standards

Every module guide should state objectives and prerequisites; language and environment assumptions; inputs, equations and dimensions; ordered steps; expected outputs; assertions and acceptance criteria; useful experiments and limitations; and validation status with the exact environment used.

A specification is not a validation result. A notebook is marked validated only after it runs from a clean environment and its checks pass.

## Course navigation

- [Start here](START_HERE.md)
- [Course roadmap](ROADMAP.md)
- [Current course position](CURRENT.md)
- [Course progress](COURSE_PROGRESS.md)
