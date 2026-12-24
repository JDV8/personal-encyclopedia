# Ring Attention

A Context Parallelism technique that splits million-token sequences across multiple GPUs and passes K/V blocks around a logical ring, overlapping inter-GPU communication with FlashAttention computation.

**Learn more:** [Long-context techniques](../../machine-learning/large-language-models/05-inference-and-systems/09-long-context-techniques.md)

**See also:** [FlashAttention](../inference-and-systems/flashattention.md), [Context window](../transformers-and-llms/context-window.md)
