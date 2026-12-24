# Decode phase

The autoregressive second phase of LLM inference that generates one output token at a time using cached Keys and Values; for small batches it is strictly memory-bandwidth-bound and sets tokens-per-second (TPS).

**Learn more:** [Prefill, decode, and memory bandwidth](../../machine-learning/large-language-models/05-inference-and-systems/03-prefill-decode-and-memory-bandwidth.md)

**See also:** [Prefill](../inference-and-systems/prefill.md), [KV cache](../inference-and-systems/kv-cache.md)
