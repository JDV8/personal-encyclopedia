# Scaling laws: Kaplan and Chinchilla

**Prerequisites:** [Web-scale datasets and data curation](02-web-scale-datasets-and-data-curation.md), [Loss functions and empirical risk](../../01-learning-from-data/02-loss-functions-and-empirical-risk.md)

Suppose you have a fixed compute budget of `C = 10²⁴` FLOPs (roughly tens of millions of dollars of GPU time). Should you train a **huge** 500-billion-parameter model on 300 billion tokens, or a **smaller** 70-billion-parameter model on 2 trillion tokens? You cannot afford to guess and re-run. **Scaling laws** give labs a quantitative formula to predict validation loss *before* launching a giant run.

```mermaid
flowchart TD
    C["Fixed Compute Budget C ≈ 6 · N · D FLOPs"] --> K["Kaplan et al. (2020)<br/>Favor larger N, fewer tokens D<br/>(led to 175B GPT-3 on 300B tokens)"]
    C --> CH["Chinchilla / Hoffmann et al. (2022)<br/>Scale N and D equally: D ≈ 20 × N<br/>(70B Chinchilla beat 280B Gopher)"]
    CH --> INF["Inference-Optimal Era (2023–present)<br/>Deliberately over-train smaller N<br/>(e.g., Llama 3 8B on 15T tokens = 1,875× N!)"]
```

## The compute formula: `C ≈ 6 N D`

For a standard dense Transformer with `N` non-embedding parameters trained on `D` tokens:
- Forward pass costs roughly **`2N`** FLOPs per token (multiply-add for every parameter).
- Backward pass costs roughly **`4N`** FLOPs per token (gradients for activations + gradients for weights).
- Total training compute is cleanly approximated by:

```
C ≈ 6 · N · D
```

## Kaplan (2020) vs. Chinchilla (2022)

In 2020, Jared Kaplan and colleagues at OpenAI (*Scaling Laws for Neural Language Models*) discovered something astonishing: validation cross-entropy loss falls as a **smooth, predictable power law** across more than seven orders of magnitude in model size `N`, dataset size `D`, and compute `C` — with architecture tweaks mattering far less than raw scale. Kaplan's initial fits suggested allocating most new compute to growing model size `N` faster than data `D`, which guided models like GPT-3 (175B parameters, 300B tokens) and Gopher (280B parameters, 300B tokens).

Two years later, Jordan Hoffmann and colleagues at Google DeepMind (*Training Compute-Optimal Large Language Models*, 2022) noticed that Kaplan's study had held learning-rate schedules fixed across different run lengths, skewing the tradeoff. Re-running 400+ models with matched cosine decay schedules, they discovered that **`N` and `D` should scale equally**, with a compute-optimal ratio of roughly:

```
D_optimal ≈ 20 × N   (about 20 training tokens per parameter)
```

To prove it, DeepMind trained **Chinchilla** (70B parameters on 1.4T tokens) using the exact same compute budget as 280B Gopher (on 300B tokens) — and the 4× smaller Chinchilla decisively outperformed Gopher across almost every benchmark!

## Beyond Chinchilla: inference-optimal "over-training"

Chinchilla optimizes *training* compute alone. Once a model is deployed to millions of users, however, **inference compute** (running the model billions of times) dwarfs training compute, and smaller models are vastly faster and cheaper to serve!

Starting with Meta's LLaMA (2023), labs deliberately trained **far past** the Chinchilla 20:1 ratio:
- Llama 3 8B trained on **15 trillion tokens** — nearly **1,875 tokens per parameter** (almost 100× Chinchilla!).
- Validation loss kept dropping steadily all the way to 15T tokens, yielding a compact 8B model that runs on a laptop yet rivals much larger earlier models.

## Key ideas

- Dense Transformer pretraining compute obeys `C ≈ 6 · N · D` FLOPs.
- Validation loss decreases smoothly as a power law with scale, enabling labs to extrapolate giant runs from small experiments.
- Chinchilla (2022) established ~20 tokens per parameter as *training-compute-optimal*.
- Modern open and commercial models deliberately over-train smaller models (hundreds to thousands of tokens per parameter) to optimize *inference* cost.

## Where this leads

- Next: [Training dynamics, schedules, and loss spikes](04-training-dynamics-schedules-and-loss-spikes.md)
- Related: [Scaling Laws and Chinchilla paper overview](../08-key-works/papers/kaplan-hoffmann-scaling-laws-and-chinchilla.md)
