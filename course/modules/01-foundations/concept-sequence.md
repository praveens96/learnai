# Module 1 — Concept Sequence and Dependencies

- Module: 01 — Neural Networks and LLM Foundations
- Duration: 2 weeks
- Planned study time: 40 hours (20 hours per week)
This is an optional reference map. The learner path is the [Module 1 README](README.md) and the lesson pages.

## Start learning

Use the [Module 1 README](README.md) as the landing page. For the first two concepts, follow the learner-facing pages in order:

1. [Lesson 01 — Understand a Neuron](lessons/01-neuron/README.md), then [Notebook 01](notebooks/01_neuron_from_scratch.ipynb).
2. [Lesson 02 — From One Neuron to a Network](lessons/02-forward-propagation/README.md), then [Notebook 02](notebooks/02_forward_propagation_numpy.ipynb).
3. Read the [Non-Linearity, Hidden Layers and XOR deep dive](lessons/02-forward-propagation/hidden-layers-and-xor.md) before moving to loss and backpropagation.

The concept sequence below is the curriculum map for reference. It is not intended to replace the guided lesson pages.

## 1. Why this order

The module moves from a single numerical computation to a trained neural network, then from a simple language model to the decoder-only Transformer used by GPT-style models.

The order is deliberate:

1. A neuron introduces inputs, parameters and a forward computation.
2. Layers introduce vectorised computation and tensor shapes.
3. Non-linear activations let a network represent relationships that a stack of linear transformations cannot; XOR makes this limitation visible.
4. Hidden layers create intermediate representations that later layers can combine.
5. A loss function gives the model an objective.
6. Derivatives explain how a parameter affects that objective.
7. Backpropagation computes those derivatives efficiently through a computation graph.
8. Gradient descent uses those gradients to update parameters.
9. A language model applies the same learning machinery to next-token prediction.
10. Tokenisation defines the discrete units the model predicts.
11. Embeddings turn token IDs into learned vectors.
12. Attention lets each position form a context-dependent representation of earlier positions.
13. Transformer blocks combine attention and feed-forward computation.
14. Autoregressive generation repeatedly predicts and appends the next token.

Do not start attention before understanding token IDs, vectors, matrix multiplication and softmax. Do not study PyTorch autograd as a replacement for manual gradients; use it after the manual exercise so the framework's abstraction is understandable.

## 2. Dependency map

```mermaid
flowchart TD
  A[Inputs, weights, bias] --> B[Weighted sum / neuron]
  B --> C[Activation functions]
  C --> D[Layers and forward propagation]
  D --> E[Predictions and loss]
  E --> F[Derivatives and gradients]
  F --> G[Chain rule and computational graph]
  G --> H[Backpropagation]
  H --> I[Gradient descent and training]
  I --> J[PyTorch autograd comparison]
  J --> K[Language modelling objective]
  K --> L[Tokenisation and vocabulary]
  L --> M[Token embeddings and positions]
  M --> N[Self-attention: Q, K, V]
  N --> O[Causal mask and multi-head attention]
  O --> P[Transformer block]
  P --> Q[Autoregressive generation]
  Q --> R[Tiny GPT end-to-end]
```

## 3. Week 1 — How a neural network learns

| Order | Concept | Prerequisites | Why it comes here | Deliverable |
|---:|---|---|---|---|
| 1 | Inputs, weights, bias and a single neuron | Python functions, scalar arithmetic | Establish the smallest trainable computation | Notebook 01 |
| 2 | Linear, sigmoid, tanh and ReLU activations | Weighted sum | Compare linear and non-linear transformations | Notebook 01 |
| 3 | Multiple examples and vectorised computation | NumPy arrays, dot product | Move from scalar arithmetic to batch operations | Notebook 01 |
| 4 | Layers, matrices and forward propagation | Neuron, activation, shapes | Compose neurons into a network | Notebook 02 |
| 5 | Linear limitations, non-linearity and XOR | Layers, activations | See why a single linear decision boundary is insufficient and how hidden features help | [XOR deep dive](lessons/02-forward-propagation/hidden-layers-and-xor.md) |
| 6 | Prediction targets and loss functions | Forward propagation | Define what "wrong" means numerically | Notebook 03 |
| 7 | Derivative, partial derivative and numerical approximation | Basic algebra and functions | Understand sensitivity of loss to a parameter | Notebook 04 |
| 8 | Chain rule and computational graphs | Derivatives | Connect local derivatives across composed operations | Notebook 04–05 |
| 9 | Backpropagation and gradient accumulation | Chain rule, graph | Efficiently calculate gradients for all parameters | Notebook 05 |
| 10 | Gradient descent, learning rate and training loop | Gradients and loss | Use gradients to update parameters and reduce loss | Notebook 06 |
| 11 | Automatic differentiation | Manual backpropagation | Compare the mechanism with a practical ML framework | Notebook 07 |

### Week 1 mastery checkpoint

Before moving to language modelling, explain and demonstrate:

- How one neuron's output is calculated.
- Why non-linear activations matter and why a stack of linear layers is still limited.
- How hidden neurons create intermediate representations, using XOR as an example.
- How layer dimensions determine matrix shapes.
- Why a loss function is required.
- What a derivative and gradient mean.
- How the chain rule produces backpropagation.
- How gradient descent changes parameters.
- What PyTorch autograd automates.

## 4. Week 2 — How an LLM processes and generates text

| Order | Concept | Prerequisites | Why it comes here | Deliverable |
|---:|---|---|---|---|
| 11 | Language modelling and next-token prediction | Classification, probability and loss | Introduce the learning objective used by a language model | Notebook 08 |
| 12 | Vocabulary, character tokens and token IDs | Text processing and arrays | Convert strings into discrete model inputs | Notebook 08–09 |
| 13 | Byte Pair Encoding (BPE) | Token IDs and pair counting | Understand a practical subword tokenisation algorithm | Notebook 09 |
| 14 | Embedding lookup | Token IDs, matrix indexing | Convert discrete IDs into dense learned vectors | Notebook 10 |
| 15 | Positional information | Embedding vectors and sequence order | Give the model information about token positions | Notebook 10 |
| 16 | Query, Key and Value projections | Vectors, matrices and learned parameters | Define how positions compare and exchange information | Notebook 11 |
| 17 | Scaled dot-product attention and softmax | Matrix multiplication and softmax | Compute a weighted combination of value vectors | Notebook 11 |
| 18 | Causal masking | Autoregressive prediction | Prevent a position from using future-token information | Notebook 11 |
| 19 | Multi-head attention | Single attention head | Learn multiple attention projections in parallel | Notebook 12 |
| 20 | Feed-forward network, residual connection and normalisation | Attention and layer composition | Build the complete Transformer block | Notebook 12 |
| 21 | Decoder-only Transformer | Transformer block and causal attention | Assemble the GPT-style architecture | Notebook 12–14 |
| 22 | Logits, sampling and autoregressive generation | Language model output | Generate one token at a time | Notebook 13 |
| 23 | Training and inference integration | All preceding concepts | Connect tokenisation, model, loss, optimisation and generation | Notebook 14 |

### Week 2 mastery checkpoint

Before completing the module, explain and demonstrate:

- Why an LLM predicts token IDs rather than raw text.
- How a tokenizer creates and decodes token IDs.
- How an embedding table maps IDs to vectors.
- What Query, Key and Value represent operationally.
- Why attention scores are scaled and normalised.
- Why a decoder-only language model uses a causal mask.
- What multi-head attention adds.
- What residual connections, normalisation and feed-forward layers do.
- How a model produces logits and samples the next token.
- How training differs from inference.

## 5. The two parallel tracks

### Track A — First-principles learning lab

The first two notebooks are published with explanations and prompts inside the notebook. Follow [Lesson 01](lessons/01-neuron/README.md) and [Lesson 02](lessons/02-forward-propagation/README.md) as the learner route. The remaining notebook specifications are being turned into runnable lessons and notebooks.

### Track B — AI Engineering Platform, starting Day 1

Build a small Enterprise Knowledge Assistant vertical slice in parallel.

| Stage | Build task | Why it starts now |
|---|---|---|
| Day 1 | Create repository structure, sample documents and a simple question-answer API | Establish the long-running product and development workflow |
| Week 1 | Add a model adapter, basic request/response schema, source tracking and logs | Create a real application boundary without claiming to have built advanced RAG |
| Week 2 | Inspect token counts, record model identifiers and latency, and document generation behaviour | Connect LLM foundations to observable application behaviour |

Do not force the educational NumPy neuron or tiny GPT to become production code in the Knowledge Assistant. The labs develop understanding; the platform is a separate engineering track that will use the appropriate abstractions.

## 6. Workload guardrails

The 40-hour schedule is an initial target, not a reason to skip prerequisites.

- Use a small, reproducible dataset.
- Keep the first network and GPT intentionally tiny.
- Prefer correctness and understanding over model size or training duration.
- Use CPU or Apple MPS for suitable experiments; do not interpret these as CUDA performance measurements.
- Record your observations in your own notes or in your forked notebooks.
- If a prerequisite is not understood, pause and repair the gap before continuing.

## 7. Learner completion checkpoint

Use this page as a reference for the ideas that connect the lessons; it is not a course-design approval checklist.

By the end of Module 1, you should be able to:

- explain the neural-network learning sequence from a single neuron through training and gradient-based updates;
- explain why language models predict tokens and how tokenisation and embeddings represent text;
- describe how causal attention and Transformer blocks build context-aware representations;
- explain how logits become generated tokens and how the Tiny GPT exercise connects the pieces;
- run the practical work, change inputs or parameters, inspect outputs and explain the behaviour.

At the time of this pilot, only notebooks 01 and 02 are published as runnable files. The remaining notebook work will be linked from the Module 1 README as it is released. Do not treat an implementation specification as a runnable notebook.

For the actual learning path, start at the [Module 1 README](README.md).
