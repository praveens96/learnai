# Module 1 — Resource-to-Concept Map

This is an optional catalogue of resources across the module. For the learning order, follow the lesson pages; they explain what to watch or read at each point.

## How to use this page

Resource types:
- **Implementation walkthrough:** author writes code or links runnable notebooks.
- **Theory/explanation:** explains concepts; does not necessarily teach our exact implementation.
- **Visual intuition:** supports conceptual understanding through diagrams or animation.
- **Official documentation:** authoritative framework/API reference.
- **Source-code reference:** inspect after attempting the independent implementation.
- **Dataset:** data used in a reproducible experiment.

Some later notebooks are still being authored. Their implementation specifications are maintained separately; learners should use the runnable notebooks and lesson pages as they are published. A theory resource is not presented as a coding implementation.

## Start with the learner-facing lessons

The catalogue below is a reference, not the starting point for study. Begin with [Lesson 01](lessons/01-neuron/README.md), which explains why the neuron concepts matter and tells you which resource to use first. Continue to [Lesson 02](lessons/02-forward-propagation/README.md) for layers and forward propagation.

### Primary resources for Lessons 01–02

| Resource | How to use it | Why it is here |
|---|---|---|
| [3Blue1Brown — But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk) | Watch the entire 18-minute video from 0:00 in Lesson 01. Revisit the chapter markers for neurons (02:42), layers (03:35), weights and biases (11:34), and ReLU vs sigmoid (17:03). | Establishes the visual mental model before formulas and code. Do not jump directly to a chapter if you have not watched the opening context. |
| [3Blue1Brown — The Structure of a Neural Network](https://www.3blue1brown.com/lessons/neural-networks/) | Use the written/interactive companion after the full video; focus on Neurons and How Information Passes Between Layers. | Lets learners revisit the diagrams and explore how information flows through layers. |
| [OpenStax — Introduction to Neural Networks, section 7.1](https://openstax.org/books/principles-data-science/pages/7-1-introduction-to-neural-networks) | Read the subsection “Neurons, Weights, Biases, and Activation Functions” and Example 7.1 while studying Lesson 01. Revisit the layer diagram in Lesson 02. | A slower written explanation and worked numerical example. |
| [University of Toronto — Limitations of Linear Models](https://www.teach.cs.toronto.edu/~csc311notes/linear_classification/limitations_of_linear_models.html) | Read alongside the [XOR and hidden-layer deep dive](lessons/02-forward-propagation/hidden-layers-and-xor.md). Focus on why one linear decision boundary cannot represent XOR. | Gives the mathematical motivation for non-linearity and hidden representations. |
| [University of Toronto — Expressiveness of Neural Networks](https://www.teach.cs.toronto.edu/~csc311notes/neural_networks/expressiveness.html) | Read immediately after Limitations of Linear Models and alongside the [XOR and hidden-layer deep dive](lessons/02-forward-propagation/hidden-layers-and-xor.md). Focus on how hidden layers and non-linear activations increase what a network can represent. | Builds on the XOR limitation and explains the expressive role of hidden layers. |
| [Michael Nielsen — How the Backpropagation Algorithm Works](https://neuralnetworksanddeeplearning.com/chap2.html) | Read after the XOR deep dive, especially the derivation of how gradients propagate through a network. | Derives backpropagation using the chain rule rather than presenting the gradients as rules to memorise. |
| [NumPy — matmul](https://numpy.org/doc/stable/reference/generated/numpy.matmul.html) | Optional API reference during Lesson 02, after the lesson explains the shape rules. | Clarifies the matrix multiplication used by the notebook; not a prerequisite reading. |

## Ordered resource-to-concept map

| Order | Resource and type | Concepts mapped | Relevant sections / chapters | What it does not replace |
|---:|---|---|---|---|
| 1 | [Karpathy — Zero to Hero](https://karpathy.ai/zero-to-hero.html) — course index | Overall progression from neural network fundamentals to language models and GPT | Use as the series index; follow Micrograd → Makemore → GPT in that order | Does not supply our exact course schedule or all 14 assignment specifications |
| 2 | [Micrograd lecture](https://www.youtube.com/watch?v=VMj-3S1tku0) — implementation walkthrough | Derivatives, computation graphs, neuron, backpropagation, MLP, loss and manual gradient descent | 00:08:08 single-variable derivative; 00:14:12 multi-input derivative; 00:19:09 Value object; 00:32:10 manual backprop example; 00:52:52 neuron; 01:09:02 backward functions; 01:17:32 whole expression graph; 01:22:28 shared-node backprop bug; 01:27:05 tanh/more ops; 01:39:31 PyTorch comparison; 01:43:55 MLP; 01:51:04 dataset/loss; 01:57:56 parameter collection; 02:01:12 manual gradient descent | Scalar-valued engine; not the same implementation as our vectorised NumPy notebooks |
| 3 | [Micrograd repository](https://github.com/karpathy/micrograd) — source-code reference | Scalar reverse-mode autodiff, operation callbacks, graph traversal and small neural-network abstractions | Read README; inspect engine.py and nn.py; run demo.ipynb after attempting Notebook 05 | Do not copy it wholesale as the assignment; its graph is scalar-valued |
| 4 | [3Blue1Brown — Gradient Descent](https://www.3blue1brown.com/lessons/gradient-descent/) — visual intuition | Loss landscape, parameter changes and iterative optimisation | Use after Notebook 04 and before/alongside Notebook 06 | Not a Python coding tutorial; does not teach how to build Notebook 01 |
| 5 | [PyTorch — Automatic Differentiation with torch.autograd](https://docs.pytorch.org/tutorials/beginner/basics/autogradqs_tutorial.html) — official tutorial | requires_grad, computation graph, grad_fn, backward, leaf gradients and gradient accumulation | Read tensors/functions/computational graph, computing gradients, disabling gradient tracking and graph notes | Does not replace manual derivative/backpropagation work |
| 6 | [Makemore — language modelling lecture](https://www.youtube.com/watch?v=PaCmpygFfXo) — implementation walkthrough | Character bigram counting, conditional probabilities, sampling, NLL, smoothing, neural bigram model and PyTorch training | 00:03:03 dataset; 00:06:24 bigram exploration; 00:09:24 dictionary counts; 00:12:45 2D tensor counts; 00:24:02 sampling; 00:36:17 vectorised normalisation; 00:50:14 NLL; 01:00:50 smoothing; 01:02:57 neural approach; 01:05:26 dataset for neural net; 01:13:53 linear layer; 01:18:46 softmax; 01:35:49 vectorised loss; 01:38:36 backward/update; 01:54:31 neural sampling | The lecture uses its own dataset and PyTorch; our Notebook 08 is a smaller NumPy statistical baseline |
| 7 | [Zero to Hero lecture notebooks](https://github.com/karpathy/nn-zero-to-hero/tree/master/lectures) — runnable source examples | Original notebooks accompanying neural-network and language-modelling lectures | Open the notebook associated with the current video after attempting the corresponding course exercise | Not a substitute for completing our exercises independently |
| 8 | [Karpathy — Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) — implementation walkthrough | Unicode, UTF-8 bytes, BPE pair counting/merging, training, encode/decode, pre-tokenisation and special tokens | 14:56 Unicode code points; 18:15 byte encodings; 23:50 BPE walkthrough; 27:02 implementation starts; 28:35 pair counting; 30:36 pair merge; 34:58 BPE training loop; 42:47 decoding; 48:21 encoding; 57:36 regex pre-tokenisation; 01:18:26 special tokens; 01:25:28 minbpe exercise | Our notebook implements a simplified byte-level BPE without production regex pre-tokenisation or special-token handling |
| 9 | [minbpe repository](https://github.com/karpathy/minbpe) — source-code reference/exercise | Minimal BPE trainer, encoder, decoder and tokenizer variants | Review README and exercise/lecture notes after Notebook 09 attempt | Do not start by copying the full implementation; our exercise intentionally implements a smaller subset |
| 10 | [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — visual explanation | Embeddings, positional encoding, attention, multi-head attention, encoder/decoder structure | Read input embeddings, positional encoding, encoder, decoder and self-attention portions | Explains the original encoder-decoder Transformer; our GPT implementation is decoder-only and causal |
| 11 | [Karpathy — Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) — implementation walkthrough | Data loader, bigram baseline, attention, causal masking, positional encoding, multi-head attention, FFN, residuals, LayerNorm and generation | 00:07:52 data; 00:09:28 tokenisation/split; 00:14:27 data loader; 00:22:11 bigram baseline; 00:42:13 averaging past context; 00:47:11 weighted aggregation; 00:51:54 matrix attention; 00:54:42 softmax; 01:00:18 positional encoding; 01:02:00 self-attention; 01:16:56 scaling; 01:21:59 multi-head; 01:24:25 FFN; 01:26:48 residuals; 01:32:51 LayerNorm; 01:37:49 scaling/dropout; 01:42:39 encoder versus decoder; 01:46:22 nanoGPT walkthrough | The lecture assumes comfort with autoregressive language modelling, tensors and PyTorch nn; it is not the first introduction to these prerequisites |
| 12 | [Tiny Shakespeare dataset](https://github.com/karpathy/char-rnn/blob/master/data/tinyshakespeare/input.txt) — dataset | Character-level corpus for Notebook 14 | Use raw file at https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt; record checksum and split locally | Dataset, not a tutorial; cite its source and record preprocessing |
| 13 | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/) — supplementary structured course | Practical tokenizer/Transformers ecosystem and model usage | Use selected tokenizer and Transformers chapters after the first-principles notebooks | Supplementary reference; not the manual implementation sequence |

## Learning sequence using these resources

Follow the lesson pages first; they explain what to learn and when to use each resource.

1. Start with [Lesson 01 — Understand a Neuron](lessons/01-neuron/README.md). Watch the full 3Blue1Brown neural-network video from the beginning, then use OpenStax for a slower written explanation if needed.
2. Complete [Notebook 01](notebooks/01_neuron_from_scratch.ipynb). It implements the weighted sum, activations and batch calculation from Lesson 01.
3. Move to [Lesson 02 — From One Neuron to a Network](lessons/02-forward-propagation/README.md). Revisit the layer and matrix sections of the same 3Blue1Brown video; do not use chapter timestamps as the first exposure.
4. Complete [Notebook 02](notebooks/02_forward_propagation_numpy.ipynb). It composes neurons into a two-layer forward pass and makes the array dimensions explicit.
5. Read the [Non-Linearity, Hidden Layers and XOR deep dive](lessons/02-forward-propagation/hidden-layers-and-xor.md). Use it to connect the limits of linear classifiers to hidden representations and to preview the chain-rule calculations used in training.
6. Continue with Notebooks 03–07 for loss, derivatives, backpropagation, training and PyTorch autograd. Use the Micrograd lecture and repository at the points specified by those lesson/assignment pages; the lecture's middle timestamps are revision references, not standalone introductions.
6. Learn the bigram language-model objective with Makemore before moving to tokenisation and Transformers; complete Notebook 08.
7. Study the tokenizer video and minbpe exercise for BPE; complete Notebook 09.
8. Learn embeddings and positional information before attention; complete Notebook 10.
9. Use Illustrated Transformer for visual orientation, then the causal-attention chapters of Let's build GPT for decoder-specific details; complete Notebooks 11–12.
10. Use the generation and integration portions of Let's build GPT for Notebooks 13–14.

## Important mapping decisions

- Micrograd is a coding walkthrough for a scalar neuron and reverse-mode autodiff. It is not a NumPy implementation of our first notebook.
- 3Blue1Brown's neural-network primer is the learner-first visual introduction for Lessons 01–02; its Gradient Descent lesson is a separate visual-intuition companion for optimisation. Neither replaces the course-authored implementation guide.
- Makemore introduces bigram language modelling and then a neural version; our Notebook 08 is a deliberately smaller statistical model.
- The tokenizer assignment is byte-level BPE without regex pre-tokenisation; do not claim equivalence to tiktoken or minbpe.
- The Illustrated Transformer shows the original encoder-decoder design. The GPT implementation uses decoder-only causal self-attention.
- Notebook 14 uses the Tiny Shakespeare text file; it is a small educational corpus, not a general language-model training dataset.

## Scope notes

- Micrograd is a coding walkthrough for a scalar neuron and reverse-mode autodiff. It is not a NumPy implementation of our first notebook.
- 3Blue1Brown's neural-network primer is the learner-first visual introduction for Lessons 01–02; its Gradient Descent lesson is a separate visual-intuition companion for optimisation.
- Makemore introduces bigram language modelling and then a neural version; our Notebook 08 is a deliberately smaller statistical model.
- The tokenizer assignment is byte-level BPE without regex pre-tokenisation; do not claim equivalence to tiktoken or minbpe.
- The Illustrated Transformer shows the original encoder-decoder design. The GPT implementation uses decoder-only causal self-attention.
- Notebook 14 uses the Tiny Shakespeare text file; it is a small educational corpus, not a general language-model training dataset.

Use the lesson pages for the recommended learning sequence. This catalogue is optional reference material; learners do not need to read it before starting.
