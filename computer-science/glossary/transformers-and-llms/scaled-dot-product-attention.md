# Scaled dot-product attention

The core Transformer attention formula softmax((QKᵀ / √d_k) + Mask) · V. Dividing by √d_k restores unit variance to raw dot products so softmax does not saturate into one-hot spikes at initialization.

**Learn more:** [Scaled dot-product and causal masking](../../machine-learning/large-language-models/02-the-transformer/03-scaled-dot-product-and-causal-masking.md)

**See also:** [Self-attention](../transformers-and-llms/self-attention.md), [FlashAttention](../inference-and-systems/flashattention.md)
