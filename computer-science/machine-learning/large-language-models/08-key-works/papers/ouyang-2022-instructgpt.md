# Ouyang et al. (2022): InstructGPT

**Prerequisites:** [RLHF and PPO](../../04-post-training-and-alignment/05-rlhf-and-ppo.md)

```mermaid
flowchart LR
    B["Pretrained GPT-3 Base"] --> S["Step 1: SFT<br/>(~13k human demos)"] --> R["Step 2: Reward Model<br/>(~33k human rankings)"] --> P["Step 3: PPO RLHF<br/>(with KL penalty)"]
```

## Citation and context

- **Authors:** Long Ouyang, Jeff Wu, Xu Jiang, Diogo Almeida, Carroll Wainwright, Pamela Mishkin, Jan Leike, Ryan Lowe, et al. (OpenAI)
- **Published:** NeurIPS 2022 (arXiv:2203.02155, *"Training language models to follow instructions with human feedback"*)

Raw GPT-3 (175B) was capable but frustrating to prompt, frequently ignoring user intent or fabricating harmful text.

## Core ideas and results

- Demonstrated the 3-stage alignment pipeline (**SFT → Reward Model → PPO RLHF**).
- Headline result: human evaluators preferred outputs from a **1.3B-parameter InstructGPT** model over the **100× larger 175B raw GPT-3** model! It also reduced toxic outputs and hallucinations on TruthfulQA with minimal loss on public NLP benchmarks ("alignment tax").

## Connections and reception

InstructGPT is the direct scientific blueprint behind **ChatGPT** (released eight months later) and established RLHF as the standard alignment layer for assistants.

- See also: [Base models versus assistants](../../04-post-training-and-alignment/01-base-models-versus-assistants.md)
