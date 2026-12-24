# Pretraining

An untrained Transformer is just a giant bag of random floating-point numbers. **Pretraining** is the massive, compute-intensive stage that turns those random numbers into a base language model — compressing trillions of words of human knowledge, code, mathematics, and reasoning into the network's weights through a single simple objective: predict the next token. As Andrej Karpathy describes it in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g) and [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI), pretraining builds a **lossy zip file of the internet** that takes weeks or months on thousands of GPUs.

**Prerequisites:** [The Transformer](../02-the-transformer/README.md) and [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md).

## Suggested reading order

Read lessons 01 through 08 in order. Begin with *why* next-token prediction works conceptually and what goes into web-scale datasets, then study scaling laws (how labs choose model size vs. token count) and training dynamics, and finally dive into the hardware and systems engineering (BF16/FP8, distributed parallelism, FlashAttention, and Karpathy's `llm.c` / GPT-2 reproduction) that make pretraining physically possible.

## Contents

1. [Next-token prediction as compression](01-next-token-prediction-as-compression.md) — why shaving bits off cross-entropy forces a model to learn world models, syntax, facts, and reasoning.
2. [Web-scale datasets and data curation](02-web-scale-datasets-and-data-curation.md) — Common Crawl, URL/language/quality filtering, MinHash deduplication, FineWeb and FineWeb-Edu, and why data quality beats raw size.
3. [Scaling laws: Kaplan and Chinchilla](03-scaling-laws-kaplan-and-chinchilla.md) — power-law predictability of loss vs. compute, the Chinchilla 20 tokens-per-parameter rule, and why modern labs deliberately "over-train" smaller models for cheap inference.
4. [Training dynamics, schedules, and loss spikes](04-training-dynamics-schedules-and-loss-spikes.md) — linear warmup, cosine decay, gradient clipping, batch-size schedules, and diagnosing sudden loss spikes at scale.
5. [Mixed precision: BF16 and FP8](05-mixed-precision-bf16-and-fp8.md) — FP32 master weights with BF16/FP8 Tensor Core matmuls, why FP16 needed loss scaling, and how precision impacts speed and stability.
6. [Distributed training: DP, TP, PP, and ZeRO](06-distributed-training-dp-tp-pp-and-zero.md) — splitting training across thousands of GPUs: Data Parallelism, ZeRO/FSDP, Tensor Parallelism, Pipeline Parallelism, and interconnects.
7. [FlashAttention and hardware-aware kernels](07-flashattention-and-hardware-aware-kernels.md) — tiling attention inside GPU SRAM, online softmax, avoiding the `O(T²)` HBM bottleneck, and exact results 2–4× faster.
8. [GPU realities and llm.c](08-gpu-realities-and-llmc.md) — Karpathy's live optimization ladder in *Let's reproduce GPT-2 (124M)* (1000ms → 90ms), `torch.compile`, MFU, and training GPT-2 in pure C/CUDA with `llm.c`.

## Key studies & sources

- Jared Kaplan et al. (OpenAI, 2020), *"Scaling Laws for Neural Language Models"* — showed smooth power-law scaling of cross-entropy loss with parameters, data, and compute.
- Jordan Hoffmann et al. (Google DeepMind, 2022), *"Training Compute-Optimal Large Language Models"* (Chinchilla) — revised scaling ratios to ~20 tokens per parameter for compute-optimal pretraining.
- Tri Dao et al. (Stanford, 2022–2024), *FlashAttention* / *FlashAttention-2* / *FlashAttention-3* — IO-aware exact attention kernels.
- Guilherme Penedo et al. (Hugging Face, 2024), *The FineWeb Datasets* — open-source curation recipe for high-quality web pretraining corpora.

## References & further reading

- Andrej Karpathy, [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU) (Intermediate). Four-hour masterclass turning naive PyTorch GPT-2 training from 1000ms/step down to 90ms/step and training on FineWeb-Edu.
- Andrej Karpathy, [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI) (Beginner). First 45 minutes give the clearest conceptual overview of pretraining data, FineWeb, and base models.
- Hugging Face, *The Ultra-Scale Playbook: Training LLMs on GPU Clusters* (Advanced). Free online engineering book detailing DP, TP, PP, ZeRO, and GPU memory math.
