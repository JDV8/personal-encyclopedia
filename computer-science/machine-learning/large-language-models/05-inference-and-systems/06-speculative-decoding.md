# Speculative decoding

**Prerequisites:** [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md), [Decoding and sampling strategies](02-decoding-and-sampling-strategies.md)

Remember why single-user decode is painfully slow: loading 140 GB of weights from HBM takes ~42 ms whether you evaluate **1 token** or **6 tokens** in parallel! Yet you cannot evaluate 6 future tokens of a 70B model in parallel because you don't know what they are yet. **Speculative decoding** (Leviathan et al., 2023; Chen et al., 2023) breaks this bottleneck with a brilliant trick borrowed from CPU branch prediction: **have a tiny, lightning-fast draft model guess the next `K` tokens, then verify all `K` tokens in ONE parallel forward pass of the giant target model!**

```mermaid
flowchart LR
    D["Tiny Draft Model (e.g., 1B)<br/>Rapidly guesses K = 5 tokens:<br/>[t₁, t₂, t₃, t₄, t₅]"] --> V["Giant Target Model (e.g., 70B)<br/>Scores ALL 5 tokens in ONE parallel pass"]
    V --> C["Accept matching prefix (e.g., t₁, t₂, t₃)<br/>Reject first mismatch t₄ & resample exact token"]
    C --> OUT["4 tokens generated for the cost of 1 target load!<br/>(100% mathematically identical output distribution)"]
```

## Why it is 100% lossless (mathematically exact!)

Many tokens in English and code are dead obvious (*"def __init__(self,"*, *"United States of America"*) — a 1B draft model gets them right on the first try! Even better, speculative decoding uses **modified rejection sampling** so the output distribution is **provably, mathematically identical** to sampling directly from the 70B target model alone:

1. For each drafted token `tᵢ` (proposed with draft probability `q(tᵢ)` and scored by the target model with probability `p(tᵢ)`):
   - If `p(tᵢ) ≥ q(tᵢ)`, **accept** `tᵢ` unconditionally!
   - If `p(tᵢ) < q(tᵢ)`, accept with probability `p(tᵢ) / q(tᵢ)`; if rejected, stop accepting further drafted tokens and sample the replacement token from the adjusted residual distribution `norm(max(0, p - q))`.
2. If all `K` drafted tokens are accepted, the target model's final logit also gives you a **free bonus token** (`K + 1` tokens in one pass!).

In practice, speculative decoding delivers **2× to 3× faster token generation** with **zero degradation in quality** — especially on code completion and summarization where draft acceptance rates exceed 70–85%. Modern variants like **Medusa**, **EAGLE**, and **Multi-Token Prediction (MTP)** (used in DeepSeek-V3) eliminate the separate draft model altogether by attaching lightweight draft heads directly onto the target model's own hidden states!

## Key ideas

- Because single-user decode is memory-bandwidth-bound, verifying `K` candidate tokens in parallel costs almost the same wall-clock time as generating 1 token.
- Speculative decoding uses a fast draft model (or draft heads like EAGLE/MTP) to propose `K` tokens and a single parallel target pass to verify them.
- Rejection sampling guarantees the generated token distribution is **mathematically identical** to the target model alone, yielding 2×–3× lossless speedups.

## Where this leads

- Next: [Continuous batching and PagedAttention](07-continuous-batching-and-pagedattention.md)
- Related: [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md)
