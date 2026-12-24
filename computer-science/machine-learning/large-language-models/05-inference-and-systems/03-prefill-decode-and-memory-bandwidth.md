# Prefill, decode, and memory bandwidth

**Prerequisites:** [Autoregressive generation](01-autoregressive-generation.md), [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md)

When you send a 2,000-token prompt to an LLM and it streams back a 500-token reply, inference actually runs in **two completely different physical regimes** on the GPU: **Prefill** and **Decode**. Understanding the difference explains every major latency metric and systems optimization in LLM serving.

```mermaid
flowchart LR
    subgraph PF["Phase 1: Prefill (Process Prompt)"]
      P1["All 2,000 prompt tokens at once<br/>Large Matrix × Matrix<br/>COMPUTE-BOUND (sets TTFT)"]
    end
    subgraph DC["Phase 2: Decode (Generate Reply)"]
      D1["1 new token per step<br/>Matrix × Vector<br/>MEMORY-BANDWIDTH-BOUND (sets TPS)"]
    end
    PF -->|"Populate KV Cache"| DC
```

## Phase 1: Prefill (Compute-bound → sets TTFT)

When your 2,000-token prompt arrives, all 2,000 tokens are already known! Just like during training, the GPU processes all 2,000 tokens **in parallel** using large matrix-matrix multiplications, populates the [KV cache](04-kv-cache-mqa-and-gqa.md), and produces the very first output token.

Because each loaded weight is reused across 2,000 tokens, arithmetic intensity is high and the GPU is **compute-bound**. Prefill determines **TTFT (Time To First Token)** — how long you stare at a blinking cursor before the first word appears.

## Phase 2: Decode (Memory-bandwidth-bound → sets TPS)

Once the first token appears, the GPU switches to generating **one token at a time** (for a single user, batch size = 1). To produce just **1 single output token**, the GPU must still read **every single weight of the entire model** from HBM memory into its compute cores!

Do the back-of-the-envelope physics on a **70B-parameter model in BF16** (140 GB of weights) running on an NVIDIA H100 (HBM bandwidth **~3.35 TB/s**, compute **~989 TFLOP/s**):
- **Compute time** for 1 token (`2 × 70B = 140 GFLOPs`): `140 GFLOP / 989,000 GFLOP/s ≈ 0.14 ms`!
- **Memory load time** to stream 140 GB from HBM: `140 GB / 3,350 GB/s ≈ 41.8 ms`!

Look at that staggering **300× gap**: during single-user decode, the H100's Tensor Cores sit idle **99.6% of the time**, waiting for weights to crawl across the memory bus! That single physical equation gives an absolute hard ceiling of `1 / 0.0418s ≈ 24 tokens/second` (even before counting KV cache reads).

## How engineers beat the memory wall

Every major inference optimization attacks that exact `Weight_Bytes / HBM_Bandwidth` ceiling:
- **Batching** ([Continuous batching](07-continuous-batching-and-pagedattention.md)): read the 140 GB of weights *once* and multiply against 64 different users' tokens simultaneously — multiplying throughput by ~64× for almost the same memory time!
- **[Quantization](05-quantization-int8-int4-and-gguf.md):** shrink weights from 16 bits to 4 bits (140 GB → 35 GB), instantly quadrupling single-user decode speed!
- **[Speculative decoding](06-speculative-decoding.md):** verify 5 guessed tokens per 140 GB weight load.
- **[Mixture of Experts](08-mixture-of-experts.md):** load only ~10–15% of total weights per token.

## Key ideas

- Prefill processes all prompt tokens in parallel (compute-bound, determining Time To First Token).
- Single-user decode loads the entire model's weights from HBM just to produce one token (strictly memory-bandwidth-bound, determining tokens per second).
- Batching, quantization, speculative decoding, and MoE all work by reducing bytes moved from HBM per generated token.

## Where this leads

- Next: [KV cache, MQA, and GQA](04-kv-cache-mqa-and-gqa.md)
- Related: [Continuous batching and PagedAttention](07-continuous-batching-and-pagedattention.md)
