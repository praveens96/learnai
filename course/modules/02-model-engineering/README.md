# Module 2 — Model Engineering and Selection

- Weeks: 3–4
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Understand model architectures, inspect checkpoints, reason about memory and precision, compare quantised models, perform a small parameter-efficient fine-tuning exercise and select models using evidence.

## Week 3 — Model structure and representation

1. Model families: encoder-only, decoder-only, encoder-decoder.
2. Dense versus mixture-of-experts architectures.
3. Parameters, layers, hidden dimensions, attention heads and context.
4. Tokenizer and configuration inspection.
5. Checkpoints, state dictionaries and weight formats.
6. Parameter count and memory estimation.

## Week 4 — Adaptation and selection

1. FP32, FP16, BF16, INT8 and INT4.
2. Quantisation and quality/resource trade-offs.
3. Temperature, top-k and top-p sampling.
4. Pretraining, supervised fine-tuning and post-training.
5. LoRA and QLoRA.
6. Benchmarking and model selection.

## Planned notebooks

15. model_architecture_inspection.ipynb
16. model_memory_estimation.ipynb
17. quantization_comparison.ipynb
18. sampling_and_generation.ipynb
19. lora_finetuning.ipynb
20. model_selection_scorecard.ipynb

## Core resource candidates

- [Hugging Face Transformers documentation](https://huggingface.co/docs/transformers/)
- [Hugging Face PEFT documentation](https://huggingface.co/docs/peft/)
- [Hugging Face bitsandbytes quantisation guide](https://huggingface.co/docs/transformers/quantization/bitsandbytes)
- [Ollama](https://ollama.com/)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)

These are candidates, not an approved reading list. Verify the relevant pages, API versions, compatibility and exact exercise mapping before marking the module approved.

## Exit assessment

Given a real application requirement and candidate models, defend a selection based on task quality, latency, memory, cost, licensing, privacy and operational constraints.

## Capstone contribution

Model catalogue, model adapters and model-selection decision record.
