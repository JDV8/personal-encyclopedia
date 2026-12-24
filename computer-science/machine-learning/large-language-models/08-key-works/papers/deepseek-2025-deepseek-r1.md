# DeepSeek-AI (2025): DeepSeek-R1

**Prerequisites:** [Verifiable rewards, GRPO, and reasoning models](../../04-post-training-and-alignment/07-verifiable-rewards-grpo-and-reasoning-models.md)

```mermaid
flowchart LR
    B["DeepSeek-V3 Base (671B MoE)"] --> R0["DeepSeek-R1-Zero<br/>Pure GRPO RL (no SFT!)<br/>→ Emergent CoT & 'Aha Moment'"]
    B --> CS["Cold-Start SFT → GRPO RL → Rejection Sampling → RLHF"] --> R1["DeepSeek-R1<br/>Open-weights frontier reasoning + Distilled 7B–70B models"]
```

## Citation and context

- **Authors:** DeepSeek-AI (2025)
- **Published:** arXiv:2501.12948 (January 2025, *"DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"*)

Following OpenAI's closed o1 preview (September 2024), the broader research community did not yet have an open-weights model or detailed public recipe for RL-trained reasoning models.

## Core ideas and results

- **DeepSeek-R1-Zero:** Applied pure **GRPO** with deterministic accuracy + format verifiers directly to a base model with *zero* human chain-of-thought SFT — witnessing spontaneous emergence of self-verification, reflection, and multi-thousand-token reasoning traces.
- **DeepSeek-R1:** Added a small cold-start SFT stage and general RLHF polish to fix readability/language-mixing issues, matching OpenAI o1-1217 on AIME 2024, MATH-500, and Codeforces while releasing open weights (MIT license). *(Note: as with all lab-reported benchmarks, independent evaluations should be consulted alongside the technical report.)*
- **Distillation:** Showed that SFT-distilling R1's reasoning traces into small 7B–32B dense models outperformed running RL from scratch on those small models!

## Connections and reception

Highlighted extensively by Andrej Karpathy in [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=8867s) as a watershed moment making verifiable-reward reasoning RL transparent and reproducible worldwide.

- See also: [Chain-of-thought and test-time compute](../../06-capabilities-limits-and-interpretability/02-chain-of-thought-and-test-time-compute.md)
