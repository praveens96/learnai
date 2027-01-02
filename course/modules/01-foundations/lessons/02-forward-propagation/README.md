# Lesson 02 — From One Neuron to a Network

> **Start here after Lesson 01.** We will reuse the neuron's weighted-sum operation and connect several neurons into layers. The goal is to understand how the data moves through a small network before worrying about training it.

**Suggested time:** 75 minutes, including the notebook  
**Prerequisites:** [Lesson 01 — Understand a Neuron](../01-neuron/README.md) and basic NumPy arrays.

## Where we are going

In Lesson 01, one neuron combined a set of inputs and produced one output. A network becomes more expressive by placing several neurons in a layer and feeding their outputs into another layer.

In this lesson, you will build a small network:

**2 input features → 3 hidden neurons → 1 output**

This is a forward pass. We are calculating what the network currently outputs for fixed parameters. We are not teaching it to produce a desired answer yet.

## 1. Why do we need layers?

Think about recognising a handwritten digit. A single weighted combination of every pixel would be a very limited way to describe the image. A network can instead form several intermediate combinations. Different hidden neurons can respond to different patterns, and a later layer can combine those responses.

A **layer** is a group of neurons that perform computations at the same stage. The **hidden layer** sits between the input and the final output; it is called hidden because its values are intermediate representations, not the original inputs or final answer.

For our small example:

- The input contains two features.
- The hidden layer contains three neurons. Each neuron has its own two weights and one bias.
- The output layer combines the three hidden values into one number.

The number of hidden neurons is a design choice. Three is small enough to inspect by hand.

## 2. Learn the new vocabulary

### Forward propagation

**Forward propagation** (or a **forward pass**) means calculating the output by moving from the input layer through each layer in order. Each layer uses its current weights and biases.

### Batch

A **batch** is a group of examples processed together. In this notebook, four rows of input are processed in one pass. Processing a batch does not mean that the model has four sets of weights: the same model parameters are reused for every row.

### Weight matrix

In Lesson 01, the weights were a vector because one neuron had two inputs. A layer with three neurons needs a separate pair of weights for each neuron. We store all of those weights in a **matrix**.

Our first weight matrix has shape (2, 3):
- 2 rows correspond to the two input features.
- 3 columns correspond to the three hidden neurons.

### Bias vector

Each hidden neuron has its own bias, so the bias has shape (1, 3). When we process four examples, NumPy broadcasts that one bias row across the four rows.

### Hidden activation

The weighted sums from the hidden layer are passed through ReLU. The resulting values are called hidden activations. They become the inputs to the output layer.

### Affine transformation

A layer first performs matrix multiplication and adds a bias:

Z = XW + b

This is an affine transformation. It is the same weighted-sum operation from Lesson 01, written for many examples and neurons at once.

## 3. Follow one forward pass

Let's understand the shapes before looking at code. We will process a batch of four examples, each with two input features.

| Name | Shape | Meaning |
|---|---:|---|
| X | (4, 2) | 4 examples, 2 input features |
| W1 | (2, 3) | 2 input features connect to 3 hidden neurons |
| b1 | (1, 3) | one bias for each hidden neuron |
| Z1 | (4, 3) | weighted sums for all 4 examples and 3 neurons |
| A1 | (4, 3) | hidden values after ReLU |
| W2 | (3, 1) | 3 hidden values connect to 1 output |
| b2 | (1, 1) | one output bias |
| Z2 | (4, 1) | one output for each example |

The first layer calculates:

Z1 = XW1 + b1

A1 = ReLU(Z1)

The second layer calculates:

Z2 = A1W2 + b2

Notice how the inner dimensions line up: (4, 2) @ (2, 3) produces (4, 3). Then (4, 3) @ (3, 1) produces (4, 1).

A helpful way to read matrix multiplication is: **the output has the same number of rows as the left matrix and the same number of columns as the right matrix. The two inner dimensions must match.**

### What do those hidden neurons actually do?

All three hidden neurons receive the same two input values, but each has its own weights and bias. So they calculate three different weighted combinations. After ReLU, the input [0, 0] becomes [0, 0.25, 0.75] in our deliberately chosen example. For [1, 0], the hidden values become [0.75, 0, 1.25].

This is the important idea: **a layer creates several different views of the same input**. The next layer can combine those intermediate values. In a trained network, the weights are learned from data; our example values are hand-picked only to make the calculations visible.

## 4. Learn from these resources

### Required visual revisit

If you watched the whole 3Blue1Brown video in Lesson 01, revisit these parts:

[3Blue1Brown — But what is a neural network?](https://www.youtube.com/watch?v=aircAruvnKk)

- 03:35 — introducing layers
- 05:31 — why layers?
- 08:38 — edge-detection example
- 11:34 — counting weights and biases
- 13:26 — notation and linear algebra

If you have not watched the full video, start at **0:00 first**. The chapter markers are revision points, not substitutes for the setup.

### Read / interact to see how layers pass information

[3Blue1Brown — The Structure of a Neural Network](https://www.3blue1brown.com/lessons/neural-networks/)

Read **How Information Passes Between Layers**. It uses a handwritten-digit example to show how one layer can respond to a pattern and how the next layer can combine those responses.

### Read to reinforce the network structure

[OpenStax — Introduction to Neural Networks, section 7.1](https://openstax.org/books/principles-data-science/pages/7-1-introduction-to-neural-networks)

Review the discussion and diagram showing input, hidden and output layers. Focus on how the output of one layer becomes the input to the next.

### Optional reference for matrix multiplication

[NumPy — matmul](https://numpy.org/doc/stable/reference/generated/numpy.matmul.html)

Use this as an API reference if you want to understand the @ operator and matrix multiplication rules in more detail. It is not required reading before the notebook.

## 5. Hands-on — connect the neurons

**Hands-on begins here.**

Open **[Notebook 02 — Forward Propagation Through Layers](../../notebooks/02_forward_propagation_numpy.ipynb)**.

You will:

1. Create a batch of four two-feature examples.
2. Set up a two-layer network with visible, deliberately chosen weights and biases.
3. Implement the reusable affine operation A @ W + b.
4. Calculate the hidden weighted sums and apply ReLU.
5. Calculate the output layer values.
6. Wrap the pass in a reusable forward() function.
7. Check the shapes and compare a batch pass with a single-example pass.
8. Experiment with batch size, hidden width and a deliberate shape mismatch.

The starter parameters are chosen for teaching visibility: the hidden neurons respond differently to the inputs. Later, we will introduce random initialisation and learn why parameter initialisation matters.

For additional reading beyond this lesson, the [optional resource catalogue](../../resources.md) contains the wider Module 1 reference list. The notebook itself contains the hands-on sequence, expected outputs and checks; you do not need the implementation guide to complete it.

## 6. What you should take away

A network is a composition of layers. Each layer repeats the same basic idea from Lesson 01, but matrix operations let us compute many neurons and many examples together.

You should now be able to explain:
- what the hidden layer contributes;
- why the first weight matrix has shape (2, 3);
- why changing batch size does not change the model's weight shapes;
- how the output shape follows from the matrix dimensions.

This network still has fixed parameters. We have not measured whether its outputs are good or bad. That is the next step.

## 7. Recommended deep dive — non-linearity, hidden layers and XOR

Before moving to loss functions, read [Non-Linearity, Hidden Layers and XOR](hidden-layers-and-xor.md). It builds on this forward-pass lesson to explain why linear layers alone are limited, how hidden neurons create intermediate representations, why two hidden neurons can represent XOR, and how the gradients in a small training example follow from the chain rule.

**Next lesson:** Lesson 03 — Loss Functions: How Does a Model Know It Is Wrong?
