# Module 5 — Evaluation and AI Reliability

- Weeks: 10–12
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Build repeatable evaluation into development and operations. Evaluate retrieval, generation, agents and event-triggered actions, and use evidence to decide whether a change is safe to release.

## Week 10 — Evaluation foundations

1. Evaluation goals, task definitions and measurable acceptance criteria.
2. Golden datasets and representative test distributions.
3. Ground truth, human annotation and data quality.
4. Retrieval precision, recall, ranking, coverage and permission correctness.
5. Translate product/specification requirements into testable evaluation cases.

## Week 11 — Generation and agent evaluation

1. Correctness, relevance, faithfulness and groundedness.
2. Hallucination, citation and structured-output checks.
3. LLM-as-a-judge, judge bias and calibration.
4. Pairwise comparisons and human review.
5. Agent trajectory, planning, tool selection, tool arguments and task-completion evaluation.
6. Evaluate action quality and restraint: correct no-op, unnecessary action, missed action and approval-policy compliance.

## Week 12 — Eval-driven development and continuous assurance

1. Prompt, model, retrieval, context and agent regression.
2. Failure taxonomies, error analysis and trace-linked debugging.
3. Eval-driven development: use evaluations during design and implementation, not only after a feature is complete.
4. CI quality gates for tests, evaluations, safety checks, latency and cost.
5. Offline evaluation versus online monitoring; shadow and canary evaluation.
6. Continuous evaluation across changing data, models, tools and user behaviour.
7. Release thresholds, rollback conditions and human sign-off for high-impact changes.

## Planned notebooks

32. golden_dataset_builder.ipynb
33. retrieval_evaluation.ipynb
34. generation_and_context_evaluation.ipynb
35. agent_trajectory_and_action_evaluation.ipynb
36. evaluation_regression_pipeline.ipynb

## Core resource candidates

- [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- [OpenAI agent evals](https://developers.openai.com/api/docs/guides/agent-evals)
- [Ragas documentation](https://docs.ragas.io/)
- [Stanford HELM](https://crfm.stanford.edu/helm/latest/)

## Exit assessment

Show that a system change improves defined metrics without creating unacceptable regressions in quality, reliability, latency, cost or safety. Demonstrate an automated gate that blocks a regression and explain which outcomes still require human review.

## Capstone contribution

Shared evaluation framework, datasets, trace-linked failure analysis, CI quality gates and production assurance.
