# Causal mask

A lower-triangular attention mask setting upper-triangular (future) attention scores to -∞ before softmax so future tokens receive exact weight 0.0, preventing tokens from peeking ahead during parallel decoder training.

**Learn more:** [Scaled dot-product and causal masking](../../machine-learning/large-language-models/02-the-transformer/03-scaled-dot-product-and-causal-masking.md)

**See also:** [Self-attention](../transformers-and-llms/self-attention.md), [Decoder-only Transformer](../transformers-and-llms/decoder-only-transformer.md)
