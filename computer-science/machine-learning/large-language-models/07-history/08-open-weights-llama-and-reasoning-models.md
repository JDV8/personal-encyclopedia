# Open weights, LLaMA, and reasoning models

**Prerequisites:** [The GPT lineage and scaling](07-the-gpt-lineage-and-scaling.md), [Verifiable rewards, GRPO, and reasoning models](../04-post-training-and-alignment/07-verifiable-rewards-grpo-and-reasoning-models.md)

After GPT-3 and GPT-4 closed their weights behind proprietary APIs, two major waves reshaped the landscape between 2023 and 2025: the **open-weights ecosystem** sparked by Meta's LLaMA, and the **reasoning / test-time compute wave** sparked by OpenAI's o1 and DeepSeek-R1.

```mermaid
timeline
    title Open Weights & The Reasoning Shift (2023–2025)
    Feb 2023 : Meta releases LLaMA 1 (7B–65B); llama.cpp runs LLMs on laptops
    Jul 2023–2024 : Llama 2, Mistral, Llama 3 (15T tokens), Qwen 2.5 close gap with proprietary models
    Sep 2024 : OpenAI previews o1 — RL-trained test-time reasoning
    Dec 2024–Jan 2025 : DeepSeek-V3 (MoE, FP8) & DeepSeek-R1 (open GRPO reasoning)
```

## The LLaMA watershed and open-weights community

In February 2023, Meta AI released **LLaMA** (7B to 65B parameters) trained far past the Chinchilla ratio (1T–1.4T tokens) with modern architectural polish (**RoPE, RMSNorm, SwiGLU**). Within weeks, Georgi Gerganov built **`llama.cpp`**, quantizing LLaMA to 4 bits so anyone could run a capable LLM locally on a MacBook!

That single release ignited an explosive global open-weights ecosystem: **Llama 2 & Llama 3** (Meta, up to 405B parameters on 15T tokens), **Mistral / Mixtral** (popularizing open sparse MoE), **Gemma** (Google), **Qwen** (Alibaba), and **DeepSeek** — plus open tools like **vLLM**, **LoRA**, and **FineWeb** that democratized training and serving.

## 2024–2025: Test-time compute and verifiable RL

By late 2024, pure pretraining scaling began facing diminishing returns on public human web text. OpenAI's **o1** (September 2024) opened a new scaling frontier: **scaling Reinforcement Learning on verifiable tasks + scaling test-time thinking tokens**. Months later, **DeepSeek-R1** (January 2025) published the open weights and an explicit technical blueprint (**GRPO** on math and code verifiers), demonstrating that pure RL could spontaneously induce long chain-of-thought reasoning, self-verification, and backtracking — and distilling those reasoning abilities down into compact 7B–32B open models.

## Key ideas

- Meta's LLaMA (2023) established the modern open-weights blueprint (RoPE, RMSNorm, SwiGLU, over-training for inference) and catalyzed local inference (`llama.cpp`) and open serving (vLLM).
- Open-weights families (Llama 3, Mistral, Qwen, DeepSeek) rapidly narrowed the gap with closed frontier APIs.
- OpenAI o1 and DeepSeek-R1 opened a second scaling axis — verifiable RL and test-time compute — complementing pretraining scale.

## Where this leads

- Next: [Software 2.0 and the LLM OS](09-software-2-and-the-llm-os.md)
- Related: [LLaMA (2023) overview](../08-key-works/papers/touvron-2023-llama.md), [DeepSeek-R1 (2025) overview](../08-key-works/papers/deepseek-2025-deepseek-r1.md)
