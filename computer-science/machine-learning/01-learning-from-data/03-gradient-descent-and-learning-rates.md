# Gradient descent and learning rates

**Prerequisites:** [Calculus, derivatives, and the chain rule](../../foundations/03-calculus-derivatives-and-the-chain-rule.md), [Loss functions and empirical risk](02-loss-functions-and-empirical-risk.md)

Once you have a parameterized model `f_θ` and a differentiable loss `L(θ)`, training becomes a geometric search problem: imagine a vast landscape where your horizontal coordinates are the parameters `θ` and your altitude is the loss `L(θ)`. Your goal is to walk down into a deep valley where the loss is as low as possible.

![Contour plot showing gradient descent stepping downhill toward a minimum](images/03-gradient-descent.png)

*Contour lines of a 2D loss surface showing gradient descent stepping perpendicular to contours toward the minimum. Credit: Zerodamage. License: Public domain. Source: [File:Gradient descent.svg](https://commons.wikimedia.org/wiki/File:Gradient_descent.svg).*

## The update rule

At any point `θ` on the loss landscape, the gradient `∇L(θ)` points in the direction of steepest *uphill* slope. To go downhill, we step in the opposite direction:

```
θ_new = θ_old - η · ∇L(θ_old)
```

Here `η` (eta) is the **learning rate** — a positive hyperparameter controlling how big each step is. Every training step repeats the same four-line loop:

1. **Forward pass:** compute predictions and loss `L(θ)`.
2. **Zero gradients:** clear leftover gradients from the previous step (forgetting this is one of the most common bugs in PyTorch, as Karpathy highlights in [`micrograd`](https://www.youtube.com/watch?v=VMj-3S1tku0&t=7272s)).
3. **Backward pass:** compute `∇L(θ)` via backpropagation.
4. **Update:** nudge every weight `w ← w - η · (∂L/∂w)`.

## The learning rate Goldilocks zone

Choosing `η` is one of the most consequential decisions in training:

- **Too small:** the model inches downhill agonizingly slowly, wasting compute and potentially stalling in poor regions.
- **Too large:** steps overshoot the valley floor, bouncing higher and higher up the opposite wall until the loss explodes to `NaN`.
- **Just right:** the loss drops smoothly and steadily.

In [*Building makemore Part 2*](https://www.youtube.com/watch?v=TCH_1BHY58I&t=2740s), Karpathy demonstrates a practical **learning rate finder**: sweep `η` exponentially from `10⁻³` to `1` over 1,000 steps and plot loss against `log(η)`. The sweet spot sits just before the curve becomes unstable and shoots upward — and once training nears convergence, **learning rate decay** shrinks `η` so the weights can settle gently into the bottom of the valley.

## Full-batch vs. stochastic minibatch gradient descent

In principle, computing the exact gradient `∇L(θ)` requires running a forward and backward pass over the *entire* training dataset before taking a single step. On a dataset of trillions of tokens, taking one step would require weeks.

Instead, deep learning uses **Stochastic Gradient Descent (SGD)** with **minibatches**:

```mermaid
flowchart LR
    D["Full dataset<br/>(millions/billions of examples)"] --> B["Sample random minibatch<br/>(e.g., 32 to 512 sequences)"]
    B --> G["Compute noisy gradient estimate g"]
    G --> U["Take step θ ← θ - η · g"]
    U -->|"Repeat thousands of times"| B
```

A minibatch gradient is noisy — it does not point in the exact direction of the true full-dataset gradient. Yet as Karpathy emphasizes in `makemore` Part 2, taking 1,000 cheap, approximate steps beats taking 1 exact step by orders of magnitude. Even better, minibatch noise acts as mild implicit regularization, helping optimization escape sharp, fragile minima in favor of flatter valleys that generalize better.

## Local minima and saddle points

In 1D or 2D, you might worry about getting trapped in a bad local minimum. Surprisingly, in millions or billions of dimensions, true local minima (where *every* direction curves upward) are extraordinarily rare. Most flat spots in high-dimensional loss landscapes are **saddle points** — curving upward in some directions and downward in others — which noisy minibatch gradients easily roll off of.

## Key ideas

- Gradient descent iteratively updates parameters opposite the gradient: `θ ← θ - η · ∇L(θ)`.
- The learning rate `η` controls step size: too small stalls, too large diverges.
- Minibatch SGD trades exact gradients for vastly more updates per second, making large-scale training tractable.
- In high dimensions, saddle points dominate over bad local minima, and learning rate schedules let weights settle cleanly near the end of training.

## Where this leads

- Next: [Autograd and backpropagation](04-autograd-and-backpropagation.md)
- Related: [Optimization: momentum and AdamW](05-optimization-momentum-and-adamw.md), [Training dynamics, schedules, and loss spikes](../large-language-models/03-pretraining/04-training-dynamics-schedules-and-loss-spikes.md)
