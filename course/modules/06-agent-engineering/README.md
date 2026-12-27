# Module 6 — Agent Engineering

- Weeks: 13–15
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Build controlled agents that use tools and manage state safely. Extend from user-requested tasks to event-driven, proactive systems that can decide whether assistance is needed without requiring a new user prompt for every step.

## Week 13 — Agent fundamentals

1. Agent versus deterministic workflow.
2. Observe-reason-act loops and bounded task execution.
3. Tool calling and structured outputs.
4. Tool contracts, validation, error handling and least-privilege access.
5. Planning, task decomposition and stop conditions.
6. Build a small agent without hiding the control loop behind a framework.

## Week 14 — Context, state and proactive interaction

1. Runtime context assembly and task-specific context.
2. Conversation state, workflow state and memory boundaries.
3. Short-term versus durable memory.
4. MCP host, client and server concepts; tool/resource discovery.
5. Event sources: webhooks, queues, scheduled jobs, application events and system signals.
6. Event-driven agents: an event starts a workflow and the system assembles context before deciding what to do.
7. Proactive/context-driven interaction: initiate a useful notification or action when conditions justify it, rather than waiting for the user to phrase a request.

### What “zero-prompt” means in this course

“Zero-prompt” is used as a working label for a proactive interaction pattern: the user does not need to write a fresh prompt to trigger every useful response. It does **not** mean the system has no instructions, goals, prompts or policies. The system still needs explicit objectives, trusted context, permissions, consent boundaries, operating rules and safety checks. The pattern should be judged by usefulness and restraint, not by how often it acts.

## Week 15 — Decision policy and reliability

1. Decide whether to ignore/no-op, notify, recommend, request approval or execute a bounded action.
2. Risk-based action policies and human approval for consequential operations.
3. Idempotency, duplicate delivery, out-of-order events and reconciliation.
4. Timeouts, retry with backoff, rate limits and circuit breakers.
5. Persistence, resumability, audit trail and failure recovery.
6. Prompt injection and untrusted event payloads.
7. Compare a custom implementation with a framework such as LangGraph.

## Planned projects

37. tool_calling_agent.ipynb
38. agent_state_and_memory.ipynb
39. mcp_server_project/
40. event_driven_proactive_agent/
41. agent_reliability.ipynb
42. langgraph_agent_workflow/

## Core resource candidates

- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [MCP architecture](https://modelcontextprotocol.io/docs/learn/architecture)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

These are candidates, not an approved reading list. The event-driven exercise should be framework-independent and should include duplicate, delayed and malformed event cases.

## Exit assessment

Build an agent that chooses tools appropriately, validates tool inputs/outputs, manages state, recovers from failure and requests approval before consequential actions. Then build an event-triggered workflow that assembles context, makes a defensible no-op/notify/recommend/act decision, and records why it did so.

## Capstone contribution

Agent runtime, state management, MCP integrations, event-triggered workflows and bounded proactive assistance.
