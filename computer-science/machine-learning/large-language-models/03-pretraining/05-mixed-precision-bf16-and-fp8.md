# Mixed precision: BF16 and FP8

**Prerequisites:** [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md), [Training dynamics, schedules, and loss spikes](04-training-dynamics-schedules-and-loss-spikes.md)

Training a Large Language Model in pure 32-bit floating-point (**FP32**) leaves most of a modern GPU's power sitting idle. On an NVIDIA A100 or H100, 16-bit and 8-bit Tensor Core matrix multiplications run **4× to 16× faster** than FP32 while using half or a quarter as much memory bandwidth! Yet simply casting every weight and optimizer state to 16 bits ruins convergence. The solution is **mixed-precision training**: use low precision where speed matters (matrix multiplications and activations) and high precision where delicate accumulation matters (master weights, optimizer states, softmax, and norms).

![Bfloat16 16-bit floating-point layout with 1 sign bit, 8 exponent bits, and 7 mantissa bits](images/05-bfloat16-format.png)

*Bfloat16 bit layout: keeping all 8 exponent bits of FP32 preserves dynamic range while halving memory footprint. Credit: MovGP0. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0). Source: [File:Bfloat16 format.svg](https://commons.wikimedia.org/wiki/File:Bfloat16_format.svg).*

## Why BF16 beat FP16

Early mixed-precision training (2018–2021) used IEEE **FP16** (5 exponent bits, 10 mantissa bits). With only 5 exponent bits, FP16's largest number is just `65,504` and small gradients underflow straight to `0.0` — forcing engineers to wrap training in a finicky **GradScaler** that multiplies the loss by a huge factor before backprop and unscales it afterward.

**BF16 (Brain Float 16)**, introduced by Google Brain and adopted by NVIDIA Ampere/Hopper GPUs, uses **8 exponent bits and 7 mantissa bits** — the **exact same dynamic range as FP32** (up to `~3.4 × 10³⁸`). Gradients almost never overflow or underflow, so **no GradScaler is needed at all**! As Andrej Karpathy demonstrates in [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=5978s), simply wrapping the forward pass in `torch.autocast(device_type="cuda", dtype=torch.bfloat16)` immediately slashes memory traffic and accelerates training without losing accuracy.

## Why FP32 master weights are still kept

During a typical AdamW step, a weight update `η · g` might be `10⁻⁴` while the weight itself is `1.0`. In BF16 (which has only 7 mantissa bits, roughly 2–3 decimal digits of relative precision), adding `1.0 + 0.0001` rounds straight back to `1.0` — the tiny gradient update vanishes completely!

Therefore, mixed-precision training keeps:
- **FP32 master weights** and **FP32 AdamW states (`m, v`)** for accurate accumulation.
- **BF16 copies** of weights and activations for fast forward/backward matrix multiplies.
- **FP32 accumulation** inside sensitive reductions like softmax, LayerNorm/RMSNorm, and cross-entropy loss.

## The FP8 frontier

NVIDIA Hopper (H100) and Blackwell GPUs double throughput again with **FP8** (8-bit floats: **E4M3** with 4 exponent / 3 mantissa bits for forward activations/weights, and **E5M2** for wider-range backward gradients). Because 8 bits have very little dynamic range, FP8 training (as demonstrated at massive scale by DeepSeek-V3 in late 2024) applies **fine-grained per-tile scaling factors** to small blocks of activations and weights so nothing clips or vanishes — cutting training costs nearly in half with virtually zero loss in quality.

## Key ideas

- Mixed-precision training runs matmuls in BF16 or FP8 for speed while keeping FP32 master weights, optimizer states, and sensitive reductions for stability.
- BF16 matches FP32's 8-bit exponent range, eliminating FP16's gradient underflow and GradScaler headaches.
- FP8 with fine-grained block scaling doubles Tensor Core throughput again on Hopper and Blackwell GPUs.

## Where this leads

- Next: [Distributed training: DP, TP, PP, and ZeRO](06-distributed-training-dp-tp-pp-and-zero.md)
- Related: [Quantization: INT8, INT4, and GGUF](../05-inference-and-systems/05-quantization-int8-int4-and-gguf.md)
