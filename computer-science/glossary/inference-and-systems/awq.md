# AWQ (Activation-Aware Weight Quantization)

A fast 4-bit post-training quantization method that protects the ~1% most salient weight channels (those multiplied by large activation outliers) by scaling them up prior to quantization, preserving nearly BF16 accuracy.

**Learn more:** [Quantization: INT8, INT4, and GGUF](../../machine-learning/large-language-models/05-inference-and-systems/05-quantization-int8-int4-and-gguf.md)

**See also:** [Quantization](../inference-and-systems/quantization.md), [GGUF](../inference-and-systems/gguf.md)
