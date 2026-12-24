# Activation functions and nonlinearity

**Prerequisites:** [Perceptrons to multilayer perceptrons](01-perceptrons-to-multilayer-perceptrons.md), [Autograd and backpropagation](../01-learning-from-data/04-autograd-and-backpropagation.md)

As we saw in [Matrices and linear transformations](../../foundations/02-matrices-and-linear-transformations.md), multiplying a vector by two matrices in a row — `W₂(W₁x)` — collapses mathematically into a single matrix `(W₂W₁)x`. Without a **nonlinear activation function** between linear layers, a 100-layer neural network has no more expressive power than a 1-layer linear regression.

```mermaid
flowchart LR
    Z["Pre-activation z = Wx + b"] --> S["Sigmoid / Tanh<br/>Saturates at tails → vanishing grad"]
    Z --> R["ReLU: max(0, z)<br/>Fast, sparse, risk of dead neurons"]
    Z --> G["GELU / SiLU (Swish)<br/>Smooth gate → modern LLM default"]
```

## Classical activations: Sigmoid and Tanh

Early neural networks used smooth S-shaped ("squashing") functions:

- **Sigmoid:** `σ(z) = 1 / (1 + e⁻ᶻ)`, mapping real numbers into `(0, 1)`.
- **Tanh:** `tanh(z) = (eᶻ - e⁻ᶻ) / (eᶻ + e⁻ᶻ)`, mapping real numbers into `(-1, 1)`, zero-centered.

Both suffer from **saturation** when `|z|` is large. Because the curve flattens completely at its tails, its derivative approaches zero (for `tanh`, `d/dz = 1 - tanh²(z) ≈ 0` when `|z| > 3`). In [*Building makemore Part 3*](https://www.youtube.com/watch?v=P6sfmUTpUmc&t=779s), Andrej Karpathy plots a histogram of hidden `tanh` activations at initialization: almost every value piles up at `-1.0` and `+1.0`! Any neuron stuck in that flat tail kills the gradient flowing backward through it — effectively turning the neuron into a **dead neuron** that stops learning forever.

## The ReLU revolution

Deep learning accelerated dramatically around 2012 (AlexNet) when researchers replaced sigmoid and tanh with the **Rectified Linear Unit (ReLU)**:

```
ReLU(z) = max(0, z)
```

ReLU looks almost absurdly simple — pass positive numbers through untouched, zero out negative numbers — yet it has two huge advantages:

1. For every positive input, its derivative is **exactly 1** — no saturation and no vanishing gradients on the positive side!
2. It is cheap to compute and produces sparse activations (many zeros).

Its main weakness is the **dying ReLU** problem: if a large gradient step pushes a neuron's bias so negative that `z < 0` for every training example, its gradient becomes permanently 0 and it never recovers.

## Smooth modern activations: GELU and SiLU (SwiGLU)

Modern Transformers use smooth cousins of ReLU that avoid the hard kink at zero and let a small non-zero gradient pass for slightly negative inputs:

- **GELU (Gaussian Error Linear Unit):** `GELU(z) = z · Φ(z)`, where `Φ(z)` is the standard normal CDF (often approximated with `tanh`). Used in BERT, GPT-2, and GPT-3. Intuitively, GELU multiplies `z` by the probability that a random Gaussian threshold is below `z` — smoothly gating inputs off as they go negative.
- **SiLU / Swish:** `SiLU(z) = z · σ(z)`. When combined with a learned multiplicative gate inside a Transformer's feed-forward block, it forms **SwiGLU** — the standard activation in Llama, Mistral, Gemma, and Qwen.

## Key ideas

- Nonlinear activation functions prevent stacked linear layers from collapsing into a single matrix multiplication.
- Sigmoid and tanh saturate for large inputs, crushing derivatives to zero and halting learning.
- ReLU solved positive-side saturation with a constant derivative of 1, though negative neurons can die permanently.
- Modern LLMs use smooth activations — GELU (GPT-2/3) and SiLU inside SwiGLU (Llama, DeepSeek, Qwen).

## Where this leads

- Next: [Initialization and normalization](03-initialization-and-normalization.md)
- Related: [Feed-forward blocks and SwiGLU](../large-language-models/02-the-transformer/06-feed-forward-blocks-and-swiglu.md)
