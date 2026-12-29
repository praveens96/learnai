# AI Architect — 30-Week Roadmap

## Schedule

- Weeks 1–2: 20 hours per week; 40 hours total. Initial target split: 40% theory, 60% implementation.
- Weeks 3–30: 5–7 hours per week.
- Progress depends on demonstrated understanding and implementation, not calendar completion alone.

## Master module map

| # | Module | Weeks | Learning sequence | Main deliverable |
|---:|---|---:|---|---|
| 1 | [Neural Networks and LLM Foundations](modules/01-foundations/README.md) | 1–2 | Neurons → forward pass → loss → gradients → backpropagation → training → language modelling → tokenisation → embeddings → attention → transformers → generation | NumPy neural network, autograd exercise, tokenizer, attention and tiny GPT |
| 2 | [Model Engineering and Selection](modules/02-model-engineering/README.md) | 3–4 | Model families → checkpoints → precision/quantisation → adaptation → model evaluation and routing → selection | Model inspection, quantisation comparison, fine-tuning and model-routing scorecard |
| 3 | [Data, Knowledge and Context Architecture](modules/03-data-knowledge/README.md) | 5–6 | Ingestion → vector/hybrid retrieval → knowledge graphs → GraphRAG → permissions → context engineering and ContextOps | Enterprise retrieval, knowledge graph/GraphRAG option and governed runtime-context pipeline |
| 4 | [Inference Engineering](modules/04-inference/README.md) | 7–9 | Prefill/decode → KV cache → serving → batching/scheduling → caching → benchmarking → agent-workload routing and capacity | Serving benchmarks, agent workload routing and capacity model |
| 5 | [Evaluation and AI Reliability](modules/05-evaluation/README.md) | 10–12 | Evaluation design → retrieval/generation/trajectory metrics → judge calibration → eval-driven development → continuous assurance and release gates | Golden dataset, reusable evaluation framework and CI/release gates |
| 6 | [Agent Engineering](modules/06-agent-engineering/README.md) | 13–15 | Workflow versus agent → tools/state → MCP → event-driven and proactive interaction → policy, no-op and recovery | Custom tool-using agent, MCP integration and bounded proactive workflow |
| 7 | [Spec-Driven Development, Harness Engineering and AI-native SDLC](modules/07-harness-sdlc/README.md) | 16–18 | Intent/specification → clarification and plans → coding-agent harness → feedback/recovery → AI Software Factory | Governed spec-to-PR workflow and controlled coding-agent harness |
| 8 | [Multi-agent Systems and Reinforcement Learning](modules/08-multi-agent-rl/README.md) | 19–20 | Single versus multi-agent → delegation → MCP/A2A interoperability → coordination → RL foundations | Multi-agent comparison, interoperability exercise and small GridWorld RL exercise |
| 9 | [AI Infrastructure, Security and Governance](modules/09-infrastructure-security/README.md) | 21–23 | Containers/Kubernetes → model and agent runtime → sandboxing/gateways → scaling/observability → security/governance | Deployed AI platform with isolated agent execution, policy controls and threat model |
| 10 | [Enterprise AI Architecture and Capstone](modules/10-capstone/README.md) | 24–30 | Requirements/specs → reference architecture → shared platform → two applications → proactive workflow → production readiness | Integrated AI Engineering Platform, Knowledge Assistant and Agentic SDLC applications |

Select any module name in the table to open its module page. The detailed sections below also link directly to those pages.

## Module detail

### [Module 1 — Neural Networks and LLM Foundations](modules/01-foundations/README.md) (Weeks 1–2)

Objective: understand how neural networks learn and how transformers generate text.

Week 1: neuron, weights, bias, activation functions, forward propagation, loss, derivatives, gradients, backpropagation, gradient descent and PyTorch autograd.

Week 2: language modelling, tokenisation, embeddings, positional information, self-attention, multi-head attention, transformer blocks, autoregressive generation and a tiny GPT.

Deliverables: first Knowledge Assistant vertical slice; NumPy neuron and network; backpropagation exercise; tokenizer; attention implementation; tiny GPT.

### [Module 2 — Model Engineering and Selection](modules/02-model-engineering/README.md) (Weeks 3–4)

Objective: inspect, compare, adapt and route models using quality, resource, latency, cost, licensing, privacy and task constraints.

Week 3: model families, dense and mixture-of-experts models, parameters, configuration, checkpoints, weight formats, tokenizers and memory estimation.

Week 4: FP32/FP16/BF16/INT8/INT4, quantisation, sampling, fine-tuning, LoRA/QLoRA, task-specific model evaluation, local-versus-cloud trade-offs and routing across model tiers.

Deliverable: model comparison, adaptation and routing laboratory.

### [Module 3 — Data, Knowledge and Context Architecture](modules/03-data-knowledge/README.md) (Weeks 5–6)

Objective: design reliable enterprise retrieval and runtime context systems, not just a vector database.

Week 5: data sources, parsing, normalisation, metadata, chunking, lexical/vector/hybrid retrieval, graph fundamentals, knowledge graph modelling, entity resolution and provenance.

Week 6: GraphRAG and multi-hop retrieval; safe structured graph queries; compare graph-augmented retrieval with vector/hybrid baselines; permission-aware context engineering; task, user, session and application state; memory; provenance, freshness, conflict resolution, context budgets and ContextOps.

Deliverable: enterprise retrieval and small GraphRAG comparison, integrated with a governed context-assembly pipeline.

### [Module 4 — Inference Engineering](modules/04-inference/README.md) (Weeks 7–9)

Objective: understand model serving, compute/memory constraints and performance engineering across direct model calls and agent workloads.

Week 7: inference lifecycle, prefill, decode, KV cache, GPU compute and memory bandwidth.

Week 8: serving engines, continuous batching, scheduling, PagedAttention, prefix caching, chunked prefill, quantisation and speculative decoding.

Week 9: TTFT, TPOT, throughput, concurrency, latency, cost per token, model routing for heterogeneous tasks and capacity planning.

Deliverable: serving, workload-routing and performance laboratory. Apple Silicon local experiments are not treated as CUDA benchmarks; cloud NVIDIA GPUs are used when necessary.

### [Module 5 — Evaluation and AI Reliability](modules/05-evaluation/README.md) (Weeks 10–12)

Objective: make evaluation part of development and operations, with evidence-based quality and release decisions.

Week 10: evaluation design, golden datasets, test distributions, retrieval precision, recall and ranking.

Week 11: correctness, relevance, faithfulness, hallucinations, LLM-as-judge, judge calibration, human evaluation and agent trajectory/tool-use evaluation.

Week 12: eval-driven development, prompt/model/retrieval/agent regression, failure analysis, continuous evaluation, CI quality gates, canary/shadow evaluation, release thresholds and production monitoring.

Deliverable: reusable evaluation framework with CI and release-gate integration.

### [Module 6 — Agent Engineering](modules/06-agent-engineering/README.md) (Weeks 13–15)

Objective: build controlled agents that use tools and state safely, including systems that can respond to events without a user composing a new prompt for every task.

Week 13: agents versus workflows, observe-reason-act, tool calling, structured outputs, validation and planning.

Week 14: context, memory, state and MCP; event sources and triggers; event-driven workflows; proactive/context-driven interaction.

Week 15: intent and policy decisions, no-op/notify/recommend/act choices, bounded execution, human approval, idempotency, duplicate and out-of-order events, timeouts, retries and recovery.

The course uses “zero-prompt” as shorthand for a proactive interaction pattern, not a literally prompt-free or instruction-free system. Internal goals, policies, context, permissions and safeguards remain necessary.

Deliverable: custom tool-using agent, MCP integration and a bounded event-driven proactive workflow.

### [Module 7 — Spec-Driven Development, Harness Engineering and AI-native SDLC](modules/07-harness-sdlc/README.md) (Weeks 16–18)

Objective: turn software intent into reviewable, verifiable changes using explicit specifications and a reliable coding-agent environment.

Week 16: spec-driven development (SDD), project constitution, requirements, scenarios, clarification, acceptance criteria, interface/contracts, architecture decisions, implementation plans and task decomposition. Cover both greenfield and brownfield work.

Week 17: harness engineering—repository instructions and legibility, context assembly, tools, environment, sandbox, permissions, checkpoints, compiler/test/runtime feedback, tracing and recovery.

Week 18: AI Software Factory workflows from issue/bug to specification, plan, implementation, generated/targeted tests, security checks, review, CI and human-approved pull request/release.

Deliverable: governed spec-to-PR workflow and controlled coding-agent harness. SDD is taught as a lifecycle and source-of-truth discipline, not as one vendor tool.

### [Module 8 — Multi-agent Systems and Reinforcement Learning](modules/08-multi-agent-rl/README.md) (Weeks 19–20)

Objective: understand agent coordination, interoperability and RL fundamentals without turning the programme into an RL research course.

Week 19: single-agent baseline, supervisor-worker, planner-executor, parallel work, shared/isolated state, delegation, agent communication, MCP versus A2A responsibilities, coordination and failure modes.

Week 20: state, action, reward, policy, value, exploration, reward hacking, SFT, RLHF and preference optimisation.

Deliverable: compare single-agent and multi-agent approaches; complete an agent-interoperability exercise and a small GridWorld RL exercise.

### [Module 9 — AI Infrastructure, Security and Governance](modules/09-infrastructure-security/README.md) (Weeks 21–23)

Objective: deploy and operate secure, scalable AI workloads and agent runtimes.

Week 21: Docker, Kubernetes, workloads, services, configuration, resource requests/limits, health checks and isolated execution environments.

Week 22: GPU architecture, model serving, AWS EKS, GPU node pools, model storage, autoscaling, AI/model gateways, agent runtime isolation, durable execution and observability.

Week 23: threat modelling, prompt injection, secrets, PII, least privilege, tool/network permissions, sandbox escape and data-egress risks, tenant isolation, policy enforcement, audit and governance.

Deliverable: deployed AI platform, isolated agent execution, operational controls, load-test report and threat model.

### [Module 10 — Enterprise AI Architecture and Capstone](modules/10-capstone/README.md) (Weeks 24–30)

Objective: integrate the platform and defend architecture decisions through two applications sharing one governed platform.

- Week 24: business requirements, SDD artefacts, NFRs, reference architecture and ADRs.
- Week 25: knowledge ingestion, retrieval, permissions, context assembly and Knowledge Assistant integration.
- Week 26: model gateway, task/model routing, serving, retries and fallbacks.
- Week 27: evaluation, tracing, monitoring, continuous assurance and release gates.
- Week 28: agent orchestration, MCP/A2A boundaries, memory, event triggers and approvals.
- Week 29: coding harness, spec-to-PR pipeline and Agentic SDLC application.
- Week 30: proactive workflow, deployment, security, load testing, cost model, documentation and final architecture review.

## After the 30-week core — Advanced AI Infrastructure Engineering

The ten-module programme remains the core AI Architect path. After completing it, continue with the optional [Advanced AI Infrastructure Engineering track](advanced-tracks/ai-infrastructure-engineering/README.md). This is a separate, substantial 12-stage specialization covering GPU cluster provisioning, distributed training, high-performance networking, vector database scaling, model artifact infrastructure, LLM serving platforms, data pipelines, AI FinOps, GPU observability, ML CI/CD and continuous training, multi-tenant isolation, and internal developer platforms.

This track is intentionally post-core and self-paced. It does not compress these topics into Module 9 or change the 30-week schedule. It uses progressive cloud labs and measured scale-out exercises; hyperscale examples are not mandatory starting requirements.

## Emerging AI engineering patterns

Revisit this section at module boundaries rather than treating trends as a separate buzzword module. The course should track durable design shifts—spec-first development, context engineering/ContextOps, harness engineering, eval-driven development, event-driven proactive agents, durable execution, agent interoperability and AI Software Factory workflows. Refresh examples and tools close to the time each topic is studied; keep the underlying architectural principles stable.

## Sequencing principles

1. Build a working product from Day 1.
2. Learn mechanisms before adopting frameworks that abstract them.
3. Establish deterministic workflows before autonomous agents.
4. Capture intent in explicit specifications; assemble trusted context; execute through a governed harness; verify with evaluations; operate with observable, durable workflows.
5. Treat evaluation, security, observability and cost as continuous disciplines.
6. Compare complex designs against simpler baselines.
7. Treat deep RL research as optional; RL literacy is required.
