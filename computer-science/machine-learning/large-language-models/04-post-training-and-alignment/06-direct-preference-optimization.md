# Direct Preference Optimization (DPO)

**Prerequisites:** [RLHF and PPO](05-rlhf-and-ppo.md)

PPO-based RLHF is notoriously finicky and expensive to engineer: it requires juggling **four** massive models in GPU memory at the same time — the live policy LLM, the frozen reference LLM, the Reward Model, and a Value (Critic) network — plus online sampling loops and delicate hyperparameters. In 2023, Rafael Rafailov and colleagues at Stanford asked a brilliant mathematical question: *what if you could skip training a separate Reward Model and skip RL entirely?*

The answer was **Direct Preference Optimization (DPO)**.

```mermaid
flowchart TD
    subgraph PPO["Classic RLHF (PPO)"]
      P1["Preferences (x, y_w, y_l)"] --> P2["Train Separate Reward Model"] --> P3["Online RL Loop (4 models in VRAM)"]
    end
    subgraph DPO["Direct Preference Optimization (DPO)"]
      D1["Preferences (x, y_w, y_l)"] --> D2["Closed-form supervised loss directly on Policy π_θ vs. frozen π_ref<br/>(2 models, no Reward Model, no RL loop!)"]
    end
```

## The mathematical trick behind DPO

Look back at PPO's KL-constrained reward objective from the previous lesson. Rafailov et al. proved that its optimal policy `π*` satisfies a closed-form algebraic relationship with the reward function `R(x, y)`:

```
R(x, y) = β · log [ π*(y | x) / π_ref(y | x) ] + constant
```

Substitute that expression directly into the Bradley-Terry pairwise preference loss! The intractable partition constant cancels out completely, leaving a **pure, stable supervised loss** expressed solely in terms of the policy's own log-probabilities:

```
L_DPO(θ) = - log σ( β · log [π_θ(y_w|x)/π_ref(y_w|x)]  -  β · log [π_θ(y_l|x)/π_ref(y_l|x)] )
```

Look how intuitive that gradient is:
- Increase the relative log-probability of the preferred completion `y_w`.
- Decrease the relative log-probability of the rejected completion `y_l`.
- Weight the update most strongly on pairs where the model currently gets the ranking *wrong*.

## DPO vs. online RL (PPO / GRPO)

DPO transformed open-source post-training (adopted by Llama 3, Zephyr, Tulu, and hundreds of open models) because it runs like standard supervised fine-tuning with half the memory and far less instability.

Its main limitation is that classic DPO is **offline**: it trains on a static, pre-collected dataset of preference pairs. As the policy changes, it does not explore brand-new completions or get feedback on its own *current* mistakes — which is why frontier labs increasingly combine **iterative / online DPO** with true online RL ([GRPO](07-verifiable-rewards-grpo-and-reasoning-models.md)) when maximum performance matters.

## Key ideas

- DPO algebraically eliminates the explicit Reward Model and PPO loop by expressing implicit reward through the policy's log-probability ratio against `π_ref`.
- It optimizes human preferences directly with a simple, stable binary cross-entropy objective.
- Offline DPO is vastly simpler than PPO, though online exploration (iterative DPO or GRPO) still outperforms purely offline data on hard reasoning tasks.

## Where this leads

- Next: [Verifiable rewards, GRPO, and reasoning models](07-verifiable-rewards-grpo-and-reasoning-models.md)
- Related: [Constitutional AI, synthetic data, and sycophancy](08-constitutional-ai-synthetic-data-and-sycophancy.md)
