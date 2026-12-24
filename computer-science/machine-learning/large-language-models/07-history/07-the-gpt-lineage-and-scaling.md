# The GPT lineage and scaling

**Prerequisites:** [Attention Is All You Need](06-attention-is-all-you-need.md), [Scaling laws: Kaplan and Chinchilla](../03-pretraining/03-scaling-laws-kaplan-and-chinchilla.md)

While Google initially focused on bidirectional encoders (BERT) for search and fine-tuned classifiers, **OpenAI** (led on research by Ilya Sutskever, Alec Radford, and colleagues) placed a contrarian bet on **scaling simple decoder-only next-token prediction** — the **GPT (Generative Pre-trained Transformer)** lineage.

```mermaid
timeline
    title The GPT & Frontier Scaling Era
    2018 : GPT-1 (117M params) — generative pretraining + task fine-tuning
    2019 : GPT-2 (1.5B params) — zero-shot multitasking from web text (WebText)
    2020 : GPT-3 (175B params) — in-context few-shot learning shocks the field
    2022 : InstructGPT & ChatGPT — SFT + RLHF brings LLMs to 100M+ users
    2023 : GPT-4 & Claude 2/3 & Gemini — multimodal frontier models
```

## Four leaps in five years

1. **GPT-1 (2018, 117M parameters):** Trained on BookCorpus (~7,000 unpublished books), showing that unsupervised next-token pretraining gave a strong starting point for supervised fine-tuning on diverse NLP benchmarks.
2. **GPT-2 (2019, 1.5B parameters):** Scaled up 10× on WebText (Reddit-curated web pages) and introduced Pre-Norm LayerNorm. Crucially, GPT-2 showed **zero-shot multitasking**: without task-specific fine-tuning, merely writing *"TL;DR:"* triggered summarization and *"Translate English to French:"* triggered translation!
3. **GPT-3 (2020, 175B parameters):** Scaled up another 100× on 300B tokens — guided directly by Kaplan's scaling laws. GPT-3 revealed **in-context few-shot learning**: pasting a handful of examples into the prompt let a single frozen model write code, answer trivia, and translate languages with zero gradient updates.
4. **InstructGPT & ChatGPT (Nov 2022):** Adding a lightweight **SFT + RLHF** post-training layer on top of GPT-3.5 turned an erratic base-model document simulator into an intuitive conversational assistant — reaching 100 million users in two months and launching the modern generative AI industry.
5. **GPT-4 (2023) and the multimodal frontier:** Combined massive scale, vision/audio multimodality, stronger post-training, and tool use — quickly joined at the frontier by Anthropic's **Claude** family, Google DeepMind's **Gemini**, and xAI's **Grok**.

## Key ideas

- The GPT series tested the **scaling hypothesis**: keeping the decoder-only Transformer almost unchanged while scaling parameters, data, and compute by 1,000×+.
- GPT-2 demonstrated zero-shot multitasking; GPT-3 revealed emergent in-context learning; ChatGPT proved how transformative SFT + RLHF post-training is for usability.

## Where this leads

- Next: [Open weights, LLaMA, and reasoning models](08-open-weights-llama-and-reasoning-models.md)
- Related: [GPT-1/2/3 paper overview](../08-key-works/papers/radford-brown-gpt-1-2-3.md), [InstructGPT (2022) overview](../08-key-works/papers/ouyang-2022-instructgpt.md)
