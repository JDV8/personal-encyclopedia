# Gradient clipping

Rescaling the entire gradient vector whenever its global L2 norm exceeds a fixed cap (universally 1.0 in LLM pretraining), protecting weights from sudden shock steps caused by corrupted or outlier data batches.

**Learn more:** [Training dynamics, schedules, and loss spikes](../../machine-learning/large-language-models/03-pretraining/04-training-dynamics-schedules-and-loss-spikes.md)

**See also:** [Loss spike](../transformers-and-llms/loss-spike.md), [Gradient descent](../neural-networks-and-training/gradient-descent.md)
