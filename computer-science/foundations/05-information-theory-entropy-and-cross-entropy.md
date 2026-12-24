# Information theory, entropy, and cross-entropy

**Prerequisites:** [Probability and distributions](04-probability-and-distributions.md)

In 1948, Claude Shannon published *A Mathematical Theory of Communication* and gave engineers a precise way to measure **information**. Nearly eighty years later, the loss function used to train every modern Large Language Model — cross-entropy — comes directly from Shannon's paper. Understanding information theory explains *why* next-token prediction forces a model to learn grammar, facts, and reasoning.

![Binary Shannon entropy curve H(p) peaking at p = 0.5](images/05-information-theory-entropy-and-cross-entropy.png)

*Binary Shannon entropy H(p) as a function of coin-flip probability p, reaching its maximum of 1 bit at p = 0.5. Credit: Original: Brona Vector: Alessio Damato Newer version by Rubber Duck. License: [CC BY-SA 3.0](http://creativecommons.org/licenses/by-sa/3.0/). Source: [File:Binary entropy plot.svg](https://commons.wikimedia.org/wiki/File:Binary_entropy_plot.svg).*

## Surprise and Shannon entropy

Suppose an event `x` happens with probability `p(x)`. How much "surprise" or information do you gain when you learn it occurred?

- If the sun rises tomorrow (`p ≈ 1`), you gain almost zero new information.
- If a fair coin lands heads (`p = 1/2`), you gain 1 bit of information.
- If you guess a specific card from a 52-card deck (`p = 1/52`), you gain much more information.

Shannon defined the **information content** (self-information) of an event as `I(x) = -log₂ p(x)` bits (or `-ln p(x)` in natural units called **nats**, which deep learning frameworks usually use). Notice that `-log p(x)` is zero when `p = 1`, grows toward infinity as `p → 0`, and is additive for independent events because `log(ab) = log a + log b`.

The **entropy** `H(P)` of a distribution `P` is simply the *expected* surprise of a random draw from `P`:

```
H(P) = - Σₓ P(x) log P(x)
```

As the binary entropy curve above shows, a fair coin (`p = 0.5`) has maximum entropy (1 bit per flip), while a biased coin (`p = 0.99`) has very low entropy (about 0.08 bits) because its outcome is nearly predictable. Shannon proved a landmark theorem: `H(P)` is the absolute physical lower bound on the average number of bits per symbol needed to losslessly compress messages drawn from `P`.

## Cross-entropy and KL divergence

In machine learning, we do not know the true distribution `P` of human language. Instead, we have a model distribution `Q` (produced by our neural network's softmax) that approximates `P`. If we build a compression code using our imperfect model `Q`, how many bits per symbol will we spend on average when true messages arrive from `P`? That quantity is the **cross-entropy**:

```
H(P, Q) = - Σₓ P(x) log Q(x)
```

When `P` is a single observed ground-truth next token `y` (a one-hot distribution with probability 1 on `y` and 0 everywhere else), this sum collapses to a single term:

```
Loss = -log Q(y)
```

That is the exact **cross-entropy loss** used in PyTorch (`F.cross_entropy`) and identical to the negative log-likelihood from the previous lesson.

The gap between what our model `Q` spends and the theoretical optimum `H(P)` is the **Kullback-Leibler (KL) divergence**:

```
D_KL(P || Q) = H(P, Q) - H(P) = Σₓ P(x) log [ P(x) / Q(x) ]
```

KL divergence is always non-negative (`≥ 0`) and equals zero if and only if `Q = P` everywhere. Because `H(P)` is a fixed property of the data and does not depend on our model's weights, minimizing cross-entropy `H(P, Q)` is mathematically identical to minimizing KL divergence `D_KL(P || Q)`. Later, KL divergence reappears in [RLHF and PPO](../machine-learning/large-language-models/04-post-training-and-alignment/05-rlhf-and-ppo.md) as a penalty that prevents a fine-tuned policy from drifting too far from the pretrained model.

```mermaid
flowchart LR
    H["True entropy H(P)<br/>(irreducible floor)"] --> CE["Cross-entropy H(P, Q)<br/>= H(P) + D_KL(P || Q)"]
    KL["KL divergence D_KL(P || Q)<br/>(model imperfection)"] --> CE
    CE --> PPL["Perplexity = exp(H(P, Q))<br/>(effective branching factor)"]
```

## Perplexity: making loss intuitive

Cross-entropy loss in nats (say, `2.3`) is hard to feel intuitively. Exponentiating it gives **perplexity**:

```
Perplexity = exp(Cross-Entropy in nats) = 2^(Cross-Entropy in bits)
```

Perplexity is the model's *effective branching factor*: how many equally likely tokens the model is effectively choosing between at each step.

- An untrained model over a 50,257-token vocabulary starts near uniform guessing: loss `≈ ln(50257) ≈ 10.82`, perplexity `≈ 50,257`. (Andrej Karpathy always checks this sanity bound first before trusting a training run.)
- A strong language model achieving a cross-entropy of `2.0` nats has a perplexity of `e² ≈ 7.4`, meaning on average it narrows 50,000+ possibilities down to about 7 plausible candidates.

## Why prediction equals compression

Because cross-entropy directly measures the average bit-length needed to encode text with arithmetic coding, training an LLM to minimize cross-entropy is literally training a lossless compressor of the internet. To shave off the last few tenths of a bit per token, surface statistics are not enough — the model must internalize syntax, world knowledge, mathematics, and human intent.

## Key ideas

- Shannon entropy `H(P)` measures average surprise and sets the fundamental lower bound on lossless compression.
- Cross-entropy `H(P, Q)` measures the average coding cost when using model `Q` for true distribution `P`; for a single target token `y`, it simplifies to `-log Q(y)`.
- KL divergence `D_KL(P || Q) = H(P, Q) - H(P)` measures how far `Q` diverges from `P`.
- Perplexity `exp(loss)` expresses cross-entropy as an intuitive effective vocabulary branching factor.

## Where this leads

- Next: [Floating-point numbers and GPU parallelism](06-floating-point-numbers-and-gpu-parallelism.md)
- Related: [Next-token prediction as compression](../machine-learning/large-language-models/03-pretraining/01-next-token-prediction-as-compression.md), [Shannon 1948 overview](../machine-learning/large-language-models/08-key-works/papers/shannon-1948-mathematical-theory-of-communication.md)
