# Module 10 — Enterprise AI Architecture and Capstone

- Weeks: 24–30
- Status: Planned; detailed architecture and acceptance criteria pending.

## Objective

Integrate the course into one coherent AI Engineering Platform and defend the architecture in a simulated enterprise review. Build two applications on the shared platform—not two unrelated demos—and demonstrate at least one proactive, event-driven workflow.

## Weekly sequence

| Week | Focus | Deliverable |
|---|---|---|
| 24 | Business requirements, SDD artefacts, NFRs, reference architecture, threat boundaries and ADRs | Architecture blueprint and specification baseline |
| 25 | Ingestion, vector/hybrid retrieval, knowledge graphs/GraphRAG, permissions, context assembly and memory boundaries | Enterprise Knowledge Assistant core |
| 26 | Model gateway, task-aware routing, serving, retries, fallback and cost controls | Model-serving and routing platform |
| 27 | Evaluation, tracing, monitoring, continuous assurance and release gates | Shared reliability framework |
| 28 | Agent runtime, MCP/A2A boundaries, durable state, event triggers, policy and approvals | Governed agent runtime and proactive workflow |
| 29 | Repository context, specification lifecycle, coding harness and issue-to-PR workflow | Agentic SDLC application |
| 30 | Security, deployment, load tests, cost, operations, documentation and review | Final architecture defence |

## Shared platform capabilities

- Model gateway, model catalogue and inference adapters.
- Task-aware routing, quotas, retries and fallback policies.
- Data ingestion, lexical/vector/hybrid retrieval, optional knowledge graph/GraphRAG retrieval and permission enforcement.
- Context assembly service with provenance, freshness and token-budget controls.
- Agent orchestration, workflow state and durable execution.
- Event ingestion and trigger handling for proactive workflows.
- Harness runtime with scoped tools, sandboxing and human approvals.
- SDD artefacts and traceability from requirements to tests and delivered changes.
- Evaluation framework and CI/release gates.
- MCP tool integrations and A2A-style agent interoperability where justified.
- Security, identity, policy enforcement, permissions and audit.
- Observability, tracing, incident support and cost measurement.

## Applications

### Enterprise Knowledge Assistant

Enterprise documents, ingestion, hybrid retrieval, optional graph-based entity and relationship retrieval for multi-hop questions, reranking, access control, context assembly, grounded answers, quality evaluation and observability.

Proactive extension: when an approved policy or knowledge document changes, identify the affected knowledge areas, assemble permission-aware context, evaluate the likely impact and prepare a concise notification for the relevant owner. A human review or configured policy controls external notifications.

### Agentic SDLC

Requirements, specifications, plans, repository understanding, coding, testing, debugging, review and human-approved changes.

Proactive extension: when a build or CI workflow fails, the system can gather the relevant logs, test failures, repository instructions, specification and code changes; decide whether the event is actionable; and prepare a diagnosis or candidate fix. Repository writes, pull-request creation, merging and release remain behind explicit scoped permissions and approval policies.

The capstone must demonstrate a correct no-op decision as well as successful action. A proactive system that creates noise or acts on stale/unauthorised context is not a successful system.

## Architecture review requirements

Be able to defend:

1. Model selection, task routing and fallback.
2. Data ingestion, retrieval strategy (including graph versus vector trade-offs) and context assembly.
3. Context provenance, freshness, memory and permission boundaries.
4. Inference engine, capacity and agent-workload cost decisions.
5. Evaluation strategy, continuous assurance and regression controls.
6. Agent/workflow boundaries, event triggers and no-op policy.
7. MCP/A2A interoperability choices and their limits.
8. Harness isolation, recovery, tool permissions and approvals.
9. Security, governance and audit controls.
10. Reliability, scalability, observability and incident response.
11. Specification traceability from business intent to implementation and tests.

## Core resource candidates

- [AI Engineering by Chip Huyen](https://huyenchip.com/ai-engineering/)
- [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning-systems/9781098107956/)
- [Stanford HELM](https://crfm.stanford.edu/helm/latest/)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

## Completion criteria

Deliver a runnable demonstration of both applications on the shared platform, architecture diagrams, specifications and ADRs, an evaluation report, a security threat model, load-test report, cost model, operational guidance and a clear defence of trade-offs. Include an end-to-end trace for the proactive workflow showing the triggering event, assembled context, policy decision, any approval, action or no-op, and evaluation evidence.
