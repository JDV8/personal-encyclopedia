# Tensor parallelism (TP)

Slicing individual Transformer weight matrices (attention heads and MLP widths) across GPUs inside a single server connected by high-speed NVLink so layers execute in parallel across multiple GPUs.

**Learn more:** [Distributed training: DP, TP, PP, and ZeRO](../../machine-learning/large-language-models/03-pretraining/06-distributed-training-dp-tp-pp-and-zero.md)

**See also:** [Pipeline parallelism (PP)](../inference-and-systems/pipeline-parallelism.md), [Data parallelism (DDP)](../inference-and-systems/data-parallelism.md)
