# Module 1 — Neural Networks and LLM Foundations

- Duration: Weeks 1–2
- Workload: 20 hours per week; 40 hours total
- Status: In review
- Objective: Understand how neural networks learn and how transformers generate text.

## Competencies

By the end, the learner should be able to:
- Explain a neuron, weights, bias and activations.
- Implement forward propagation and backpropagation.
- Explain loss, derivatives, gradients and gradient descent.
- Use PyTorch autograd and compare it with manual gradients.
- Explain language modelling and next-token prediction.
- Implement a basic tokenizer, embeddings and causal attention.
- Explain a decoder-only transformer and autoregressive generation, including greedy, temperature, top-k and top-p sampling.
- Inspect and run a tiny GPT-style educational model.

## Start here — follow the lessons in order

This is the module landing page. You do not need to read every supporting document before starting.

1. [Lesson 01 — Understand a Neuron](lessons/01-neuron/README.md) → [Hands-on Notebook 01](notebooks/01_neuron_from_scratch.ipynb)
2. [Lesson 02 — From One Neuron to a Network](lessons/02-forward-propagation/README.md) → [Hands-on Notebook 02](notebooks/02_forward_propagation_numpy.ipynb)

Continue with the remaining lessons as they are developed. Each lesson page explains the concept, recommends the resource to use at that point, and marks exactly where the hands-on work begins.

**Reference documents:** [Module 1 implementation guide](implementation-guide.md) · [Course master implementation index](../../IMPLEMENTATION_GUIDE.md) · [Concept sequence](concept-sequence.md) · [Resource catalogue](resources.md)

## Concept dependency sequence

### Week 1 — How a neural network learns

1. Neuron: inputs, weights, bias and weighted sum.
2. Activation functions: linear, sigmoid, tanh and ReLU.
3. Forward propagation: layers, vectors and matrix multiplication.
4. Loss: predictions, targets, MSE and cross-entropy.
5. Derivatives and partial derivatives.
6. Chain rule and computational graphs.
7. Backpropagation and gradient accumulation.
8. Gradient descent, learning rate and training.
9. Automatic differentiation using PyTorch.

### Week 2 — How an LLM processes and generates text

1. Language modelling and next-token prediction.
2. Vocabulary and tokenisation.
3. Character tokenisation and byte-pair encoding.
4. Token embeddings and positional information.
5. Self-attention: Query, Key and Value.
6. Scaled dot-product attention and causal masking.
7. Multi-head attention.
8. Transformer block: residuals, normalisation and feed-forward network.
9. Decoder-only transformer.
10. Autoregressive generation, logits and sampling.
11. Tiny GPT end-to-end.

## Notebook inventory

| ID | Notebook | Purpose |
|---:|---|---|
| 01 | [neuron_from_scratch.ipynb](notebooks/01_neuron_from_scratch.ipynb) | Weighted sum, bias and activations |
| 02 | [forward_propagation_numpy.ipynb](notebooks/02_forward_propagation_numpy.ipynb) | Multi-layer forward computation |
| 03 | loss_functions.ipynb | MSE and cross-entropy |
| 04 | derivatives_and_gradients.ipynb | Analytical and numerical gradients |
| 05 | backpropagation_from_scratch.ipynb | Computational graph and chain rule |
| 06 | training_a_neural_network.ipynb | Gradient descent and training loop |
| 07 | pytorch_autograd.ipynb | Reproduce the exercise with PyTorch |
| 08 | bigram_language_model.ipynb | Character-level next-token prediction |
| 09 | tokenization_from_scratch.ipynb | Character tokenizer and BPE |
| 10 | token_embeddings.ipynb | Embedding lookup and positional representation |
| 11 | attention_from_scratch.ipynb | Q/K/V, softmax and causal mask |
| 12 | transformer_block.ipynb | Multi-head attention and FFN |
| 13 | autoregressive_generation.ipynb | Sampling and token-by-token generation |
| 14 | tiny_gpt_end_to_end.ipynb | Integrate a small GPT-style model |

## Suggested weekly schedule

### Week 1 — 20 hours

| Day | Hours | Focus |
|---|---:|---|
| 1 | 4 | Knowledge Assistant vertical slice; neuron fundamentals and NumPy neuron |
| 2 | 3 | Weights, bias, activations and multiple inputs |
| 3 | 3 | Forward propagation and multilayer networks |
| 4 | 3 | Loss, derivatives and numerical gradients |
| 5 | 3 | Backpropagation and chain rule |
| 6 | 2 | Gradient descent, Micrograd and PyTorch autograd |
| 7 | 2 | Training experiment and review |

### Week 2 — 20 hours

| Day | Hours | Focus |
|---|---:|---|
| 8 | 2 | Language modelling and bigram model |
| 9 | 3 | Tokenisation and BPE |
| 10 | 2 | Embeddings and positional representations |
| 11 | 4 | Self-attention and causal masking |
| 12 | 3 | Multi-head attention and transformer block |
| 13 | 3 | Autoregressive generation and GPT walkthrough |
| 14 | 3 | Tiny GPT, model inspection and review |

The schedule is a planning target and includes both theory and practical work. The [implementation guide](implementation-guide.md) contains a corrected practical-time budget by notebook and the Day 1 product slice. If a prerequisite or implementation takes longer, record the variance and adjust; do not skip concepts to preserve dates.

## Supporting documents

- [Module 1 implementation guide — cell-by-cell specifications for notebooks 01–14](implementation-guide.md)
- [Course master implementation index — all ten modules](../../IMPLEMENTATION_GUIDE.md)
- [Concept sequence and dependencies](concept-sequence.md)
- [Resource catalogue and concept mapping](resources.md)
- [Legacy assignment reference: neuron from scratch](assignments/01-neuron-from-scratch.md)

Every assignment must follow the [course learning standard](../../LEARNING_STANDARD.md).

## Capstone relationship

Begin the Enterprise Knowledge Assistant vertical slice during Day 1. The first-principles notebooks do not need to be forced into the application code; they develop the understanding needed to make later model and transformer decisions.
