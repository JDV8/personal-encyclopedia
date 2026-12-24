# Prefill phase

The parallel first phase of LLM inference that processes all prompt tokens simultaneously using large compute-bound matrix multiplications, populates the KV cache, and determines Time To First Token (TTFT).

**Learn more:** [Prefill, decode, and memory bandwidth](../../machine-learning/large-language-models/05-inference-and-systems/03-prefill-decode-and-memory-bandwidth.md)

**See also:** [Decode phase](../inference-and-systems/decode-phase.md), [TTFT](../inference-and-systems/ttft.md)
