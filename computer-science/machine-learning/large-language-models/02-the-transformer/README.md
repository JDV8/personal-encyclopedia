# The Transformer

Introduced by Ashish Vaswani and colleagues at Google in 2017 (*Attention Is All You Need*), the **Transformer** is the neural network architecture behind virtually every modern Large Language Model — GPT, Claude, Gemini, Llama, DeepSeek, and Qwen. Remarkably, despite billions of parameters and trillions of training tokens, the core mathematical blueprint of a decoder-only Transformer fits into ~100 lines of PyTorch, as Andrej Karpathy demonstrates in [*Let's build GPT: from scratch, in code, spelled out*](https://www.youtube.com/watch?v=kCc8FmEb1nY).

**Prerequisites:** [Neural networks](../../02-neural-networks/README.md) (especially [residual connections](../../02-neural-networks/04-residual-connections-and-deep-signal-flow.md), [normalization](../../02-neural-networks/03-initialization-and-normalization.md), and [RNNs/LSTMs](../../02-neural-networks/06-recurrent-networks-lstms-and-wavenet.md)) and [Tokenization](../01-tokenization/README.md).

## Suggested reading order

Read lessons 01 through 09 in sequence. Start by understanding why attention displaced recurrence, then build self-attention piece by piece (Q/K/V, scaling, causal masking, multi-head attention), add positional information and MLP blocks around the residual stream, compare encoder vs. decoder designs, and finish by assembling a complete GPT model from scratch.

## Contents

1. [Why attention replaced recurrence](01-why-attention-replaced-recurrence.md) — parallel training across all time steps, direct `O(1)` path length between distant tokens, and the quadratic `O(T²)` tradeoff.
2. [Self-attention: queries, keys, and values](02-self-attention-queries-keys-and-values.md) — data-dependent token communication, Karpathy's 4-step matrix-multiply buildup, and his six notes on attention.
3. [Scaled dot-product and causal masking](03-scaled-dot-product-and-causal-masking.md) — why dividing by `√d_k` saves softmax from saturation, and how lower-triangular `-∞` masking enforces causality during autoregressive training.
4. [Multi-head attention](04-multi-head-attention.md) — running parallel communication channels in distinct subspaces and projecting their outputs back into the residual stream.
5. [Positional encoding: sinusoidal, RoPE, and ALiBi](05-positional-encoding-sinusoidal-rope-and-alibi.md) — why attention is permutation-equivariant without position info, learned vs. sinusoidal embeddings, and Rotary Position Embeddings (RoPE).
6. [Feed-forward blocks and SwiGLU](06-feed-forward-blocks-and-swiglu.md) — why attention communicates while MLPs "think" per token, the 4× expansion rule, and how SwiGLU improved Llama and modern LLMs.
7. [The residual stream and pre-norm blocks](07-the-residual-stream-and-pre-norm-blocks.md) — viewing the Transformer as a shared communication bus where attention and MLP blocks read and write additive updates, and why Pre-Norm replaced Post-Norm.
8. [Encoder, decoder, and decoder-only architectures](08-encoder-decoder-and-decoder-only-architectures.md) — comparing BERT (encoder-only), T5/original Transformer (encoder-decoder), and GPT/Llama (decoder-only), and why decoder-only won at scale.
9. [Building GPT from scratch](09-building-gpt-from-scratch.md) — tracing tensors end-to-end from token IDs to next-token logits, parameter counting on GPT-2 (124M), and Karpathy's `nanoGPT` walkthrough.

## Key studies & sources

- Ashish Vaswani et al. (Google Brain / Google Research, 2017), *"Attention Is All You Need"*, NeurIPS 2017 — introduced the Transformer architecture.
- Alec Radford et al. (OpenAI, 2018–2019), GPT-1 and GPT-2 — popularized decoder-only pretraining and Pre-Norm LayerNorm placement.
- Jianlin Su et al. (2021), *"RoFormer: Enhanced Transformer with Rotary Position Embedding"* — introduced RoPE, now standard across open and frontier LLMs.
- Noam Shazeer (Google, 2020), *"GLU Variants Improve Transformer"* — introduced SwiGLU feed-forward blocks.

## References & further reading

- Andrej Karpathy, [*Let's build GPT: from scratch, in code, spelled out*](https://www.youtube.com/watch?v=kCc8FmEb1nY) (Beginner–Intermediate). Builds a character-level GPT from a bigram baseline to multi-head self-attention in ~2 hours.
- Jay Alammar, *The Illustrated Transformer* (Beginner). Widely praised visual walkthrough of Q/K/V matrices and multi-head attention.
- Sebastian Raschka, *Build a Large Language Model (From Scratch)* (Intermediate). Step-by-step PyTorch implementation of a GPT-style Transformer, pretraining, and fine-tuning.
- Phuong & Hutter (DeepMind, 2022), *"Formal Algorithms for Transformers"* (Advanced). Concise, unambiguous pseudocode for every Transformer component.
