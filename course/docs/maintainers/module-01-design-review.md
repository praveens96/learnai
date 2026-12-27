# Module 1 — Design Review, Workload and Validation (Maintainers)

> Internal curriculum-maintainer record. Learners should follow the [Module 1 README](../../modules/01-foundations/README.md), lessons and runnable notebooks. They do not need to complete this checklist.

## 1. Publication snapshot

- Module: Neural Networks and LLM Foundations.
- Planned duration: 2 weeks, 40 hours.
- Planned notebook count: 14.
- Published runnable notebooks: 01 and 02.
- Notebooks 03–14: implementation specifications only; notebook files and learner-facing lessons are not yet published.
- Course design status: in review; external learner feedback is pending.

## 2. Workload model

Notebook target times are estimates for the hands-on implementation, not total lesson times. The learner-facing daily plan also includes resource study, concept review, experiments and reflection.

| Work item | Target | Implementation / project reference |
|---|---:|---|
| Notebook 01 — Neuron | 0.75 h | [Runnable Notebook 01](../../modules/01-foundations/notebooks/01_neuron_from_scratch.ipynb) |
| Notebook 02 — Forward propagation | 1.00 h | [Runnable Notebook 02](../../modules/01-foundations/notebooks/02_forward_propagation_numpy.ipynb) |
| Notebook 03 — Loss functions | 1.25 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-03-loss-functions) |
| Notebook 04 — Derivatives and gradients | 1.25 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-04-derivatives-and-gradients) |
| Notebook 05 — Backpropagation | 2.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-05-backpropagation-from-scratch) |
| Notebook 06 — Training a network | 2.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-06-training-a-neural-network) |
| Notebook 07 — PyTorch autograd | 0.75 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-07-pytorch-autograd) |
| Notebook 08 — Bigram language model | 1.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-08-bigram-language-model) |
| Notebook 09 — Tokenisation | 1.50 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-09-tokenization-from-scratch) |
| Notebook 10 — Embeddings | 0.75 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-10-token-embeddings) |
| Notebook 11 — Attention | 2.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-11-attention-from-scratch) |
| Notebook 12 — Transformer block | 2.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-12-transformer-block) |
| Notebook 13 — Generation | 1.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-13-autoregressive-generation) |
| Notebook 14 — Tiny GPT | 2.00 h | [Specification](../../modules/01-foundations/implementation-guide.md#notebook-14-tiny-gpt-end-to-end) |
| Knowledge Assistant vertical slice | 2.00 h | [Project specification](../../modules/01-foundations/implementation-guide.md) |
| Review, debugging and experiment notes | 2.75 h | Course design allocation |

Notebook implementation target totals **19.25 hours**. Adding the 2-hour parallel project and 2.75 hours for review/debugging gives **24 practical hours**. The remaining **16 hours** are planned for theory and resource study, preserving the 40% theory / 60% practical split.

### Weekly budget check

| Week | Theory/resources | Notebooks | Project | Review/debugging | Total |
|---|---:|---:|---:|---:|---:|
| Week 1 | 8 h | Notebooks 01–07: 9 h | Knowledge Assistant: 2 h | 1 h | 20 h |
| Week 2 | 8 h | Notebooks 08–14: 10.25 h | — | 1.75 h | 20 h |
| **Total** | **16 h** | **19.25 h** | **2 h** | **2.75 h** | **40 h** |

The daily learner schedule is published in the [Module 1 README](../../modules/01-foundations/README.md). If actual completion times differ, update the estimates only after collecting learner evidence; do not treat target times as deadlines.

## 3. Course-design approval checklist

These checks are for course maintainers. They are not learner exercises or prerequisites.

- [ ] Lesson order and dependencies have been reviewed by the course owner and external reviewers.
- [ ] Each lesson explains new terms before relying on them.
- [ ] Each required resource is linked at the point where it becomes useful.
- [ ] Learner-facing explanations and prompts live inside the lesson or beside the relevant notebook cells.
- [ ] Every planned notebook has inputs, outputs, shapes, tests, experiments and a clear completion outcome.
- [ ] Notebooks 03–14 have been authored and run from clean kernels.
- [ ] Resource mappings, workload assumptions and capstone scope have been reviewed.
- [ ] Learner feedback has been incorporated before the template is propagated to the rest of the module.

Course-design approval is separate from learner completion. A learner should not be asked to understand or complete this maintainer checklist.

## 4. Notebook validation evidence

| Notebook | File status | Validation result | Environment / notes |
|---|---|---|---|
| 01 — Neuron | Published | Executed from a clean kernel; expected scalar and batch values and assertions passed | Python 3.13.5, NumPy 2.3.5 |
| 02 — Forward propagation | Published | Executed from a clean kernel; hidden activation values, output values, shapes and finiteness assertions passed | Python 3.13.5, NumPy 2.3.5 |
| 03–14 | Specification only | Not executed; runnable notebook files have not yet been published | Validation pending |

The two pilot notebooks were validated in the course-authoring environment. The learner's own Mac environment has not been validated. Do not describe all 14 notebooks as tested or complete.

## 5. Resource provenance and verification

Course-authored lesson prose, examples, notebook exercises, expected outputs and acceptance checks are original course material unless a lesson explicitly attributes a passage or implementation to an upstream source. External resources are linked as references; they are not represented as course-authored content.

| Resource | What was checked | Status / last checked |
|---|---|---|
| 3Blue1Brown — But what is a Neural Network? | Full-video context and published chapters for neurons, layers, weights/biases and activation functions | Checked for Lessons 01–02 on 2026-12-27 |
| 3Blue1Brown — The Structure of a Neural Network | Written/interactive companion on neurons and information flow between layers | Checked for Lessons 01–02 on 2026-12-27 |
| OpenStax — Introduction to Neural Networks, section 7.1 | Neurons, weights, biases, activation functions and worked example | Checked for Lessons 01–02 on 2026-12-27 |
| NumPy — matmul | Matrix multiplication API reference | Checked for Lesson 02 on 2026-12-27 |
| Karpathy Zero to Hero | Course overview and lecture ordering | Checked 2026-12-25 |
| Micrograd lecture | Published chapter list and mapped sections | Checked 2026-12-25 |
| Micrograd repository | README, demo and scalar-value implementation scope | Checked 2026-12-25 |
| 3Blue1Brown Gradient Descent | Lesson scope as visual intuition for optimisation | Checked 2026-12-25 |
| PyTorch Autograd | Official tutorial on computation graphs, gradients and accumulation | Checked 2026-12-25 |
| Makemore lecture | Published chapter list and description | Checked 2026-12-25 |
| Zero to Hero lecture notebooks | Repository notebook collection | Checked 2026-12-25 |
| GPT Tokenizer lecture | Published chapter list | Checked 2026-12-25 |
| minbpe repository | Repository scope as a BPE source-code reference | Checked 2026-12-25 |
| Illustrated Transformer | Article scope and original encoder-decoder architecture | Checked 2026-12-25 |
| Let's build GPT | Published chapter list and prerequisite notes | Checked 2026-12-25 |
| Tiny Shakespeare dataset | Source file location in Karpathy's public repository | Checked 2026-12-25 |
| Hugging Face LLM Course | Course landing page; individual chapter mapping remains partial | Partially checked 2026-12-25 |

Recheck version-sensitive documentation when the relevant notebook is authored. A source-page check does not prove that a course notebook runs, and a notebook execution check does not establish that a learner understood it.

## 6. Release interpretation

- **Available:** learner-facing lesson and runnable notebook exist; execution checks are recorded.
- **Specification only:** implementation plan exists, but no runnable notebook should be linked as if it were published.
- **In review:** course owner or external reviewers are still evaluating the learning experience.
- **Approved:** course owner accepts the module design after the approval checklist is satisfied.

Keep these states distinct in the README, implementation index and maintainer records.
