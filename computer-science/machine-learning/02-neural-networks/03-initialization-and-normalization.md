# Initialization and normalization

**Prerequisites:** [Activation functions and nonlinearity](02-activation-functions-and-nonlinearity.md), [Probability and distributions](../../foundations/04-probability-and-distributions.md)

Suppose you stack 20 layers of matrix multiplications and activations. If each layer shrinks activation variance by just a factor of `0.5`, after 20 layers your signal has shrunk by `0.5²⁰ ≈ 10⁻⁶` — vanishing into noise. If each layer expands variance by `2×`, after 20 layers activations explode by `2²⁰ ≈ 10⁶` and overflow to `NaN`. Keeping activation and gradient scales healthy across dozens of layers requires two complementary tools: **careful initialization** and **normalization layers**.

```mermaid
flowchart TD
    A["Input x (mean 0, var 1)"] --> W["Linear Wx (var grows by fan_in × Var(W))"]
    W --> K["Fix 1: Kaiming Init<br/>Var(W) = gain² / fan_in"]
    W --> N["Fix 2: Normalization<br/>Subtract mean, divide by std, apply learned γ, β"]
    K --> H["Healthy activations & gradients<br/>across all layers"]
    N --> H
```

## Kaiming initialization and Karpathy's diagnostic plots

Consider multiplying an input vector `x` of dimension `fan_in` (each entry having mean 0 and variance 1) by a random weight row `w` whose entries have mean 0 and variance `σ²`. The dot product `w · x = Σᵢ wᵢxᵢ` is a sum of `fan_in` independent terms, so its variance is:

```
Var(w · x) = fan_in · σ²
```

If `fan_in = 100` and you initialize weights with standard Gaussian `σ = 1`, the output variance jumps to `100` (standard deviation 10), instantly slamming every `tanh` into saturation! To keep output variance equal to 1, you must scale initial weights by `σ = gain / √(fan_in)` — known as **Kaiming (He) initialization** (He et al., 2015) or **Xavier/Glorot initialization** for linear/tanh layers.

In [*Building makemore Part 3: Activations & Gradients, BatchNorm*](https://www.youtube.com/watch?v=P6sfmUTpUmc), Andrej Karpathy treats neural network debugging like reading a car dashboard, tracking four live histograms across every layer:

1. **Forward activation distribution** (checking for saturation near `±1`).
2. **Backward gradient distribution** (checking that early layers receive comparable gradient magnitudes to late layers).
3. **Parameter gradient-to-data ratio** (checking that weights aren't blowing up).
4. **Update-to-data ratio** (`std(η · grad) / std(data)`, which Karpathy notes should sit right around `10⁻³` — if it is far smaller, training is crawling; if much larger, weights are thrashing).

## BatchNorm vs. LayerNorm vs. RMSNorm

Hand-tuning initialization scales is fragile once training begins and weights start moving. Normalization layers enforce healthy statistics *directly inside the network* at every step:

| Layer | Normalizes across… | Pros & Cons | Where it's used |
| --- | --- | --- | --- |
| **BatchNorm** (Ioffe & Szegedy, 2015) | The **batch** dimension (all examples for one feature) | Works great for fixed-size CNNs; **couples examples in a batch** and requires running train/eval buffers — a frequent source of subtle bugs (as Karpathy warns in `makemore` Part 3!) | Vision CNNs (ResNet) |
| **LayerNorm** (Ba et al., 2016) | The **feature (channel)** dimension of *each individual token* | Completely independent per token and per example; behaves identically at train and inference time | GPT-2, GPT-3, BERT |
| **RMSNorm** (Zhang & Sennrich, 2019) | Root-mean-square of features per token (drops mean-centering) | Faster than LayerNorm with virtually identical quality; fewer memory passes | Llama, Mistral, Gemma, DeepSeek |

Every normalization layer finishes with a learnable **gain** `γ` (and optional **bias** `β`), so if the network genuinely *needs* a particular feature to have a larger scale or shifted mean, backpropagation can learn it.

## Key ideas

- Unscaled matrix multiplications amplify or shrink signal variance exponentially with depth.
- Kaiming/Xavier initialization scales weights by `1 / √(fan_in)` to preserve unit variance at step 0.
- BatchNorm normalizes across examples in a batch, which introduces train/eval discrepancies; Transformers instead use **LayerNorm** or **RMSNorm**, normalizing each token vector independently.
- Monitoring activation histograms, gradient magnitudes, and the update-to-data ratio (`~1e-3`) diagnoses unstable networks before compute is wasted.

## Where this leads

- Next: [Residual connections and deep signal flow](04-residual-connections-and-deep-signal-flow.md)
- Related: [The residual stream and pre-norm blocks](../large-language-models/02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md)
