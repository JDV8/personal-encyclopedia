# Calculus, derivatives, and the chain rule

**Prerequisites:** [Matrices and linear transformations](02-matrices-and-linear-transformations.md)

Linear algebra lets a model compute an output from its inputs and weights. Calculus tells us how to *improve* those weights. If a language model assigns too low a probability to the right next word, we need to know — for every single one of its millions or billions of parameters — whether nudging that parameter slightly up or slightly down will reduce the error. That question is the exact definition of a derivative.

```mermaid
flowchart LR
    X["x"] --> F["u = f(x)"]
    F --> G["L = g(u)"]
    G -. "dL/du" .-> F
    F -. "dL/dx = (dL/du) · (du/dx)" .-> X
```

## The derivative as sensitivity

For a function `f(x)` of one variable, its **derivative** `df/dx` measures local sensitivity: if you nudge `x` by a tiny amount `h`, how much does `f(x)` change per unit of `h`?

```
df/dx = lim (h -> 0) [ f(x + h) - f(x) ] / h
```

- If `df/dx = 3`, nudging `x` up by `0.001` nudges `f(x)` up by roughly `0.003`.
- If `df/dx = -2`, nudging `x` up by `0.001` pushes `f(x)` *down* by `0.002`.
- If `df/dx = 0`, the function is locally flat — possibly at a minimum, a maximum, or a saddle point.

Geometrically, the derivative is the slope of the tangent line at `x`. In machine learning, we rarely care about closed-form textbook integrals; we care almost exclusively about local slopes so we can walk downhill on an error surface.

## Partial derivatives and the gradient

Real models depend on millions of parameters `w₁, w₂, ..., wₙ`, not one `x`. To measure the sensitivity of a scalar error `L(w₁, ..., wₙ)` to a single weight `wᵢ`, we hold every other weight fixed and differentiate with respect to `wᵢ` alone. That is the **partial derivative** `∂L/∂wᵢ`.

Pack all `n` partial derivatives into a single vector of the same shape as the weights:

```
∇L(w) = [ ∂L/∂w₁, ∂L/∂w₂, ..., ∂L/∂wₙ ]
```

This vector is the **gradient**. It has a crucial geometric property: `∇L(w)` points in the direction of **steepest ascent** — the direction that increases `L` fastest. Therefore, its negative `-∇L(w)` points in the direction of **steepest descent**. Stepping a small distance in the direction `-∇L(w)` is the heart of [gradient descent](../machine-learning/01-learning-from-data/03-gradient-descent-and-learning-rates.md).

## The chain rule

A neural network is a deep composition of simple functions: `L = fₖ(...f₂(f₁(x))...)`. Computing `∂L/∂w` directly from first principles for a 100-layer network would be intractable without the **chain rule**.

Suppose `L` depends on `u`, and `u` depends on `x`. If nudging `x` changes `u` by a factor of `du/dx`, and nudging `u` changes `L` by a factor of `dL/du`, then nudging `x` changes `L` by their product:

```
dL/dx = (dL/du) · (du/dx)
```

When `x` influences `L` through multiple paths (for instance, a weight reused across time steps or a residual branch), the multivariable chain rule says you simply **sum** the contributions from every path:

```
∂L/∂x = Σᵢ (∂L/∂uᵢ) · (∂uᵢ/∂x)
```

This is the entire mathematical engine behind [autograd and backpropagation](../machine-learning/01-learning-from-data/04-autograd-and-backpropagation.md). As Andrej Karpathy demonstrates in `micrograd`, every basic operation (addition, multiplication, exponentiation, matrix multiply) only needs to know its own local derivative; multiplying those local derivatives backward from the loss gives exact gradients for every parameter in the graph.

## Jacobians and matrix calculus

When a layer maps a vector `x` (size `n`) to a vector `y` (size `m`), the collection of all `m × n` partial derivatives `∂yᵢ/∂xⱼ` is called the **Jacobian matrix**. In practice, deep learning frameworks rarely materialize huge Jacobians explicitly; instead they compute **vector-Jacobian products (VJPs)** — directly multiplying the upstream gradient vector by the layer's local derivative rule. For a linear layer `Y = XW`, the backward pass is just two matrix multiplications (`dX = dY · Wᵀ` and `dW = Xᵀ · dY`), which is why backward passes run at roughly twice the cost of forward passes on GPUs.

## Key ideas

- A derivative measures local sensitivity: how fast an output changes when an input is nudged.
- The gradient collects all partial derivatives of a scalar loss into a vector pointing in the direction of steepest increase.
- The chain rule multiplies local derivatives along paths and sums across parallel paths.
- Backpropagation is simply the systematic, reverse-mode application of the chain rule through a computation graph.

## Where this leads

- Next: [Probability and distributions](04-probability-and-distributions.md)
- Related: [Gradient descent and learning rates](../machine-learning/01-learning-from-data/03-gradient-descent-and-learning-rates.md), [Autograd and backpropagation](../machine-learning/01-learning-from-data/04-autograd-and-backpropagation.md)
