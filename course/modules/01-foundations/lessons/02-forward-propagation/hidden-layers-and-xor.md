# Deep Dive — Non-Linearity, Hidden Layers and XOR

> **Read after Lesson 02.** This companion explains why a network needs non-linear activations, what a hidden layer contributes, and where the gradients in a small XOR training example come from. It is a conceptual bridge into the lessons on loss, derivatives and backpropagation—not a replacement for those lessons.

## 1. First distinguish layers from neurons

A **layer** is a group of neurons that compute at the same stage. A hidden layer is a layer between the input and output.

Our XOR example uses this architecture:

**2 inputs → 1 hidden layer with 2 neurons → 1 output neuron**

That is one hidden layer, not two hidden layers. The earlier example with four hidden neurons also had just one hidden layer. The number of neurons (width) and the number of layers (depth) are separate design choices.

Each hidden neuron receives both inputs. It has its own weights and bias, so it can produce a different intermediate value:

\[
z_1=w_{11}x_1+w_{21}x_2+b_1,\qquad h_1=f(z_1)
\]

\[
z_2=w_{12}x_1+w_{22}x_2+b_2,\qquad h_2=f(z_2)
\]

The same operation is applied to both neurons; their parameters differ. The activation function is applied independently to each neuron. It does not select one neuron.

## 2. Why a stack of linear layers is still limited

A neuron first computes a weighted sum plus a bias:

\[
z=w_1x_1+w_2x_2+b
\]

This is an affine function. In two dimensions, a threshold applied to it creates a straight-line decision boundary.

Suppose we stack layers but use no non-linear activation—equivalently, the activation is the identity function. The output of one layer is just another affine transformation. Composing affine transformations still gives an affine transformation.

For example:

\[
h=W_1x+b_1
\]

\[
o=W_2h+b_2
\]

Substitute the first equation into the second:

\[
o=W_2(W_1x+b_1)+b_2
\]

\[
o=(W_2W_1)x+(W_2b_1+b_2)
\]

This is still one affine transformation of the original input. Adding more linear layers does not change that fact.

### Why XOR exposes the limitation

XOR produces 1 for opposite input pairs and 0 for matching pairs:

| x1 | x2 | XOR |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

No single straight line can put both 1-labelled points on one side and both 0-labelled points on the other. This is the limitation shown in the University of Toronto linear-classification reading.

The problem is not that the network has too few linear layers. The problem is that the overall function remains linear/affine.

## 3. A quadratic equation can solve XOR too

This is a useful connection to feature engineering. For binary inputs, this equation gives XOR exactly:

\[
y=x_1+x_2-2x_1x_2
\]

The product \(x_1x_2\) is an **interaction term**: it represents a relationship that depends on both inputs together.

| x1 | x2 | x1 + x2 - 2x1x2 |
|---:|---:|---:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

So a quadratic equation is already non-linear and can solve this particular problem. We could manually add the interaction feature and solve XOR without a hidden layer.

The trade-off is that we had to know which interaction term to create. For a larger problem, manually guessing useful squared terms, products and higher-order interactions can become difficult. A neural network instead learns useful intermediate transformations through its weights and activations. It does not remove the need to choose an architecture, but it reduces the need to hand-design every useful feature.

## 4. How two hidden neurons can represent XOR

First, use a simple **step activation** just to make the logic visible:

\[
step(z)=
\begin{cases}
1 & z\geq 0\\
0 & z<0
\end{cases}
\]

We can manually construct two hidden neurons:

\[
h_1=step(x_1-x_2-0.5)
\]

\[
h_2=step(-x_1+x_2-0.5)
\]

For these four binary input combinations:

- H1 is 1 only for input (1, 0).
- H2 is 1 only for input (0, 1).

The output neuron combines them:

\[
y=step(h_1+h_2-0.5)
\]

| x1 | x2 | h1 | h2 | Output |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 1 | 0 | 0 | 0 |

> **Remember this distinction:**
> - Hidden neurons identify intermediate patterns.
> - Activation functions introduce non-linearity.
> - Output neurons combine those intermediate patterns to produce the answer.
>
> Here, “identify patterns” is a helpful way to describe the hand-designed XOR example. In a trained network, a hidden neuron's representation is not necessarily a neat, human-readable pattern.

This is a **hand-designed demonstration**. We chose the weights and biases to show one way two hidden neurons can create useful intermediate features.

It explains why two hidden neurons are sufficient for this construction. In this standard one-hidden-layer XOR setup, a single hidden threshold neuron cannot create both separated positive cases. The two neurons are not two layers, and the activation function does not choose between them.

### Important: the step activation is for explanation, not our training code

The step function jumps suddenly from 0 to 1. Its derivative is zero almost everywhere and undefined at the threshold, so it is not suitable for ordinary gradient-based learning.

For the trainable XOR example, we used **sigmoid** instead. It is smooth and differentiable, so gradients can be calculated. Training adjusts the weights and biases. The learned hidden neurons are not guaranteed to match the hand-designed H1 and H2 conditions above; they only need to work together to produce the right output.

## 5. Why use sigmoid in the hidden layer and output layer?

The two uses have related mathematics, but different purposes.

### Hidden neurons: introduce non-linearity

A hidden neuron first computes \(z\), then applies an activation:

\[
h=sigmoid(z)=\frac{1}{1+e^{-z}}
\]

The critical reason for applying an activation in a hidden layer is to introduce non-linearity. Without a non-linear activation, multiple layers collapse into one affine transformation.

Sigmoid also maps values into (0, 1), but that range is not the main reason to use it in a hidden layer. Other non-linear activations can be used:

| Activation | Formula | Output range | Common context |
|---|---|---|---|
| Sigmoid | \(1/(1+e^{-z})\) | (0, 1) | Binary output; also useful in small teaching examples |
| tanh | \(\tanh(z)\) | (-1, 1) | Smooth, zero-centred hidden activation |
| ReLU | \(\max(0,z)\) | [0, infinity) | Common hidden-layer activation |
| GELU / SwiGLU | More involved functions | Varies | Used in many modern Transformer architectures |

No one activation is required for every network.

### Output neuron: match the output to the task

Our XOR task is binary classification. The output neuron computes a score and applies sigmoid to turn it into a value between 0 and 1. We interpret that value as the model's estimated probability of class 1.

Other tasks use different output conventions. For example, multiclass classification commonly uses softmax across class scores, while regression may use a linear output.

## 6. What the small Python network is doing

The trainable example uses:

**2 inputs → 2 sigmoid hidden neurons → 1 sigmoid output neuron**

For each input pair, the forward pass is:

\[
h_1=sigmoid(w_{11}x_1+w_{21}x_2+b_1)
\]

\[
h_2=sigmoid(w_{12}x_1+w_{22}x_2+b_2)
\]

\[
p=sigmoid(v_1h_1+v_2h_2+b_{out})
\]

Here:

- \(h_1,h_2\) are hidden activations: intermediate values produced by the hidden neurons.
- \(p\) is the prediction.
- \(w\), \(v\), and \(b\) are trainable parameters.

The code uses the same calculation for each neuron, with different parameters. It starts with random weights and then learns by repeatedly predicting, calculating gradients and updating parameters.

## 7. Where the gradient formulas come from

The simplified training code uses a sigmoid output and binary cross-entropy loss. For one example, the loss is:

\[
L=-[y\log(p)+(1-y)\log(1-p)]
\]

Here \(y\) is the correct binary target and \(p\) is the predicted probability.

### Gradient in machine learning

A **gradient** is a vector of partial derivatives. It measures how the loss changes when each parameter is adjusted slightly, considering one parameter at a time while holding the others fixed.

For weights \(w=[w_0,w_1,\ldots,w_D]^\top\):

\[
\nabla_w L =
\begin{bmatrix}
\frac{\partial L}{\partial w_0} \\
\frac{\partial L}{\partial w_1} \\
\vdots \\
\frac{\partial L}{\partial w_D}
\end{bmatrix}
\]

**Geometric intuition:** Imagine standing on a hillside. Your east-west position is \(w_1\), your north-south position is \(w_2\), and the hillside's elevation is the loss \(L\).

- The partial derivative with respect to \(w_1\) tells you the slope if you move strictly east-west.
- The partial derivative with respect to \(w_2\) tells you the slope if you move strictly north-south.
- Combining those partial derivatives into the gradient vector gives the direction of steepest uphill increase.
- The gradient's magnitude describes how steep that direction is. A magnitude near zero indicates a locally flat or stationary point; it does not by itself prove that the point is a minimum.

To reduce the loss, gradient descent moves in the **opposite direction**:

\[
w \leftarrow w - \alpha\nabla_w E(w)
\]

Here, \(\alpha\) is the learning rate, which controls the step size. In a gradient-descent step, the gradients for the parameters are calculated and the parameters are updated together. The small XOR code later in this section performs this update after each training example; that is a stochastic-gradient-descent variant of the same idea.

When this loss is combined with a sigmoid output, the derivative with respect to the output neuron's pre-activation simplifies to:

\[
error=\frac{\partial L}{\partial z_{out}}=p-y
\]

That is why the code starts with:

\[
error=prediction-target
\]

It is not a universal error formula for every loss and output activation. It is the useful simplification for this particular sigmoid + binary-cross-entropy combination.

### Gradients for the output parameters

The output weighted sum is:

\[
z_{out}=v_1h_1+v_2h_2+b_{out}
\]

Using the chain rule:

\[
\frac{\partial L}{\partial v_1}
=
\frac{\partial L}{\partial z_{out}}
\frac{\partial z_{out}}{\partial v_1}
=error\cdot h_1
\]

Likewise:

\[
dv_1=error\cdot h_1
\]

\[
dv_2=error\cdot h_2,\qquad db_{out}=error
\]

These are exactly the code lines:

`dv1 = error * h1`, `dv2 = error * h2`, `dbout = error`.

### Send the learning signal to hidden neuron 1

The output depends on \(h_1\), and \(h_1\) depends on \(z_1\). Apply the chain rule through both operations:

\[
\frac{\partial L}{\partial z_1}
=
\frac{\partial L}{\partial z_{out}}
\frac{\partial z_{out}}{\partial h_1}
\frac{\partial h_1}{\partial z_1}
\]

For sigmoid, \(h_1=sigmoid(z_1)\), and its derivative is \(h_1(1-h_1)\). Also, the derivative of \(z_{out}\) with respect to \(h_1\) is \(v_1\). Therefore:

\[
dz_1=error\cdot v_1\cdot h_1(1-h_1)
\]

That is the origin of:

`dz1 = error * v1 * h1 * (1-h1)`.

The same reasoning gives:

`dz2 = error * v2 * h2 * (1-h2)`.

### Gradients for the input-to-hidden parameters

The first hidden neuron's weighted sum is:

\[
z_1=w_{11}x_1+w_{21}x_2+b_1
\]

So:

\[
\frac{\partial z_1}{\partial w_{11}}=x_1,\qquad
\frac{\partial z_1}{\partial w_{21}}=x_2,\qquad
\frac{\partial z_1}{\partial b_1}=1
\]

Applying the chain rule:

\[
dw_{11}=dz_1x_1,\qquad dw_{21}=dz_1x_2,\qquad db_1=dz_1
\]

The formulas for neuron 2 are identical in structure, using \(dz_2\).

This is why the code contains:

`dw11 = dz1 * x1`, `dw21 = dz1 * x2`, `db1 = dz1`, and the corresponding expressions for neuron 2.

### Update each parameter

A gradient estimates how the loss changes when a parameter changes. Gradient descent moves the parameter in the negative-gradient direction:

\[
parameter \leftarrow parameter - learning\_rate \times gradient
\]

For example:

`v1 -= learning_rate * dv1`

The learning rate controls the step size. The training loop repeats this process so the predictions can improve. A very large learning rate can overshoot or become unstable; a very small one can make learning slow.

In this small Python example, the code updates after each training example (stochastic gradient descent). The earlier NumPy batch example calculated gradients across a batch and averaged them. Both follow the same gradient-based principle.

## 8. How this connects to LLMs

The learning principle carries over to Transformer-based language models:

1. The model processes token representations and predicts next-token scores.
2. A loss function compares the scores with the correct next token.
3. Backpropagation applies the chain rule through the model to calculate gradients.
4. An optimiser such as AdamW updates the model's parameters.

The architecture is much richer than XOR: Transformers include attention, feed-forward layers, residual connections and normalisation. Their hidden dimensions are vectors, not just the two scalar activations in our toy example. Modern Transformer models also use activations such as GELU or SwiGLU rather than necessarily using sigmoid in every hidden neuron.

During ordinary inference, a deployed model uses its learned parameters to generate outputs; it does not update those parameters just because a user asks a question.

## 9. Check your understanding

You should be able to explain these statements in your own words:

- A layer is a stage; neurons are the computations within that stage.
- Multiple linear layers without a non-linear activation still reduce to one affine transformation.
- XOR cannot be separated by one straight-line decision boundary.
- A quadratic interaction term can solve XOR if we engineer it explicitly.
- A hidden layer creates intermediate representations by applying learned transformations to the inputs.
- Each hidden neuron applies its activation independently; the activation function does not select a neuron.
- Backpropagation uses the chain rule to calculate how every parameter affects the loss.
- Gradient descent uses those gradients to update the parameters.

If one point is still unclear, revisit the relevant section before moving to the loss and backpropagation lessons.

## 10. Further reading

1. [University of Toronto — Limitations of Linear Models](https://www.teach.cs.toronto.edu/~csc311notes/linear_classification/limitations_of_linear_models.html) — the linear-classification limitation that motivates the XOR example.
2. [University of Toronto — Expressiveness of Neural Networks](https://www.teach.cs.toronto.edu/~csc311notes/neural_networks/expressiveness.html) — explains how hidden layers and non-linear activations expand the functions a neural network can represent; read this immediately after the limitations page.
3. [3Blue1Brown — The Structure of a Neural Network](https://www.3blue1brown.com/lessons/neural-networks/) — visual explanation of neurons, layers and information flow.
4. [Michael Nielsen — How the Backpropagation Algorithm Works](https://neuralnetworksanddeeplearning.com/chap2.html) — a derivation-focused explanation of backpropagation and the chain rule.
5. [Karpathy — Micrograd lecture](https://www.youtube.com/watch?v=VMj-3S1tku0) — a code walkthrough that builds intuition for derivatives, computation graphs and manual backpropagation.