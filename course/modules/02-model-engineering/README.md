# Module 2 — Model Engineering and Selection

- Weeks: 3–4
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Understand model architectures and constraints, inspect and adapt models, then select or route models using evidence from the actual task rather than parameter count or leaderboard position alone.

## Week 3 — Model structure and representation

1. Model families: encoder-only, decoder-only and encoder-decoder.
2. Dense versus mixture-of-experts architectures.
3. Parameters, layers, hidden dimensions, attention heads and context windows.
4. Tokenizer and configuration inspection.
5. Checkpoints, state dictionaries and weight formats.
6. Parameter count, memory estimation and practical hardware constraints.
7. Local model execution on Apple Silicon; distinguish Metal/MLX/MPS-compatible experiments from CUDA workloads.

## Week 4 — Adaptation, evaluation and selection

1. FP32, FP16, BF16, INT8 and INT4.
2. Quantisation and quality/resource trade-offs.
3. Temperature, top-k and top-p sampling.
4. Pretraining, supervised fine-tuning and post-training.
5. LoRA and QLoRA.
6. Task-specific model evaluation: quality, instruction following, structured output, tool use and latency.
7. Model selection and routing across task/model tiers: small versus large models, local versus hosted models, fallback and escalation policies.
8. Cost, privacy, licensing, data residency and operational constraints.

## Planned notebooks

15. model_architecture_inspection.ipynb
16. model_memory_estimation.ipynb
17. quantization_comparison.ipynb
18. sampling_and_generation.ipynb
19. lora_finetuning.ipynb
20. model_selection_and_routing_scorecard.ipynb

## Core resource candidates

- [Hugging Face Transformers documentation](https://huggingface.co/docs/transformers/)
- [Hugging Face PEFT documentation](https://huggingface.co/docs/peft/)
- [Hugging Face bitsandbytes quantisation guide](https://huggingface.co/docs/transformers/quantization/bitsandbytes)
- [Ollama](https://ollama.com/)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)

These are candidates, not an approved reading list. Verify the relevant pages, API versions, Apple Silicon compatibility and exact exercise mapping before marking the module approved.

## Exit assessment

Given a real application requirement and candidate models, defend both a default model choice and a routing policy. Include task quality, latency, memory, cost, licensing, privacy, fallback behaviour and the evidence that would cause the router to escalate or decline a request.

## Capstone contribution

Model catalogue, model adapters, task-aware routing policy and model-selection decision record.
