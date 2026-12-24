# Residual connections and deep signal flow

**Prerequisites:** [Initialization and normalization](03-initialization-and-normalization.md), [Autograd and backpropagation](../01-learning-from-data/04-autograd-and-backpropagation.md)

Intuitively, a 56-layer neural network should always perform at least as well on the training set as a 20-layer network — after all, the extra 36 layers could simply learn to be the identity function (copy input to output). Yet before 2015, researchers observed the exact opposite: making plain neural networks deeper caused *training* error to get **worse**. Optimization itself broke down because gradients had to survive dozens of sequential matrix multiplications and nonlinearities.

```mermaid
flowchart LR
    X["Input x"] --> F["Sublayer F(x)<br/>(Attention or MLP)"]
    X -->|"Identity skip path (+)"| ADD["+"]
    F --> ADD
    ADD --> Y["Output y = x + F(x)"]
```

## The residual trick: `y = x + F(x)`

In *Deep Residual Learning for Image Recognition* (He et al., 2015, **ResNet**), Kaiming He and colleagues introduced a deceptively tiny change: instead of asking a layer to compute `y = F(x)` directly, add the input directly to the output:

```
y = x + F(x)
```

Now think about what happens in both directions:

1. **Forward pass:** the layer only has to learn the **residual** (the small *correction* `F(x) = y - x`) rather than reconstructing the entire representation from scratch. If a layer's output weights are initialized small, `F(x) ≈ 0` at step 0, so the entire 100-layer network starts near the identity function and smoothly adds complexity as training progresses.
2. **Backward pass:** recall from [Autograd and backpropagation](../01-learning-from-data/04-autograd-and-backpropagation.md) that an **addition gate distributes gradients equally to both branches**:
```
∂L/∂x = ∂L/∂y · (1 + ∂F(x)/∂x) = ∂L/∂y + ∂L/∂y · (∂F(x)/∂x)
```
That lonely **`+ 1`** changes everything. Even if `∂F(x)/∂x` is tiny or noisy early in training, the upstream gradient `∂L/∂y` flows **unimpeded straight back to the earliest layers** along the identity path!

As Andrej Karpathy explains in [*Let's build GPT*](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=5208s), residual connections act as a **gradient superhighway** from the loss all the way back to the token embeddings, with each Transformer block branching off the highway, doing some computation, and merging back in.

## Scaling residual projections at initialization

There is one subtle catch: if you add `N` independent random residual branches into the same vector, the variance of the running sum grows linearly with `N`. In GPT-2 — and in Karpathy's [*Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=4427s) — the final projection matrix of each residual block (both attention and MLP, making `2N` residual additions for an `N`-layer Transformer) has its initial standard deviation scaled down by `1 / √(2N)`. That keeps the variance of the residual stream neatly at `1` from layer 1 to layer 96.

## Key ideas

- Plain very deep networks suffer from optimization degradation because gradients attenuate or distort across many sequential layers.
- Residual (skip) connections `y = x + F(x)` let layers learn incremental refinements rather than full transformations.
- Because addition distributes gradients unchanged, skip connections create an unimpeded gradient highway directly from the loss to early layers.
- Scaling residual output projections by `1 / √(2N)` keeps residual-stream variance constant regardless of depth.

## Where this leads

- Next: [N-grams and neural language models](05-n-grams-and-neural-language-models.md)
- Related: [The residual stream and pre-norm blocks](../large-language-models/02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md)
