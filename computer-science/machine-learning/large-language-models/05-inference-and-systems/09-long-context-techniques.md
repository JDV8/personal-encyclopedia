# Long-context techniques

**Prerequisites:** [Positional encoding: sinusoidal, RoPE, and ALiBi](../02-the-transformer/05-positional-encoding-sinusoidal-rope-and-alibi.md), [KV cache, MQA, and GQA](04-kv-cache-mqa-and-gqa.md)

GPT-2 (2019) had a context window of **1,024 tokens** (~750 words). GPT-3 (2020) doubled it to 2,048. By 2024–2025, frontier models routinely accept **128,000 to 1,000,000+ tokens** — whole codebases, entire books, or hours of transcripts inside a single prompt! Pushing Transformers to 1M tokens required solving three simultaneous bottlenecks: positional extrapolation, `O(T²)` attention compute, and KV-cache VRAM.

```mermaid
flowchart TD
    LC["Scaling Context from 4k → 1M+ Tokens"] --> P["1. Positional Extrapolation<br/>RoPE base-frequency scaling & YaRN<br/>+ staged long-context continued pretraining"]
    LC --> C["2. Taming O(T²) Compute<br/>FlashAttention + Ring Attention (Context Parallelism)<br/>+ Sliding-Window / Sparse Attention"]
    LC --> M["3. Shrinking KV Memory<br/>GQA / DeepSeek MLA + Hybrid SSM/Mamba layers"]
```

## 1. Extending RoPE (NTK scaling & YaRN)

If you train a model with RoPE up to 8,192 tokens and suddenly feed it token #50,000 at inference time, the model sees unseen rotation angles and perplexity collapses to gibberish. Rather than retraining from scratch at 128k tokens (prohibitively expensive), labs use **staged context extension**:
- Pretrain ~95% of tokens cheaply at 4k–8k context.
- Increase RoPE's base wavelength `θ_base` (for example, Llama 3 raised `θ_base` from 10,000 to 500,000, or apply **YaRN**, which stretches slow-rotating long-distance frequencies while keeping fast-rotating local frequencies sharp!).
- Run a brief continued-pretraining phase (~1–5% of tokens) on genuine long documents (full books, multi-file code repositories) so the model learns to attend cleanly across 100k+ tokens.

## 2. Sub-quadratic and distributed attention

- **Ring Attention (Context Parallelism):** split a 1,000,000-token sequence across 64 GPUs; each GPU holds its local chunk of Q and passes K/V blocks around a logical ring while overlapping network communication with FlashAttention compute.
- **Sliding-Window & Hybrid Attention:** Mistral and Gemma alternate **local sliding-window layers** (each token attends only to the last 4,096 tokens, costing `O(T)`) with periodic **full global attention layers** that bridge long distances!
- **Hybrid State-Space Models (Mamba / Jamba / MiniMax):** replace most Transformer attention layers with modern linear-time recurrent **State-Space Models (SSMs)** that maintain a fixed-size compressed state (`O(1)` memory per token), keeping a small fraction of full attention layers for exact verbatim retrieval.

## Effective context vs. advertised context

A critical caveat when evaluating long-context claims: **"needle in a haystack"** benchmarks (hiding one secret passcode inside 100,000 tokens of filler text) test simple verbatim retrieval, which is relatively easy for attention heads. Harder multi-hop reasoning tasks across 100,000 tokens ("find all subtle contradictions across these 15 contracts") still degrade as context fills up — a phenomenon sometimes called **context rot**. Providing focused, well-structured context still beats dumping everything blindly.

## Key ideas

- Extending Transformers to 128k–1M+ tokens relies on RoPE frequency scaling (YaRN), staged long-context training, Ring Attention, and KV-cache compression (GQA/MLA).
- Sliding-window and hybrid SSM/Transformer architectures mix `O(T)` local/recurrent layers with periodic global attention layers.
- Advertised context length does not guarantee uniform reasoning accuracy across every token; retrieval ("needle in a haystack") is much easier than multi-hop synthesis.

## Where this leads

- Next: [In-context learning and induction heads](../06-capabilities-limits-and-interpretability/01-in-context-learning-and-induction-heads.md) in [Capabilities, limits, and interpretability](../06-capabilities-limits-and-interpretability/README.md)
- Related: [Positional encoding: sinusoidal, RoPE, and ALiBi](../02-the-transformer/05-positional-encoding-sinusoidal-rope-and-alibi.md)
