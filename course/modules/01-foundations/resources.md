# Module 1 — Resource-to-Concept Map

Status: Resource candidates checked against their public source pages on 2026-12-25. This is not module approval; individual sections still need to be followed during study and implementation.

## How to read this page

Resource types:
- **Implementation walkthrough:** the author builds code during the lesson or provides runnable notebooks.
- **Theory / explanation:** explains mechanisms; does not necessarily teach our exact implementation.
- **Visual intuition:** builds conceptual understanding through visual explanation.
- **Official documentation:** authoritative reference for framework behaviour and APIs.
- **Source-code reference:** useful for inspection after attempting an independent implementation.

Every coding assignment also has a course-authored implementation specification in [implementation-guide.md](implementation-guide.md). A conceptual resource is never treated as a substitute for those instructions.

## Ordered resource map

| Learning order | Resource and type | Concepts it supports | Exact focus | What it does not replace |
|---:|---|---|---|---|
| 1 | [Karpathy — Zero to Hero](https://karpathy.ai/zero-to-hero.html) — course index and guided coding lectures | Neurons, backpropagation, language modelling, MLPs, gradients and GPT | Follow the Micrograd lecture first, then Makemore, then the GPT lecture only after the prerequisites | Our explicit NumPy notebook steps and acceptance tests |
| 2 | [Micrograd lecture](https://www.youtube.com/watch?v=VMj-3S1tku0) — implementation walkthrough | Derivatives, computational graphs, neuron, backpropagation, MLP, loss and optimisation | Chapters: 00:08:08 single-variable derivative; 00:14:12 multi-input derivative; 00:19:09 Value object; 00:32:10 manual backprop; 00:52:52 neuron; 01:09:02 backward operations; 01:17:32 whole graph; 01:39:31 PyTorch comparison; 01:43:55 MLP; 01:51:04 loss; 02:01:12 gradient descent | It uses a scalar autograd engine and its own teaching sequence; it is not the same as our vectorised NumPy notebooks |
| 3 | [Micrograd repository](https://github.com/karpathy/micrograd) — source-code reference | Value object, local derivatives, backward graph, MLP abstraction | Inspect after trying Notebook 05; compare operation functions and the demo notebook | Do not copy the repository wholesale as the assignment solution |
| 4 | [3Blue1Brown — Gradient Descent](https://www.3blue1brown.com/lessons/gradient-descent/) — visual intuition | Cost landscape and iterative parameter optimisation | Use after derivatives and before/alongside Notebook 06 | It does not teach how to implement Notebook 01 or a NumPy neuron |
| 5 | [PyTorch — Fundamentals of Autograd](https://docs.pytorch.org/tutorials/beginner/introyt/autogradyt_tutorial.html) — official tutorial | Tensors, autograd, dynamic computation graph, backward pass and training | Read Introduction, Tensors, Autograd, Building Models and Training Models after manual backprop | Does not replace manual derivative or backpropagation exercises |
| 6 | [Makemore lecture](https://www.youtube.com/watch?v=PaCmpygFfXo) — implementation walkthrough | Bigram character language model, tensors, training, sampling and negative log likelihood | Follow after Week 1; use the lecture's bigram baseline before moving to attention | Does not cover BPE tokenisation or modern Transformer architecture |
| 7 | [Zero to Hero lecture notebooks](https://github.com/karpathy/nn-zero-to-hero/tree/master/lectures) — runnable examples | Original course code for Micrograd and Makemore | Inspect the notebook associated with the current lecture; run it separately from our course notebooks | Not a substitute for completing our exercises independently |
| 8 | [Karpathy — GPT Tokenizer](https://www.youtube.com/watch?v=zduSFxRajkE) — implementation walkthrough | Unicode, byte encoding, BPE, vocabulary, encode/decode and special tokens | Chapters: 14:56 Unicode code points; 18:15 byte encodings; 23:50 BPE walkthrough; 27:02 implementation starts; 28:35 pair counts; 30:36 pair merge; 34:58 training loop; 42:47 decoding; 48:21 encoding; 57:36 regex pre-tokenisation; 01:18:15 special tokens; 01:25:28 minbpe exercise | We implement a deliberately smaller BPE exercise; production tokenizer parity is not an expected outcome |
| 9 | [minbpe repository](https://github.com/karpathy/minbpe) — source-code reference and exercise | Minimal BPE implementation, training and encoding/decoding | Review the README, lecture.md, exercise.md and implementation after attempting Notebook 09 | Do not start by copying the complete production-like implementation |
| 10 | [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — visual explanation | Embeddings, positional encoding, encoder/decoder, attention and multi-head attention | Read the input embedding, positional encoding, encoder, decoder and attention sections | It explains the original encoder-decoder Transformer; our GPT implementation is decoder-only and causal |
| 11 | [Karpathy — Let's build GPT](https://www.youtube.com/watch?v=kCc8FmEb1nY) — implementation walkthrough | Bigram baseline, data loader, self-attention, masking, multi-head attention, FFN, residuals, LayerNorm and generation | Chapters: 00:07:52 data; 00:09:28 tokenisation and split; 00:14:27 data loader; 00:22:11 bigram baseline; 00:42:13 attention intuition; 00:47:11 matrix attention; 00:54:42 softmax; 01:00:18 positional encoding; 01:02:00 self-attention; 01:16:56 scaling; 01:21:59 multi-head; 01:24:25 FFN; 01:26:48 residuals; 01:32:51 LayerNorm; 01:42:39 encoder versus decoder | The lecture assumes earlier tensor and language-modelling familiarity; do not use it as the first introduction to all concepts |
| 12 | [Hugging Face LLM Course](https://huggingface.co/learn/llm-course/) — structured supplementary course | Tokenizers, Transformers library, models and practical ecosystem | Use selected early chapters after first-principles exercises to map concepts to library APIs | Supplementary; not the core manual implementation sequence |

## Resource verification notes

### Checked source facts

- Karpathy's course page identifies Zero to Hero as a code-building course and lists Micrograd, Makemore and later language-model lessons in sequence.
- The Micrograd video description includes chapter markers for derivatives, a neuron, backward operations, MLP, loss and manual gradient descent.
- The PyTorch Autograd tutorial describes dynamic computation graphs and gradient computation.
- The tokenizer video description contains chapters for BPE pair counting, merging, encoding and decoding.
- The Illustrated Transformer describes the original encoder-decoder Transformer and explicitly presents its components visually.
- The GPT lecture description and chapter list cover data loading, bigram baseline, self-attention, causal masking, multi-head attention, feed-forward layers, residual connections, LayerNorm and generation.

### Mapping decisions

- Micrograd is the main coding walkthrough for the neuron/backpropagation concepts. Our Notebook 01 is a simpler NumPy forward-only exercise, so the course guide supplies the actual steps.
- 3Blue1Brown is only a visual companion for gradient descent. It is not linked as the implementation source for the neuron.
- The Illustrated Transformer is used for intuition. The causal decoder-specific implementation is taught through the GPT walkthrough and Notebook 11.
- The tokenizer lecture and minbpe source are used for BPE. The assignment intentionally implements a smaller educational version.
- PyTorch Autograd comes after manual differentiation so the framework is understood as an abstraction over gradient computation.

## Verification status

| Resource | Source page checked | Relevant content checked | Status |
|---|---|---|---|
| Karpathy Zero to Hero | Yes | Course sequence and descriptions | Verified for course scope |
| Micrograd lecture | Yes | Video description and chapter list | Verified for mapped topics |
| Micrograd repository | Yes | Repository description and files | Verified as source reference |
| 3Blue1Brown Gradient Descent | Yes | Lesson purpose and content | Verified as visual intuition |
| PyTorch Autograd | Yes | Official tutorial sections and explanation | Verified for mapped topics |
| Makemore lecture | Course page | Course-page description; individual chapter details not listed here | Partially verified |
| Zero to Hero notebooks | Repository page | Repository states that lecture notebooks are provided | Verified as notebook collection |
| GPT Tokenizer lecture | Yes | Video description and chapter list | Verified for mapped topics |
| minbpe repository | Yes | Repository description, exercise and lecture files | Verified as implementation reference |
| Illustrated Transformer | Yes | Article sections and encoder-decoder scope | Verified for visual explanation |
| Let's build GPT | Yes | Video description and chapter list | Verified for mapped topics |
| Hugging Face LLM Course | Yes | Course landing page | Partially verified for specific chapter mapping |

Last checked: 2026-12-25. Recheck version-sensitive library documentation when implementing. This table records source inspection, not proof that every learner exercise has been run.
