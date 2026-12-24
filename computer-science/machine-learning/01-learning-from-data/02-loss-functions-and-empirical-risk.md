# Loss functions and empirical risk

**Prerequisites:** [Functions, models, and parameters](01-functions-models-and-parameters.md), [Information theory, entropy, and cross-entropy](../../foundations/05-information-theory-entropy-and-cross-entropy.md)

To improve a model automatically, you need a single number that tells you — unambiguously and smoothly — how badly the model is currently doing. That number is the **loss** (or **cost**). Lower loss means better predictions; zero loss means perfection.

```mermaid
flowchart TD
    D["Dataset of N examples (xᵢ, yᵢ)"] --> M["Model predictions ŷᵢ = f_θ(xᵢ)"]
    M --> E["Per-example loss l(ŷᵢ, yᵢ)"]
    E --> A["Average over dataset:<br/>Empirical Risk L(θ) = (1/N) Σ l(ŷᵢ, yᵢ)"]
    A --> O["Differentiate L(θ) w.r.t. θ"]
```

## Why the loss must be smooth

You might be tempted to measure a classifier by **accuracy**: the percentage of answers it got right. Accuracy is easy for humans to read, but useless for gradient-based training. If you nudge a weight by `0.0001`, the predicted class rarely flips, so accuracy stays flat (derivative = 0) until it suddenly jumps (derivative = undefined).

Instead, we choose a **differentiable** loss function that rewards small nudges in the right direction — even when the top prediction has not changed yet.

## The two workhorse loss functions

1. **Mean Squared Error (MSE)** — for continuous regression targets:
```
L_MSE = (1/N) Σᵢ (ŷᵢ - yᵢ)²
```
Squaring ensures positive and negative errors do not cancel out, and penalizes large mistakes disproportionately. In Andrej Karpathy's [`micrograd` lecture](https://www.youtube.com/watch?v=VMj-3S1tku0&t=6664s), he uses a simple sum of squared errors to train a tiny 4-example neural network from scratch so every gradient is easy to trace by hand.

2. **Cross-Entropy / Negative Log-Likelihood (NLL)** — for discrete probability predictions (classification and language modeling):
```
L_CE = -(1/N) Σᵢ log P_θ(yᵢ | xᵢ)
```
Suppose the true next token is *"Paris"*. If the model assigns probability `0.90` to *"Paris"*, the loss is `-ln(0.90) ≈ 0.105` (tiny). If it assigns `0.01`, the loss is `-ln(0.01) ≈ 4.605` (steep penalty). If it assigns `0.0001`, the loss explodes to `9.21`. Cross-entropy punishes confident wrong predictions ruthlessly.

In [*Building makemore Part 1*](https://www.youtube.com/watch?v=PaCmpygFfXo&t=3014s), Karpathy derives this loss step by step from the product of probabilities of every bigram in a 32,000-name dataset: taking the log turns the product into a sum, negating turns maximization into minimization, and averaging makes the scale independent of dataset size.

## Empirical risk minimization

Ideally we would minimize the expected loss over *all possible future data* drawn from the true world distribution. Since we only possess a finite training set of `N` examples, we minimize the **empirical risk**: the average loss across our training examples. This framework — **Empirical Risk Minimization (ERM)** — underpins virtually all of modern deep learning.

## Karpathy's initial-loss sanity check

Before running any long training job, experienced practitioners compute the **expected initial loss** analytically. For a language model with vocabulary size `V` whose weights are initialized near zero, every token should initially have roughly uniform probability `1 / V`:

- For `makemore`'s 27 characters (a–z plus `.`): expected initial loss is `-ln(1/27) = ln(27) ≈ 3.296`.
- For GPT-2's 50,257 tokens: expected initial loss is `ln(50257) ≈ 10.825`.

In [*Building makemore Part 3*](https://www.youtube.com/watch?v=P6sfmUTpUmc&t=259s), Karpathy demonstrates what happens when an untrained network starts at loss `27.0` instead of `3.3`: the output logits are wildly overconfident and wrong at step zero, creating a steep "hockey-stick" drop where the first several thousand steps are wasted merely shrinking bloated initial weights. Checking initial loss at step 0 catches initialization bugs immediately.

## Key ideas

- A loss function converts model error into a single differentiable scalar so gradients can guide weight updates.
- MSE is standard for continuous targets; cross-entropy (negative log-likelihood) is standard for classification and language models.
- Empirical Risk Minimization averages the loss over observed training examples as a proxy for true population error.
- Always check initial loss against `ln(V)` before training: a much higher starting loss signals broken initialization.

## Where this leads

- Next: [Gradient descent and learning rates](03-gradient-descent-and-learning-rates.md)
- Related: [Initialization and normalization](../02-neural-networks/03-initialization-and-normalization.md), [Cross-entropy](../../foundations/05-information-theory-entropy-and-cross-entropy.md)
