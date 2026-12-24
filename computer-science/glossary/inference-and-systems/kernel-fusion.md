# Kernel fusion

Combining several consecutive element-wise GPU operations (like LayerNorm, GELU, or AdamW updates) into a single compiled GPU kernel (via torch.compile or custom CUDA/Triton) so intermediate tensors stay in registers instead of round-tripping to HBM.

**Learn more:** [GPU realities and llm.c](../../machine-learning/large-language-models/03-pretraining/08-gpu-realities-and-llmc.md)

**See also:** [HBM](../inference-and-systems/hbm.md), [FlashAttention](../inference-and-systems/flashattention.md)
