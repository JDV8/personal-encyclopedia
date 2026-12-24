# Multi-Query Attention (MQA)

An extreme KV-compression variant (Shazeer, 2019) where all Query heads share a single Key and Value head—shrinking KV cache maximally at a slight quality tradeoff that Grouped-Query Attention (GQA) later balanced.

**Learn more:** [KV cache, MQA, and GQA](../../machine-learning/large-language-models/05-inference-and-systems/04-kv-cache-mqa-and-gqa.md)

**See also:** [Grouped-Query Attention (GQA)](../inference-and-systems/gqa.md), [KV cache](../inference-and-systems/kv-cache.md)
