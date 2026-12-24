# Continuous batching

Iteration-level request scheduling for LLM servers that evicts finished sequences and slots waiting prompts into the active GPU batch on every single token step, eliminating idle padding bubbles.

**Learn more:** [Continuous batching and PagedAttention](../../machine-learning/large-language-models/05-inference-and-systems/07-continuous-batching-and-pagedattention.md)

**See also:** [PagedAttention](../inference-and-systems/pagedattention.md), [Prefill](../inference-and-systems/prefill.md)
