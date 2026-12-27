# Current Course Position

Update this file at the end of every course-design review or study session.

## Current phase

Module 1 learner-experience pilot: Lessons 01–02.

## Current status

- Overall programme: 30 weeks, 10 modules.
- Repository duplicate-path issue: corrected; the accidental course/modules/modules directory is removed.
- Module 1: concept sequence, resource map and corrected implementation guide for notebooks 01–14 are committed as drafts; remaining specifications now include pinned sample data, a specific XOR gradient-check target, explicit EOS-optional generation, canonical Transformer helper-file reuse and a consistent experiments/ directory layout. Awaiting learner review and approval.
- Module 1 notebooks: pilot notebooks 01–02 created and clean-kernel checked locally; notebooks 03–14 remain specifications only.
- Modules 2–10: roadmap and module overview pages committed; detailed concept/resource/implementation documents pending.
- Learning execution: not started.
- Capstone: Day 1 build planned; implementation not yet started.

## Current focus

Review the first two guided lessons and their hands-on notebooks:

1. [Lesson 01 — Understand a Neuron](modules/01-foundations/lessons/01-neuron/README.md)
2. [Notebook 01](modules/01-foundations/notebooks/01_neuron_from_scratch.ipynb)
3. [Lesson 02 — From One Neuron to a Network](modules/01-foundations/lessons/02-forward-propagation/README.md)
4. [Notebook 02](modules/01-foundations/notebooks/02_forward_propagation_numpy.ipynb)
5. [Course master implementation index](IMPLEMENTATION_GUIDE.md)

Supporting reference documents:

1. [Concept sequence](modules/01-foundations/concept-sequence.md)
2. [Resource mapping](modules/01-foundations/resources.md)
3. [Corrected implementation guide](modules/01-foundations/implementation-guide.md)
4. [Module overview](modules/01-foundations/README.md)

First assignment:
[Neuron from scratch](modules/01-foundations/assignments/01-neuron-from-scratch.md)

## Findings and corrections from repository audit

- Removed six misplaced duplicate module README files from the accidental nested path course/modules/modules/.
- Confirmed the nested duplicate directory no longer exists and exactly one README remains for each module 01–10 under course/modules/.
- Replaced vague/ambiguous Module 1 cell outlines with fixed dimensions, test data, formulas, tensor shapes, training configuration, causal-attention checks and explicit acceptance criteria.
- Fixed ambiguous MLP topology in Notebook 06 to exactly 2→4→1 with tanh hidden activation and BCE-with-logits.
- Fixed Notebook 11 framework choice to NumPy and Notebook 12 choice to PyTorch.
- Added top-p sampling to Notebook 13.
- Defined an explicit reproducible corpus and non-crossing train/validation pairs for Notebook 08.
- Specified a real shifted next-token target for the embedding-gradient exercise in Notebook 10.
- Updated Module 1 resource mappings with the published chapter sequences and the Tiny Shakespeare dataset source.
- Reduced duplicate assignment content by making the Notebook 01 assignment link to the single authoritative cell specification.

## Next actions

1. Learner reviews Lessons 01–02 and tries the two pilot notebooks in their own development environment.
2. Capture feedback on the explanation sequence, resource guidance and point where hands-on begins.
3. Revise this pattern before applying it to Lessons 03 onward.
4. Keep Module 1 in review until the full set of notebook specifications, resources and assessments are approved.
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

2026-12-27 — added learner-guided Lesson 01–02 pages, pilot notebooks, course-level implementation index and navigation links; pilot notebooks executed locally from clean kernels.
