# Pre-Norm

Placing LayerNorm or RMSNorm inside each Transformer residual branch (x = x + Sublayer(Norm(x))) rather than outside (Post-Norm). Preserves a pure additive gradient highway from output to input, stabilizing deep 100-layer training.

**Learn more:** [The residual stream and pre-norm blocks](../../machine-learning/large-language-models/02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md)

**See also:** [Residual stream](../transformers-and-llms/residual-stream.md), [RMSNorm](../neural-networks-and-training/rmsnorm.md)
