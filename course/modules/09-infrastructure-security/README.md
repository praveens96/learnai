# Module 9 — AI Infrastructure, Security and Governance

- Weeks: 21–23
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Deploy and operate AI workloads and agent runtimes with appropriate scaling, isolation, observability, security and governance. Treat model serving and agent execution as related but distinct infrastructure concerns.

## Week 21 — Container and orchestration fundamentals

1. Docker images and containers.
2. Kubernetes architecture.
3. Pods, Deployments and Services.
4. Configuration, secrets and identity.
5. Resource requests/limits, health checks and rollout/rollback.
6. Workload isolation and the difference between application containers and untrusted agent execution sandboxes.

## Week 22 — AI and agent infrastructure

1. CPU, GPU and accelerator roles.
2. GPU memory, execution and inference deployment.
3. AWS EKS and GPU node pools.
4. Model storage, loading, autoscaling and capacity planning.
5. AI/model gateway: authentication, routing, quotas, telemetry and centralised policy.
6. Agent runtime gateway and tool mediation: identity, scoped permissions, approval and audit.
7. Sandboxed agent execution: isolated workspaces, short-lived environments, filesystem controls, process/resource limits and restricted network egress.
8. Durable execution and workflow orchestration: persist state, resume safely and handle long-running or interrupted work.
9. Observability across requests, model calls, tool calls, agent traces and workflow state.

## Week 23 — Security and governance

1. Threat modelling and trust boundaries across users, models, agents, tools and data.
2. Prompt injection and untrusted documents, event payloads, code and tool output.
3. Sensitive data, secrets, PII and data minimisation.
4. Least privilege, workload identity and short-lived credentials.
5. Tool permissions, network egress policies, tenant isolation and retrieval access controls.
6. Sandbox escape, supply-chain, dependency and data-exfiltration risks.
7. Policy enforcement, approval gates, auditability, incident response and governance.
8. Residual risk, human accountability and operational ownership.

## Planned projects

55. containerised_ai_platform/
56. kubernetes_deployment/
57. gpu_inference_eks/
58. ai_observability_and_load_testing.ipynb
59. agent_runtime_security_and_policy_gateway/

## Core resource candidates

- [Kubernetes Concepts](https://kubernetes.io/docs/concepts/)
- [AWS AI/ML inference on EKS](https://docs.aws.amazon.com/eks/latest/userguide/ml-inference.html)
- [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-c-programming-guide/)
- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
- [AWS Well-Architected Framework](https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html)

## Exit assessment

Deploy the platform, demonstrate scaling and observability, and present a threat model with mitigations and explicitly documented residual risks. Show that an agent cannot freely access credentials, arbitrary files or the public network, and demonstrate how tool actions are authenticated, authorised and audited.

## Capstone contribution

Production deployment, isolated agent execution, policy gateways, security, governance and operations.
