# Dao et al. (2022): FlashAttention

**Prerequisites:** [FlashAttention and hardware-aware kernels](../../03-pretraining/07-flashattention-and-hardware-aware-kernels.md)

```mermaid
flowchart LR
    H["HBM (Slow, Large)"] <-->|"Load small Q,K,V tiles once"| S["On-Chip SRAM (Fast, Tiny)<br/>Online Softmax + Matmul"]
    S -->|"Write O(T) output only"| H
```

## Citation and context

- **Authors:** Tri Dao, Daniel Y. Fu, Stefano Ermon, Atri Rudra, and Christopher Ré (Stanford University & University at Buffalo)
- **Published:** NeurIPS 2022 (arXiv:2205.14135, *"FlashAttention: Fast and Memory-Efficient Exact Attention with IO-Awareness"*), followed by FlashAttention-2 (2023) and FlashAttention-3 (2024 for H100 FP8)

Prior "efficient attention" papers tried to speed up Transformers by *approximating* attention (sparse/linear attention), which degraded model quality and rarely ran faster on real GPUs.

## Core ideas and results

- Diagnosed the true bottleneck: attention was **HBM memory-bandwidth-bound**, not FLOP-bound.
- Combined **SRAM tiling**, **online softmax**, and backward-pass **recomputation** to compute **exact** attention in `O(T)` memory instead of `O(T²)`, running 2–4× faster end-to-end!

## Connections and reception

Adopted almost universally across PyTorch (`F.scaled_dot_product_attention`), vLLM, TensorRT-LLM, and Karpathy's GPT-2 reproduction — unlocking 100k–1M+ token contexts.

- See also: [GPU realities and llm.c](../../03-pretraining/08-gpu-realities-and-llmc.md)
