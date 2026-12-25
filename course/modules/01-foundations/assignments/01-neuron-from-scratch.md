# Assignment 01 — Neuron from Scratch

- Notebook: neuron_from_scratch.ipynb
- Target time: 45 minutes
- Status: Draft; review against the Module 1 implementation guide
- Objective: implement a single neuron's forward computation for one example and a batch.

## What you are learning

A neuron receives a feature vector, multiplies each feature by its corresponding weight, adds a bias, then applies an activation function.

For x, w and scalar bias b:

- z = dot(x,w) + b
- output = activation(z)

This is a forward-computation exercise only. It does not train the neuron or calculate gradients; training comes later.

## Learning resources

- [Karpathy — Micrograd lecture](https://www.youtube.com/watch?v=VMj-3S1tku0): use the neuron segment beginning at 00:52:52 for conceptual and coding context. It is not the same as this NumPy assignment.
- [3Blue1Brown — Gradient Descent](https://www.3blue1brown.com/lessons/gradient-descent/): optional visual intuition for how parameters are adjusted during optimisation. It is not the implementation tutorial for this notebook.

## Authoritative cell-by-cell specification

Follow **Notebook 01 — neuron_from_scratch.ipynb** in the [Module 1 Implementation Guide](../implementation-guide.md).

The fixed example is:

~~~python
x = np.array([2.0, 3.0])
w = np.array([0.5, -0.25])
b = 0.1
~~~

Expected weighted sum: 0.35.

The implementation guide contains the complete 13-cell sequence, expected outputs, assertions, experiments and completion criteria. It is the single source of truth for the cell sequence; this assignment page intentionally does not duplicate that plan.

## Completion criteria

- [ ] Notebook runs top-to-bottom.
- [ ] Scalar and batch outputs match the expected values in the implementation guide.
- [ ] Assertions pass.
- [ ] You can explain input, weight, bias, pre-activation and activation.
- [ ] You can add a third input and matching weight without help.
- [ ] You record observations from at least three experiments.

## Review questions

1. What is the difference between an input feature and its weight?
2. What does the bias contribute?
3. What is the difference between the weighted sum and activated output?
4. Why do multilayer networks need nonlinear activations?
5. Why is this notebook not yet training a neuron?

## Capstone relationship

This first-principles exercise is a learning lab. Its code is not promoted directly into the Knowledge Assistant application.
