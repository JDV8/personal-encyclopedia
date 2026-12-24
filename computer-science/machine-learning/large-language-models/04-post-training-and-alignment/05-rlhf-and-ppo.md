# RLHF and PPO

**Prerequisites:** [Reward models and human preferences](04-reward-models-and-human-preferences.md), [Information theory, entropy, and cross-entropy](../../../foundations/05-information-theory-entropy-and-cross-entropy.md)

With an SFT model and a trained Reward Model in hand, **Reinforcement Learning from Human Feedback (RLHF)** — popularized by OpenAI's InstructGPT (2022) and ChatGPT — closes the loop: let the language model generate responses to prompts, score them with the Reward Model, and update the language model's weights so high-scoring responses become more likely and low-scoring responses become less likely.

![Reinforcement learning from human feedback (RLHF) training pipeline diagram](images/05-rlhf-diagram.png)

*Overview of the RLHF pipeline from pretrained model to SFT, reward modeling, and RL optimization. Credit: PopoDameron. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0). Source: [File:RLHF diagram.svg](https://commons.wikimedia.org/wiki/File:RLHF_diagram.svg).*

## Framing text generation as Reinforcement Learning

In RL terminology:
- **Policy (`π_θ`):** the LLM being trained.
- **Action:** emitting the next token `a_t`.
- **State:** the prompt plus all tokens generated so far.
- **Reward (`r`):** the scalar score from the frozen Reward Model at the end of the response.

## PPO and the KL-divergence leash

Standard **Proximal Policy Optimization (PPO)** (Schulman et al., 2017) optimizes the policy `π_θ` while keeping updates gentle so training does not collapse. Crucially, PPO adds a **per-token KL-divergence penalty** comparing the live policy `π_θ` against a frozen copy of the original SFT model `π_ref`:

```
Total Reward = R_φ(x, y)  -  β · D_KL( π_θ(y | x) || π_ref(y | x) )
```

That `-β · D_KL` term acts as a **rubber-band leash**: if the policy starts drifting toward weird, reward-hacking gibberish that fools the Reward Model (say repeating *"the the the"*), its probabilities diverge sharply from the coherent English of `π_ref`, triggering a stiff KL penalty that pulls it back!

## Karpathy's nuance: why RLHF is "upside-capped"

In [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=10106s), Andrej Karpathy emphasizes an important distinction: RLHF works on **unverifiable** creative domains (like writing jokes, essays, or helpful summaries) where no objective grading script exists. Because you are optimizing against a **simulated human judge** (the Reward Model) rather than ground-truth reality, you can only run RLHF for a few hundred steps before the policy starts gaming the Reward Model! Thus RLHF is great for polish, tone, and alignment, but cannot run indefinitely to discover superhuman strategies the way AlphaGo or [verifiable-reward RL](07-verifiable-rewards-grpo-and-reasoning-models.md) can.

## Key ideas

- RLHF treats the LLM as an RL policy and uses PPO to increase the probability of completions that score high on a learned Reward Model.
- A KL-divergence penalty against the frozen SFT reference model acts as a leash preventing reward hacking and language collapse.
- Because the Reward Model is an imperfect proxy, RLHF must be stopped early before gaming degrades real quality.

## Where this leads

- Next: [Direct Preference Optimization (DPO)](06-direct-preference-optimization.md)
- Related: [InstructGPT (2022) paper overview](../08-key-works/papers/ouyang-2022-instructgpt.md)
