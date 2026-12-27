# AI Architect — 30-Week Roadmap

## Schedule

- Weeks 1–2: 20 hours per week; 40 hours total. Initial target split: 40% theory, 60% implementation.
- Weeks 3–30: 5–7 hours per week.
- Progress depends on demonstrated understanding and implementation, not calendar completion alone.

## Master module map

| # | Module | Weeks | Learning sequence | Main deliverable |
|---:|---|---:|---|---|
| 1 | [Neural Networks and LLM Foundations](modules/01-foundations/README.md) | 1–2 | Neurons → forward pass → loss → gradients → backpropagation → training → language modelling → tokenisation → embeddings → attention → transformers → generation | NumPy neural network, autograd exercise, tokenizer, attention and tiny GPT |
| 2 | [Model Engineering and Selection](modules/02-model-engineering/README.md) | 3–4 | Model families → checkpoints → weight formats → memory → precision → quantisation → sampling → fine-tuning → LoRA/QLoRA → selection | Model inspection, memory estimation, quantisation comparison, fine-tuning and model-selection scorecard |
| 3 | [Data and Knowledge Architecture](modules/03-data-knowledge/README.md) | 5–6 | Ingestion → parsing → metadata → chunking → embeddings → lexical/vector search → hybrid retrieval → reranking → permissions | Enterprise ingestion and retrieval pipeline with permission tests |
| 4 | [Inference Engineering](modules/04-inference/README.md) | 7–9 | Prefill/decode → KV cache → memory and compute → serving engines → batching/scheduling → caching → benchmarking → capacity | Serving benchmarks, concurrency tests and capacity model |
| 5 | [Evaluation and AI Reliability](modules/05-evaluation/README.md) | 10–12 | Evaluation goals → datasets → retrieval metrics → generation metrics → judges/human review → agent trajectories → regression → monitoring | Golden dataset, evaluation framework and release gates |
| 6 | [Agent Engineering](modules/06-agent-engineering/README.md) | 13–15 | Workflow versus agent → tools → structured outputs → planning → context → memory/state → MCP → retries/recovery/approval | Custom tool-using agent, MCP server/client and framework comparison |
| 7 | [Harness Engineering and AI-native SDLC](modules/07-harness-sdlc/README.md) | 16–18 | Repository context → tools/environment → sandbox → checkpoints → test feedback → trace/recovery → specification → coding/test/review | Controlled coding agent and specification-driven workflow |
| 8 | [Multi-agent Systems and Reinforcement Learning](modules/08-multi-agent-rl/README.md) | 19–20 | Single versus multi-agent → supervisor/worker → delegation → shared state → coordination → RL state/action/reward/policy → preference optimisation | Multi-agent comparison and small GridWorld RL exercise |
| 9 | [AI Infrastructure, Security and Governance](modules/09-infrastructure-security/README.md) | 21–23 | Containers → Kubernetes → GPU/inference deployment → AWS → scaling/observability → threat modelling → permissions/governance | Deployed platform, load tests and threat model |
| 10 | [Enterprise AI Architecture and Capstone](modules/10-capstone/README.md) | 24–30 | Requirements/NFRs → reference architecture → integration → production readiness → cost/security/reliability → architecture defence | Integrated AI Engineering Platform and final architecture review |

Select any module name in the table to open its module page. The detailed sections below also link directly to those pages.

## Module detail

### [Module 1 — Neural Networks and LLM Foundations](modules/01-foundations/README.md) (Weeks 1–2)

Objective: understand how neural networks learn and how transformers generate text.

Week 1: neuron, weights, bias, activation functions, forward propagation, loss, derivatives, gradients, backpropagation, gradient descent and PyTorch autograd.

Week 2: language modelling, tokenisation, embeddings, positional information, self-attention, multi-head attention, transformer blocks, autoregressive generation and a tiny GPT.

Deliverables: first Knowledge Assistant vertical slice; NumPy neuron and network; backpropagation exercise; tokenizer; attention implementation; tiny GPT.

### [Module 2 — Model Engineering and Selection](modules/02-model-engineering/README.md) (Weeks 3–4)

Objective: inspect, compare, adapt and select models using quality, resource, latency, cost, licensing and privacy constraints.

Week 3: model families, dense and mixture-of-experts models, parameters, configuration, checkpoints, weight formats, tokenizers and memory estimation.

Week 4: FP32/FP16/BF16/INT8/INT4, quantisation, sampling, fine-tuning, LoRA/QLoRA, model benchmarking and selection decisions.

Deliverable: model comparison and adaptation laboratory.

### [Module 3 — Data and Knowledge Architecture](modules/03-data-knowledge/README.md) (Weeks 5–6)

Objective: design reliable enterprise ingestion and retrieval systems.

Week 5: data sources, parsing, normalisation, metadata, chunking, indexing and incremental updates.

Week 6: embeddings, vector and lexical retrieval, hybrid search, rank fusion, reranking, query transformation, metadata filters and document permissions.

Deliverable: enterprise knowledge ingestion and retrieval pipeline.

### [Module 4 — Inference Engineering](modules/04-inference/README.md) (Weeks 7–9)

Objective: understand model serving, compute/memory constraints and performance engineering.

Week 7: inference lifecycle, prefill, decode, autoregressive generation, KV cache, GPU compute and memory bandwidth.

Week 8: serving engines, continuous batching, scheduling, PagedAttention, prefix caching, chunked prefill, quantisation and speculative decoding.

Week 9: TTFT, TPOT, throughput, concurrency, latency, cost per token and capacity planning.

Deliverable: serving and performance laboratory. Apple Silicon local experiments are not treated as CUDA benchmarks; cloud NVIDIA GPUs are used when necessary.

### [Module 5 — Evaluation and AI Reliability](modules/05-evaluation/README.md) (Weeks 10–12)

Objective: measure task quality and system reliability.

Week 10: evaluation design, golden datasets, test distributions, retrieval precision, recall and ranking.

Week 11: correctness, relevance, faithfulness, hallucinations, LLM-as-judge, judge calibration and human evaluation.

Week 12: agent trajectory evaluation, regression, tracing, failure analysis, production monitoring and release gates.

Deliverable: reusable evaluation framework.

### [Module 6 — Agent Engineering](modules/06-agent-engineering/README.md) (Weeks 13–15)

Objective: build controlled agents that use tools and manage state safely.

Week 13: agents versus workflows, observe-reason-act, tool calling, structured outputs, validation and planning.

Week 14: decomposition, context engineering, memory, state and MCP.

Week 15: persistence, timeouts, retries, recovery, permissions, approval gates and framework comparison.

Deliverable: custom tool-using agent and MCP integration.

### [Module 7 — Harness Engineering and AI-native SDLC](modules/07-harness-sdlc/README.md) (Weeks 16–18)

Objective: engineer the environment and feedback loops that make agents reliable.

Week 16: repository legibility, context retrieval, filesystem, terminal, tools, sandboxing and permissions.

Week 17: checkpoints, resumability, test/compiler feedback, retries, context compaction, tracing and recovery.

Week 18: requirements, specifications, acceptance criteria, implementation plans, coding, testing, review, CI/CD and human approval.

Deliverable: controlled coding-agent harness and specification-driven SDLC workflow.

### [Module 8 — Multi-agent Systems and Reinforcement Learning](modules/08-multi-agent-rl/README.md) (Weeks 19–20)

Objective: understand agent coordination and RL foundations without turning the programme into an RL research course.

Week 19: single-agent baseline, supervisor-worker, planner-executor, parallel work, shared/isolated state, coordination and failure modes.

Week 20: state, action, reward, policy, value, exploration, reward hacking, SFT, RLHF and preference optimisation.

Deliverable: compare single-agent and multi-agent approaches; complete a small GridWorld RL exercise.

### [Module 9 — AI Infrastructure, Security and Governance](modules/09-infrastructure-security/README.md) (Weeks 21–23)

Objective: deploy and operate secure, scalable AI workloads.

Week 21: Docker, Kubernetes, workloads, services, configuration, resource requests/limits and health checks.

Week 22: GPU architecture, model serving, AWS EKS, GPU node pools, model storage, autoscaling, monitoring and capacity/cost.

Week 23: threat modelling, prompt injection, secrets, PII, least privilege, tool permissions, tenant isolation, audit and governance.

Deliverable: deployed AI platform, load-test report and threat model.

### [Module 10 — Enterprise AI Architecture and Capstone](modules/10-capstone/README.md) (Weeks 24–30)

Objective: integrate the platform and defend architecture decisions.

- Week 24: requirements, NFRs, reference architecture and ADRs.
- Week 25: knowledge ingestion, retrieval, permissions and Knowledge Assistant integration.
- Week 26: model gateway, routing, serving, retries and fallbacks.
- Week 27: evaluation, tracing, monitoring and release gates.
- Week 28: agent orchestration, MCP, memory and approvals.
- Week 29: coding harness and Agentic SDLC application.
- Week 30: deployment, security, load testing, cost model, documentation and final architecture review.

## Sequencing principles

1. Build a working product from Day 1.
2. Learn mechanisms before adopting frameworks that abstract them.
3. Establish deterministic workflows before autonomous agents.
4. Treat evaluation, security, observability and cost as continuous disciplines.
5. Compare complex designs against simpler baselines.
6. Treat deep RL research as optional; RL literacy is required.
