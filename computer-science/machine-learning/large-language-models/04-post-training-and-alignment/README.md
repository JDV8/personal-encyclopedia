# Post-training and alignment

Pretraining produces a **base model** — a powerful internet document simulator that can complete Wikipedia articles or code, but does not reliably answer questions, follow instructions, admit ignorance, or refuse harmful requests. **Post-training** is the much shorter, cheaper, yet transformative set of stages that turns a raw base model into a helpful, honest, and reasoning assistant like ChatGPT, Claude, or DeepSeek-R1.

Andrej Karpathy's [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=8082s) frames the entire pipeline with a memorable **textbook analogy**:
- **Pretraining** is reading the background exposition of every chapter to absorb world knowledge.
- **Supervised Fine-Tuning (SFT)** is studying the worked example problems with step-by-step solutions written by experts.
- **Reinforcement Learning (RL)** is trying the practice problems at the back of the chapter on your own, checking your final answer against the answer key, and discovering which thinking strategies actually work!

**Prerequisites:** [Pretraining](../03-pretraining/README.md) and [Information theory, entropy, and cross-entropy](../../../foundations/05-information-theory-entropy-and-cross-entropy.md).

## Suggested reading order

Read lessons 01 through 08 in sequence: why base models are not assistants, how SFT and chat templates shape conversational behavior, why hallucinations emerge from SFT and how labs mitigate them, how reward models and RLHF/PPO work, how DPO simplifies preference optimization, how verifiable-reward RL (GRPO) unlocked reasoning models like DeepSeek-R1, and how Constitutional AI, synthetic data, and sycophancy shape modern alignment.

## Contents

1. [Base models versus assistants](01-base-models-versus-assistants.md) — why pretrained models simulate internet documents, Karpathy's textbook analogy, and the three stages of modern post-training.
2. [Supervised fine-tuning and chat templates](02-supervised-fine-tuning-and-chat-templates.md) — formatting multi-turn conversations into flat token streams with special tokens, human & synthetic demonstration datasets, and loss masking.
3. [Hallucinations and knowledge boundaries](03-hallucinations-and-knowledge-boundaries.md) — why SFT teaches models to guess confidently, Karpathy's distinction between vague weight memory and exact context working memory, and teaching models to say "I don't know" or search the web.
4. [Reward models and human preferences](04-reward-models-and-human-preferences.md) — why ranking is easier than writing, Bradley-Terry pairwise preference modeling, and why learned reward models are imperfect proxies.
5. [RLHF and PPO](05-rlhf-and-ppo.md) — optimizing a language model policy with Proximal Policy Optimization, the KL divergence penalty against reward hacking, and why Karpathy distinguishes RLHF from verifiable RL.
6. [Direct Preference Optimization (DPO)](06-direct-preference-optimization.md) — removing the explicit reward model and RL loop by rewriting preference alignment as a closed-form supervised loss.
7. [Verifiable rewards, GRPO, and reasoning models](07-verifiable-rewards-grpo-and-reasoning-models.md) — RLVR on math and code, Group Relative Policy Optimization (DeepSeek-R1), emergent self-correction ("aha moments"), and the AlphaGo parallel.
8. [Constitutional AI, synthetic data, and sycophancy](08-constitutional-ai-synthetic-data-and-sycophancy.md) — RLAIF with explicit principles, synthetic data flywheels, sycophancy as a reward-hacking pathology, and open alignment challenges.

## Key studies & sources

- Long Ouyang et al. (OpenAI, 2022), *"Training language models to follow instructions with human feedback"* (InstructGPT) — established the SFT → Reward Model → PPO RLHF pipeline behind ChatGPT.
- Rafael Rafailov et al. (Stanford, 2023), *"Direct Preference Optimization: Your Language Model is Secretly a Reward Model"* (DPO).
- Yuntao Bai et al. (Anthropic, 2022), *"Constitutional AI: Harmlessness from AI Feedback"* — replaced portions of human preference labeling with principle-guided AI feedback.
- DeepSeek-AI (2025), *"DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning"* — demonstrated pure verifiable-reward RL (GRPO) inducing emergent chain-of-thought reasoning. (Note: benchmark comparisons in lab technical reports should always be read alongside independent evaluations.)

## References & further reading

- Andrej Karpathy, [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI) (Beginner). Hours 1–3 give an unusually lucid walkthrough of SFT, hallucinations, RLVR, DeepSeek-R1, and RLHF.
- Andrej Karpathy, *State of GPT* (Microsoft Build 2023) (Beginner–Intermediate). Concise overview of the 4-stage GPT training pipeline (Pretraining, SFT, RM, RLHF).
- Nathan Lambert, *RLHF Book* (Intermediate–Advanced). Free online book covering reward modeling, PPO, DPO, GRPO, and post-training engineering in full mathematical detail.
- Richard S. Sutton and Andrew G. Barto, *Reinforcement Learning: An Introduction* (Intermediate). The foundational textbook on RL, policy gradients, and reward signals.
