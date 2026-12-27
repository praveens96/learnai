# Module 4 — Inference Engineering

- Weeks: 7–9
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Understand the full inference lifecycle and engineer serving systems around latency, throughput, memory and cost constraints. Extend the analysis from isolated model requests to multi-step agent workloads.

## Week 7 — Inference fundamentals

1. Inference lifecycle.
2. Prefill and decode phases.
3. Autoregressive generation.
4. KV cache and memory requirements.
5. GPU compute, memory bandwidth and utilisation.
6. How context length, output length, concurrency and tool loops change inference cost.

## Week 8 — Serving architecture

1. Serving engines and model loading.
2. Continuous batching and scheduling.
3. PagedAttention and KV cache management.
4. Prefix caching and chunked prefill.
5. Quantisation and speculative decoding.
6. Tensor and pipeline parallelism.
7. Serving local models on Apple Silicon versus CUDA-based cloud inference.

## Week 9 — Performance, routing and capacity

1. Time to first token (TTFT).
2. Time per output token (TPOT).
3. Throughput, concurrency, tail latency and saturation.
4. Benchmark design and representative workload distributions.
5. Cost per token and capacity planning.
6. Dynamic model routing for heterogeneous tasks: classification, extraction, retrieval synthesis, coding, planning and review.
7. Agent workload economics: repeated calls, retries, parallel branches, context growth and stop conditions.
8. Routing objectives and constraints: quality floors, latency SLOs, spend budgets, availability, privacy and fallback behaviour.

## Planned notebooks

27. inference_baseline.ipynb
28. prefill_decode_kv_cache.ipynb
29. serving_engine_benchmark.ipynb
30. batching_and_memory_experiments.ipynb
31. agent_workload_routing_and_capacity.ipynb

## Core resource candidates

- [vLLM documentation](https://docs.vllm.ai/)
- [SGLang documentation](https://docs.sglang.ai/)
- [PagedAttention paper](https://arxiv.org/abs/2309.06180)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)

Local Mac experiments will use compatible Apple Silicon backends. CUDA-specific experiments will use suitable NVIDIA cloud hardware; local Metal/MPS results must not be presented as CUDA benchmarks.

## Exit assessment

Recommend a serving and routing architecture for a given request distribution, model mix, latency target, throughput target and budget. Support the recommendation with measured or explicitly estimated evidence, including the cost of multi-step agent execution.

## Capstone contribution

Model-serving layer, inference gateway, task-aware model routing and capacity plan.
