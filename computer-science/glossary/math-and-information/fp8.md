# FP8

An 8-bit floating-point format supported natively by NVIDIA Hopper and Blackwell Tensor Cores (typically E4M3 for forward activations/weights and E5M2 for backward gradients). Paired with fine-grained block scaling, FP8 roughly doubles training and serving throughput over BF16.

**Learn more:** [Mixed precision: BF16 and FP8](../../machine-learning/large-language-models/03-pretraining/05-mixed-precision-bf16-and-fp8.md)

**See also:** [Bfloat16 (BF16)](../math-and-information/bfloat16.md), [Quantization](../inference-and-systems/quantization.md)
