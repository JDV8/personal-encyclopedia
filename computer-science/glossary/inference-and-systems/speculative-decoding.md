# Speculative decoding

A lossless inference acceleration technique where a tiny draft model (or draft head) guesses K tokens ahead and the giant target model verifies all K tokens in one parallel forward pass using exact rejection sampling for 2×–3× speedups.

**Learn more:** [Speculative decoding](../../machine-learning/large-language-models/05-inference-and-systems/06-speculative-decoding.md)

**See also:** [Decode phase](../inference-and-systems/decode-phase.md), [Memory-bandwidth-bound](../inference-and-systems/memory-bandwidth-bound.md)
