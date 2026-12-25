# Module 7 — Harness Engineering and AI-native SDLC

- Weeks: 16–18
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Engineer the environment, controls and feedback loops that allow coding agents to perform reliable software engineering tasks.

## Week 16 — Agent environment

1. Repository legibility and project instructions.
2. Filesystem, shell and controlled tools.
3. Context retrieval and selection.
4. Sandboxing, permissions and resource limits.

## Week 17 — Reliability and feedback

1. Checkpoints and resumability.
2. Compiler, test and runtime feedback.
3. Retries, timeouts and recovery.
4. Context compaction and stale-context detection.
5. Tracing and trajectory evaluation.

## Week 18 — Specification-driven development

1. Requirements and acceptance criteria.
2. Technical specifications and plans.
3. Task decomposition.
4. Coding, debugging and test agents.
5. Review, CI/CD and human release approval.

## Planned projects

42. coding_agent_environment/
43. repository_context_engineering/
44. coding_agent_feedback_loop/
45. agent_checkpoint_recovery/
46. spec_driven_development/

## Core resource candidates

- [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

## Exit assessment

Build a coding agent that can inspect a repository, implement a scoped change, run tests, respond to failures, recover from interruption and prepare a reviewable change without unrestricted access.

## Capstone contribution

Coding-agent harness and Agentic SDLC application.
