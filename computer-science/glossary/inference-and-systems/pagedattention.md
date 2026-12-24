# PagedAttention

An inference memory manager (vLLM, Kwon et al., 2023) inspired by OS virtual memory paging that stores KV caches in small non-contiguous VRAM blocks allocated on demand—cutting memory waste below 4% and enabling prefix caching.

**Learn more:** [Continuous batching and PagedAttention](../../machine-learning/large-language-models/05-inference-and-systems/07-continuous-batching-and-pagedattention.md)

**See also:** [Continuous batching](../inference-and-systems/continuous-batching.md), [KV cache](../inference-and-systems/kv-cache.md)
