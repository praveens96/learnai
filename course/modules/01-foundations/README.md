# Module 1 — Neural Networks and LLM Foundations

- Duration: Weeks 1–2
- Planned workload: 40 hours (20 hours per week)
- Publication status: **Pilot** — 2 of 14 planned notebooks are currently available to run; notebooks 03–14 are still being prepared.
- Objective: understand how neural networks learn and how decoder-only language models process and generate text.

## What you will learn

By the end of this module, you should be able to explain how a neuron combines inputs, how layers form a neural network, how training uses loss and gradients, and how a GPT-style language model uses tokens, embeddings, attention and autoregressive generation.

## Start here — follow the lessons in order

These are the first two published lessons. Start with Lesson 01; you do not need to read the supporting documents before you begin.

1. [Lesson 01 — Understand a Neuron](lessons/01-neuron/README.md) → [Run Notebook 01](notebooks/01_neuron_from_scratch.ipynb)
2. [Lesson 02 — From One Neuron to a Network](lessons/02-forward-propagation/README.md) → [Run Notebook 02](notebooks/02_forward_propagation_numpy.ipynb)
   - **Recommended concept deep dive:** [Non-linearity, hidden layers and XOR](lessons/02-forward-propagation/hidden-layers-and-xor.md) — read this after Lesson 02 to understand why hidden layers help and how a small network can learn XOR.

The remaining lessons and notebooks will be published in sequence. Until a notebook is marked **Available**, its link below opens the implementation specification—not a runnable notebook.

## Module outline

### Week 1 — How neural networks learn

Neurons, weights, bias, activations, forward propagation, loss, derivatives, backpropagation, gradient descent and PyTorch autograd.

### Week 2 — How language models process and generate text

Next-token prediction, tokenisation, BPE, embeddings, positional information, self-attention, causal masking, Transformer blocks, autoregressive generation and a tiny GPT.

## Hands-on notebook map

There are **14 planned notebooks in Module 1**. The table distinguishes runnable notebooks from specifications that are still being prepared.

| ID | Notebook | Purpose | Availability |
|---:|---|---|---|
| 01 | [neuron_from_scratch.ipynb](notebooks/01_neuron_from_scratch.ipynb) | Weighted sum, bias and activations | **Available** |
| 02 | [forward_propagation_numpy.ipynb](notebooks/02_forward_propagation_numpy.ipynb) | Multi-layer forward computation | **Available** |
| 03 | [Notebook 03 specification](implementation-guide.md#notebook-03-loss-functions) | MSE and cross-entropy | Specification only |
| 04 | [Notebook 04 specification](implementation-guide.md#notebook-04-derivatives-and-gradients) | Analytical and numerical gradients | Specification only |
| 05 | [Notebook 05 specification](implementation-guide.md#notebook-05-backpropagation-from-scratch) | Computational graph and chain rule | Specification only |
| 06 | [Notebook 06 specification](implementation-guide.md#notebook-06-training-a-neural-network) | Gradient descent and training loop | Specification only |
| 07 | [Notebook 07 specification](implementation-guide.md#notebook-07-pytorch-autograd) | Automatic differentiation with PyTorch | Specification only |
| 08 | [Notebook 08 specification](implementation-guide.md#notebook-08-bigram-language-model) | Character-level next-token prediction | Specification only |
| 09 | [Notebook 09 specification](implementation-guide.md#notebook-09-tokenization-from-scratch) | Character tokenizer and BPE | Specification only |
| 10 | [Notebook 10 specification](implementation-guide.md#notebook-10-token-embeddings) | Embedding lookup and positional representation | Specification only |
| 11 | [Notebook 11 specification](implementation-guide.md#notebook-11-attention-from-scratch) | Q/K/V, softmax and causal mask | Specification only |
| 12 | [Notebook 12 specification](implementation-guide.md#notebook-12-transformer-block) | Multi-head attention and feed-forward network | Specification only |
| 13 | [Notebook 13 specification](implementation-guide.md#notebook-13-autoregressive-generation) | Sampling and token-by-token generation | Specification only |
| 14 | [Notebook 14 specification](implementation-guide.md#notebook-14-tiny-gpt-end-to-end) | Integrate a small GPT-style model | Specification only |

## Suggested two-week study plan

The daily hours include lesson reading, resource study, hands-on work and review. Notebook target times are shorter than the day allocations because you also need time to understand the concepts and experiment.

### Week 1 — 20 hours

| Day | Hours | Study focus and linked work |
|---:|---:|---|
| 1 | 4 | Begin with [Lesson 01](lessons/01-neuron/README.md) and [Notebook 01](notebooks/01_neuron_from_scratch.ipynb). Start the parallel [Knowledge Assistant project specification](implementation-guide.md#3-project-p0-knowledge-assistant-vertical-slice) if you are following the product track. |
| 2 | 3 | Revisit [Notebook 01](notebooks/01_neuron_from_scratch.ipynb): experiment with inputs, weights, bias and activation functions. Explain each change in your own words. |
| 3 | 3 | Study [Lesson 02](lessons/02-forward-propagation/README.md) and complete [Notebook 02](notebooks/02_forward_propagation_numpy.ipynb). |
| 4 | 3 | Learn loss and derivatives: [Notebook 03 specification](implementation-guide.md#notebook-03-loss-functions) and [Notebook 04 specification](implementation-guide.md#notebook-04-derivatives-and-gradients). |
| 5 | 3 | Learn computation graphs and the chain rule: [Notebook 05 specification](implementation-guide.md#notebook-05-backpropagation-from-scratch). |
| 6 | 2 | Learn parameter updates and the training loop: [Notebook 06 specification](implementation-guide.md#notebook-06-training-a-neural-network). |
| 7 | 2 | Compare manual gradients with automatic differentiation: [Notebook 07 specification](implementation-guide.md#notebook-07-pytorch-autograd), then review Week 1. |

### Week 2 — 20 hours

| Day | Hours | Study focus and linked work |
|---:|---:|---|
| 8 | 2 | Understand next-token prediction with [Notebook 08 specification](implementation-guide.md#notebook-08-bigram-language-model). |
| 9 | 3 | Learn character tokenisation and BPE with [Notebook 09 specification](implementation-guide.md#notebook-09-tokenization-from-scratch). |
| 10 | 2 | Learn token and positional embeddings with [Notebook 10 specification](implementation-guide.md#notebook-10-token-embeddings). |
| 11 | 4 | Study Query, Key, Value, attention and causal masking with [Notebook 11 specification](implementation-guide.md#notebook-11-attention-from-scratch). |
| 12 | 3 | Build a decoder Transformer block with [Notebook 12 specification](implementation-guide.md#notebook-12-transformer-block). |
| 13 | 3 | Learn logits, sampling and autoregressive generation with [Notebook 13 specification](implementation-guide.md#notebook-13-autoregressive-generation). |
| 14 | 3 | Integrate the pieces in the Tiny GPT exercise: [Notebook 14 specification](implementation-guide.md#notebook-14-tiny-gpt-end-to-end), then review the module. |

This is a guide, not a deadline. If a concept takes longer, spend the time to understand it and adjust the schedule.

## Optional learner references

You can skip these on your first pass. The lesson pages already tell you what to read and when.

- [Concept sequence](concept-sequence.md) — a dependency map if you want to see how the topics connect.
- [Resource catalogue](resources.md) — a broader list of videos, books and documentation. Use the lesson pages for the recommended order.

## Course contributor reference

The [Module 1 implementation specification](implementation-guide.md) is for people authoring or reviewing the course, especially the 12 notebooks that are not published yet. Learners do not need to open it.

## Parallel engineering project (optional)

The course also develops an Enterprise Knowledge Assistant alongside the first-principles notebooks. It is a separate engineering track; you do not need it to understand the neural-network lessons. Its initial scope is described in the [Knowledge Assistant project specification](implementation-guide.md).

## How to know you are making progress

After each lesson, try to explain the idea without reading the page, run the linked notebook, change at least one parameter or input, and explain why the output changed. Completing the notebook is not enough on its own; you should understand what you built.
