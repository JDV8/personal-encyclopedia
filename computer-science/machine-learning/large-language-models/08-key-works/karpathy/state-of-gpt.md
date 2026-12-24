# State of GPT (Microsoft Build)

**Prerequisites:** [Post-training and alignment](../../04-post-training-and-alignment/README.md)

- **Talk:** *State of GPT* — Andrej Karpathy's keynote at Microsoft Build (May 2023, ~45m)

```mermaid
flowchart LR
    P["1. Pretraining<br/>(Base Model)"] --> S["2. SFT<br/>(Assistant Format)"] --> R["3. Reward Modeling<br/>(Pairwise Quality)"] --> RL["4. RLHF / PPO<br/>(Aligned Policy)"]
```

## Core ideas and lasting takeaways

Delivered right after ChatGPT's launch while Karpathy was back at OpenAI, *State of GPT* became the canonical concise map of the 4-stage GPT training stack (Pretraining → SFT → Reward Modeling → RLHF) and introduced several widely cited practical rules:
- **Base models vs. assistants:** showed why base models have higher entropy and diversity while RLHF models are sharper, safer, and easier to prompt.
- **Give the model room to think:** popularized the concrete rule of thumb *"LLMs don't want to succeed — they want to imitate"*, urging users to ask for step-by-step reasoning, use few-shot examples, and ground answers in retrieved context (RAG).
- **System 1 vs. tree search / agents:** previewed the transition from single-pass prompting to iterative self-reflection, tool use, and constrained workflows.

- Related section: [Post-training and alignment](../../04-post-training-and-alignment/README.md)
