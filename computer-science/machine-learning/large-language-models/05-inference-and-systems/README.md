# Inference and systems

Training an LLM happens once; **inference** (generating replies for millions of users) happens billions of times every day. Surprisingly, the physics of inference looks almost upside-down compared to training: whereas training processes giant batches of tokens in parallel and is compute-bound, generating text one token at a time is **memory-bandwidth-bound** and constrained by GPU VRAM. This section explains how modern serving engines (vLLM, TensorRT-LLM, llama.cpp) deliver fast, affordable text generation at scale.

**Prerequisites:** [The Transformer](../02-the-transformer/README.md), [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md), and [Pretraining](../03-pretraining/README.md).

## Suggested reading order

Read lessons 01 through 09 in order. Start with the autoregressive loop and sampling knobs (temperature, top-k, top-p), then understand the two phases of inference (prefill vs. decode), why KV caching and GQA are mandatory, how quantization and speculative decoding crush latency, how continuous batching and PagedAttention maximize server throughput, and how Mixture of Experts and long-context architectures push scale even further.

## Contents

1. [Autoregressive generation](01-autoregressive-generation.md) — generating one token at a time, appending to context, stop tokens, and why generation is fundamentally sequential.
2. [Decoding and sampling strategies](02-decoding-and-sampling-strategies.md) — greedy decoding, temperature scaling, top-k, top-p (nucleus sampling), min-p, and repetition penalties.
3. [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md) — TTFT vs. ITL/TPS, why prefill is compute-bound while decode is memory-bandwidth-bound, and back-of-the-envelope speed limits.
4. [KV cache, MQA, and GQA](04-kv-cache-mqa-and-gqa.md) — caching past Keys and Values to avoid `O(T²)` recomputation, calculating KV VRAM footprint, and how Multi-Query and Grouped-Query Attention slash cache size.
5. [Quantization: INT8, INT4, and GGUF](05-quantization-int8-int4-and-gguf.md) — compressing weights from 16 bits to 8 or 4 bits, group-wise scaling, activation outliers, GPTQ/AWQ/GGUF, and why quantization accelerates decode speed.
6. [Speculative decoding](06-speculative-decoding.md) — using a tiny draft model to guess 5 tokens ahead and verifying all 5 in a single parallel pass of the big model with **exact mathematical equivalence**.
7. [Continuous batching and PagedAttention](07-continuous-batching-and-pagedattention.md) — iteration-level scheduling to eliminate padded bubbles, and virtual-memory paging of KV cache (vLLM).
8. [Mixture of Experts (MoE)](08-mixture-of-experts.md) — decoupling total parameter count (knowledge capacity) from active parameters per token (compute cost) via sparse top-k routers.
9. [Long-context techniques](09-long-context-techniques.md) — stretching RoPE (YaRN), sliding-window attention, Ring Attention, KV-cache compression, and hybrid SSM/Transformer models.

## References & further reading

- Andrej Karpathy, [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=1561s) (Beginner). Clear intuitive explanation of autoregressive inference and why models need tokens to think.
- Woosuk Kwon et al. (UC Berkeley, 2023), *"Efficient Memory Management for Large Language Model Serving with PagedAttention"* (Intermediate–Advanced). The vLLM paper that transformed LLM serving throughput.
- Yaniv Leviathan, Matan Kalman, and Yossi Matias (Google, 2023), *"Fast Inference from Transformers via Speculative Decoding"* (Intermediate). Clean derivation of lossless draft-and-verify decoding.
- Austin et al. (Google DeepMind, 2025), *How to Scale Your Model: A Systems View of LLMs on TPUs/GPUs* (Advanced). Concrete roofline arithmetic for prefill, decode, and KV cache.
