# Base models versus assistants

**Prerequisites:** [Next-token prediction as compression](../03-pretraining/01-next-token-prediction-as-compression.md)

If you interact directly with a freshly pretrained **base model** (such as GPT-3 base or Llama 3.1 405B base), the experience is jarring. Ask it *"Can you explain photosynthesis simply?"* and it might reply:

> *"Can you explain cellular respiration simply? 3. Compare and contrast photosynthesis and cellular respiration. (10 points)"*

The base model is not broken — it is doing **exactly** what pretraining rewarded it for: predicting plausible continuations of internet text, where a question is often followed by another homework question!

```mermaid
flowchart LR
    B["Stage 1: Pretraining<br/>(Trillions of web tokens)<br/>→ Base Model<br/>'Internet Document Simulator'"] --> S["Stage 2: SFT<br/>(10k–1M curated conversations)<br/>→ Instruction-Following Assistant<br/>'Imitates human labelers'"]
    S --> R["Stage 3: Reinforcement Learning<br/>(Verifiable RL + RLHF)<br/>→ Reasoning & Aligned Assistant<br/>'Discovers strategies & preferences'"]
```

## The base model as an "internet document simulator"

In [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=2572s), Andrej Karpathy calls a base model a **stochastic internet document simulator**. Inside its weights lives an astonishing breadth of world knowledge, programming idioms, and reasoning patterns — yet all of it is tangled together with raw web formats, forum arguments, and half-finished fragments.

You *can* coax a base model into acting like an assistant using **few-shot prompting** (writing out 3 fake Q&A turns between "Human:" and "Assistant:" and stopping after "Assistant:"), because the base model recognizes the dialogue pattern and continues it. That trick is fragile, however: it wastes context, drifts easily, and struggles with complex multi-turn rules.

## What post-training actually changes

A crucial empirical insight from post-training research is the **Superficial Alignment Hypothesis** (Zhou et al., 2023, LIMA): almost *all* of a model's factual knowledge and broad world modeling comes from **pretraining** (99%+ of the total compute). **Post-training** (often costing <1–5% of pretraining compute, though growing rapidly with modern reasoning RL) primarily teaches **format, style, helpfulness, refusal boundaries, tool use, and reasoning habits** — surfacing and steering capabilities that pretraining already compressed into the weights.

In Karpathy's textbook analogy ([02:14:42](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=8082s)):
1. **Pretraining** = reading the background exposition of the textbook.
2. **Supervised Fine-Tuning (SFT)** = studying worked examples written by human (or strong AI) experts.
3. **Reinforcement Learning (RL / RLHF)** = solving practice problems yourself and getting feedback on what actually succeeded.

## Key ideas

- A pretrained base model is an internet document simulator, not a conversational assistant.
- Post-training uses a tiny fraction of pretraining compute to steer the base model into helpful, aligned, multi-turn assistant behavior.
- Modern post-training splits into Supervised Fine-Tuning (imitating demonstrations) and Reinforcement Learning (optimizing against verifiable correctness or human preferences).

## Where this leads

- Next: [Supervised fine-tuning and chat templates](02-supervised-fine-tuning-and-chat-templates.md)
- Related: [Karpathy's Deep Dive into LLMs overview](../08-key-works/karpathy/deep-dive-into-llms-like-chatgpt.md)
