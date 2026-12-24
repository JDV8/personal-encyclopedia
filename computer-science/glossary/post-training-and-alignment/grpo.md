# GRPO (Group Relative Policy Optimization)

An online RL algorithm popularized by DeepSeek-R1 that removes PPO's memory-hungry Value/Critic network by sampling a group of G candidate rollouts per prompt and scoring each completion's advantage relative to the group mean.

**Learn more:** [Verifiable rewards, GRPO, and reasoning models](../../machine-learning/large-language-models/04-post-training-and-alignment/07-verifiable-rewards-grpo-and-reasoning-models.md)

**See also:** [RLVR](../post-training-and-alignment/rlvr.md), [PPO](../post-training-and-alignment/ppo.md)
