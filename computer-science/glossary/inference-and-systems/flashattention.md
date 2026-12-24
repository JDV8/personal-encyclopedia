# FlashAttention

An IO-aware exact attention algorithm (Dao et al., 2022) that tiles Q, K, and V inside ultra-fast GPU SRAM with online softmax so the O(T²) score matrix is never written to slow HBM—delivering 2–4× speedups and O(T) memory.

**Learn more:** [FlashAttention and hardware-aware kernels](../../machine-learning/large-language-models/03-pretraining/07-flashattention-and-hardware-aware-kernels.md)

**See also:** [HBM](../inference-and-systems/hbm.md), [SRAM](../inference-and-systems/sram.md)
