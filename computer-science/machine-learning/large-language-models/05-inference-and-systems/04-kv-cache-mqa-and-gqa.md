# KV cache, MQA, and GQA

**Prerequisites:** [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md), [Multi-head attention](../02-the-transformer/04-multi-head-attention.md)

Suppose an LLM has generated 1,000 tokens and now wants to generate token #1,001. Because causal self-attention ensures that earlier tokens *never* attend to future tokens, the Key vectors `k₁..k₁₀₀₀` and Value vectors `v₁..v₁₀₀₀` of the first 1,000 tokens are **100% unchanged** from the previous step! Recomputing them from scratch at every step would waste `O(T²)` work per generation. Instead, every production LLM saves them in GPU memory inside a **KV cache**.

```mermaid
flowchart TD
    NEW["New token x_t"] --> QKV["Compute only q_t, k_t, v_t"]
    QKV --> APP["Append k_t, v_t to KV Cache<br/>[K₁..K_t], [V₁..V_t]"]
    APP --> ATT["Attend q_t against full cached K, V"]
    ATT --> OUT["Output token x_{t+1}"]
```

## The KV cache VRAM explosion

With KV caching, generating token #1,001 only computes `q₁₀₀₁, k₁₀₀₁, v₁₀₀₁` for the **single new token**, appends `k₁₀₀₁, v₁₀₀₁` to the cache, and computes attention against the cached keys and values.

There is a catch: **the KV cache grows linearly with context length and batch size, and quickly consumes tens of gigabytes of VRAM!** Let's compute the exact formula per token across `L` layers in BF16 (2 bytes per float):

```
KV_bytes_per_token = 2 (K and V) × L × n_kv_heads × d_head × 2 bytes
```

For a classic **Multi-Head Attention (MHA)** 70B model (`L = 80` layers, `n_kv_heads = 64`, `d_head = 128`):
- Per token: `2 × 80 × 64 × 128 × 2 = 2.62 MB per token`!
- For a single 32,768-token document: **~86 GB of KV cache for ONE user** — larger than an entire H100 GPU!

## MQA and GQA: sharing Key-Value heads

To shrink KV cache memory and memory-bandwidth reads dramatically without losing model quality, researchers decoupled the number of **Query** heads from the number of **Key/Value** heads:

| Architecture | Query heads | KV heads | KV Cache Reduction | Used In |
| --- | --- | --- | --- | --- |
| **MHA** (Multi-Head) | `h` (e.g., 64) | `h` (64) | 1× (baseline) | GPT-2, GPT-3, Llama 1 |
| **MQA** (Multi-Query, Shazeer 2019) | `h` (64) | **1** shared KV head | **64× smaller!** | PaLM, Falcon |
| **GQA** (Grouped-Query, Ainslie et al. 2023) | `h` (64) | **`g`** groups (e.g., 8 KV heads; 8 Q heads per KV) | **8× smaller!** | Llama 2 70B, Llama 3, Mistral, Qwen, Gemma |

GQA hits the sweet spot: virtually indistinguishable quality from full MHA while slashing KV cache VRAM and bandwidth by **4× to 8×**! DeepSeek-V2/V3 pushed this idea even further with **MLA (Multi-Head Latent Attention)**, compressing Keys and Values into a tiny shared low-rank latent vector before caching them — cutting KV memory by **>90%**.

## Key ideas

- KV caching stores past Keys and Values across decode steps so each new token avoids recomputing the entire prompt history.
- In standard MHA, KV cache VRAM explodes at long contexts and large batch sizes.
- Grouped-Query Attention (GQA) shares one KV head across groups of Query heads, cutting KV cache size and bandwidth by 4×–8× with minimal quality loss.

## Where this leads

- Next: [Quantization: INT8, INT4, and GGUF](05-quantization-int8-int4-and-gguf.md)
- Related: [Continuous batching and PagedAttention](07-continuous-batching-and-pagedattention.md)
