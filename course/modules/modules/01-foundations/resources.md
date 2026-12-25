# Module 1 — Resource Map

Status: Draft. Recheck source content and exact sections before module approval.

| Resource | Type | Concepts mapped | How to use it | Limitation |
|---|---|---|---|---|
| [Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) | Guided coding lecture and course index | Neuron, computational graph, derivatives, backpropagation, MLP, language modelling and GPT | Primary guided path. Follow the lecture and associated notebooks in the concept order in README.md. Pause and implement rather than passively watch. | The course's own notebooks are not identical to our 14 course assignments. Our assignment briefs define the expected work. |
| [Micrograd repository](https://github.com/karpathy/micrograd) | Educational source code | Reverse-mode automatic differentiation and a small MLP | Inspect Value objects, operations, backward functions and the demo after attempting manual gradients. | Micrograd is a compact autodiff library, not the required NumPy neuron notebook. |
| [3Blue1Brown — Gradient Descent](https://www.3blue1brown.com/lessons/gradient-descent) | Visual intuition | Cost/loss landscape and parameter updates | Use after understanding a neuron and before or alongside gradient descent. | It is not a Python implementation walkthrough and does not teach how to build the neuron notebook. |
| [PyTorch — Fundamentals of Autograd](https://docs.pytorch.org/tutorials/beginner/introyt/autogradyt_tutorial.html) | Official framework tutorial | Dynamic computation graph and automatic gradient calculation | Study after manually implementing derivatives and backpropagation. Compare manual operations with tensor operations and backward(). | Does not replace first-principles gradient implementation. |
| [Karpathy — Makemore / Zero to Hero](https://karpathy.ai/zero-to-hero.html) | Guided coding lecture | Bigram model, tensor operations, loss, training and sampling | Use after Week 1 to learn the language-modelling objective before transformer architecture. | Do not jump directly to transformer material before understanding the language-model baseline. |
| [Karpathy — Let's build the GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) | Guided implementation lecture | Unicode, BPE, vocabulary, encode/decode and special tokens | Follow the tokenizer implementation and relate each step to assignment 09. | The lecture is longer than our required exercise; use relevant sections and notebook steps. |
| [minBPE repository](https://github.com/karpathy/minbpe) | Educational implementation | Byte-pair encoding implementation | Inspect after implementing a simplified BPE exercise. | Do not begin by copying the full implementation; first understand pair counting and merges. |
| [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) | Visual explanation | Embeddings, Q/K/V, attention, multi-head attention and transformer architecture | Read after tokenisation and embeddings, before writing attention. | Explains the original encoder-decoder transformer; our GPT exercise is decoder-only and causal. |
| [Karpathy — Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) | Guided coding walkthrough | Bigram baseline, self-attention, positional encoding, transformer blocks and generation | Follow after attention fundamentals; implement the corresponding components in our own notebook sequence. | Requires comfort with PyTorch tensors and earlier language-modelling concepts. |
| [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/) | Structured supplementary course | Tokenizers, transformer ecosystem, model loading and usage | Use selected chapters as a bridge from first principles to practical libraries. | Supplementary; it does not replace the manual exercises. |

## Resource-use order

1. Start with the Karpathy neural-network lecture and the first neuron assignment.
2. Use Micrograd to inspect how a tiny autodiff engine is implemented.
3. Use 3Blue1Brown for visual intuition when the topic reaches gradient descent.
4. Implement manual gradients before reading PyTorch Autograd.
5. Learn a bigram language model before moving to transformers.
6. Learn token IDs and embeddings before attention.
7. Use The Illustrated Transformer to build visual intuition, then implement causal decoder attention.
8. Finish by connecting the components through the GPT walkthrough and tiny GPT assignment.

## Verification policy

Do not publish exact video timestamps until the source chapter list or video content has been checked. Do not label an upstream resource as verified merely because its URL is known. For every assignment, provide original implementation details when the linked resource does not teach the exact required exercise.
