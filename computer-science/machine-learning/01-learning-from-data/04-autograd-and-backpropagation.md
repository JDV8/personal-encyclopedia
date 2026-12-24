# Autograd and backpropagation

**Prerequisites:** [Calculus, derivatives, and the chain rule](../../foundations/03-calculus-derivatives-and-the-chain-rule.md), [Gradient descent and learning rates](03-gradient-descent-and-learning-rates.md)

A modern Large Language Model has billions of weights. If you tried to estimate each weight's derivative numerically — nudging `w₁` by `h = 10⁻⁵` and re-running the entire network, then nudging `w₂` and re-running again — computing a single gradient would require *billions* of forward passes. **Backpropagation** (reverse-mode automatic differentiation) computes the exact gradient for *every single parameter simultaneously* in just **one** backward sweep, costing roughly twice a single forward pass.

```mermaid
flowchart LR
    X1["x₁ = 2.0<br/>grad = -1.5"] --> M1["×"]
    W1["w₁ = -3.0<br/>grad = 1.0"] --> M1
    M1 -->|"x₁w₁ = -6.0<br/>grad = 0.5"| A1["+"]
    B["b = 6.88<br/>grad = 0.5"] --> A1
    A1 -->|"n = 0.88<br/>grad = 0.5"| T["tanh"]
    T -->|"o = 0.707<br/>grad = 1.0"| OUT["Output o"]
```

## Computation graphs and Karpathy's `micrograd`

In [*The spelled-out intro to neural networks and backpropagation: building micrograd*](https://www.youtube.com/watch?v=VMj-3S1tku0), Andrej Karpathy demystifies deep learning frameworks by building a complete automatic differentiation (**autograd**) engine in ~100 lines of Python.

The core abstraction is a tiny `Value` wrapper around a single scalar number. Whenever you write `c = a * b` or `o = n.tanh()`, `micrograd` does two things:

1. Computes the forward numerical value (`c.data = a.data * b.data`).
2. Records pointers to the inputs (`a` and `b`) and stores a tiny `_backward` closure that knows that single operation's local derivative rule.

As your program runs forward, it silently constructs a **directed acyclic graph (DAG)** — the **computation graph** — tracing every arithmetic operation from inputs and weights all the way to the scalar loss `L`.

## Local rules: how gradients flow backward

To compute `∂L/∂v` for every node `v` in the graph, we sort the graph topologically, set `L.grad = 1.0` (since `∂L/∂L = 1`), and walk backward from output to inputs applying the chain rule at each gate:

- **Addition gate (`c = a + b`):** local derivatives are `1` and `1`. An addition node is a **gradient distributor** — it copies the upstream gradient `c.grad` directly to both `a` and `b` unchanged. (This seemingly trivial fact is why [residual connections](../02-neural-networks/04-residual-connections-and-deep-signal-flow.md) create "gradient superhighways" through 100-layer Transformers!)
- **Multiplication gate (`c = a * b`):** local derivatives swap the operands: `∂c/∂a = b` and `∂c/∂b = a`. So `a.grad += b.data * c.grad` and `b.grad += a.data * c.grad`.
- **Nonlinearity (`o = tanh(n)`):** local derivative is `1 - o²`, so `n.grad += (1 - o.data**2) * o.grad`. Notice that when `o` is near `+1` or `-1` (saturated), `1 - o² ≈ 0` — the gate kills the gradient!

## The classic `+=` accumulation bug

At [01:22:28 of the `micrograd` lecture](https://www.youtube.com/watch?v=VMj-3S1tku0&t=4948s), Karpathy intentionally hits a famous bug: what happens if the same node `a` is used *twice*, as in `b = a + a`? If your backward rule writes `a.grad = 1.0 * b.grad` (overwriting), you get `∂b/∂a = 1` instead of the true answer `2`!

The multivariable chain rule requires **summing** gradients from all outgoing paths, which means every backward rule must use **`+=`** (accumulate) rather than `=` (assign) — and that is why you must explicitly zero out `.grad = 0` before each new training iteration.

## From scalars to tensors: PyTorch and "Backprop Ninja"

PyTorch, JAX, and TensorFlow run the exact same algorithm as `micrograd` — except every node in the graph holds a multi-dimensional **tensor** on a GPU rather than a Python float, and each backward rule executes a fused GPU matrix kernel. Even when an operation is composite (like `tanh` or `F.cross_entropy`), Karpathy shows in [*Becoming a Backprop Ninja*](https://www.youtube.com/watch?v=q8SA3rM6ckI) that differentiating through the fused mathematical formula directly (for cross-entropy, `∂L/∂z = softmax(z) - one_hot(y)`) is both numerically cleaner and much faster than backpropagating through dozens of atomic ops.

Backpropagation is not magic, and as Karpathy warns in his famous essay *"Yes you should understand backprop"*, treating it as a leaky black box hides why vanishing gradients, dead ReLUs, and exploding activations happen.

## Key ideas

- Reverse-mode automatic differentiation (backpropagation) computes exact gradients for all parameters in a single backward sweep.
- Addition gates route gradients equally to both branches; multiplication gates scale by the other operand; saturated nonlinearities crush gradients toward zero.
- When a variable feeds multiple branches, its gradients must be *accumulated* (`+=`), which is why gradients must be zeroed each step.
- Production frameworks like PyTorch implement the exact same algorithm as `micrograd`, generalized from scalars to GPU tensors.

## Where this leads

- Next: [Optimization: momentum and AdamW](05-optimization-momentum-and-adamw.md)
- Related: [Andrej Karpathy's micrograd overview](../large-language-models/08-key-works/karpathy/micrograd.md), [Rumelhart, Hinton & Williams (1986)](../large-language-models/08-key-works/papers/rumelhart-hinton-williams-1986-backpropagation.md)
