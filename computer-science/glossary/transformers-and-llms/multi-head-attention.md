# Multi-head attention

Splitting d_model into h parallel self-attention heads of dimension d_k = d_model / h so each head attends to distinct syntactic, positional, or semantic relationships simultaneously before concatenating and projecting through W_O.

**Learn more:** [Multi-head attention](../../machine-learning/large-language-models/02-the-transformer/04-multi-head-attention.md)

**See also:** [Self-attention](../transformers-and-llms/self-attention.md), [Grouped-Query Attention (GQA)](../inference-and-systems/gqa.md)
