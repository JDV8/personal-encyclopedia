# Data parallelism (DDP)

Distributed training strategy that replicates the full model on multiple GPUs, feeds each GPU a distinct slice of the minibatch, and averages gradients across GPUs via an All-Reduce collective before stepping the optimizer.

**Learn more:** [Distributed training: DP, TP, PP, and ZeRO](../../machine-learning/large-language-models/03-pretraining/06-distributed-training-dp-tp-pp-and-zero.md)

**See also:** [ZeRO / FSDP](../inference-and-systems/zero-fsdp.md), [Tensor parallelism](../inference-and-systems/tensor-parallelism.md)
