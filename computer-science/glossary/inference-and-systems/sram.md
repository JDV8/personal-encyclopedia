# SRAM (On-chip GPU memory)

Tiny (~20–50 MB) but ultra-fast (~20+ TB/s) memory sitting directly beside a GPU's Tensor Cores. Algorithms like FlashAttention tile computations inside SRAM to avoid slow HBM round-trips.

**Learn more:** [FlashAttention and hardware-aware kernels](../../machine-learning/large-language-models/03-pretraining/07-flashattention-and-hardware-aware-kernels.md)

**See also:** [HBM](../inference-and-systems/hbm.md), [FlashAttention](../inference-and-systems/flashattention.md)
