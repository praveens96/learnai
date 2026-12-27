# Lesson 01 — Understand a Neuron

> **Start here.** This page teaches the idea first, then points you to the reading and the hands-on notebook. You do not need to open the implementation guide before starting the lesson.

**Suggested time:** 60 minutes, including the notebook  
**Prerequisites:** basic Python and comfort with multiplication, addition and arrays. No prior machine-learning experience is assumed.

## Where this lesson fits

We are beginning with the smallest useful building block of a neural network: one artificial neuron.

The next lessons will build on it:

1. One neuron: how inputs are combined.
2. Multiple neurons: how a layer is formed.
3. Loss: how a model measures whether its prediction is wrong.
4. Gradients and backpropagation: how parameters can be adjusted.
5. Training: how a network learns from examples.

For now, our goal is only to understand and calculate a neuron's output. **We are not training anything in this lesson.**

## 1. Why do we need a neuron?

Imagine a small scoring system that receives two numerical signals. One signal should increase the score; the other may decrease it. We want a reusable mathematical unit that can combine those signals and adjust how much each one matters.

An artificial neuron does that. It receives input values, gives each input a weight, adds a bias, and then applies an activation function.

This is a simplified mathematical model inspired by some ideas about biological neurons. It is not a literal simulation of a brain cell.

## 2. Learn the vocabulary before the formula

Read this section in order. These terms will appear throughout the course.

### Input — the information coming in

An input is a feature value supplied to the neuron. In our example there are two inputs:

- x1 = 2
- x2 = 3

In a real application, inputs might represent numerical measurements, image pixels or values produced by an earlier layer.

### Weight — how much each input contributes

Every input has a corresponding weight:

- w1 = 0.5
- w2 = -0.25

A weight scales its input's contribution. A positive weight preserves the sign of the contribution; a negative weight reverses it. During training, the model learns suitable weights from examples. Here, we choose them ourselves so the arithmetic is visible.

### Bias — an adjustable offset

The bias is another parameter added to the weighted inputs. Our example uses b = 0.1.

It gives the neuron an offset that is not tied to one particular input. Changing the bias shifts the weighted sum for every input example, even when the weights stay the same.

### Weighted sum / pre-activation — the raw combined value

First multiply each input by its weight, then add the results and the bias:

z = x1*w1 + x2*w2 + b

With our values:

z = (2 * 0.5) + (3 * -0.25) + 0.1 = 0.35

The value z is called the **weighted sum** or **pre-activation**. It is the value before the activation function is applied.

### Activation function — what happens to the weighted sum?

An activation function transforms the weighted sum into the neuron's output. The choice matters because non-linear activation functions let a network made of multiple layers represent more complex relationships than a stack of linear operations alone.

The first three functions to recognise are:

| Function | What it does | Why it matters |
|---|---|---|
| **ReLU** | Returns 0 for a negative input; leaves a positive input unchanged | A common choice for hidden layers; simple and does not saturate on its positive side |
| **Sigmoid** | Maps a real number to a value between 0 and 1 | Often used when a binary model needs a probability-like output |
| **tanh** | Maps a real number to a value between -1 and 1 | A bounded, zero-centred activation; useful for comparison and in some architectures |

For this course, use ReLU first. We will use the other functions as comparison points. You do not need to memorise their derivatives yet; those belong in the later lesson on gradients.

ReLU is defined as:

ReLU(z) = max(0, z)

So for our z = 0.35, ReLU returns 0.35. If z = -1.4, ReLU returns 0. By contrast, tanh(-1.4) is approximately -0.885, so tanh retains a negative output rather than clipping it to zero.

## 3. Put the pieces together

The complete computation is:

output = f(x1*w1 + x2*w2 + b)

where f is the chosen activation function.

For the example in this lesson:

| Stage | Calculation | Result |
|---|---|---:|
| First input contribution | 2 * 0.5 | 1.00 |
| Second input contribution | 3 * -0.25 | -0.75 |
| Add bias | 1.00 - 0.75 + 0.1 | 0.35 |
| Apply ReLU | max(0, 0.35) | 0.35 |
| Apply tanh instead | tanh(0.35) | ≈ 0.3364 |

This is the same operation for one input example or for many examples. The notebook will make that connection explicit.

## 4. Learn from these resources

Do not start the Micrograd lecture at its neuron timestamp. That section assumes context built earlier in the lecture. Use the resources in this order:

### Required first viewing — build the mental picture

[3Blue1Brown: But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk)

Watch the **whole 18-minute video from 0:00**. It introduces the recognition problem, then neurons, layers, weights and biases, and finally ReLU versus sigmoid. The opening example is part of the explanation, not filler.

Useful points to revisit after the full viewing:

- 02:42 — what are neurons?
- 03:35 — introducing layers
- 11:34 — counting weights and biases
- 17:03 — ReLU versus sigmoid

### Read / interact when you want to explore the diagrams at your own pace

[3Blue1Brown — The Structure of a Neural Network](https://www.3blue1brown.com/lessons/neural-networks/)

This is the written, interactive companion to the visual introduction. Focus on **Neurons** and **How Information Passes Between Layers**. Try the interactive parts rather than only reading the text.

### Read when you want a slower written explanation

[OpenStax — Introduction to Neural Networks, section 7.1](https://openstax.org/books/principles-data-science/pages/7-1-introduction-to-neural-networks)

Focus on the subsection **“Neurons, Weights, Biases, and Activation Functions”** and Example 7.1. It explains the vocabulary and works through a numerical example. You do not need to read the later training material for this lesson.

### Optional implementation context — only after the above

[Andrej Karpathy — Micrograd lecture](https://www.youtube.com/watch?v=VMj-3S1tku0)

If you use this lecture, start at **0:00**, not at 00:52:52. The neuron section at 00:52:52 is a useful later reference, but it is not a standalone introduction. We will return to the lecture's derivative and backpropagation ideas in later lessons.

## 5. Hands-on — build the neuron yourself

**Hands-on begins here.**

Open **[Notebook 01 — Build a Neuron from Scratch](../../notebooks/01_neuron_from_scratch.ipynb)**.

The notebook follows the same order as the lesson. It will ask you to:

1. Define two inputs, two weights and a bias.
2. Calculate the weighted sum and check that it is 0.35.
3. Implement ReLU and tanh and compare their behaviour.
4. Change one weight, then the bias, then the inputs—one thing at a time.
5. Process several input examples together using NumPy.
6. Add a third input and matching weight as your own experiment.

**How to work:** read each notebook explanation, predict the result, run the cell, and explain the result in your own words. Do not just run every cell and move on.

For the complete Module 1 reference catalogue and concept mapping, see [Resources](../../resources.md). For the precise cell sequence and acceptance checks, see [Module 1 implementation guide — Notebook 01](../../implementation-guide.md#notebook-01-neuron). The [course master implementation index](../../../../IMPLEMENTATION_GUIDE.md) explains where implementation guides for every module live.

## 6. What you should take away

A neuron is a weighted combination of its inputs plus a bias, followed by an activation function. The weights control individual input contributions; the bias shifts the combined value; the activation introduces a transformation, often non-linear.

You have calculated an output, not learned it. The weights and bias in this exercise were selected by us. In later lessons, we will see how a model can learn its parameters.

**Next lesson:** [Lesson 02 — From One Neuron to a Network](../02-forward-propagation/README.md).
