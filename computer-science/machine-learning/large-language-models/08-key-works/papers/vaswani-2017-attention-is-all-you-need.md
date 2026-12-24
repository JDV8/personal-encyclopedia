# Vaswani et al. (2017): Attention Is All You Need

**Prerequisites:** [The Transformer](../../02-the-transformer/README.md)

```mermaid
flowchart LR
    IN["Input Tokens + Pos Enc"] --> ENC["6× Encoder Layers<br/>(Multi-Head Self-Attn + FFN)"]
    ENC -->|"Cross-Attention K, V"| DEC["6× Decoder Layers<br/>(Causal Self-Attn + Cross-Attn + FFN)"]
    DEC --> OUT["Linear + Softmax"]
```

## Citation and context

- **Authors:** Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin (Google Brain & Google Research)
- **Published:** NeurIPS 2017 (arXiv:1706.03762)

Sequential RNN/LSTM bottlenecks prevented NLP models from exploiting modern GPU parallelism. The authors proposed replacing recurrence completely with stacked self-attention.

## Core ideas and results

- Introduced **Scaled Dot-Product Attention** (`softmax(QKᵀ/√d_k)V`), **Multi-Head Attention**, sinusoidal positional encodings, and residual + LayerNorm + 4× FFN blocks.
- Achieved new state-of-the-art WMT 2014 translation scores (28.4 BLEU EN-DE, 41.8 BLEU EN-FR) in a fraction of the training compute (3.5 days on 8 P100 GPUs).

## Connections and reception

Arguably the most influential computer science paper of the 21st century — the architectural foundation of GPT, BERT, Claude, Gemini, Llama, AlphaFold 2, and modern multimodal AI.

- See also: [Ashish Vaswani and the Transformer authors](../../09-people/ashish-vaswani-and-transformer-authors.md), [Building GPT from scratch](../../02-the-transformer/09-building-gpt-from-scratch.md)
