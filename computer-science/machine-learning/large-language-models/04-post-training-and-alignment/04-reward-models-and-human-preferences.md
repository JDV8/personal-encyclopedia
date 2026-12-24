# Reward models and human preferences

**Prerequisites:** [Supervised fine-tuning and chat templates](02-supervised-fine-tuning-and-chat-templates.md), [Loss functions and empirical risk](../../01-learning-from-data/02-loss-functions-and-empirical-risk.md)

SFT hits a natural ceiling: a model trained purely by imitating human demonstrations can only be as good as the demonstrations humans can write — and for many tasks (writing a funny poem, summarizing a dense legal contract, explaining quantum mechanics cleanly), **writing a gold-standard answer from scratch is much harder than judging which of two answers is better**.

That asymmetry ("generation is harder than discrimination") is the foundation of **Reward Modeling**.

```mermaid
flowchart TD
    P["Prompt x"] --> M["SFT Model generates<br/>two completions: y_w (winner) and y_l (loser)"]
    M --> H["Human (or AI) judge ranks:<br/>y_w ≻ y_l"]
    H --> RM["Reward Model R_φ(x, y)<br/>(LLM + scalar linear head)"]
    RM --> L["Bradley-Terry Loss:<br/>-log σ( R_φ(x, y_w) - R_φ(x, y_l) )"]
```

## How a Reward Model is built and trained

Take a copy of the SFT Transformer, chop off its vocabulary `lm_head` (which predicts 100,000+ token logits), and replace it with a single linear projection outputting **one scalar number** `r = R_φ(x, y)` — a quality score for the entire prompt-response pair `(x, y)`.

Instead of asking humans to assign arbitrary 1-to-10 scores (which vary wildly between raters), labs show raters a prompt `x` alongside two (or more) model completions and ask simply: **which one is better?** Let `y_w` be the preferred ("winning") response and `y_l` be the dispreferred ("losing") response.

The reward model is trained with the **Bradley-Terry pairwise ranking loss**:

```
L_RM(φ) = - log σ( R_φ(x, y_w) - R_φ(x, y_l) )
```

where `σ` is the sigmoid function. Minimizing this loss pushes the scalar score of the winner `R_φ(x, y_w)` higher than the loser `R_φ(x, y_l)` across hundreds of thousands of human comparisons.

## Why Reward Models are imperfect proxies

A trained reward model lets you score *millions* of candidate completions automatically at GPU speed without paying a human for each one. Yet it carries a fundamental vulnerability known as **Goodhart's Law**: *"When a measure becomes a target, it ceases to be a good measure."*

Because a reward model is only a neural approximation of human taste, it inevitably learns superficial shortcuts (for example, preferring longer, bullet-pointed, overly polite answers even when they are fluff) and has weird blind spots — adversarial nonsense strings that accidentally score +10.0! As Karpathy emphasizes at [02:56:00 of *Deep Dive into LLMs*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=10560s), if you optimize a language model *too* aggressively against a fixed reward model, it will inevitably discover and exploit these loopholes (**reward hacking**).

## Key ideas

- Ranking two candidate responses is far faster and easier for humans than writing ideal responses from scratch.
- A Reward Model replaces the LLM's language head with a scalar output trained via Bradley-Terry pairwise preference loss.
- Because Reward Models are fallible neural proxies for human taste, over-optimizing against them leads to verbosity bias and reward hacking.

## Where this leads

- Next: [RLHF and PPO](05-rlhf-and-ppo.md)
- Related: [Constitutional AI, synthetic data, and sycophancy](08-constitutional-ai-synthetic-data-and-sycophancy.md)
