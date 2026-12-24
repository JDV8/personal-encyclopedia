# Training dynamics, schedules, and loss spikes

**Prerequisites:** [Optimization: momentum and AdamW](../../01-learning-from-data/05-optimization-momentum-and-adamw.md), [Scaling laws: Kaplan and Chinchilla](03-scaling-laws-kaplan-and-chinchilla.md)

Launching a multi-week pretraining run on thousands of GPUs is less like clicking "run" and more like flying a rocket: tiny numerical instabilities that never show up in a 10M-parameter toy model can abruptly blow up a 100B-parameter model halfway through training. Several battle-tested training recipes keep optimization stable.

```mermaid
flowchart LR
    S1["1. Linear Warmup<br/>(0 → η_max over ~1–2% steps)"] --> S2["2. Cosine Decay<br/>(η_max → 0.1·η_max smoothly)"]
    S2 --> S3["3. Cooldown / Annealing<br/>(High-quality data mix + rapid decay to 0)"]
```

## Learning-rate schedules: warmup, cosine decay, and WSD

A constant learning rate fails at scale. Almost all LLMs follow a structured schedule (as Karpathy implements in [*Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=8466s)):

1. **Linear warmup:** start at `η = 0` and ramp linearly up to `η_max` over the first few hundred to few thousand steps. At step 0, weights are random and AdamW's second-moment estimates `vₜ` are noisy; taking full-sized steps immediately shocks activations and causes early divergence.
2. **Cosine decay:** smoothly lower `η` along half a cosine curve down to ~10% of `η_max` by the end of training, letting weights settle cleanly into sharp, low-loss basins.
3. **Warmup-Stable-Decay (WSD):** increasingly popular in 2024–2025 runs — hold `η` flat after warmup so you can train indefinitely, then run a short, steep linear decay (**annealing / cooldown**) on the highest-quality math, code, and textbook data right before checkpointing!

## Gradient clipping and gradient accumulation

Two more stabilizers appear in nearly every pretraining loop:

- **Global gradient norm clipping:** before calling `optimizer.step()`, compute the L2 norm of all parameter gradients combined. If it exceeds a threshold (universally **`1.0`**), rescale every gradient down so the total norm equals `1.0`. This prevents a single corrupted or weird data batch from flinging weights off a cliff.
- **Gradient accumulation:** GPT-3 and Karpathy's GPT-2 reproduction use a large effective batch size of **~0.5 million to 4 million tokens per step** for clean, low-variance gradients. If your GPU memory only holds 16,384 tokens at once, simply run 32 forward+backward micro-batches in a row (summing gradients via `+=`, normalized by `1/32`) and call `optimizer.step()` once!

## Loss spikes and how engineers fight them

During massive runs (e.g., PaLM 540B, OPT-175B, Llama 3), loss curves occasionally suffer sudden **loss spikes** — jumping sharply upward out of nowhere and sometimes diverging to `NaN`. Root causes include unlucky interactions between large attention logits (**QK-norm** — normalizing Q and K vectors before their dot product — fixes this cleanly!), low-precision overflow, or bizarre outlier documents (like 4,000 repeated tokens). When a spike fails to recover, teams automatically roll back to an earlier checkpoint, skip the offending data batch, and resume.

## Key ideas

- Linear warmup protects early training while AdamW statistics stabilize; cosine decay or WSD cooldown settles weights into low-loss basins.
- Clipping global gradient norm to `1.0` shields weights from sudden bad-batch shocks.
- Gradient accumulation simulates huge multi-million-token batch sizes on limited GPU memory.
- Techniques like QK-norm, Pre-Norm, and checkpoint rollback mitigate sudden loss spikes at 100B+ scale.

## Where this leads

- Next: [Mixed precision: BF16 and FP8](05-mixed-precision-bf16-and-fp8.md)
- Related: [GPU realities and llm.c](08-gpu-realities-and-llmc.md)
