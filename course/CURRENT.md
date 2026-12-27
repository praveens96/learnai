# Course Development Status — Maintainers

Internal course-maintainer record. This file tracks curriculum design and publishing status; learners should follow the Learner Guide and their module lessons instead.

## Current phase

Module 1 learner-experience pilot: Lessons 01–02.

## Current status

- Overall programme: 30 weeks, 10 modules.
- Repository duplicate-path issue: corrected; the accidental course/modules/modules directory is removed.
- Module 1: concept sequence, resource map and detailed implementation guide for notebooks 01–14 are retained as drafts; learner-facing Lesson 01 and Lesson 02 pages are now added.
- Pilot notebooks 01–02: created and their executable cells were run from clean Python kernels locally using Python 3.13.5 and NumPy 2.3.5. Expected values and assertions passed.
- Module 1 notebooks 03–14: implementation specifications exist; notebook files have not yet been generated or executed.
- Modules 2–10: roadmap and module overview pages committed; detailed lesson/resource/implementation documents pending.
- Learner course execution: not started. The learner is invited to try the pilot notebooks in their own environment.
- Capstone: Day 1 Knowledge Assistant slice planned; implementation not yet started.

## Maintainer focus

Review the guided learning experience, especially whether the concepts, vocabulary, resource sequence and hands-on transition are clear:

1. [Lesson 01 — Understand a Neuron](modules/01-foundations/lessons/01-neuron/README.md)
2. [Notebook 01](modules/01-foundations/notebooks/01_neuron_from_scratch.ipynb)
3. [Lesson 02 — From One Neuron to a Network](modules/01-foundations/lessons/02-forward-propagation/README.md)
4. [Notebook 02](modules/01-foundations/notebooks/02_forward_propagation_numpy.ipynb)
5. [Course master implementation index](IMPLEMENTATION_GUIDE.md)
6. [Module 1 implementation guide](modules/01-foundations/implementation-guide.md)

## Next actions

1. Learner reviews Lessons 01–02 and tries the two pilot notebooks in their own development environment.
2. Capture feedback on the explanation sequence, resource guidance and point where hands-on begins.
3. Revise the pilot pattern before applying it to Lesson 03 onward.
4. Keep Module 1 in review until all notebook specifications, resources and assessments are reviewed.
5. Continue building the Day 1 Knowledge Assistant slice when the learning pilot is accepted.

## Decisions to preserve

- Build the capstone from Day 1.
- Maintain two tracks: first-principles learning labs and one evolving AI Engineering Platform.
- Python for model and ML experiments; TypeScript for application integration where appropriate.
- Keep ten modules and the 30-week sequence unless review identifies a substantive reason to change them.
- Every core resource must map to concepts and be labelled by purpose: theory, visual intuition, implementation walkthrough, official reference or dataset.
- Every coding task must have implementation steps, inputs, outputs, shapes, formulas, tests and experiments. A theory link alone is not an implementation guide.
- Design the full course upfront, module by module; validate actual code and environment as we execute.
- Never mark untested code or unverified resources as verified.

## Last updated

2026-12-27 — learner-first pilot pages and notebooks 01–02 added, course/master/module implementation navigation updated; clean-kernel checks passed locally.
