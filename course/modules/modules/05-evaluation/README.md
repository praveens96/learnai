# Module 5 — Evaluation and AI Reliability

- Weeks: 10–12
- Status: Planned; detailed resource and implementation verification pending.

## Objective

Create systematic, repeatable evaluations for retrieval, generation, agents and production changes.

## Week 10 — Evaluation foundations

1. Evaluation goals and task definitions.
2. Golden datasets and representative test distributions.
3. Ground truth and human annotation.
4. Retrieval precision, recall, ranking and coverage.

## Week 11 — Generation evaluation

1. Correctness, relevance and faithfulness.
2. Hallucination and citation checks.
3. LLM-as-a-judge and judge bias.
4. Pairwise comparisons and human calibration.

## Week 12 — Operational evaluation

1. Agent trajectory and tool-call evaluation.
2. Prompt/model/retrieval regression.
3. Failure taxonomies and error analysis.
4. Tracing, feedback and production monitoring.
5. Release gates and evaluation thresholds.

## Planned notebooks

32. golden_dataset_builder.ipynb
33. retrieval_evaluation.ipynb
34. generation_evaluation.ipynb
35. agent_trajectory_evaluation.ipynb
36. evaluation_regression_pipeline.ipynb

## Core resource candidates

- [OpenAI evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- [OpenAI agent evals](https://developers.openai.com/api/docs/guides/agent-evals)
- [Ragas documentation](https://docs.ragas.io/)
- [Stanford HELM](https://crfm.stanford.edu/helm/latest/)

## Exit assessment

Show that a system change improves defined metrics without creating unacceptable regressions in quality, reliability, latency, cost or safety.

## Capstone contribution

Shared evaluation framework, test datasets, tracing and release gates.
