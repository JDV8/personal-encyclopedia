# Neural Networks: Zero to Hero (series overview)

**Prerequisites:** None — this is the roadmap to Karpathy's foundational YouTube lecture series.

```mermaid
flowchart LR
    L1["1. micrograd<br/>(Autograd & Backprop)"] --> L2["2–6. makemore 1–5<br/>(Bigrams → MLP → BatchNorm<br/>→ Backprop Ninja → WaveNet)"]
    L2 --> L3["7. Let's build GPT<br/>(Transformer from scratch)"]
    L3 --> L4["8. GPT Tokenizer<br/>(UTF-8 & BPE / minbpe)"]
    L4 --> L5["9. Reproduce GPT-2<br/>(124M on GPUs / llm.c)"]
```

## Overview and pedagogy

Launched in August 2022 at [karpathy.ai/zero-to-hero.html](https://karpathy.ai/zero-to-hero.html), **Neural Networks: Zero to Hero** is a free, ~20-hour YouTube lecture series teaching modern deep learning and LLMs strictly from first principles — live-coding every component in Python and PyTorch without relying on opaque high-level wrappers until the student has built the math by hand.

## The nine-lecture progression

1. [**micrograd**](micrograd.md) ([2h 25m](https://www.youtube.com/watch?v=VMj-3S1tku0)) — derivatives, chain rule, scalar autograd engine, and training an MLP.
2. [**makemore Part 1: Bigrams**](makemore.md) ([1h 57m](https://www.youtube.com/watch?v=PaCmpygFfXo)) — counting character pairs, NLL loss, smoothing, and the equivalent 1-layer neural net.
3. [**makemore Part 2: MLP**](makemore.md) ([1h 15m](https://www.youtube.com/watch?v=TCH_1BHY58I)) — Bengio et al. (2003), learned embeddings, minibatches, learning-rate sweeps, and train/val/test splits.
4. [**makemore Part 3: Activations, Gradients & BatchNorm**](makemore.md) ([1h 55m](https://www.youtube.com/watch?v=P6sfmUTpUmc)) — fixing hockey-stick initial loss, saturated `tanh`, Kaiming init, BatchNorm, and diagnostic histograms.
5. [**makemore Part 4: Becoming a Backprop Ninja**](makemore.md) ([1h 55m](https://www.youtube.com/watch?v=q8SA3rM6ckI)) — deriving analytical tensor gradients for cross-entropy and BatchNorm manually without `.backward()`.
6. [**makemore Part 5: Building a WaveNet**](makemore.md) ([56m](https://www.youtube.com/watch?v=t3YJ5hKiMQ0)) — hierarchical dilated causal convolutions and clean PyTorch module engineering.
7. [**Let's build GPT: from scratch**](nanogpt.md) ([1h 56m](https://www.youtube.com/watch?v=kCc8FmEb1nY)) — self-attention, causal masking, multi-head attention, residuals, and LayerNorm on Tiny Shakespeare.
8. [**Let's build the GPT Tokenizer**](minbpe.md) ([2h 13m](https://www.youtube.com/watch?v=zduSFxRajkE)) — UTF-8, BPE from scratch (`minbpe`), regex splits, and tokenizer failure modes.
9. [**Let's reproduce GPT-2 (124M)**](llmc.md) ([4h 02m](https://www.youtube.com/watch?v=l8pRSuU81PU)) — TF32/BF16, `torch.compile`, FlashAttention, DDP, FineWeb-Edu, and `llm.c`.

## Connections

This encyclopedia's technical progression — from [Learning from data](../../../01-learning-from-data/README.md) through [Pretraining](../../03-pretraining/README.md) — mirrors the exact conceptual arc of *Zero to Hero*.

- See also: [Andrej Karpathy profile](../../09-people/andrej-karpathy.md)
