# MFU (Model FLOPs Utilization)

The ratio of actual useful model FLOPs/sec achieved during training (6 · N · tokens/sec) to a GPU's theoretical peak BF16 FLOPs/sec. Strong production LLM clusters reach 45–60% MFU.

**Learn more:** [GPU realities and llm.c](../../machine-learning/large-language-models/03-pretraining/08-gpu-realities-and-llmc.md)

**See also:** [FLOP](../math-and-information/flop.md), [Kernel fusion](../inference-and-systems/kernel-fusion.md)
