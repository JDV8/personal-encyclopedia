# LoRA (Low-Rank Adaptation)

A parameter-efficient fine-tuning method (Hu et al., 2021) that freezes pretrained weights W and trains only tiny low-rank bypass matrices ΔW = B · A, slashing VRAM by 95%+ and merging back with zero inference overhead.

**Learn more:** [Supervised fine-tuning and chat templates](../../machine-learning/large-language-models/04-post-training-and-alignment/02-supervised-fine-tuning-and-chat-templates.md)

**See also:** [Supervised fine-tuning (SFT)](../post-training-and-alignment/sft.md), [Quantization](../inference-and-systems/quantization.md)
