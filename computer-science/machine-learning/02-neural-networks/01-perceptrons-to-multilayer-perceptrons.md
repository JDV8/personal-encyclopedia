# Perceptrons to multilayer perceptrons

**Prerequisites:** [Matrices and linear transformations](../../foundations/02-matrices-and-linear-transformations.md), [Autograd and backpropagation](../01-learning-from-data/04-autograd-and-backpropagation.md)

The simplest neural building block is a single artificial **neuron** (inspired loosely by biological synapses, though mathematically much simpler). It takes a vector of input numbers `x = [x₁, ..., xₙ]`, computes a weighted sum with learnable weights `w` plus a bias `b`, and passes the result through an activation function `σ`:

```
y = σ(w · x + b)
```

![Feedforward neural network with input, hidden, and output layers](images/01-multilayer-perceptron.png)

*A multilayer perceptron (MLP) with an input layer, one hidden layer, and an output layer. Credit: Glosser.ca. License: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0). Source: [File:Colored neural network.svg](https://commons.wikimedia.org/wiki/File:Colored_neural_network.svg).*

## The Perceptron and the XOR barrier

In 1957, Frank Rosenblatt built the **Perceptron** — a single neuron with a hard step function (output 1 if `w · x + b > 0`, else 0). Geometrically, `w · x + b = 0` defines a straight line (in 2D) or flat hyperplane (in higher dimensions) that slices input space into two halves.

That geometric picture immediately reveals a fatal limitation proved famously by Marvin Minsky and Seymour Papert in 1969: a single neuron can only solve **linearly separable** problems. Consider the logical **XOR** function:

- `(0, 0) → 0` and `(1, 1) → 0`
- `(0, 1) → 1` and `(1, 0) → 1`

Plot those four points on a square: the two `1`s sit on opposite corners and the two `0`s sit on the other diagonal. No single straight line can separate them.

## Stacking layers: the Multilayer Perceptron (MLP)

The fix is deceptively simple: arrange many neurons side by side into a **layer**, and feed that layer's outputs as inputs into a *second* layer. This architecture is called a **Multilayer Perceptron (MLP)** or **feedforward neural network**.

Using matrix notation, a 2-layer MLP computes:

```
h = σ(W₁ x + b₁)      # hidden layer
ŷ = W₂ h + b₂         # output layer
```

Geometrically, the first layer bends and folds input space so that points which were not linearly separable (like XOR) become linearly separable for the second layer. In fact, the **Universal Approximation Theorem** (Cybenko 1989; Hornik 1991) proves that an MLP with just *one* sufficiently wide hidden layer and a non-polynomial activation can approximate any continuous function on a bounded domain to arbitrary precision.

In practice, however, *deep* networks (many moderate layers) represent complex hierarchical functions exponentially more efficiently than *shallow, ultra-wide* networks — learning edges from pixels, shapes from edges, or syntax from words and reasoning from syntax.

## Where MLPs live inside LLMs

MLPs did not disappear when Transformers arrived. Inside every single layer of GPT, Llama, or Claude, roughly **two-thirds of all parameters** sit inside a simple 2-layer MLP (the feed-forward block) applied identically to every token position! Understanding MLPs means you already understand the bulk of a Transformer's parameter budget.

## Key ideas

- A single neuron computes `σ(w · x + b)` and draws one flat linear boundary through space.
- Single-layer perceptrons cannot solve non-linearly separable functions such as XOR.
- Stacking hidden layers with nonlinearities creates an MLP capable of approximating arbitrary continuous functions.
- Inside modern Transformers, MLPs account for roughly two-thirds of the model's weights.

## Where this leads

- Next: [Activation functions and nonlinearity](02-activation-functions-and-nonlinearity.md)
- Related: [Feed-forward blocks and SwiGLU](../large-language-models/02-the-transformer/06-feed-forward-blocks-and-swiglu.md), [Perceptrons and the AI winters](../large-language-models/07-history/03-perceptrons-and-the-ai-winters.md)
