# Module 1 — Implementation Guide

- Module: Neural Networks and LLM Foundations
- Duration: Weeks 1–2; 40 planned hours
- Status: Cell-level specifications drafted; code has not yet been executed as a complete course.
- Companion documents: [Concept sequence](concept-sequence.md) · [Resources](resources.md)

## How to use this guide

Each notebook is specified as a sequence of cells. The table tells you what to write, what the cell should do and how to validate it. This is an implementation specification, not a claim that all notebooks have already been generated or executed.

Recommended workflow for each notebook:

1. Read the learning objective and prerequisites.
2. Study only the mapped resource sections.
3. Create the notebook with the specified cells.
4. Attempt the implementation before consulting a reference solution.
5. Run the notebook top-to-bottom.
6. Check outputs and assertions.
7. Record observations and answer the understanding questions.
8. Ask for review before moving to the next dependent concept.

## Environment and conventions

Use Python and Jupyter. The initial experiments need NumPy and Matplotlib. PyTorch is introduced when the course reaches autograd and the language-model implementation. Exact package versions should be pinned in the course environment file when the execution environment is validated; this document does not claim a tested lockfile.

Suggested directory:

- experiments/01-neural-networks/
- experiments/02-language-models/
- experiments/03-transformers/

Conventions:
- Use float64 in early NumPy gradient exercises when numerical comparisons benefit from it.
- State tensor/array shapes in Markdown before implementing matrix operations.
- Set random seeds for reproducible demonstrations.
- Distinguish an illustrative hand-set parameter from a parameter learned through training.
- Use tolerances with numerical assertions rather than exact floating-point equality.
- Never report a notebook as tested until it has been run from a clean kernel.

---

# Track B — Day 1 capstone vertical slice

## Project P0 — First Knowledge Assistant vertical slice

- Planned time: approximately 2 hours within Day 1; adjust Week 1 allocation if needed.
- Status: File-level specification only; not implemented or tested.

### Objective

Create a very small application that accepts a question, searches a few local sample documents using simple lexical matching, passes the selected text to a model adapter, and returns an answer with source identifiers.

This is deliberately not advanced RAG. Do not add embeddings, vector databases, agents or complex orchestration on Day 1.

### Proposed files

- apps/knowledge-assistant/api.py — minimal FastAPI endpoint.
- apps/knowledge-assistant/retrieval.py — simple local document selection.
- apps/knowledge-assistant/model_adapter.py — provider-neutral interface and one initial implementation.
- apps/knowledge-assistant/schemas.py — request and response models.
- datasets/sample_documents/ — 3–5 synthetic Markdown documents.
- tests/test_retrieval.py — deterministic retrieval tests.
- README for setup and example request.

### Implementation sequence

1. Create the folders and a README explaining the deliberately limited scope.
2. Add three synthetic documents with distinct topics and source IDs.
3. Define a request schema with a question string.
4. Define a response schema with answer, source IDs and basic execution metadata.
5. Implement a simple lexical scorer such as query-term overlap. Make no claim that this is semantic search.
6. Return the top relevant document snippets and source IDs.
7. Define a model adapter interface that accepts a prompt/context and returns text plus model metadata.
8. Add a local or hosted model implementation only after the chosen runtime is available and configured.
9. Add a FastAPI endpoint that connects retrieval and generation.
10. Add deterministic tests for retrieval and schema behaviour. Mock the model adapter in tests.
11. Run one manual end-to-end request when a model endpoint is configured.
12. Record limitations: lexical retrieval, tiny synthetic corpus, no permission model, no evaluation set and no production security controls.

### Acceptance criteria

- API accepts a non-empty question.
- Retrieval returns deterministic source IDs for known queries.
- Model adapter can be replaced without changing the API contract.
- Response contains the answer and source identifiers.
- Unit tests do not require a live model.
- README clearly labels this as a learning prototype, not production RAG.

---

# Track A — First-principles notebooks

# Week 1 — Neural network foundations

## Notebook 01 — neuron_from_scratch.ipynb

- Objective: implement one neuron's forward calculation for one example and a batch.
- Prerequisites: Python functions, scalar arithmetic, NumPy arrays and dot product.
- Main resource: Karpathy's Micrograd lecture, neuron section; see resources.md.
- Important distinction: this notebook performs forward computation only. It does not train the neuron or compute gradients.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | State objective; define x, w, b, z and activation notation | Reader can distinguish pre-activation from output |
| 2 | Code | Import NumPy | Import succeeds |
| 3 | Code | Define x = [2.0, 3.0], w = [0.5, -0.25], b = 0.1 | x and w both have shape (2,) |
| 4 | Code | Calculate z = dot(x,w) + b | z = 0.35 |
| 5 | Code | Define ReLU and tanh functions | Both accept scalar and NumPy array inputs |
| 6 | Code | Apply activations to z | ReLU(z)=0.35; tanh(z) approximately 0.3363755 |
| 7 | Code | Change first weight to 0.75 | New z = 0.85 |
| 8 | Code | Change bias to 0.4 while keeping x,w fixed | New z = 0.65 |
| 9 | Code | Change x to [1.0, 2.0] while keeping w,b fixed | New z = 0.10 |
| 10 | Code | Define a batch X = [[2,3],[1,2],[-1,4]] and calculate X @ w + b | [0.35, 0.10, -1.40] |
| 11 | Code | Apply ReLU elementwise to batch output | [0.35, 0.10, 0.00] |
| 12 | Code | Add np.isclose and np.allclose assertions | All assertions pass |
| 13 | Markdown | Record three parameter/input experiments and explain the observed changes | Explain weight contribution and bias shift |

### Required experiments

- Change one weight at a time.
- Change bias while keeping inputs and weights fixed.
- Compare ReLU and tanh for positive, negative and zero inputs.
- Add a third input and matching weight.

### Completion criteria

- Notebook runs top-to-bottom.
- Shapes and expected numerical outputs are correct.
- Learner can explain input, weight, bias, pre-activation and activation.
- Learner can extend the neuron to another input feature.
- Learner understands why this is not yet training.

## Notebook 02 — forward_propagation_numpy.ipynb

- Objective: compose neurons into layers and calculate a batched forward pass.
- Prerequisites: Notebook 01; NumPy dot products and array shapes.
- Resource: Karpathy Micrograd lecture for neuron/MLP intuition. The course guide supplies the explicit vectorised NumPy implementation.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Define a network with 2 input features, 3 hidden units and 1 output | Layer dimensions are explicit |
| 2 | Code | Import NumPy and set random seed | Reproducible weights |
| 3 | Code | Create a small batch X with shape (4,2) | Shape assertion passes |
| 4 | Code | Initialise W1 with shape (2,3) and b1 with shape (3,) | Dimensions align for X @ W1 + b1 |
| 5 | Code | Implement affine layer function returning X @ W + b | Output shape is (4,3) |
| 6 | Code | Apply ReLU to hidden layer | Output shape remains (4,3) |
| 7 | Code | Initialise W2 with shape (3,1) and b2 with shape (1,) | Dimensions align |
| 8 | Code | Calculate output layer | Output shape is (4,1) |
| 9 | Code | Wrap the operations in a forward function | Same output as individual steps |
| 10 | Code | Run a single-example input | Output shape is (1,1), not a silently squeezed scalar |
| 11 | Code | Add shape and finite-value assertions | No NaNs or infinities |
| 12 | Markdown | Draw the data flow and record matrix shapes at each stage | Every multiplication is dimensionally justified |

### Required experiments

- Change hidden-unit count from 3 to 5 and adjust matrix shapes.
- Compare ReLU with tanh.
- Show why changing batch size does not require changing weight dimensions.
- Deliberately create a shape mismatch and explain the error.

### Completion criteria

- Forward pass works for single examples and batches.
- Every intermediate shape is documented.
- Learner can derive the dimensions of W1 and W2.

## Notebook 03 — loss_functions.ipynb

- Objective: understand how model predictions are converted into a scalar objective.
- Prerequisites: forward propagation, targets, probability basics.
- Resources: Karpathy Micrograd lecture's loss section; PyTorch autograd tutorial later for framework connection.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Explain prediction, target and loss | Distinguish a prediction from its error |
| 2 | Code | Import NumPy | Import succeeds |
| 3 | Code | Create regression predictions and target values | Shapes match |
| 4 | Code | Implement mean squared error | Hand-computed example matches |
| 5 | Code | Change predictions to be closer to targets | MSE decreases |
| 6 | Code | Create a small multi-class logits example | Shape is (batch, classes) |
| 7 | Code | Implement numerically stable softmax using max subtraction | Probabilities sum to 1 per example |
| 8 | Code | Implement cross-entropy from integer class labels using log-softmax/log-sum-exp | Loss is finite and positive |
| 9 | Code | Compare correct-class high versus low logits | Better correct-class confidence yields lower loss |
| 10 | Code | Compare mean and per-example loss | Mean matches aggregation of per-example values |
| 11 | Code | Add tests for shape and probability invariants | Assertions pass |
| 12 | Markdown | Explain why MSE is common for regression and cross-entropy for classification | Correct conceptual distinction |

### Required experiments

- Plot or tabulate loss as predictions approach targets.
- Change the correct-class logit while keeping other logits fixed.
- Demonstrate why softmax should be stabilised numerically.
- Explain the difference between accuracy and cross-entropy loss.

### Completion criteria

- Correctly implement MSE and multiclass cross-entropy.
- Explain why loss is a training objective, not necessarily the business metric.
- Avoid numerically unstable direct exponentiation.

## Notebook 04 — derivatives_and_gradients.ipynb

- Objective: understand how a scalar output changes when inputs/parameters change.
- Prerequisites: functions, slopes, basic derivatives.
- Resources: Karpathy Micrograd lecture chapters on single-input and multi-input derivatives; 3Blue1Brown gradient descent for visual intuition.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Define derivative as local sensitivity | State what variable changes and what remains fixed |
| 2 | Code | Import NumPy and plotting library | Imports succeed |
| 3 | Code | Define f(x)=x² and evaluate at selected points | Values match hand calculation |
| 4 | Code | Implement analytical derivative for x² | f'(x)=2x |
| 5 | Code | Implement forward finite difference | Approximation approaches analytical derivative as epsilon shrinks, within numerical limits |
| 6 | Code | Implement central finite difference | Usually more accurate for a smooth function at a suitable epsilon |
| 7 | Code | Compare analytical and numerical derivatives over several x values | Error is reported |
| 8 | Code | Define a two-variable function | Inputs and partial derivatives are explicit |
| 9 | Code | Approximate each partial derivative while holding the other input fixed | Results match analytical values within tolerance |
| 10 | Code | Plot a one-dimensional function and tangent at a point | Visual slope matches derivative sign and magnitude |
| 11 | Markdown | Explain gradient as the vector of partial derivatives | Distinguish derivative from gradient |

### Required experiments

- Compare finite differences for multiple epsilon values.
- Show a positive, negative and near-zero derivative.
- Change one variable at a time in a multivariable function.

### Completion criteria

- Derive a simple derivative manually.
- Explain partial derivatives.
- Implement a numerical approximation.
- Recognise numerical precision limitations.

## Notebook 05 — backpropagation_from_scratch.ipynb

- Objective: implement reverse-mode automatic differentiation for a small scalar computation graph and understand how it applies to a neuron.
- Prerequisites: derivatives, chain rule, computational graph.
- Main resource: Karpathy Micrograd lecture from manual backpropagation through MLP; inspect original Micrograd implementation after attempting the exercise.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Define computation graph, local gradient and chain rule | Explain why gradients flow from output to inputs |
| 2 | Code | Import required Python utilities | Imports succeed |
| 3 | Code | Create a Value class holding scalar data and gradient | Initial gradient is zero |
| 4 | Code | Implement addition with local derivative propagation | Derivative of a+b with respect to each input is 1 |
| 5 | Code | Implement multiplication with local derivatives | Derivatives are the other factor |
| 6 | Code | Implement negation, subtraction and scalar power | Local derivatives are correct |
| 7 | Code | Implement tanh or another differentiable activation | Forward value and local derivative agree with calculus |
| 8 | Code | Store parent nodes and backward functions for each operation | Operation graph can be traversed |
| 9 | Code | Implement topological ordering of the graph | Parents are processed before a node's backward contribution |
| 10 | Code | Implement backward traversal from output with initial gradient 1 | Gradients reach leaf nodes |
| 11 | Code | Add gradient accumulation for nodes reused in multiple expressions | Shared-node gradient is the sum of all paths |
| 12 | Code | Test a compound expression with manually derived gradients | Analytical and automatic gradients agree |
| 13 | Code | Compare automatic gradients with finite differences | Values agree within tolerance |
| 14 | Code | Build a single neuron from Value objects | Gradients reach inputs, weights and bias |
| 15 | Markdown | Record graph diagram and gradient explanation | Explain chain rule at each node |

### Required experiments

- Reuse the same Value in two branches and confirm gradients accumulate.
- Compare automatic gradients to finite differences.
- Change the activation and observe the gradient.
- Deliberately omit gradient accumulation and show the failing test.

### Completion criteria

- Backward traversal works for the supported operations.
- Reused nodes accumulate gradients correctly.
- Numerical gradient check passes within a documented tolerance.
- Learner can trace one parameter's gradient through the graph.

## Notebook 06 — training_a_neural_network.ipynb

- Objective: train a small NumPy MLP using forward propagation, a suitable loss, manually computed backpropagation and gradient descent.
- Prerequisites: Notebooks 01–05.
- Resource: Karpathy Micrograd lecture's MLP and optimisation chapters; course guide supplies the batch-oriented training exercise.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | State a small binary classification problem, such as XOR | Inputs and expected targets documented |
| 2 | Code | Import NumPy and set seed | Reproducible setup |
| 3 | Code | Define X and y with explicit shapes | X=(4,2), y=(4,1) |
| 4 | Code | Initialise a 2-hidden-layer or one-hidden-layer MLP with small random weights | Shapes align; no extreme initial values |
| 5 | Code | Implement forward pass and cache intermediate activations | Output shape=(4,1) |
| 6 | Code | Implement sigmoid or logits-based binary cross-entropy with numerical stability | Loss finite |
| 7 | Code | Derive and implement gradients for output layer | Gradient shapes match parameters |
| 8 | Code | Backpropagate through activation and hidden layer | All parameter gradients have matching shapes |
| 9 | Code | Implement one gradient-descent update | Parameters change in direction expected from gradients |
| 10 | Code | Implement training loop with learning rate and epochs | Training loss trends down for a suitable setup |
| 11 | Code | Record loss history and plot it | Plot generated |
| 12 | Code | Evaluate predictions and accuracy on the tiny dataset | Report predictions and accuracy; avoid claiming generalisation from four samples |
| 13 | Code | Add gradient/shape/finite-value assertions | Tests pass |
| 14 | Markdown | Discuss learning rate, convergence and limitations | Explain overfitting and the tiny dataset limitation |

### Required experiments

- Compare at least three learning rates.
- Demonstrate a too-large learning rate.
- Compare different random seeds.
- Record loss and accuracy, and explain why accuracy alone is insufficient.

### Completion criteria

- Training loop updates all parameters.
- Gradients match parameter shapes.
- Loss is finite and generally decreases for the selected configuration.
- Learner can explain each term in the update rule.

## Notebook 07 — pytorch_autograd.ipynb

- Objective: reproduce a small network's forward and backward computations using PyTorch and compare with manual gradients.
- Prerequisites: Notebooks 04–06.
- Resource: official PyTorch Fundamentals of Autograd tutorial.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Explain what autograd should automate | Distinguish model definition from gradient calculation |
| 2 | Code | Import torch and record version/device | Version and available device displayed |
| 3 | Code | Create tensors with requires_grad enabled | Gradient tracking is active |
| 4 | Code | Implement a small forward computation | Output matches NumPy reference |
| 5 | Code | Calculate loss | Scalar loss |
| 6 | Code | Call backward | Gradients populated on leaf parameters |
| 7 | Code | Compare PyTorch gradients with manual or finite-difference gradients | Values agree within tolerance |
| 8 | Code | Zero gradients, perform a new forward/backward pass | No unintended accumulation across steps |
| 9 | Code | Use torch.nn.Linear to represent the same affine layer | Output shape and parameter shapes correct |
| 10 | Code | Use torch.optim.SGD for a single update | Parameters change |
| 11 | Code | Run a short training loop | Loss behaviour consistent with NumPy experiment |
| 12 | Markdown | Explain computation graph, requires_grad, backward and grad | Learner can describe what PyTorch automates |

### Required experiments

- Compare manual and autograd gradients.
- Demonstrate gradient accumulation if gradients are not cleared.
- Inspect parameter shapes in nn.Linear.
- Run on CPU first; MPS is optional and only used after checking availability.

### Completion criteria

- PyTorch outputs and gradients agree with the reference.
- Learner can explain the purpose of requires_grad, backward and zero_grad.
- No claim is made that PyTorch autograd and Micrograd are identical implementations.

---

# Week 2 — Language models and Transformers

## Notebook 08 — bigram_language_model.ipynb

- Objective: understand next-character prediction with a simple statistical bigram baseline.
- Prerequisites: token IDs, probabilities, loss and train/validation split.
- Resource: Karpathy's Makemore lecture; the course page describes its bigram character-level model, training, sampling and negative log likelihood.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Explain next-character prediction | Define context token and target token |
| 2 | Code | Load a small text corpus from a documented source or bundled sample | Text is non-empty |
| 3 | Code | Build sorted character vocabulary and mappings | Encode/decode round trip works |
| 4 | Code | Create input-target pairs for adjacent characters | Pair count is corpus length minus one |
| 5 | Code | Count bigram transitions into a matrix | Matrix dimensions are vocabulary size squared |
| 6 | Code | Convert counts to conditional probabilities with smoothing | Each row sums to 1 |
| 7 | Code | Calculate negative log likelihood on held-out pairs | Loss finite |
| 8 | Code | Sample next characters using conditional probabilities | Generated sequence uses known vocabulary |
| 9 | Code | Compare sampling from a high-frequency row and low-frequency row | Distribution changes with context |
| 10 | Code | Compare with a random/uniform baseline | Report loss difference |
| 11 | Markdown | Explain limitations of a one-character context | No long-range context captured |

### Required experiments

- Compare smoothed and unsmoothed probabilities.
- Compare training and validation loss.
- Generate multiple samples and describe repetitive behaviour.

### Completion criteria

- Correctly maps characters to token IDs.
- Builds a transition matrix with normalised probabilities.
- Calculates held-out negative log likelihood.
- Explains why a bigram model is not a Transformer.

## Notebook 09 — tokenization_from_scratch.ipynb

- Objective: build a simple character tokenizer and a minimal educational BPE trainer/encoder/decoder.
- Prerequisites: Python strings, lists, dictionaries and integer sequences.
- Primary resource: Karpathy's GPT Tokenizer lecture and minbpe repository.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Explain vocabulary, token IDs, encode and decode | Define round-trip invariant |
| 2 | Code | Import collections and required utilities | Imports succeed |
| 3 | Code | Inspect characters, Unicode code points and UTF-8 bytes on sample text | Show that character and byte lengths can differ |
| 4 | Code | Build character vocabulary | Unique characters map bijectively to IDs |
| 5 | Code | Implement character encode/decode | Exact text round trip |
| 6 | Code | Convert sample strings into UTF-8 byte sequences | Every value is in 0–255 |
| 7 | Code | Implement a function counting adjacent token pairs | Known toy pair counts match hand calculation |
| 8 | Code | Implement merging one selected pair | Only the selected adjacent pair is merged |
| 9 | Code | Train a small BPE vocabulary by repeatedly selecting the most frequent pair | Merge table is recorded |
| 10 | Code | Implement BPE encode using the learned merge order | Output IDs belong to learned vocabulary |
| 11 | Code | Implement decode using token byte/string representations | Round trip restores original bytes/text |
| 12 | Code | Compare character and BPE sequence lengths on sample corpus | Compression ratio reported |
| 13 | Code | Add tests for empty input, repeated pairs and Unicode text | Expected edge cases pass |
| 14 | Markdown | Explain why production tokenizers add pre-tokenisation rules and special-token handling | State limitations of simplified BPE |

### Required experiments

- Train with two different target vocabulary sizes.
- Compare token counts for English, code, whitespace and non-English examples.
- Demonstrate that BPE is a learned merge process, not simply splitting on spaces.
- Compare the exercise with minbpe's implementation after the first attempt.

### Completion criteria

- Character encode/decode round-trips.
- BPE merge loop is deterministic for fixed tie-breaking.
- BPE encode/decode round-trips supported inputs.
- Learner explains why a production tokenizer needs more than the minimal exercise.

## Notebook 10 — token_embeddings.ipynb

- Objective: map token IDs to learned vectors and represent positions.
- Prerequisites: token IDs, matrix indexing and vector dimensions.
- Resources: Karpathy GPT walkthrough and Illustrated Transformer input-embedding/positional sections.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Explain discrete token IDs versus dense vector representations | State vocabulary size and embedding dimension |
| 2 | Code | Create a small vocabulary and token ID sequence | IDs are in range |
| 3 | Code | Create an embedding matrix with shape (vocab_size, embedding_dim) | Shape assertion passes |
| 4 | Code | Perform embedding lookup using token IDs | Output shape=(sequence_length, embedding_dim) |
| 5 | Code | Demonstrate that repeated IDs retrieve the same row before training | Exact equality |
| 6 | Code | Create position IDs and positional embedding table | Position vectors have matching embedding dimension |
| 7 | Code | Add token and positional embeddings | Combined shape unchanged |
| 8 | Code | Show that changing token position changes the combined vector | Values differ when positions differ |
| 9 | Code | Optional PyTorch nn.Embedding comparison | Output shape and lookup behaviour match |
| 10 | Markdown | Explain initial random embeddings versus learned embeddings | Do not claim random vectors already encode semantic meaning |

### Required experiments

- Change embedding dimension.
- Change sequence length.
- Compare token-only and token-plus-position representations.
- Explain why embedding values are learned during model training.

### Completion criteria

- Correctly perform embedding lookup.
- Track dimensions and sequence positions.
- Distinguish embedding index from embedding vector.

## Notebook 11 — attention_from_scratch.ipynb

- Objective: implement causal scaled dot-product self-attention with explicit tensor shapes.
- Prerequisites: matrix multiplication, softmax, embeddings and sequence/batch dimensions.
- Main resources: Karpathy GPT walkthrough and Illustrated Transformer. The original Illustrated Transformer is encoder-decoder focused; the implementation here is causal decoder self-attention.

### Shape convention

Use batch B, sequence length T, channel/embedding width C, and head dimension H.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Define self-attention and shape symbols B,T,C,H | Shape contract documented |
| 2 | Code | Import NumPy or PyTorch and set seed | Reproducible setup |
| 3 | Code | Create input X with shape (B,T,C) | Example B=2,T=4,C=8 |
| 4 | Code | Initialise Wq, Wk, Wv with shape (C,H) | Projection dimensions align |
| 5 | Code | Calculate Q=XWq, K=XWk and V=XWv | Each projected tensor is (B,T,H) |
| 6 | Code | Calculate attention scores QK-transpose across sequence positions | Score shape=(B,T,T) |
| 7 | Code | Scale scores by square root of H | Values remain finite |
| 8 | Code | Create lower-triangular causal mask | Future positions are masked |
| 9 | Code | Apply mask with negative infinity before softmax | Masked probabilities become zero |
| 10 | Code | Apply softmax over key positions | Each unmasked query row sums to 1 |
| 11 | Code | Multiply attention weights by V | Output shape=(B,T,H) |
| 12 | Code | Add assertions that future-token attention weights are zero | Causal property passes |
| 13 | Code | Inspect one example's attention weights | Rows show allowed context only |
| 14 | Markdown | Explain Q, K and V using the actual tensor operation | Avoid unsupported anthropomorphic interpretations |

### Required experiments

- Remove causal masking and show future positions can receive attention.
- Change head dimension H and verify scaling.
- Change sequence length T.
- Confirm that attention is computed independently for each batch item.

### Completion criteria

- All tensor shapes are correct.
- Softmax rows normalise.
- Causal mask prevents future-position attention.
- Learner can explain the weighted aggregation.

## Notebook 12 — transformer_block.ipynb

- Objective: combine multi-head causal self-attention with feed-forward layers, residual connections and normalisation.
- Prerequisites: Notebook 11 and tensor reshaping/transposition.
- Resource: Karpathy GPT video chapters for multi-head attention, FFN, residuals and LayerNorm; Illustrated Transformer for visual reinforcement.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Draw a decoder block and define all dimensions | Flow and shapes documented |
| 2 | Code | Import framework modules and define configuration | Small reproducible configuration |
| 3 | Code | Implement one attention head using Notebook 11 logic | Output shape=(B,T,head_dim) |
| 4 | Code | Implement multiple heads and concatenate outputs | Concatenated width equals configured embedding width |
| 5 | Code | Apply output projection | Output shape=(B,T,C) |
| 6 | Code | Implement a position-wise feed-forward network | Shape returns to C |
| 7 | Code | Implement residual connections | Sequence shape preserved |
| 8 | Code | Implement LayerNorm over embedding dimension | Normalised output shape preserved |
| 9 | Code | Compose attention and FFN into a block | Input and output shapes match |
| 10 | Code | Add causal-mask test through the block | No future-token information path through attention |
| 11 | Code | Add parameter-count and shape reporting | Counts are finite and reproducible |
| 12 | Markdown | Explain multi-head attention, residual path, normalisation and FFN roles | Learner can explain each component |

### Required experiments

- Compare one head with multiple heads.
- Remove residual connection in an experimental copy and observe optimisation implications; do not claim a universal outcome from a tiny test.
- Compare pre-norm and post-norm only as an extension.
- Change feed-forward hidden width and parameter count.

### Completion criteria

- Transformer block has the required subcomponents.
- All dimensions align.
- Causal property is preserved.
- Learner can describe the data flow through the block.

## Notebook 13 — autoregressive_generation.ipynb

- Objective: turn model logits into a sequence one token at a time.
- Prerequisites: token vocabulary, next-token model output, softmax and causal context.
- Resource: Karpathy GPT walkthrough generation section; Hugging Face generation documentation is supplementary when later using pretrained models.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | Explain autoregressive loop and stopping criteria | State model input and next-token output |
| 2 | Code | Create a deterministic toy vocabulary and logits | Shape=(vocab_size,) |
| 3 | Code | Implement stable softmax | Probabilities sum to 1 |
| 4 | Code | Implement greedy decoding | Selects the maximum-logit token |
| 5 | Code | Implement temperature scaling | Temperature changes distribution sharpness |
| 6 | Code | Implement top-k filtering | Only up to k candidate tokens remain possible |
| 7 | Code | Implement multinomial sampling with a seed | Reproducible sample for fixed seed |
| 8 | Code | Implement the generation loop: context → logits → sampling → append | Sequence grows by one token each iteration |
| 9 | Code | Add context-window cropping | Model input never exceeds configured block size |
| 10 | Code | Add maximum token count and optional end-of-sequence stopping | Generation terminates |
| 11 | Code | Compare greedy, temperature and top-k outputs | Differences are recorded, not judged on one sample |
| 12 | Markdown | Explain why generation is sequential even though the model processes a context in parallel | Learner can distinguish training batch computation from generation loop |

### Required experiments

- Temperature below 1, equal to 1 and above 1.
- Greedy versus sampled generation.
- Different top-k settings.
- Verify maximum context and stopping behaviour.

### Completion criteria

- Generation loop is deterministic with fixed seed and toy logits.
- Token IDs remain valid.
- Context and stopping conditions are enforced.
- Learner explains the role of logits and sampling.

## Notebook 14 — tiny_gpt_end_to_end.ipynb

- Objective: integrate tokenisation, data loading, decoder-only Transformer, loss, optimisation and autoregressive generation.
- Prerequisites: Notebooks 08–13.
- Main resource: Karpathy's "Let's build GPT" lecture and its associated educational notebook/repository.
- Scope: a small character-level model on a small corpus, not a performant general-purpose LLM.

### Cell plan

| Cell | Type | Purpose and implementation | Validation / expected result |
|---:|---|---|---|
| 1 | Markdown | State scope, dataset provenance, compute assumptions and limitations | Learner understands this is educational scale |
| 2 | Code | Import PyTorch, NumPy and utility libraries; set seeds and device | Device availability recorded |
| 3 | Code | Load a small text corpus and inspect it | Text non-empty; source documented |
| 4 | Code | Build character vocabulary and encode/decode helpers | Text round trip succeeds |
| 5 | Code | Split token IDs into train and validation portions | No accidental overlap at split boundary |
| 6 | Code | Create batch sampler for input-target windows | x and y shapes=(batch, block_size) |
| 7 | Code | Implement and train a bigram baseline | Baseline train/validation loss recorded |
| 8 | Code | Define token and positional embeddings | Input representation shape=(B,T,C) |
| 9 | Code | Implement causal multi-head self-attention | Output shape=(B,T,C) |
| 10 | Code | Implement Transformer block with FFN, residuals and normalisation | Input/output shape preserved |
| 11 | Code | Stack a small number of blocks and define language-model head | Logits shape=(B,T,vocab_size) |
| 12 | Code | Implement cross-entropy loss over flattened batch/time dimensions | Loss finite |
| 13 | Code | Add evaluation function using no-gradient context | Train and validation loss recorded |
| 14 | Code | Implement optimiser and training loop | Training loss trends down for suitable settings |
| 15 | Code | Compare Transformer against bigram baseline | Same dataset and split; compare validation loss |
| 16 | Code | Implement autoregressive generation using learned model | Generated text uses vocabulary |
| 17 | Code | Save minimal model configuration and weights | Reload reproduces logits within tolerance |
| 18 | Markdown | Explain model limitations, compute used, observed quality and next learning questions | Results are reproducible and honestly described |

### Required experiments

- Change context length.
- Change embedding dimension or number of heads.
- Compare bigram baseline and Transformer on the same held-out split.
- Change training steps and inspect train/validation loss.
- Generate several samples from fixed prompts.
- Record runtime and device used.

### Completion criteria

- Notebook runs from clean kernel on the declared environment.
- Data split, training and evaluation are reproducible.
- Model outputs have correct shapes.
- Loss and generation execute.
- Learner can explain the end-to-end path from characters to next-character probabilities.
- Limitations and compute costs are documented.

---

# Module 1 final review questions

Before marking Module 1 approved, review these questions:

1. Does the concept order feel coherent and sufficiently deep for your background?
2. Is the balance between manual NumPy implementation and PyTorch appropriate?
3. Is the character-level tiny GPT a sufficient first model, or should we include a subword-token GPT as an extension?
4. Is the two-week workload realistic given that Day 1 also starts the Knowledge Assistant?
5. Are any exercises redundant or missing?

## Provenance and validation state

- Resource descriptions and source mappings are based on the linked upstream pages and lecture descriptions listed in resources.md.
- The cell plans and acceptance criteria are original course specifications.
- The notebooks themselves have not yet been created and executed as a complete module.
- Exact dependency versions, notebook outputs and runtime claims remain pending execution validation.
