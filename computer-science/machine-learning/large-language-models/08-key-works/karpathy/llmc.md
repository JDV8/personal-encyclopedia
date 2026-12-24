# Let's reproduce GPT-2 (124M) & llm.c

**Prerequisites:** [Pretraining](../../03-pretraining/README.md)

- **YouTube lecture:** [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU) (June 9, 2024 · 4h 02m)
- **Companion repos:** `github.com/karpathy/build-nanogpt` and `github.com/karpathy/llm.c` (pure C/CUDA training)

```mermaid
flowchart LR
    A["1,000 ms (FP32)"] -->|"TF32"| B["333 ms"]
    B -->|"BF16"| C["300 ms"]
    C -->|"torch.compile"| D["130 ms"]
    D -->|"FlashAttention"| E["96 ms"]
    E -->|"Vocab 50304 + FusedAdamW"| F["90 ms → 8×GPU DDP → ~$20 GPT-2!"]
```

## Key chapters and engineering takeaways

- **Section 1 — Architecture & init** ([00:13:47–01:22:18](https://www.youtube.com/watch?v=l8pRSuU81PU&t=827s)): builds GPT-2 matching OpenAI's exact Hugging Face checkpoint, tying `wte` and `lm_head` weights ([01:06:14](https://www.youtube.com/watch?v=l8pRSuU81PU&t=3974s)) and scaling residual projections by `1/√(2N)` ([01:13:47](https://www.youtube.com/watch?v=l8pRSuU81PU&t=4427s)).
- **Section 2 — Making it fast on GPUs** ([01:22:18–02:14:55](https://www.youtube.com/watch?v=l8pRSuU81PU&t=4938s)): live-profiles an 11× speedup (1,000ms → 90ms/step) via TF32, BF16, `torch.compile` kernel fusion, FlashAttention, padding vocabulary from ugly `50,257` to nice power-of-2 multiple `50,304` ([02:06:54](https://www.youtube.com/watch?v=l8pRSuU81PU&t=7614s)), and FusedAdamW.
- **Section 3 — Hyperparameters & DDP** ([02:14:55–03:43:05](https://www.youtube.com/watch?v=l8pRSuU81PU&t=8095s)): AdamW (`β₁=0.9, β₂=0.95`), global grad clipping (1.0), warmup + cosine decay, gradient accumulation for 0.5M-token batches, 8-GPU DDP, FineWeb-Edu, and HellaSwag evaluation.
- **Section 4 — Results & `llm.c`** ([03:43:05–03:56:21](https://www.youtube.com/watch?v=l8pRSuU81PU&t=13385s)): surpasses OpenAI's original 124M GPT-2 HellaSwag score (~30%+) overnight on FineWeb-Edu, and previews `llm.c` training GPT-2 in pure C/CUDA for ~$20 in ~90 minutes on 8×H100.

- Related lesson: [GPU realities and llm.c](../../03-pretraining/08-gpu-realities-and-llmc.md)
