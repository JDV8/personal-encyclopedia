# Radford & Brown et al. (2018–2020): GPT-1, GPT-2, and GPT-3

**Prerequisites:** [The GPT lineage and scaling](../../07-history/07-the-gpt-lineage-and-scaling.md), [In-context learning and induction heads](../../06-capabilities-limits-and-interpretability/01-in-context-learning-and-induction-heads.md)

```mermaid
flowchart LR
    G1["GPT-1 (2018)<br/>117M params<br/>Pretrain + Fine-tune"] --> G2["GPT-2 (2019)<br/>1.5B params<br/>Zero-shot multitasking"]
    G2 --> G3["GPT-3 (2020)<br/>175B params<br/>In-context few-shot learning"]
```

## Citation and context

- **Authors:** Alec Radford, Karthik Narasimhan, Tim Salimans, Ilya Sutskever, Tom B. Brown, Jared Kaplan, Dario Amodei, et al. (OpenAI)
- **Papers:** GPT-1 (June 2018), GPT-2 (*"Language Models are Unsupervised Multitask Learners"*, Feb 2019), GPT-3 (*"Language Models are Few-Shot Learners"*, NeurIPS 2020)

While most of NLP in 2018–2019 relied on bidirectional BERT encoders fine-tuned per task, OpenAI scaled a simple causal decoder-only Transformer across three orders of magnitude.

## Core ideas and results

- **GPT-1:** Proved generative unsupervised pretraining transfers strongly to downstream supervised tasks.
- **GPT-2:** Introduced byte-level BPE, Pre-Norm LayerNorm, and WebText (~40 GB), revealing emergent zero-shot task execution without gradient updates.
- **GPT-3:** Scaled to 175B parameters on 300B tokens, demonstrating **in-context few-shot learning** — performing translation, arithmetic, coding, and Q&A from prompt examples alone.

## Connections and reception

Established the decoder-only scaling paradigm that defines modern LLMs; note that GPT-3 also marked OpenAI's shift from open-weights releases (GPT-2) to API-only proprietary deployment.

- See also: [Karpathy's nanoGPT & Let's build GPT](../karpathy/nanogpt.md), [Ilya Sutskever](../../09-people/ilya-sutskever.md)
