# SwiGLU

A gated feed-forward activation block (Shazeer, 2020) computing W_down(SiLU(W_gate x) ⊙ W_up x) at ~8/3 · d_model hidden width; consistently outperforms classic GELU MLPs at equal parameter count and is standard in Llama, Gemma, and DeepSeek.

**Learn more:** [Feed-forward blocks and SwiGLU](../../machine-learning/large-language-models/02-the-transformer/06-feed-forward-blocks-and-swiglu.md)

**See also:** [Feed-forward network](../transformers-and-llms/feed-forward-network.md), [Activation function](../neural-networks-and-training/activation-function.md)
