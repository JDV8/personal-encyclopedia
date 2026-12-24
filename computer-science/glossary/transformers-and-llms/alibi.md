# ALiBi (Attention with Linear Biases)

A relative positional method (Press et al., 2022) that subtracts a head-specific linear distance penalty -m · |i - j| directly from attention scores before softmax instead of adding positional embeddings, supporting clean length extrapolation at zero parameter cost.

**Learn more:** [Positional encoding: sinusoidal, RoPE, and ALiBi](../../machine-learning/large-language-models/02-the-transformer/05-positional-encoding-sinusoidal-rope-and-alibi.md)

**See also:** [RoPE](../transformers-and-llms/rope.md), [Positional encoding](../transformers-and-llms/positional-encoding.md)
