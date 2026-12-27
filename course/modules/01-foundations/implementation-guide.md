# Module 1 — Implementation Specifications (Course Contributors)

- Duration: Weeks 1–2; 40 hours planned.
- Status: Technical implementation reference. Notebooks 01–02 are published and locally executed; notebooks 03–14 are specifications only.
- Maintainer record: [Module 1 design review, workload and validation evidence](../../docs/maintainers/module-01-design-review.md).

> **Audience:** course contributors, not learners. Learners should use the [Module 1 landing page](README.md), follow the lesson pages and work inside the published notebooks. Do not read this large specification file as a substitute for the lesson.
>
> For notebooks 01–02, explanations and activity prompts now live beside the relevant code cells in the notebooks; this guide records only their objective, framework and acceptance summary. For notebooks 03–14, the cell-level outlines below are temporary authoring specifications. When each notebook is published, move learner-facing explanations into the notebook and replace its long cell table with a concise status and acceptance summary.

## 1. Corrections in this version

The previous guide was too vague to build from. This revision fixes:
- Framework choices: NumPy for early numerical work and attention; plain Python for scalar autodiff; PyTorch for autograd, Transformer blocks and GPT integration.
- Fixed dimensions and sample data.
- The ambiguous “one or two hidden layers” instruction in the XOR exercise.
- The exact BCE-with-logits loss and MLP backpropagation equations.
- Train/validation boundary handling in the bigram exercise.
- A deterministic byte-level BPE procedure and its limitations.
- Attention axes, causal masking and causal-invariance checks.
- A specific pre-LayerNorm decoder block.
- Top-p sampling.
- Practical notebook time estimates and the Day 1 capstone allocation.

## 2. Environment and conventions

Use Python 3.11 or a compatible version supported by the PyTorch release selected for execution. Use JupyterLab or VS Code notebooks.

Core libraries: NumPy, Matplotlib and PyTorch. Exact tested versions must be recorded when the notebook environment is validated. This guide is not a dependency lockfile.

| Notebook | Framework | Reason |
|---|---|---|
| 01–04 | NumPy | Make numerical operations visible |
| 05 | Plain Python | Build a small scalar reverse-mode autodiff engine |
| 06 | NumPy | Implement batched MLP backpropagation explicitly |
| 07 | PyTorch | Compare autograd to a known analytical gradient |
| 08–09 | Python + NumPy | Build a simple language model and tokenizer |
| 10 | PyTorch | Demonstrate trainable embedding parameters |
| 11 | NumPy | Make Q/K/V math and axes explicit |
| 12–14 | PyTorch | Build and integrate a decoder-only Transformer |

Conventions:
- Use fixed random seeds.
- State every array/tensor shape in Markdown.
- Put reusable code imported by later notebooks in ordinary .py helper files; do not rely on execution state from a previously run notebook.
- Use float64 for early finite-difference exercises.
- Use isclose/allclose with tolerances for floating-point comparisons.
- Use CPU first; MPS is optional after checking availability. Apple MPS results are not CUDA benchmarks.
- Every notebook must run top-to-bottom from a clean kernel before it is marked validated.

## 3. Project P0: Knowledge Assistant vertical slice

### Project P0: First Knowledge Assistant

Target time: 2 hours across Day 1. Status: specification only; no code execution claimed.

**Scope:** A small API accepts a question, searches a few synthetic Markdown documents using deterministic lexical matching, passes selected context to a replaceable model adapter and returns an answer with source IDs.

This is deliberately not advanced RAG. Do not add embeddings, vector databases, agents or orchestration on Day 1.

**Files to create**

~~~text
apps/knowledge-assistant/
  api.py
  schemas.py
  retrieval.py
  model_adapter.py
  README.md
datasets/sample_documents/
  procurement-policy.md
  approval-matrix.md
  travel-policy.md
tests/
  test_retrieval.py
  test_api.py
~~~

**Implementation sequence**

1. Create the folders and document the deliberately limited scope.
2. Add three short synthetic documents with stable source IDs.
3. Define a request schema with a question string; reject blank questions.
4. Define a response schema containing answer, sources, model and latency_ms.
5. Implement a deterministic lexical scorer: lowercase query terms, tokenise document text, count term matches and return top-k documents with a stable tie-breaker.
6. Return document ID, title and matching excerpt.
7. Define a model adapter interface accepting question and context and returning answer text plus model metadata.
8. Use a mock adapter for unit tests. Add a local adapter only after the local model endpoint is configured.
9. Expose POST /ask using FastAPI.
10. Test blank input, a matching query, no-match query, deterministic ranking and response schema.
11. Run a manual end-to-end request if a model endpoint is configured.
12. Document limitations: tiny synthetic corpus, lexical retrieval, no semantic search, no permission model, no evaluation set and no production security controls.

**Acceptance criteria**
- Blank questions are rejected.
- Retrieval is deterministic for fixed inputs.
- Response includes answer and source identifiers.
- Unit tests do not require a live model.
- The model provider can change without changing the API contract.
- README labels this a learning prototype, not production RAG.

---

# Track A — First-principles notebooks

# Week 1 — Neural networks and learning


## Notebook 01: Neuron

- Runnable notebook: [01_neuron_from_scratch.ipynb](notebooks/01_neuron_from_scratch.ipynb).
- Learner lesson: [Lesson 01 — Understand a Neuron](lessons/01-neuron/README.md).
- Framework: NumPy.
- Target hands-on time: 45 minutes.
- Objective: calculate one neuron's weighted sum and activation for one example and a batch.
- Scope: forward computation only; no loss, gradients or parameter updates.
- Acceptance checks: weighted sum 0.35; ReLU/tanh comparison; parameter-change experiments; batch output and assertions.

The teaching notes, prompts, code and expected results are embedded beside the relevant code cells in the notebook. This specification intentionally does not duplicate the notebook cell by cell.

## Notebook 02: Forward Propagation

- Runnable notebook: [02_forward_propagation_numpy.ipynb](notebooks/02_forward_propagation_numpy.ipynb).
- Learner lesson: [Lesson 02 — From One Neuron to a Network](lessons/02-forward-propagation/README.md).
- Framework: NumPy.
- Target hands-on time: 1 hour.
- Objective: compose neurons into a two-layer network and calculate a batched forward pass.
- Fixed dimensions: B=4, D=2, H=3, O=1; X=(4,2), W1=(2,3), b1=(1,3), W2=(3,1), b2=(1,1), Z2=(4,1).
- Acceptance checks: hidden activations match the fixed expected matrix; output values match [0.4, -0.075, 0.875, 0.475]; single-example and batch passes work; shape and finiteness assertions pass.
- Pedagogical choice: deliberately selected parameters make distinct hidden activations visible. Random initialisation is a later experiment.

The teaching notes, prompts, calculations and expected results are embedded beside the relevant code cells in the notebook. This specification intentionally does not duplicate the notebook cell by cell.

## Notebook 03: Loss Functions

- Target implementation time: 1 hour 15 minutes.
- Objective: calculate regression MSE and classification cross-entropy directly from logits.
- Framework: NumPy.

Fixed examples:
- Regression: y_true=[1,3], y_pred=[2,1], MSE=2.5.
- Classification logits=[[2,1,0],[0,1,2]], labels=[0,2], mean cross-entropy approximately 0.407606.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Explain prediction, target, per-example loss and batch reduction | Distinguish loss from accuracy |
| 2 | Code | Import NumPy and define regression arrays | Matching shape (2,) |
| 3 | Code | Implement mean squared error as mean((y_true-y_pred)**2) | 2.5 |
| 4 | Code | Change predictions to [1.5,2.5] | MSE becomes 0.25 |
| 5 | Code | Define classification logits and labels above | Shapes (2,3) and (2,) |
| 6 | Code | Implement stable row-wise log-sum-exp by subtracting row maximum | Finite for large logits |
| 7 | Code | Implement CE from logits: mean(logsumexp(logits,axis=1)-logits[range(N),labels]) | Approximately 0.407606 |
| 8 | Code | Implement stable softmax separately for probability inspection | Rows sum to 1 |
| 9 | Code | Increase correct-class logits while holding other logits fixed | Cross-entropy decreases |
| 10 | Code | Return per-example losses and mean loss | Mean matches reduction |
| 11 | Code | Add shape, probability and finiteness checks | Assertions pass |
| 12 | Markdown | Explain why stable CE is calculated from logits, not naive softmax then log | Numerical stability explained |

Experiments: confidence versus cross-entropy; same argmax with different confidence; demonstrate overflow risk from naive exponentiation.

Completion: stable MSE and logits-based cross-entropy implemented and explained.

## Notebook 04: Derivatives and Gradients

- Target implementation time: 1 hour 15 minutes.
- Objective: calculate analytical derivatives, partial derivatives and numerical approximations.
- Framework: NumPy and Matplotlib.
- Resources: Micrograd lecture chapters 00:08:08 and 00:14:12; 3Blue1Brown is optional visual intuition only.

Fixed functions:
- f(x)=x²+3x at x=2; derivative=7.
- g(a,b)=a²+3ab+2b² at (1,2); partial derivatives 8 and 11.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Define derivative as local rate of change; define partial derivative and gradient | Explain what is held fixed |
| 2 | Code | Import NumPy and Matplotlib | Imports succeed |
| 3 | Code | Define f(x), evaluate f(2) | 10 |
| 4 | Code | Define analytical derivative 2x+3 | f'(2)=7 |
| 5 | Code | Implement forward finite difference | Close to 7 for suitable epsilon |
| 6 | Code | Implement central finite difference | Close to 7 |
| 7 | Code | Compare analytical/numerical estimates for eps 1e-1, 1e-3 and 1e-5 | Error table |
| 8 | Code | Define g(a,b) | g(1,2)=15 |
| 9 | Code | Implement central partial derivatives by perturbing one argument at a time | Values close to 8 and 11 |
| 10 | Code | Plot f near x=2 and draw tangent with slope 7 | Tangent visually consistent |
| 11 | Markdown | Explain derivative, partial derivative, gradient and finite-difference limitations | Correct distinction |

Experiments: positive/negative/near-zero derivative; forward versus central difference; too-small epsilon and floating-point precision.

Completion: analytical and numerical derivatives understood and implemented.

## Notebook 05: Backpropagation from Scratch

- Target implementation time: 2 hours 30 minutes.
- Objective: implement a scalar-valued reverse-mode autodiff engine and verify gradients.
- Framework: plain Python.
- Resource: [Micrograd lecture](https://www.youtube.com/watch?v=VMj-3S1tku0), especially 00:19:09–01:27:05; inspect [Micrograd source](https://github.com/karpathy/micrograd) after attempting the exercise.

Important: Micrograd's graph is scalar-valued. It decomposes neuron operations into scalar operations; this is not vectorised NumPy autodiff.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Draw graph for L=(a*b)+a; explain local and accumulated gradients | dL/da=b+1; dL/db=a |
| 2 | Code | Create Value skeleton with data, grad, parents, op label and backward callback | grad initially 0 |
| 3 | Code | Implement addition | Local derivative 1 to each input |
| 4 | Code | Implement multiplication | Local derivative to each input is the other operand |
| 5 | Code | Implement negation, subtraction and integer power | Match manually derived derivatives |
| 6 | Code | Implement tanh with derivative 1-tanh(x)^2 | Analytical check |
| 7 | Code | Implement ReLU; explicitly define derivative at zero | Positive, negative and zero tests |
| 8 | Code | Store predecessor nodes and local backward callbacks | Forward pass builds graph |
| 9 | Code | Implement topological sort with visited set | Parents appear before consumers |
| 10 | Code | Implement backward(): output grad=1; traverse reverse topological order and call callbacks | Leaf gradients populated |
| 11 | Code | Test a=2,b=3,L=a*b+a | L=8; dL/da=4; dL/db=2 |
| 12 | Code | Test shared node x=2,L=x*x+x | dL/dx=5; catches overwrite bug |
| 13 | Code | Implement central finite-difference checker | Autodiff and numerical gradients agree |
| 14 | Code | Build a two-input neuron using Value objects and tanh | Gradients reach inputs, weights and bias |
| 15 | Markdown | Explain one gradient path and shared-node accumulation | Learner traces reverse traversal |

Experiments: reuse a node on two branches; deliberately overwrite gradients rather than accumulate; compare to finite differences.

Completion: supported operations pass manual and numerical gradient checks.

## Notebook 06: Training a Neural Network

- Target implementation time: 2 hours 30 minutes.
- Objective: train a small NumPy MLP using explicit batched backpropagation.
- Framework: NumPy.
- Prerequisites: Notebooks 01–05.

**Fixed problem and architecture**
- XOR: X=[[0,0],[0,1],[1,0],[1,1]], shape (4,2).
- y=[[0],[1],[1],[0]], shape (4,1).
- Exactly one hidden layer: 2 → 4 → 1.
- Hidden activation tanh; output is logits.
- Loss: BCE with logits.
- RNG: default_rng(7); W1 normal(0,0.5), W2 normal(0,0.5), biases zero.
- Learning rate 0.1; 10,000 full-batch updates.

**Required equations**

Forward:
- Z1=X@W1+b1
- A1=tanh(Z1)
- Z2=A1@W2+b2
- P=sigmoid(Z2)

Stable mean BCE-with-logits:
- mean(max(Z2,0)-Z2*y+log1p(exp(-abs(Z2))))

Backward, N=4:
- dZ2=(P-y)/N
- dW2=A1.T@dZ2
- db2=sum(dZ2,axis=0,keepdims=True)
- dA1=dZ2@W2.T (use pre-update W2)
- dZ1=dA1*(1-A1**2)
- dW1=X.T@dZ1
- db1=sum(dZ1,axis=0,keepdims=True)

Update parameters only after all gradients are computed.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | State XOR, exact 2→4→1 architecture, tanh hidden, logits output and BCE objective | No ambiguity about layer count |
| 2 | Code | Import NumPy; set RNG seed 7 | Reproducible |
| 3 | Code | Define X and y exactly as above | Shapes (4,2),(4,1) |
| 4 | Code | Initialise W1(2,4), b1(1,4), W2(4,1), b2(1,1) | Shapes asserted |
| 5 | Code | Implement numerically stable sigmoid with separate non-negative and negative branches; avoid evaluating exp(-z) for large negative z | P shape (4,1), values in (0,1), all finite |
| 6 | Code | Implement forward() returning Z1,A1,Z2,P | Shapes (4,4),(4,4),(4,1),(4,1) |
| 7 | Code | Implement stable BCE-with-logits formula above | Initial loss finite |
| 8 | Code | Implement all gradient equations above | Gradient shapes match parameter shapes |
| 9 | Code | Compare analytic gradient dW2[0,0] with central finite difference of mean loss; perturb only W2[0,0] by eps=1e-5 in copied parameter arrays and recompute full forward/loss for plus and minus cases | np.isclose(analytic, numerical, rtol=1e-4, atol=1e-6) passes |
| 10 | Code | Apply one update at lr=0.1 after all gradients calculated | Parameters change |
| 11 | Code | Train for 10,000 updates; record loss every 100 epochs | Loss decreases substantially |
| 12 | Code | Run final forward; threshold P at 0.5 | Predictions [0,1,1,0]; loss below 0.01 for stated seed/config |
| 13 | Code | Plot loss history | Labelled plot |
| 14 | Code | Assert shapes, finite loss, expected predictions and loss threshold | Assertions pass |
| 15 | Markdown | Explain chain from loss to output gradient to hidden gradient to updates | Learner derives each expression |

Experiments: compare lr=0.01, 0.1 and 1.0 with fresh initialisation; compare two additional seeds; remove tanh and explain why a linear model cannot represent XOR.

Completion: explicit NumPy gradients; gradient check; XOR predictions; correct explanation of pre-update weights.

## Notebook 07: PyTorch Autograd

- Target implementation time: 45 minutes.
- Objective: compare PyTorch autograd with a known analytical gradient.
- Framework: PyTorch.
- Resource: [Official PyTorch autograd tutorial](https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html).

Fixed example:
- x=[2,3], w=[0.5,-0.25], b=0.1
- z=0.35; L=z²=0.1225
- dL/dx=[0.35,-0.175], dL/dw=[1.4,2.1], dL/db=0.7

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Explain that autograd tracks tensor operations and applies chain rule in backward | Distinguish graph creation from gradient retrieval |
| 2 | Code | Import torch; print version and CPU/MPS availability | Environment visible |
| 3 | Code | Create float64 x,w,b tensors with requires_grad=True | Leaf tensors track gradients |
| 4 | Code | Calculate z=dot(x,w)+b and L=z**2 | z=0.35; L=0.1225 |
| 5 | Code | Call L.backward() | Leaf gradients populated |
| 6 | Code | Assert gradients against fixed analytical values | Exact values within tolerance |
| 7 | Code | Clear gradients; run a second backward pass; compare accumulated versus reset gradients | Demonstrates accumulation |
| 8 | Code | Create nn.Linear(2,1,bias=True) and inspect parameter shapes | Weight (1,2), bias (1,) |
| 9 | Markdown | Explain requires_grad, grad_fn, backward and gradient reset | Learner can explain framework behaviour |

Completion: gradients match and autograd mechanics explained.

---

# Week 2 — Language models and Transformers

## Notebook 08: Bigram Language Model

- Target implementation time: 1 hour.
- Objective: build a statistical character bigram model and evaluate next-character prediction.
- Framework: Python and NumPy.
- Resource: [Karpathy Makemore lecture](https://www.youtube.com/watch?v=PaCmpygFfXo).

Data handling:
- Use this exact first-run corpus: text = "the cat sat. the cat ate. the dog sat. the dog ate.".
- Build a character vocabulary from the complete known corpus so validation characters have IDs.
- Set split = int(0.8 * len(text)); define train_text = text[:split] and val_text = text[split:].
- Build train pairs only within train_text and validation pairs only within val_text. Never create a pair across the split boundary.
- This tiny deterministic corpus is for understanding counting and NLL, not a meaningful language-model benchmark.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Explain next-character prediction from exactly one previous character | Context length=1 |
| 2 | Code | Set text to the fixed corpus above; calculate split=int(0.8*len(text)); slice train_text and val_text | Both segments non-empty; lengths sum to original text length |
| 3 | Code | Build sorted character vocabulary and stoi/itos | Encode/decode round-trip |
| 4 | Code | Implement make_pairs(segment) by mapping segment[:-1] to x IDs and segment[1:] to y IDs; call separately for train_text and val_text | Pair counts equal len(segment)-1 for each segment; no pair crosses split |
| 5 | Code | Count train transitions in integer matrix (V,V) using np.add.at | Total count equals number of train pairs |
| 6 | Code | Add Laplace smoothing alpha=1 and normalise each row | Every row sums to 1 |
| 7 | Code | Calculate validation NLL as mean(-log(P[x_val,y_val])) | Finite |
| 8 | Code | Calculate uniform-vocabulary baseline NLL | Equals log(V) |
| 9 | Code | Sample next characters from one probability row using seeded RNG | IDs in vocabulary |
| 10 | Code | Generate a short sequence from a starting character | Length and seed controlled |
| 11 | Markdown | Explain one-character context limitation | Learner explains why longer context is needed |

Experiments: alpha=0 versus alpha=1; train versus validation NLL; multiple start characters.

Completion: vocabulary, split, transition matrix and held-out NLL correct.

## Notebook 09: Tokenization from Scratch

- Target implementation time: 1 hour 30 minutes.
- Objective: implement character tokenisation and a minimal byte-level BPE trainer/encoder/decoder.
- Framework: Python.
- Resource: [Karpathy GPT Tokenizer lecture](https://www.youtube.com/watch?v=zduSFxRajkE): 14:56 Unicode, 18:15 UTF-8, 23:50 BPE walkthrough, 28:35 pair counts, 30:36 merges, 34:58 training loop, 42:47 decode, 48:21 encode. [minbpe](https://github.com/karpathy/minbpe) is inspect-after-attempt reference.

Scope limitation: use UTF-8 bytes and BPE merges, but omit regex pre-tokenisation and production special-token handling. Merges may cross word boundaries; do not claim GPT-4/tiktoken compatibility.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Define vocabulary, token IDs, encode/decode and BPE merge rank | Distinguish ID from token bytes |
| 2 | Code | Import collections/counter utilities | Imports succeed |
| 3 | Code | Compare Python characters, Unicode code points and UTF-8 bytes | Byte count may differ from character count |
| 4 | Code | Build character stoi/itos and encode/decode functions | Exact round-trip |
| 5 | Code | Encode the exact toy corpus low low lower lowest into UTF-8 byte IDs 0–255 | All IDs in range |
| 6 | Code | Count adjacent integer-token pairs | Hand-built pair-count test passes |
| 7 | Code | Implement merge_pair scanning left-to-right and merging non-overlapping pair occurrences | Toy merge result exact |
| 8 | Code | Train BPE: initialise byte vocabulary; count pairs; choose max frequency; tie-break lexicographically; merge all occurrences; store merge and token bytes; stop after target merges/no pairs | Deterministic merge list |
| 9 | Code | Encode: bytes → apply learned merges in ascending merge-rank order → token IDs | All IDs exist |
| 10 | Code | Decode IDs by concatenating stored byte sequences and UTF-8 decoding | Exact round-trip for valid UTF-8 |
| 11 | Code | Compare sequence lengths before/after BPE | Compression ratio reported |
| 12 | Code | Test empty text, repeated pairs, Unicode and invalid IDs | Tests pass or documented exception |
| 13 | Markdown | Explain missing pre-tokenisation and special-token handling | Limitations clear |

Experiments: two merge counts; prose/code/whitespace/non-English token counts; compare with minbpe after independent attempt.

Completion: deterministic BPE, supported UTF-8 round-trip and limitations understood.

## Notebook 10: Token Embeddings

- Target implementation time: 45 minutes.
- Objective: map token IDs to trainable vectors and add learned positional vectors.
- Framework: PyTorch.

Fixed dimensions: vocabulary V=12, batch B=2, sequence T=4, embedding C=8, token IDs shape (2,4).

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Explain discrete IDs versus vectors; random initial vectors have no guaranteed semantic meaning | No semantic claim about random values |
| 2 | Code | Import torch and nn; set seed | Reproducible |
| 3 | Code | Define token_ids shape (2,4), values 0–11 | Range assertion |
| 4 | Code | Create nn.Embedding(12,8) | Weight shape (12,8) |
| 5 | Code | Lookup token embeddings | Shape (2,4,8) |
| 6 | Code | Show repeated ID retrieves same row before positions are added | Exact equality |
| 7 | Code | Create nn.Embedding(8,8) for positions; position IDs 0–3 | Positional tensor (4,8) |
| 8 | Code | Add token and position embeddings using broadcasting | Combined shape (2,4,8) |
| 9 | Code | Use tokens=[[1,2,3,4],[2,3,4,5]]; define input_ids=tokens[:,:-1], targets=tokens[:,1:]; embed input_ids with position IDs 0–2; apply nn.Linear(8,12); calculate CE over logits.reshape(-1,12) and targets.reshape(-1) and call backward | Input embeddings (2,3,8), logits (2,3,12), scalar finite loss and nonzero embedding gradients |
| 10 | Markdown | Explain which tensors are parameters and how training updates embeddings | Distinguish lookup from learning |

Completion: correct dimensions and explanation of trainable embeddings.

## Notebook 11: Attention from Scratch

- Target implementation time: 2 hours.
- Objective: implement causal scaled dot-product self-attention with explicit batch/head dimensions.
- Framework: NumPy.
- Resources: [Karpathy GPT walkthrough](https://www.youtube.com/watch?v=kCc8FmEb1nY) and [Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/). The latter explains the original encoder-decoder Transformer visually; this notebook implements causal decoder self-attention.

Shape contract:
- B=2, T=4, C=8, H=4.
- X=(B,T,C)=(2,4,8)
- Wq/Wk/Wv=(C,H)=(8,4)
- Q/K/V=(B,T,H)=(2,4,4)
- Scores/weights=(B,T,T)=(2,4,4)
- Output=(B,T,H)=(2,4,4)

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Explain Q/K/V projections, score matrix and value aggregation; define B,T,C,H | Shape contract explicit |
| 2 | Code | Import NumPy; set RNG seed | Reproducible |
| 3 | Code | Create X from seeded normal distribution, shape (2,4,8) | Shape correct |
| 4 | Code | Create Wq,Wk,Wv shape (8,4) | Projection shapes correct |
| 5 | Code | Calculate Q=X@Wq, K=X@Wk, V=X@Wv | Each (2,4,4) |
| 6 | Code | Calculate scores = Q @ K.transpose(0,2,1) | (2,4,4) |
| 7 | Code | Scale scores by sqrt(H) | Shape unchanged |
| 8 | Code | Create boolean upper-triangular mask with diagonal offset 1 | Shape (4,4) |
| 9 | Code | Broadcast mask over batch; replace future scores with -inf | Future scores masked |
| 10 | Code | Stable row softmax over last axis | Each row sums to 1; future weights zero |
| 11 | Code | Calculate output=weights@V | (2,4,4) |
| 12 | Code | Assert future weights zero and allowed rows sum to 1 | Causal and normalisation tests pass |
| 13 | Code | Perturb only final input token and recompute | Outputs at earlier positions 0–2 unchanged within tolerance |
| 14 | Markdown | Explain why causal masking is needed for next-token training | No-future-token constraint understood |

Experiments: remove mask; change H; change T; compare batches.

Completion: shapes, stable softmax, mask and causal-invariance tests pass.

## Notebook 12: Transformer Block

- Notebook path: experiments/03-transformers/transformer_block.ipynb.
- Reusable source path: experiments/03-transformers/transformer_components.py.
- Target implementation time: 2 hours.
- Objective: implement a small pre-LayerNorm decoder block with multi-head causal attention, residual connections and feed-forward network.
- Framework: PyTorch.
- Prerequisites: Notebook 11; tensor reshape/transpose.

Fixed config:
- B=2,T=4,C=32; heads=4; head_dim=8; FFN width=128.
- Pre-LN structure: x = x + attention(LayerNorm(x)); then x = x + feed_forward(LayerNorm(x)).
- No dropout in the first implementation, to keep tests deterministic.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Draw pre-LN decoder block and state dimensions | Norm order unambiguous |
| 2 | Code | Import torch, nn and functional; set seed/config | head_dim=C/heads=8 |
| 3 | Code | Create x shape (2,4,32) | Shape assertion |
| 4 | Code | Implement QKV linear projection C→3C; reshape/permute to (B,heads,T,head_dim) | Q/K/V shape (2,4,4,8) |
| 5 | Code | Calculate scaled scores Q@K.transpose(-2,-1)/sqrt(head_dim) | (2,4,4,4) |
| 6 | Code | Apply upper-triangular causal mask before softmax | Future probabilities zero |
| 7 | Code | Multiply weights by V; transpose/reshape to (B,T,C); apply output projection | (2,4,32) |
| 8 | Code | Implement FFN Linear(32,128) → GELU → Linear(128,32) | (2,4,32) |
| 9 | Code | Implement LayerNorm and pre-LN residual block | Input/output (2,4,32) |
| 10 | Code | Run forward pass and assert finite output | No NaN/Inf |
| 11 | Code | In eval mode, perturb final token input and compare earlier outputs | Earlier positions unchanged within tolerance |
| 12 | Code/test | Import CausalSelfAttention, FeedForward and TransformerBlock from the canonical sibling transformer_components.py source; run clean-kernel shape, finite-value and causality tests | Import succeeds; expected shapes and tests pass |
| 13 | Markdown | Explain attention, FFN, residual and LayerNorm roles | Learner describes data flow |

Experiments: one versus four heads; FFN width 2C versus 4C; optional pre-LN versus post-LN comparison.

Completion: correct dimensions, causal property, residuals, LayerNorm and FFN.

## Notebook 13: Autoregressive Generation

- Target implementation time: 1 hour.
- Objective: turn next-token logits into sequences using greedy, temperature, top-k and top-p.
- Framework: PyTorch for tensor operations; start with toy logits.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | Explain logits, probability distribution, decoding and stop conditions | Input/output of a generation step defined |
| 2 | Code | Define toy logits for vocabulary size 5: [1.0,2.0,0.5,0.1,-1.0] | Shape (5,) |
| 3 | Code | Implement stable softmax | Probabilities sum to 1 |
| 4 | Code | Implement greedy argmax | Token ID 1 |
| 5 | Code | Implement temperature softmax(logits/T), rejecting T≤0 | Lower T sharpens distribution |
| 6 | Code | Implement top-k by setting all but k largest logits to -inf before softmax | At most k nonzero probabilities |
| 7 | Code | Implement top-p: sort probabilities; retain the smallest descending prefix whose cumulative mass reaches p; always retain the highest-probability token | Remaining probabilities renormalise to 1 |
| 8 | Code | Implement seeded sampling with torch.multinomial | Reproducible with fixed generator |
| 9 | Code | Implement generation loop accepting a model callable returning next-token logits | Appends one token each step |
| 10 | Code | Crop context to model block size before every forward call; select final-position logits | Model input never exceeds block size |
| 11 | Code | Stop at EOS when an eos_token_id is configured, otherwise stop at max_new_tokens | Both configured-EOS and no-EOS cases terminate correctly |
| 12 | Code | Compare greedy, temperature, top-k and top-p on fixed logits and multiple seeds | Differences recorded, not judged from one sample |
| 13 | Markdown | Explain sequential generation versus parallel processing of positions during training | Distinction explained |

Experiments: temperature 0.5/1.0/1.5; top-k 1/3/5; top-p 0.7/0.9; EOS/max token checks.

Completion: valid distributions; IDs in range; context and stopping rules enforced.

## Notebook 14: Tiny GPT End to End

- Target implementation time: 2 hours for guided integration; further training/experiments optional.
- Objective: connect tokenisation, data batches, decoder-only Transformer, loss, optimisation and autoregressive generation.
- Framework: PyTorch.
- Resource: [Karpathy — Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY). The author recommends earlier Makemore material for comfort with autoregressive language modelling and PyTorch tensors.
- Scope: educational character-level GPT, not production LLM.

Fixed small config:
- Tiny Shakespeare text from https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt; record exact download URL, file size and SHA-256 checksum.
- Character vocabulary.
- First 90% train, final 10% validation.
- B=16, block_size=64, C=64, n_heads=4, n_layers=2, dropout=0.
- Optimiser: AdamW with learning_rate=3e-4; max_iters=300; eval_interval=100; eval_iters=10; batch_size=16; block_size=64.
- First run: 300 training iterations to validate the path; increase only if runtime allows.
- MPS if available, otherwise CPU. Record device/time.
- Implement the reusable CausalSelfAttention, FeedForward and TransformerBlock classes in experiments/03-transformers/transformer_components.py as the canonical source. Notebook 12 imports and tests them; Notebook 14 imports the same classes. Do not depend on Notebook 12 having been run in the same kernel.

| Cell | Type | Exact content and operation | Expected result / test |
|---:|---|---|---|
| 1 | Markdown | State scope, data provenance, config and compute limits | No general-purpose model claim |
| 2 | Code | Import torch/NumPy/urllib/pathlib; set seeds; detect device | Device recorded |
| 3 | Code | Download/load the exact Tiny Shakespeare raw file URL above; record URL, byte size and SHA-256 checksum | Non-empty text; checksum is a 64-character hex digest |
| 4 | Code | Build character vocabulary and encode/decode | Exact round-trip |
| 5 | Code | Split encoded tokens at 90% boundary | Train/validation segments disjoint by index |
| 6 | Code | Implement batch sampler: draw start indices uniformly from [0, len(data)-block_size); set x[b]=data[i:i+block_size] and y[b]=data[i+1:i+block_size+1] | x,y shapes (B,T); every target is the next token; no out-of-range slice |
| 7 | Code | Define bigram baseline and evaluate train/validation loss | Baseline finite |
| 8 | Code | Define configuration constants V, block_size=64, C=64, n_heads=4, n_layers=2; assert C is divisible by n_heads and block_size is at least T | Configuration checks pass |
| 9 | Code | Define TinyGPT(nn.Module): token embedding, learned positional embedding, ModuleList of n_layers imported TransformerBlock instances, final LayerNorm and linear lm_head. Forward: token IDs (B,T) → summed embeddings → blocks → final norm → logits | Logits shape (B,T,V); no cross-token future leakage |
| 10 | Code | Implement cross-entropy over logits.reshape(B*T,V) and targets.reshape(B*T) | Scalar finite loss |
| 11 | Code | Implement estimate_loss using eval mode and no_grad over fixed batches | Train/validation estimates |
| 12 | Code | Run forward/backward; inspect one parameter gradient | Gradient exists and is finite |
| 13 | Code | Create AdamW(model.parameters(), lr=3e-4); for each iteration call model.train(), get a training batch, zero_grad(set_to_none=True), forward, calculate loss, call backward() and optimizer.step(); every 100 steps call estimate_loss() in eval/no_grad mode and log results | Training loop runs; loss values finite; model parameters change |
| 14 | Code | Generate characters from a short prompt using Notebook 13 generation logic | Output contains vocabulary characters |
| 15 | Code | Save state_dict/config; reload same architecture | Reloaded logits match within tolerance |
| 16 | Markdown | Compare bigram baseline and GPT validation loss; describe generation and limitations | No invented quality claim |

Experiments: context length; one versus two blocks; baseline versus Transformer on same split; training duration; record runtime/device.

Completion: clean-kernel run; provenance and split recorded; shapes correct; training and generation work; save/load consistency; learner explains full text-to-token-to-logit-to-generation path.

---

## Workload, approval and validation records

The learner-facing study plan is in the [Module 1 README](README.md), with direct links to each published notebook or planned specification.

The workload model, course-design approval checklist, resource provenance and notebook execution evidence are maintained separately in [Module 1 maintainer review](../../docs/maintainers/module-01-design-review.md). Learners do not need to read or complete those records.
