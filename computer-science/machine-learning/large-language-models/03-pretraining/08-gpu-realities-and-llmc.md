# GPU realities and llm.c

**Prerequisites:** [FlashAttention and hardware-aware kernels](07-flashattention-and-hardware-aware-kernels.md), [Vocabulary size and compression tradeoffs](../01-tokenization/04-vocabulary-size-and-compression-tradeoffs.md)

There is often a 10× speed gap between naive PyTorch code that is mathematically correct and code that actually keeps an NVIDIA GPU's Tensor Cores busy. In [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU) and his C/CUDA project **`llm.c`**, Andrej Karpathy demystifies GPU performance engineering step by step — turning a 1,000-millisecond training step into a 90-millisecond step right on screen!

```mermaid
flowchart LR
    S0["Naive FP32 PyTorch<br/>~1,000 ms/step"] -->|"TF32 Tensor Cores"| S1["~333 ms"]
    S1 -->|"BF16 autocast"| S2["~300 ms"]
    S2 -->|"torch.compile<br/>(kernel fusion)"| S3["~130 ms"]
    S3 -->|"FlashAttention"| S4["~96 ms"]
    S4 -->|"Nice vocab: 50257→50304"| S5["~93 ms"]
    S5 -->|"Fused AdamW"| S6["~90 ms (>11× faster!)"]
```

## Karpathy's live GPT-2 optimization ladder

Watch what drove each speedup in [Section 2 of *Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=4938s) on an NVIDIA A100 GPU (exact batch of 16 × 1,024 tokens):

1. **Baseline FP32 (~1,000 ms/step):** standard Python/PyTorch execution using regular FP32 CUDA cores.
2. **TF32 Tensor Cores (~333 ms/step — 3× faster):** one line (`torch.set_float32_matmul_precision('high')`) truncates FP32 matmul mantissas inside NVIDIA's Tensor Cores while keeping identical FP32 memory tensors.
3. **BF16 Mixed Precision (~300 ms/step):** halving activation and weight bytes cuts HBM memory traffic directly.
4. **`torch.compile` (~130 ms/step — 2.3× faster):** Python runs one tiny GPU kernel at a time, sending intermediate tensors back and forth to HBM between every element-wise op (like GELU's multiply, cube, add, tanh). `torch.compile` compiles the whole graph into **fused Triton kernels** that keep values in registers and eliminate Python interpreter overhead!
5. **FlashAttention (~96 ms/step):** fuses attention inside SRAM so the `T × T` score matrix never touches HBM.
6. **"Nice" power-of-2 numbers (~93 ms/step):** padding vocabulary from odd `50,257` to `50,304` (divisible by 128) aligns matrix tiles cleanly with Tensor Cores.
7. **Fused AdamW (~90 ms/step):** fuses the parameter update loop into a single GPU kernel instead of launching hundreds of separate per-tensor kernels.

Together, seven clean, principled engineering changes yielded an **>11× speedup** on the exact same mathematical model!

## MFU (Model FLOPs Utilization) and `llm.c`

How do you know when your training loop is *actually* fast? Measure **MFU (Model FLOPs Utilization)**: the ratio of actual useful model FLOPs/sec (`6·N·tokens/sec`) to the GPU's advertised peak BF16 FLOPs/sec. Naive code often achieves 5–10% MFU; well-engineered LLM training clusters achieve **45–60% MFU** (it rarely reaches 100% due to memory-bound ops, norms, and multi-GPU communication).

To strip away every ounce of framework abstraction, Karpathy built **`llm.c`**: a direct, dependency-free implementation of GPT-2 training in ~1,000 lines of raw C and CUDA (calling NVIDIA's cuBLASLt directly). With `llm.c`, reproducing OpenAI's original 2019 GPT-2 (124M) checkpoint on 10 billion tokens of FineWeb-Edu takes roughly **90 minutes on an 8×H100 node for ~$20** — proof of how dramatically open software and hardware efficiency have progressed since 2019.

## Key ideas

- Naive PyTorch wastes 90%+ of a GPU's speed on FP32 cores, unfused HBM round-trips, Python overhead, and unaligned matrix shapes.
- Kernel fusion (`torch.compile`), BF16, FlashAttention, power-of-2 dimensions, and fused optimizers together deliver >10× speedups with identical math.
- MFU measures real training efficiency against theoretical GPU peak FLOPs; 45–60% is strong in practice.
- Karpathy's `llm.c` proves that the entire training loop of GPT-2 fits in ~1,000 lines of transparent C/CUDA and runs for ~$20 on modern GPUs.

## Where this leads

- Next: [Base models versus assistants](../04-post-training-and-alignment/01-base-models-versus-assistants.md) in [Post-training and alignment](../04-post-training-and-alignment/README.md)
- Related: [Karpathy's llm.c & Let's reproduce GPT-2 overview](../08-key-works/karpathy/llmc.md)
