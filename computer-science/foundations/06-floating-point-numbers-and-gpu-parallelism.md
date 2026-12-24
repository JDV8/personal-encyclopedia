# Floating-point numbers and GPU parallelism

**Prerequisites:** [Matrices and linear transformations](02-matrices-and-linear-transformations.md), [Information theory, entropy, and cross-entropy](05-information-theory-entropy-and-cross-entropy.md)

The mathematics of neural networks — matrix multiplication, chain rule, softmax — was mostly known by the 1980s. What turned those equations into Large Language Models was hardware: specifically, how computers represent real numbers in finite bits and how **Graphics Processing Units (GPUs)** execute trillions of those operations per second.

![IEEE 754 single-precision floating-point bit layout showing sign, exponent, and fraction](images/06-floating-point-numbers.png)

*IEEE 754 single-precision (FP32) floating-point layout: 1 sign bit, 8 exponent bits, and 23 mantissa (fraction) bits. Credit: Vectorization: Stannered. License: [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/). Source: [File:Float example.svg](https://commons.wikimedia.org/wiki/File:Float_example.svg).*

## Floating-point numbers and precision

Real numbers like `π` or `0.1` cannot be stored exactly in finite binary memory. Computers approximate them using **floating-point** format — essentially binary scientific notation:

```
value = (-1)^sign × (1.mantissa) × 2^(exponent - bias)
```

Different precisions trade off **dynamic range** (controlled by exponent bits) against **fine precision** (controlled by mantissa bits) and **memory footprint**:

| Format | Total bits | Exponent | Mantissa | Role in LLMs |
| --- | --- | --- | --- | --- |
| **FP32** | 32 | 8 | 23 | Master weights, optimizer states, numerical stability |
| **FP16** | 16 | 5 | 10 | Fast compute, but narrow range causes gradient underflow/overflow |
| **BF16** | 16 | 8 | 7 | Same range as FP32 at half the memory; default for modern LLM pretraining |
| **FP8** | 8 | 4 or 5 | 3 or 2 | Next-gen Hopper/Blackwell training and serving |
| **INT4** | 4 | — | — | Post-training quantization for running models on consumer hardware |

Notice why **BF16** ("Brain Float 16") revolutionized training: by keeping FP32's 8 exponent bits and sacrificing mantissa precision, it avoids the overflow headaches of FP16 while cutting memory bandwidth in half. Neural networks are remarkably tolerant of low-precision noise, provided gradients do not vanish to zero or explode to `NaN`.

## Why GPUs beat CPUs for deep learning

A **CPU** is designed for low-latency sequential execution: a handful of sophisticated cores with large caches, branch predictors, and complex control logic that fly through unpredictable `if/else` code.

A **GPU** makes the opposite trade-off: thousands of simpler arithmetic units (plus specialized **Tensor Cores** that multiply small matrices in a single clock cycle) designed for massive **data parallelism**. Every entry of an output matrix `C = A × B` can be computed independently at the same time.

![Generic block diagram of a graphics processing unit showing parallel compute units and memory hierarchy](images/06-gpu-block-diagram.png)

*Generic block diagram of a GPU illustrating parallel compute units and tiered memory. Credit: ScotXW. License: [CC0](http://creativecommons.org/publicdomain/zero/1.0/deed.en). Source: [File:Generic block diagram of a GPU.svg](https://commons.wikimedia.org/wiki/File:Generic_block_diagram_of_a_GPU.svg).*

## Compute-bound vs. memory-bandwidth-bound

A crucial insight — emphasized heavily by Andrej Karpathy in `llm.c` and by the authors of FlashAttention — is that modern GPUs can calculate far faster than they can move numbers from main GPU memory (**HBM**, high-bandwidth memory) into the tiny, ultra-fast on-chip **SRAM** next to the compute cores.

```mermaid
flowchart LR
    HBM["HBM (Main GPU Memory)<br/>Large (80 GB), Slower (~3 TB/s)"] <-->|"Memory Bandwidth Bottleneck"| SRAM["On-chip SRAM / Registers<br/>Tiny (~50 MB), Ultra-fast (~20+ TB/s)"]
    SRAM <--> TC["Tensor Cores<br/>~1,000 TFLOP/s (BF16)"]
```

To tell which resource limits a given operation, engineers measure its **arithmetic intensity**: floating-point operations (FLOPs) performed per byte loaded from HBM.

- **Large matrix multiplications** (like LLM training or prompt prefill) have high arithmetic intensity: each weight loaded from HBM is reused across thousands of tokens, so the GPU stays **compute-bound** and Tensor Cores run near peak speed.
- **Element-wise operations** (like LayerNorm, ReLU, or softmax) and **single-token autoregressive decoding** load huge weight matrices to do very little arithmetic per byte. They are **memory-bandwidth-bound**: the Tensor Cores sit mostly idle waiting for bytes to arrive from HBM.

This single hardware bottleneck explains why [FlashAttention](../machine-learning/large-language-models/03-pretraining/07-flashattention-and-hardware-aware-kernels.md), [KV caching](../machine-learning/large-language-models/05-inference-and-systems/04-kv-cache-mqa-and-gqa.md), and [quantization](../machine-learning/large-language-models/05-inference-and-systems/05-quantization-int8-int4-and-gguf.md) exist.

## Key ideas

- Floating-point formats split bits between exponent (range) and mantissa (precision); BF16 preserves FP32's range at half the memory cost.
- GPUs trade single-thread control complexity for thousands of parallel cores and matrix-multiply Tensor Cores.
- Hardware performance is governed by the ratio of compute (FLOPs) to memory bandwidth (HBM bytes/sec).
- Large batched matmuls are compute-bound; element-wise ops and single-token decoding are memory-bandwidth-bound.

## Where this leads

- Next: [Functions, models, and parameters](../machine-learning/01-learning-from-data/01-functions-models-and-parameters.md) in [Machine learning](../machine-learning/README.md)
- Related: [Mixed precision: BF16 and FP8](../machine-learning/large-language-models/03-pretraining/05-mixed-precision-bf16-and-fp8.md), [Prefill, decode, and memory bandwidth](../machine-learning/large-language-models/05-inference-and-systems/03-prefill-decode-and-memory-bandwidth.md)
