# Assignment 01 — Neuron from Scratch

- Notebook: neuron_from_scratch.ipynb
- Estimated time: 60–90 minutes
- Status: Draft implementation specification
- Prerequisites: Python functions, NumPy arrays, multiplication and addition

## Learning objective

Implement a single artificial neuron for one example and for a batch of examples. Understand how input features, weights, bias and activation determine output.

This is a forward-computation exercise. It does not train the neuron or calculate gradients; training and backpropagation are later assignments.

## Resource mapping

- [Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html): main conceptual/coding introduction to neurons and MLPs. Follow the neuron section and associated notebook. Our NumPy exercise below is a separate, smaller implementation.
- [3Blue1Brown — Gradient Descent](https://www.3blue1brown.com/lessons/gradient-descent): optional visual intuition for parameter changes and optimisation. It is not needed to implement this notebook and does not provide its NumPy instructions.

## Mathematical model

For input vector x, weight vector w and scalar bias b:

z = dot(x, w) + b
output = activation(z)

Use this illustrative example:

- x = [2.0, 3.0]
- w = [0.5, -0.25]
- b = 0.1
- Expected weighted sum: 0.35

## Cell-by-cell implementation

| Cell | Type | Purpose | Implementation | Expected result |
|---:|---|---|---|---|
| 1 | Markdown | State objective and formula | Explain forward computation only | Distinguish inference from training |
| 2 | Code | Import dependency | import numpy as np | Import succeeds |
| 3 | Code | Define a single example | Create x and w arrays and scalar b | x.shape and w.shape are (2,) |
| 4 | Code | Calculate weighted sum | np.dot(x, w) + b | z is approximately 0.35 |
| 5 | Code | Implement activations | ReLU with np.maximum; tanh with np.tanh | Functions handle scalar and array values |
| 6 | Code | Apply activations | Print raw, ReLU and tanh outputs | ReLU(0.35)=0.35; tanh(0.35)≈0.3364 |
| 7 | Code | Change one weight | Set w_changed=[0.75,-0.25] | Weighted sum becomes 0.85 |
| 8 | Code | Change bias | Set b_changed=0.4 | Weighted sum becomes 0.65 |
| 9 | Code | Change inputs | Set x_changed=[1.0,2.0] | Weighted sum becomes 0.1 |
| 10 | Code | Process a batch | X=[[2,3],[1,2],[-1,4]]; calculate X @ w + b | [0.35, 0.10, -1.40] |
| 11 | Code | Apply batch ReLU | Apply ReLU elementwise | [0.35, 0.10, 0.00] |
| 12 | Code | Validate results | Use np.isclose and np.allclose | Assertions pass |
| 13 | Markdown | Record observations | Explain effect of each input, weight and bias change | Correctly distinguishes feature contribution from bias shift |

## Reference implementation

Attempt the cells independently before consulting this reference.

~~~python
import numpy as np

x = np.array([2.0, 3.0])
w = np.array([0.5, -0.25])
b = 0.1

z = np.dot(x, w) + b

def relu(value):
    return np.maximum(0, value)

def tanh(value):
    return np.tanh(value)

print("raw:", z)
print("relu:", relu(z))
print("tanh:", tanh(z))

X = np.array([
    [2.0, 3.0],
    [1.0, 2.0],
    [-1.0, 4.0],
])

batch_z = X @ w + b
print("batch raw:", batch_z)
print("batch relu:", relu(batch_z))

assert np.isclose(z, 0.35)
assert np.isclose(relu(z), 0.35)
assert np.isclose(tanh(z), np.tanh(0.35))
assert np.allclose(batch_z, [0.35, 0.10, -1.40])
assert np.allclose(relu(batch_z), [0.35, 0.10, 0.0])
~~~

## Expected output

~~~text
raw: 0.35
relu: 0.35
tanh: 0.3363755443363322
batch raw: [ 0.35  0.1  -1.4 ]
batch relu: [0.35 0.1  0. ]
~~~

## Experiments

1. Change only the first weight. Explain how the first feature's contribution changes.
2. Change only the second weight. Explain why its direction differs in this example.
3. Change the bias while holding inputs and weights fixed. Explain why it shifts each pre-activation by the same amount.
4. Test negative and positive values with ReLU and tanh.
5. Add a third input and matching weight. Confirm the neuron generalises without changing its formula.

## Understanding questions

1. What is the difference between an input feature and a weight?
2. Why does each input have a corresponding weight?
3. What does bias contribute?
4. What is the difference between weighted sum z and activated output?
5. Why do multilayer networks need nonlinear activations?
6. Why is this notebook not yet training a neuron?

## Completion criteria

- [ ] Notebook runs top-to-bottom.
- [ ] Outputs match expected results.
- [ ] Assertions pass.
- [ ] Learner can add a third input and corresponding weight without help.
- [ ] Learner can explain input, weight, bias and activation.
- [ ] Observations from at least three experiments are recorded.

## Capstone relationship

No code is promoted directly into the Knowledge Assistant. This is a first-principles laboratory that establishes vocabulary and mathematical foundations for later model and transformer work.
