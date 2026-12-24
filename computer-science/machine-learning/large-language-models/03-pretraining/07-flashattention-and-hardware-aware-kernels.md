# FlashAttention and hardware-aware kernels

**Prerequisites:** [Scaled dot-product and causal masking](../02-the-transformer/03-scaled-dot-product-and-causal-masking.md), [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md)

Naive self-attention computes the `T × T` score matrix `S = Q @ Kᵀ`, writes it out to slow GPU main memory (**HBM**), reads it back to apply the causal mask and softmax `P = softmax(S)`, writes `P` back to HBM, and reads `P` *again* to multiply by `V`! For a sequence length of `T = 8,192`, that intermediate `T × T` matrix is gigantic — turning attention into a slow **memory-bandwidth bottleneck** that runs out of VRAM long before the Tensor Cores break a sweat.

In 2022, Tri Dao and colleagues introduced **FlashAttention**, proving that you can compute **exact** scaled dot-product attention — with zero approximation — **2–4× faster** and using **`O(T)` memory instead of `O(T²)`** simply by respecting the GPU's memory hierarchy!

```mermaid
flowchart TD
    subgraph Naive["Naive Attention (HBM-bound)"]
      N1["Load Q, K from HBM"] --> N2["Write T×T matrix S to HBM"]
      N2 --> N3["Read S, Softmax, write T×T P to HBM"]
      N3 --> N4["Read P, V from HBM → Out"]
    end
    subgraph Flash["FlashAttention (SRAM-tiled)"]
      F1["Load small Q, K, V tiles into fast on-chip SRAM"] --> F2["Compute scores + Online Softmax + P@V<br/>entirely inside SRAM (never write T×T to HBM!)"]
      F2 --> F3["Write only final O(T) output to HBM"]
    end
```

## Two clever tricks: tiling + online softmax

How can you compute softmax *without* ever storing the full row of `T` attention scores in HBM? Remember that softmax needs the **maximum** and the **sum of exponentials** across the entire row before normalizing.

FlashAttention combines two classic algorithms:

1. **Tiling:** slice `Q, K, V` into small blocks that fit completely inside the GPU's tiny, lightning-fast on-chip **SRAM** (~20 TB/s vs. ~3 TB/s HBM). Load one tile of `Q` and sweep tiles of `K` and `V` through SRAM, computing partial attention outputs on the fly without ever materializing the full `T × T` matrix in HBM!
2. **Online softmax:** as each new tile of `K` arrives, maintain running statistics (the current row-wise maximum `m` and running denominator `l`). Whenever a new tile reveals a larger maximum `m_new > m_old`, simply rescale the accumulated output so far by `exp(m_old - m_new)` and add the new tile's contribution! By the last tile, the result is **mathematically identical** to standard softmax.

During the backward pass, FlashAttention uses **recomputation**: instead of saving the huge `T × T` attention matrix from the forward pass, it saves only the tiny `O(T)` log-sum-exp vector and recomputes the tiles on the fly inside SRAM. Even though that does *more* raw FLOPs, avoiding HBM traffic makes it dramatically faster!

## Why Karpathy calls it a masterclass in hardware awareness

In [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=7218s), Andrej Karpathy shows that even PyTorch's automatic compiler (`torch.compile`) cannot discover FlashAttention's algorithmic rewrite on its own — switching his manual attention lines to `F.scaled_dot_product_attention(..., is_causal=True)` (which dispatches to FlashAttention) dropped his step time immediately from **130ms to 96ms**!

## Key ideas

- Standard attention writes and re-reads `O(T²)` intermediate matrices to slow HBM, making it memory-bandwidth-bound and VRAM-hungry.
- FlashAttention tiles Q, K, and V inside ultra-fast on-chip SRAM and uses **online softmax** so the `T × T` matrix is never written to HBM.
- It computes **exact** attention in `O(T)` memory and runs 2–4× faster, unlocking long-context training and inference.

## Where this leads

- Next: [GPU realities and llm.c](08-gpu-realities-and-llmc.md)
- Related: [FlashAttention (2022) paper overview](../08-key-works/papers/dao-2022-flashattention.md)
