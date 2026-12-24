# Residual stream

The central additive vector highway of shape (T, d_model) running from Layer 0 to the final readout of a Transformer. Every attention and MLP block reads from it and adds its update back in without overwriting earlier signals.

**Learn more:** [The residual stream and pre-norm blocks](../../machine-learning/large-language-models/02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md)

**See also:** [Pre-Norm](../transformers-and-llms/pre-norm.md), [Residual connection](../neural-networks-and-training/residual-connection.md)
