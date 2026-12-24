# Grouped-Query Attention (GQA)

An attention variant (Ainslie et al., 2023) in which groups of Query heads share a single Key/Value head (e.g., 64 Q heads sharing 8 KV heads), slashing KV-cache VRAM and decode bandwidth by 4×–8× with near-MHA quality.

**Learn more:** [KV cache, MQA, and GQA](../../machine-learning/large-language-models/05-inference-and-systems/04-kv-cache-mqa-and-gqa.md)

**See also:** [KV cache](../inference-and-systems/kv-cache.md), [Multi-Query Attention (MQA)](../inference-and-systems/mqa.md)
