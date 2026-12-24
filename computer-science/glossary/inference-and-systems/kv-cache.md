# KV cache

A GPU memory buffer storing the computed Key and Value tensors of all past tokens across layers during autoregressive decoding so each new token avoids recomputing the entire prompt history.

**Learn more:** [KV cache, MQA, and GQA](../../machine-learning/large-language-models/05-inference-and-systems/04-kv-cache-mqa-and-gqa.md)

**See also:** [Grouped-Query Attention (GQA)](../inference-and-systems/gqa.md), [PagedAttention](../inference-and-systems/pagedattention.md)
