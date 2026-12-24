# Gradient accumulation

A memory-saving training trick that runs several smaller micro-batches sequentially, summing their gradients before calling optimizer.step() once—simulating a large effective batch size (such as 0.5M–4M tokens) on limited GPU VRAM.

**Learn more:** [Training dynamics, schedules, and loss spikes](../../machine-learning/large-language-models/03-pretraining/04-training-dynamics-schedules-and-loss-spikes.md)

**See also:** [Minibatch](../neural-networks-and-training/minibatch.md), [Gradient clipping](../neural-networks-and-training/gradient-clipping.md)
