# Bfloat16 (BF16)

A 16-bit floating-point format ('Brain Float 16') with 1 sign bit, 8 exponent bits, and 7 mantissa bits. Because it preserves the exact 8-bit exponent range of FP32 while halving memory footprint, BF16 avoids FP16 gradient underflow and has become the default format for LLM pretraining.

**Learn more:** [Mixed precision: BF16 and FP8](../../machine-learning/large-language-models/03-pretraining/05-mixed-precision-bf16-and-fp8.md)

**See also:** [FP32](../math-and-information/fp32.md), [FP8](../math-and-information/fp8.md)
