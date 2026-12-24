# Batch normalization (BatchNorm)

A normalization layer (Ioffe & Szegedy, 2015) that standardizes activations across the minibatch dimension to zero mean and unit variance. Effective for CNNs, it couples examples within a batch and requires separate train/eval statistics—leading Transformers to prefer LayerNorm or RMSNorm.

**Learn more:** [Initialization and normalization](../../machine-learning/02-neural-networks/03-initialization-and-normalization.md)

**See also:** [LayerNorm](../neural-networks-and-training/layernorm.md), [RMSNorm](../neural-networks-and-training/rmsnorm.md)
