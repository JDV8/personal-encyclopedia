# Verifiable rewards, GRPO, and reasoning models

**Prerequisites:** [RLHF and PPO](05-rlhf-and-ppo.md), [Direct Preference Optimization (DPO)](06-direct-preference-optimization.md)

The biggest paradigm shift in LLMs since ChatGPT arrived in 2024–2025 with OpenAI's **o1** and DeepSeek's open-weights **DeepSeek-R1**: **Reinforcement Learning with Verifiable Rewards (RLVR)**. Instead of training against a fuzzy, gameable neural Reward Model, you train on domains where answers can be checked **objectively and programmatically** — mathematics, competitive programming, unit-tested software engineering, and formal logic!

```mermaid
flowchart TD
    Q["Math / Code Problem x"] --> G["Sample a group of G completions<br/>(e.g., G = 16 independent reasoning traces)"]
    G --> V["Deterministic Verifier<br/>(Exact answer match / Unit tests)<br/>Rewards: r₁, r₂, ..., r_G ∈ {0, 1}"]
    V --> A["GRPO Group Advantage:<br/>Aᵢ = (rᵢ - mean(r)) / std(r)<br/>(No separate Critic network needed!)"]
    A --> U["Reinforce winning reasoning traces,<br/>suppress failing traces (with KL leash)"]
```

## Why verifiable rewards unlock "AlphaGo moments"

In [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=8867s), Andrej Karpathy draws a direct line between **DeepMind's AlphaGo (2016)** and **DeepSeek-R1 (2025)**:

- In Go, the rules of the board are 100% objective and ungameable — you either win or lose. So RL could run for millions of self-play games and discover **Move 37**, a creative strategy no human teacher would ever have demonstrated in SFT!
- In RLVR for LLMs, a math grader or Python test suite is equally ungameable. You cannot sweet-talk a unit test with bullet points! Therefore, you can run RL for **thousands of steps** without reward hacking.

## GRPO: simplifying RL for reasoning

DeepSeek-R1 popularized **GRPO (Group Relative Policy Optimization)**. Remember how PPO needed a giant separate Value/Critic network to estimate how good a state is? GRPO deletes the Critic network completely!

For each problem `x`, the model samples a **group** of `G` independent rollouts (say 8 or 16 full chain-of-thought solutions), grades each one with the deterministic verifier (`1` if correct, `0` if wrong), and normalizes each rollout's reward against the **group's own average**:

```
Advantageᵢ = (rᵢ - mean(r₁..r_G)) / std(r₁..r_G)
```

Rollouts that beat the group average get reinforced; rollouts that lose get suppressed.

## Emergent reasoning and the "Aha Moment"

When DeepSeek ran pure GRPO directly on a base model (**DeepSeek-R1-Zero**) with *zero* human chain-of-thought examples, something remarkable happened spontaneously:
- Average response length grew organically from hundreds to thousands of tokens as the model discovered that **spending more thinking tokens raises accuracy**.
- The model spontaneously invented **backtracking, self-verification, sub-goal decomposition, and sanity checks** — even emitting phrases like *"Wait, wait. Wait. That's an aha moment I can flag here..."* when catching its own algebraic slip!

Rather than imitating human thought patterns via SFT, RLVR lets the model discover whatever internal thinking habits actually maximize correctness for *its* own neural network.

## Key ideas

- RLVR trains LLMs on problems with objective, programmatic verifiers (math answers, code unit tests) that cannot be reward-hacked.
- GRPO eliminates PPO's memory-hungry Critic network by scoring each completion relative to a group of sampled rollouts on the same prompt.
- Pure verifiable RL induces emergent reasoning behaviors — longer chains of thought, backtracking, and self-checking — mirroring AlphaGo's Move 37.

## Where this leads

- Next: [Constitutional AI, synthetic data, and sycophancy](08-constitutional-ai-synthetic-data-and-sycophancy.md)
- Related: [DeepSeek-R1 (2025) paper overview](../08-key-works/papers/deepseek-2025-deepseek-r1.md), [Chain-of-thought and test-time compute](../06-capabilities-limits-and-interpretability/02-chain-of-thought-and-test-time-compute.md)
