# Optimization: momentum and AdamW

**Prerequisites:** [Gradient descent and learning rates](03-gradient-descent-and-learning-rates.md), [Autograd and backpropagation](04-autograd-and-backpropagation.md)

Plain stochastic gradient descent (`θ ← θ - η · g`) works on simple problems, but training a deep Transformer with plain SGD is painfully slow and finicky. Real neural network loss surfaces look like long, narrow, twisting canyons: steep across the walls, nearly flat along the canyon floor. Different layers — embeddings, attention projections, LayerNorm scales — also have wildly different gradient magnitudes. Modern LLM training relies on **AdamW**, which combines three ideas: momentum, adaptive per-parameter step sizes, and decoupled weight decay.

```mermaid
flowchart TD
    G["Current minibatch gradient gₜ"] --> M["First moment (Momentum)<br/>mₜ = β₁ mₜ₋₁ + (1 - β₁) gₜ"]
    G --> V["Second moment (Variance)<br/>vₜ = β₂ vₜ₋₁ + (1 - β₂) gₜ²"]
    M --> BC["Bias correction<br/>m̂ₜ, v̂ₜ"]
    V --> BC
    BC --> U["Adaptive step:<br/>θ ← θ - η · m̂ₜ / (√v̂ₜ + ε)"]
    W["Decoupled weight decay:<br/>θ ← θ - η · λ · θ"] --> U
```

## Momentum: remembering velocity

In a steep, narrow canyon, plain SGD zig-zags violently back and forth across the steep walls while barely creeping forward along the gentle floor. **Momentum** treats the parameter vector like a heavy ball rolling downhill: it maintains an exponential moving average of past gradients:

```
mₜ = β₁ · mₜ₋₁ + (1 - β₁) · gₜ
```

with `β₁` typically around `0.9`. Across the steep canyon walls, opposing zig-zag gradients cancel out; along the gentle floor, consistent gradients add up and build speed. Momentum damps oscillations and sails right through small flat plateaus.

## Adaptive learning rates: RMSProp and Adam

Even with momentum, one global learning rate `η` is awkward when rare token embeddings receive tiny sporadic gradients while dense attention layers receive huge constant gradients. **Adam** (Adaptive Moment Estimation, Kingma & Ba, 2014) tracks a *second* exponential moving average — the average *squared* gradient for every individual parameter:

```
vₜ = β₂ · vₜ₋₁ + (1 - β₂) · gₜ²
```

with `β₂` typically `0.95` or `0.999` (GPT-3 and Karpathy's [`Let's reproduce GPT-2`](https://www.youtube.com/watch?v=l8pRSuU81PU&t=8095s) use `β₁ = 0.9, β₂ = 0.95`).

Adam divides each parameter's momentum update by `√vₜ + ε`:

- Parameters with historically **huge** gradients get their effective step size scaled **down**.
- Parameters with historically **small** or rare gradients get their effective step size scaled **up**.

Because `m₀ = 0` and `v₀ = 0` start at zero, early steps are biased toward zero; Adam divides by `(1 - β₁ᵗ)` and `(1 - β₂ᵗ)` (**bias correction**) so the first few iterations move at full strength.

## Weight decay and the "W" in AdamW

To prevent weights from growing unnecessarily large (which hurts generalization), we apply **weight decay**: gently pulling weights slightly toward zero on every step. In plain SGD, adding an L2 penalty `(λ/2)||θ||²` to the loss is identical to multiplying weights by `(1 - ηλ)`.

In Adam, however, Loshchilov & Hutter (2017) proved that putting L2 penalty inside the gradient `gₜ` gets distorted by Adam's `1/√vₜ` scaling! **AdamW** fixes this by **decoupling** weight decay from the gradient step — shrinking weights directly (`θ ← θ - ηλθ`) outside the adaptive denominator. In Transformer training, weight decay is applied only to 2D weight matrices (linear projections and embeddings), *not* to 1D biases or LayerNorm scales.

## The memory cost of AdamW

AdamW's convenience comes with a steep hardware price tag: for *every* parameter in the model, AdamW must store two extra FP32 state tensors (`mₜ` and `vₜ`). For a 70-billion-parameter model:

- BF16 weights: ~140 GB
- FP32 master weights + gradients + AdamW `m` and `v`: ~16 bytes per parameter ≈ **1.12 terabytes** of optimizer memory alone!

That memory explosion is a primary reason [distributed training and ZeRO](../large-language-models/03-pretraining/06-distributed-training-dp-tp-pp-and-zero.md) exist.

## Key ideas

- Plain SGD oscillates in steep, ill-conditioned valleys and struggles when layers have different gradient scales.
- Momentum (first moment `mₜ`) smooths gradients over time; adaptive scaling (second moment `vₜ`) normalizes per-parameter step sizes.
- AdamW decouples weight decay from the adaptive gradient denominator and is the default optimizer for LLM pretraining.
- Storing FP32 `mₜ` and `vₜ` states makes AdamW memory-intensive, driving distributed sharding techniques like ZeRO.

## Where this leads

- Next: [Generalization, overfitting, and regularization](06-generalization-overfitting-and-regularization.md)
- Related: [Training dynamics, schedules, and loss spikes](../large-language-models/03-pretraining/04-training-dynamics-schedules-and-loss-spikes.md), [Distributed training: DP, TP, PP, and ZeRO](../large-language-models/03-pretraining/06-distributed-training-dp-tp-pp-and-zero.md)
