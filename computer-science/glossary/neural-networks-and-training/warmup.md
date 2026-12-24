# Warmup (Learning-rate warmup)

Gradually ramping the learning rate linearly from 0 up to its peak value over the first ~1–2% of training steps so random initial weights and noisy AdamW second-moment statistics stabilize before taking full-sized steps.

**Learn more:** [Training dynamics, schedules, and loss spikes](../../machine-learning/large-language-models/03-pretraining/04-training-dynamics-schedules-and-loss-spikes.md)

**See also:** [Cosine decay](../neural-networks-and-training/cosine-decay.md), [Learning rate](../neural-networks-and-training/learning-rate.md)
