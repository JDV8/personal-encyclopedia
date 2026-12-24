# Distributed training: DP, TP, PP, and ZeRO

**Prerequisites:** [Mixed precision: BF16 and FP8](05-mixed-precision-bf16-and-fp8.md), [Optimization: momentum and AdamW](../../01-learning-from-data/05-optimization-momentum-and-adamw.md)

A single NVIDIA H100 GPU has **80 GB** of HBM memory and ~1,000 TFLOP/s of BF16 compute. Training a 70-billion-parameter model requires **>1 TB** just to hold weights, gradients, and AdamW states — and ~10²⁴ FLOPs of compute, which would take a single H100 roughly **30+ years**! Frontier LLMs are therefore trained across clusters of **thousands to tens of thousands of GPUs** working in concert, combining four complementary parallelism dimensions ("3D parallelism + ZeRO").

![Large-scale data center facility illustrating physical scale of modern compute clusters](images/06-data-center-scale.jpg)

*Modern hyperscale data center infrastructure illustrating the physical scale required for multi-thousand-GPU training clusters. Credit: Swilsonmc. License: [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0). Source: [File:Utah Data Center Panorama (cropped).jpg](https://commons.wikimedia.org/wiki/File:Utah_Data_Center_Panorama_(cropped).jpg).*

```mermaid
flowchart TD
    G["How to split training across N GPUs?"] --> DP["Data Parallelism (DDP)<br/>Each GPU holds full model, processes different batches,<br/>All-Reduces gradients"]
    G --> Z["ZeRO / FSDP<br/>Shards optimizer states, gradients, & weights across DP GPUs"]
    G --> TP["Tensor Parallelism (TP)<br/>Slices individual weight matrices across GPUs inside one node (NVLink)"]
    G --> PP["Pipeline Parallelism (PP)<br/>Puts different layers (e.g., L1-20, L21-40) on different nodes"]
```

## 1. Data Parallelism (DDP)

When the entire model fits on one GPU (like GPT-2 124M in Karpathy's [*Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=10012s)), **Distributed Data Parallelism (DDP)** is the simplest speedup: put an identical copy of the model on all 8 GPUs, feed each GPU a different slice of the minibatch, run forward and backward independently, and run a single **All-Reduce** collective to average gradients across all 8 GPUs before stepping AdamW. Every GPU stays bit-for-bit synchronized while training ~8× faster!

## 2. ZeRO / FSDP: eliminating redundant memory

Plain DDP wastes memory: if you have 64 GPUs, all 64 GPUs store identical redundant copies of the FP32 weights, gradients, and AdamW states! Microsoft's **ZeRO** (Zero Redundancy Optimizer) and PyTorch's **FSDP** (Fully Sharded Data Parallel) slice those states across the GPUs:
- **ZeRO-1:** shard only the AdamW optimizer states (4× memory reduction).
- **ZeRO-2:** shard optimizer states + gradients (8× reduction).
- **ZeRO-3 / FSDP:** shard optimizer states + gradients + **weights** themselves — each GPU temporarily gathers a layer's weights right before executing that layer, then discards them immediately afterward!

## 3. Tensor Parallelism (TP)

When even a *single layer* is huge or latency-sensitive, **Tensor Parallelism** (Megatron-LM) slices each weight matrix itself across GPUs — for example, splitting 64 attention heads into 8 heads per GPU across 8 GPUs inside a single server! Because GPUs must synchronize activations twice *per Transformer layer*, TP requires ultra-fast intra-node interconnects (**NVLink**, ~900 GB/s) and rarely crosses server boundaries.

## 4. Pipeline Parallelism (PP) and Context Parallelism (CP)

- **Pipeline Parallelism** places consecutive blocks of layers on different servers (Node 1 runs layers 1–20, Node 2 runs layers 21–40, etc.), passing only thin activation tensors over slower inter-node networking (InfiniBand). Micro-batching minimizes idle "pipeline bubbles."
- **Context Parallelism (Ring Attention)** splits ultra-long sequences (e.g., 128k tokens) across GPUs so activation memory never blows up.

Real frontier runs (such as Llama 3 405B on 16,384 H100s) combine all four simultaneously — carefully matching fast communication (TP) to NVLink and sparser communication (DP/PP) to InfiniBand.

## Key ideas

- Single GPUs lack both the memory and compute to train large models; clusters combine multiple orthogonal parallelism axes.
- Data Parallelism (DDP) replicates the model across batches; ZeRO/FSDP shards redundant optimizer, gradient, and weight memory across data-parallel ranks.
- Tensor Parallelism splits individual layers across NVLink-connected GPUs within a server; Pipeline Parallelism assigns groups of layers across servers.

## Where this leads

- Next: [FlashAttention and hardware-aware kernels](07-flashattention-and-hardware-aware-kernels.md)
- Related: [Continuous batching and PagedAttention](../05-inference-and-systems/07-continuous-batching-and-pagedattention.md)
