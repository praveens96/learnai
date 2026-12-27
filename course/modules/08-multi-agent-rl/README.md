# Module 8 — Multi-agent Systems and Reinforcement Learning

- Weeks: 19–20
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Understand when multiple agents are justified, how independent agents coordinate, and where reinforcement learning fits. The goal is architecture literacy and controlled experiments, not becoming an RL researcher.

## Week 19 — Multi-agent systems and interoperability

1. Establish a deterministic and single-agent baseline before adding agents.
2. Supervisor-worker and planner-executor patterns.
3. Delegation, task decomposition and bounded agent responsibilities.
4. Parallel and sequential execution; critical-path and coordination costs.
5. Shared versus isolated state, ownership and consistency.
6. Agent communication, task contracts, capability discovery and failure handling.
7. Interoperability boundaries:
   - MCP standardises how an AI application connects to tools and context providers.
   - A2A-style protocols address communication and task collaboration between independently operated agents.
   - These solve related but different integration problems; neither makes an agent trustworthy by itself.
8. Coordination, termination, retries, duplicate work and human escalation.
9. Compare quality, latency, cost, debuggability and operational complexity against simpler designs.

## Week 20 — Reinforcement learning foundations

1. State, action and environment.
2. Reward and policy.
3. Value, exploration and exploitation.
4. Reward design, reward hacking and sparse feedback.
5. SFT, preference optimisation and RLHF at a conceptual level.
6. Decide when an RL formulation is appropriate and when ordinary supervised learning, rules or evaluation-driven iteration is better.

## Planned projects

50. single_vs_multi_agent.ipynb
51. multi_agent_orchestration/
52. multi_agent_evaluation.ipynb
53. agent_interoperability_exercise/
54. gridworld_rl_and_preference_experiment.ipynb

## Core resource candidates

- [OpenAI Spinning Up](https://spinningup.openai.com/en/latest/)
- [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course/)
- [LangGraph multi-agent concepts](https://docs.langchain.com/oss/python/langgraph/multi-agent)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Agent2Agent protocol](https://a2a-protocol.org/)

Protocol documentation and maturity can change. Recheck current specifications and ecosystem support immediately before authoring the hands-on interoperability exercise.

## Exit assessment

Demonstrate whether multiple agents improve a task over a single agent or deterministic workflow. Explain the coordination and failure costs, identify the appropriate interoperability boundary, and explain when RL-based adaptation is and is not justified.

## Capstone contribution

Optional multi-agent capabilities and interoperable agent boundaries, adopted only when evaluation demonstrates value.
