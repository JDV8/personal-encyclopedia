# Weight tying

Sharing the exact same matrix of parameters between a Transformer's input token embedding table (wte) and output vocabulary projection (lm_head), saving ~30% of parameters in small models like GPT-2 Small while enforcing input/output geometric symmetry.

**Learn more:** [Building GPT from scratch](../../machine-learning/large-language-models/02-the-transformer/09-building-gpt-from-scratch.md)

**See also:** [Embedding](../neural-networks-and-training/embedding.md), [Logits](../math-and-information/logits.md)
