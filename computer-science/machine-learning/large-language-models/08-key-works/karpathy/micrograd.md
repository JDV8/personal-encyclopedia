# micrograd — neural networks and backpropagation

**Prerequisites:** [Calculus, derivatives, and the chain rule](../../../../foundations/03-calculus-derivatives-and-the-chain-rule.md)

- **YouTube lecture:** [*The spelled-out intro to neural networks and backpropagation: building micrograd*](https://www.youtube.com/watch?v=VMj-3S1tku0) (August 16, 2022 · 2h 25m)
- **Companion repo:** `github.com/karpathy/micrograd` (~100 lines of scalar autograd + ~50 lines of MLP classes)

```mermaid
flowchart LR
    V["Value(data, _prev, _op)"] --> FWD["Forward Pass<br/>Builds DAG of scalar ops"]
    FWD --> TOPO["Topological Sort"]
    TOPO --> BWD["Backward Pass<br/>Applies local chain rule with += accumulation"]
```

## Key chapters and teaching moments

- **Intuition for derivatives** ([00:08:08](https://www.youtube.com/watch?v=VMj-3S1tku0&t=488s)): starts with numerical finite differences `(f(x+h)-f(x))/h` on a simple polynomial so derivatives feel concrete before any formulas appear.
- **Manual backpropagation on a neuron** ([00:52:52](https://www.youtube.com/watch?v=VMj-3S1tku0&t=3172s)): traces gradients backward through `x₁w₁ + x₂w₂ + b → tanh` by hand, demonstrating that addition routes gradients unchanged while multiplication swaps operands.
- **The classic `+=` accumulation bug** ([01:22:28](https://www.youtube.com/watch?v=VMj-3S1tku0&t=4948s)): deliberately breaks backprop on `b = a + a` to prove why multivariable chain rule requires `+=` (and why PyTorch requires `zero_grad()`!).
- **Breaking up `tanh`** ([01:27:05](https://www.youtube.com/watch?v=VMj-3S1tku0&t=5225s)): proves you can differentiate either through a composite op or its atomic `exp`/division pieces and get identical gradients.
- **PyTorch comparison** ([01:39:31](https://www.youtube.com/watch?v=VMj-3S1tku0&t=5971s)): confirms `micrograd` matches PyTorch's exact numerical gradients to the last decimal place.

## Core takeaway

Deep learning frameworks are not mysterious magic; PyTorch is simply `micrograd` upgraded from Python floats to GPU tensors for speed.

- Related lesson: [Autograd and backpropagation](../../../01-learning-from-data/04-autograd-and-backpropagation.md)
