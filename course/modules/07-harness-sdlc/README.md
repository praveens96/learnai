# Module 7 — Spec-Driven Development, Harness Engineering and AI-native SDLC

- Weeks: 16–18
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Engineer a disciplined path from software intent to reviewable, tested changes. The module combines Spec-Driven Development (SDD), the harness that makes coding agents dependable, and the operating model for an AI-native software delivery workflow.

The central lifecycle is:

**Business intent → specification → clarification and acceptance criteria → architecture/technical plan → small tasks → agent implementation → automated tests and evaluations → human review/convergence → pull request and release.**

This is not a prompt-writing course and it is not tied to one coding-agent product.

## Week 16 — Spec-Driven Development

1. Why prompt-first coding breaks down on ambiguous, risky or long-running work.
2. Greenfield versus brownfield discovery: understand the existing system before proposing changes.
3. Project constitution: architectural principles, constraints, quality bars and non-negotiable rules.
4. Requirements and specifications: goals, non-goals, personas, scenarios, edge cases and system behaviour.
5. Clarification: surface ambiguity, resolve conflicts and record assumptions before implementation.
6. Acceptance criteria and executable examples; functional and non-functional requirements.
7. API/interface contracts, data changes, architecture decisions and technical plans.
8. Task decomposition: small, ordered, independently verifiable work items with dependencies.
9. Specification change management: keep implementation, tests and the source-of-truth specification aligned.

Study the lifecycle as a method. A toolkit such as GitHub Spec Kit is an example for practice, not a required dependency.

## Week 17 — Harness Engineering

1. Repository legibility: architecture maps, setup instructions, conventions and explicit project instructions.
2. Context assembly: relevant files, dependency boundaries, code search, history, specifications and task state.
3. Agent instructions, reusable skills and tool contracts.
4. Execution environment: filesystem, shell, browser and scoped credentials.
5. Sandboxing, network boundaries, resource limits and safe handling of untrusted content.
6. Checkpoints, resumability, durable task state and interruption recovery.
7. Compiler, type-checker, test, linter and runtime feedback loops.
8. Traces, action history, trajectory evaluation and diagnosability.
9. Preventing stale context, unsafe retries and unbounded execution.

The harness is the engineered environment around the model: it supplies context, tools, boundaries, feedback and continuity. It is not simply a longer system prompt.

## Week 18 — AI Software Factory

1. Turn an issue, bug report or feature request into a clarified specification and task plan.
2. Route bounded work to coding, test, debugging, documentation and review agents or deterministic tools.
3. Generate targeted tests from acceptance criteria; run existing regression suites.
4. Run static analysis, dependency/security checks and AI evaluations where relevant.
5. Use CI feedback to repair and converge; detect when an agent is looping or needs human intervention.
6. Prepare a reviewable diff and pull request with evidence, limitations and traceability to the specification.
7. Human review, approval, merge and release policies; no blind auto-merge for consequential changes.
8. Apply the same workflow to both greenfield features and brownfield maintenance.

## Planned projects

45. coding_agent_environment/
46. repository_context_engineering/
47. coding_agent_feedback_loop/
48. agent_checkpoint_recovery/
49. spec_driven_development_and_ai_software_factory/

## Core resource candidates

- [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

These are candidates, not an approved reading list. Verify the current workflow and terminology when the module is authored. The course will compare the concepts across tools and keep the exercises portable.

## Exit assessment

Given a non-trivial feature request in an existing repository, produce a specification, resolve ambiguities, create an implementation plan, run a constrained coding agent, verify the change against tests and acceptance criteria, and prepare a reviewable pull request. Show the trace from intent to final evidence and explain where human judgment was required.

## Capstone contribution

Specification lifecycle, repository/context conventions, coding-agent harness, quality gates and Agentic SDLC application.
