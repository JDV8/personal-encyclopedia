# Scaled dot-product and causal masking

**Prerequisites:** [Self-attention: queries, keys, and values](02-self-attention-queries-keys-and-values.md), [Probability and distributions](../../../foundations/04-probability-and-distributions.md)

The famous equation from *Attention Is All You Need* fits on one line:

```
Attention(Q, K, V) = softmax( (Q @ Kᵀ) / √d_k  +  Mask ) @ V
```

Two subtle details inside that softmax — dividing by **`√d_k`** and adding the **causal mask** — look minor at first glance, yet omitting either one breaks LLM training completely.

```mermaid
flowchart LR
    QK["Raw scores Q @ Kᵀ<br/>(Variance = d_k)"] --> SC["Divide by √d_k<br/>(Restores Variance = 1)"]
    SC --> MK["Apply Causal Mask<br/>(Future entries → -∞)"]
    MK --> SM["Row-wise Softmax<br/>(Future weights → exact 0.0)"]
    SM --> AV["Multiply by V"]
```

## Why divide by `√d_k`?

Suppose the entries of `q` and `k` are independent random numbers with mean `0` and variance `1` (which is true right after initialization and normalization). Their dot product `q · k = Σ_{m=1}^{d_k} q_m k_m` is a sum of `d_k` independent zero-mean, unit-variance terms. Therefore:

```
Var(q · k) = d_k     ⇒     Std(q · k) = √d_k
```

If `d_k = 64` or `128`, the raw dot products have standard deviation `8` or `11.3` — meaning individual scores easily hit `+20` or `-20` at step 0!

Now feed a vector containing `+20` into **softmax**: `exp(20) ≈ 4.85 × 10⁸` completely swamps every other entry. Softmax collapses into a sharp **one-hot vector** (`[0, 0, 1, 0, 0]`), so each token attends to a single arbitrary random node instead of blending information from many tokens — and worse, the derivative of saturated softmax vanishes toward zero, stalling learning!

Dividing `Q @ Kᵀ` by `√d_k` brings the variance cleanly back to **1.0** regardless of head dimension, keeping softmax soft and diffuse at initialization so gradients flow smoothly. Karpathy explicitly demonstrates this variance explosion live in PyTorch at [01:16:56 of *Let's build GPT*](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=4616s).

## Causal masking: preventing peeking into the future

During training, we feed an entire 1,024-token sequence into the Transformer at once so the GPU can predict *every* next token in parallel:
- Position 0 predicts token 1 using only token 0.
- Position 1 predicts token 2 using tokens 0–1.
- Position `t` predicts token `t + 1` using tokens `0..t`.

If position 4 could attend to position 5, predicting token 5 would be trivial cheating — the model would just copy token 5 from the future and learn nothing!

To enforce the arrow of time (**causality**), we construct a lower-triangular matrix `tril` of size `T × T` where every entry above the main diagonal (where `j > i`, i.e., future tokens) is set to **`-∞`** *before* applying softmax:

```
Position 0: [  s₀₀,   -∞,   -∞,   -∞ ]   ──softmax──►  [ 1.00, 0.00, 0.00, 0.00 ]
Position 1: [  s₁₀,  s₁₁,   -∞,   -∞ ]   ──softmax──►  [ 0.38, 0.62, 0.00, 0.00 ]
Position 2: [  s₂₀,  s₂₁,  s₂₂,   -∞ ]   ──softmax──►  [ 0.15, 0.55, 0.30, 0.00 ]
Position 3: [  s₃₀,  s₃₁,  s₃₂,  s₃₃ ]   ──softmax──►  [ 0.10, 0.20, 0.25, 0.45 ]
```

Because `exp(-∞) = 0`, every future token receives an exact attention weight of **zero**, while every allowed past token's weights still normalize cleanly to sum to 1. In one single parallel pass over a sequence of length `T`, the model simultaneously trains on `T` distinct autoregressive prediction problems!

## Key ideas

- Dot products of `d_k`-dimensional unit-variance vectors have variance `d_k`; dividing by `√d_k` restores unit variance and prevents softmax saturation and vanishing gradients.
- Causal masking sets upper-triangular (future) attention scores to `-∞` before softmax so future tokens get weight 0.
- Causal masking allows a decoder Transformer to train on all `T` next-token predictions of a sequence simultaneously without leaking future answers.

## Where this leads

- Next: [Multi-head attention](04-multi-head-attention.md)
- Related: [Autoregressive generation](../05-inference-and-systems/01-autoregressive-generation.md)
