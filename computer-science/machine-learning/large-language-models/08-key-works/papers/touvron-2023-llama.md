# Touvron et al. (2023): LLaMA

**Prerequisites:** [Open weights, LLaMA, and reasoning models](../../07-history/08-open-weights-llama-and-reasoning-models.md)

```mermaid
flowchart LR
    ARCH["Modernized Transformer<br/>Pre-Norm RMSNorm + SwiGLU + RoPE"] --> DATA["Inference-Optimal Over-Training<br/>1T–1.4T public tokens on 7B–65B"]
    DATA --> ECO["Catalyzed Open-Weights Ecosystem<br/>(llama.cpp, LoRA fine-tunes, Llama 2/3)"]
```

## Citation and context

- **Authors:** Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, Aurelien Rodriguez, Armand Joulin, Edouard Grave, and Guillaume Lample (Meta AI / FAIR)
- **Published:** arXiv:2302.13971 (Feb 2023), followed by Llama 2 (July 2023) and Llama 3 (2024)

After GPT-3 and PaLM remained closed, researchers lacked strong open-weights base models small enough to run and fine-tune locally.

## Core ideas and results

- Standardized the modern LLM Transformer recipe: **RMSNorm**, **SwiGLU**, and **RoPE** (later adding **GQA** in Llama 2/3).
- Deliberately trained far past Chinchilla's 20:1 ratio (1T–1.4T tokens on 7B–65B models), proving a **13B LLaMA** could outperform 175B GPT-3 on most benchmarks while fitting on a single GPU!

## Connections and reception

Sparked the open-weights revolution (`llama.cpp`, Alpaca/Vicuna, Mistral, Qwen, DeepSeek) and shifted the entire industry toward inference-optimal over-training.

- See also: [Scaling laws: Kaplan and Chinchilla](../../03-pretraining/03-scaling-laws-kaplan-and-chinchilla.md)
