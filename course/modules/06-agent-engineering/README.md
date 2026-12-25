# Module 6 — Agent Engineering

- Weeks: 13–15
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Build controlled tool-using agents with explicit state, reliable execution and safe boundaries.

## Week 13 — Agent fundamentals

1. Agent versus deterministic workflow.
2. Observe-reason-act loops.
3. Tool calling and structured outputs.
4. Tool contracts, validation and error handling.
5. Planning and task decomposition.

## Week 14 — Context and integration

1. Context engineering.
2. Conversation state and memory.
3. Short-term versus long-term memory.
4. MCP host, client and server concepts.
5. Tool discovery and context boundaries.

## Week 15 — Reliability and orchestration

1. Timeouts and retry with backoff.
2. Idempotency and failure recovery.
3. Persistence and resumability.
4. Human approval and permission boundaries.
5. Custom implementation versus LangGraph.

## Planned projects

37. tool_calling_agent.ipynb
38. agent_state_and_memory.ipynb
39. mcp_server_project/
40. agent_reliability.ipynb
41. langgraph_agent_workflow/

## Core resource candidates

- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

## Exit assessment

Build an agent that chooses tools appropriately, validates tool inputs/outputs, manages state, recovers from failure and requests approval before consequential actions.

## Capstone contribution

Agent runtime, state management and MCP integrations.
