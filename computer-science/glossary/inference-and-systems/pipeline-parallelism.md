# Pipeline parallelism (PP)

Distributed training strategy placing consecutive blocks of Transformer layers onto different GPU servers and streaming micro-batch activations between stages over inter-node networking.

**Learn more:** [Distributed training: DP, TP, PP, and ZeRO](../../machine-learning/large-language-models/03-pretraining/06-distributed-training-dp-tp-pp-and-zero.md)

**See also:** [Tensor parallelism](../inference-and-systems/tensor-parallelism.md), [Data parallelism (DDP)](../inference-and-systems/data-parallelism.md)
