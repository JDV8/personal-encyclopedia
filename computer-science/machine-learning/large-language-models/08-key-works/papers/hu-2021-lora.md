# Hu et al. (2021): LoRA

**Prerequisites:** [Supervised fine-tuning and chat templates](../../04-post-training-and-alignment/02-supervised-fine-tuning-and-chat-templates.md)

```mermaid
flowchart LR
    X["Input x"] --> W["Frozen Pretrained W<br/>(d × d)"]
    X --> A["Trainable A (d × r)"] --> B["Trainable B (r × d)<br/>(Init to 0)"]
    W --> ADD(("+"))
    B --> ADD --> Y["Output h = Wx + BAx"]
```

## Citation and context

- **Authors:** Edward J. Hu, Yelong Shen, Phillip Wallis, Zeyuan Allen-Zhu, Yuanzhi Li, Shean Wang, Lu Wang, and Weizhu Chen (Microsoft)
- **Published:** ICLR 2022 (arXiv:2106.09685, *"LoRA: Low-Rank Adaptation of Large Language Models"*)

Full fine-tuning of a 175B model required storing full AdamW states and a separate 350 GB checkpoint for every single downstream task.

## Core ideas and results

- Hypothesized that weight updates during fine-tuning have a very low **intrinsic rank**: freeze `W` and learn only two tiny low-rank matrices `ΔW = B · A` (with rank `r = 4..64`).
- Reduced trainable parameters by up to **10,000×** and GPU VRAM by 3× while matching full fine-tuning quality — and because `W + BA` can be merged back into `W` after training, LoRA adds **zero inference latency**!

## Connections and reception

Combined with 4-bit quantization (**QLoRA**, Dettmers et al., 2023), LoRA democratized fine-tuning 70B models on a single consumer or workstation GPU.

- See also: [Quantization: INT8, INT4, and GGUF](../../05-inference-and-systems/05-quantization-int8-int4-and-gguf.md)
