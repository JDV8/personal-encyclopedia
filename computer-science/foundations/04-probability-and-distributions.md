# Probability and distributions

**Prerequisites:** [Calculus, derivatives, and the chain rule](03-calculus-derivatives-and-the-chain-rule.md)

A language model does not output a single deterministic word. Given the prompt *"The capital of France is"*, it outputs a **probability distribution** over every token in its vocabulary — perhaps 0.94 for *" Paris"*, 0.01 for *" located"*, 0.00001 for *" banana"*, and so on, summing to 1. Understanding probability is therefore essential to understanding both what an LLM computes and how it is trained.

![Normal distribution probability density curves for different means and variances](images/04-probability-and-distributions.png)

*Normal distribution probability density curves showing how mean shifts the center and variance controls spread. Credit: Inductiveload. License: Public domain. Source: [File:Normal Distribution PDF.svg](https://commons.wikimedia.org/wiki/File:Normal_Distribution_PDF.svg).*

## Discrete distributions and random variables

A **random variable** `X` is a quantity whose value is uncertain. In language modeling, the next token `X` is a discrete random variable taking values in a finite vocabulary `V` of size `|V|` (for example, 50,257 tokens in GPT-2 or ~100,000 in GPT-4). A **probability distribution** `P(X)` assigns each outcome `x ∈ V` a non-negative number `P(X = x) ≥ 0` such that all probabilities sum to 1:

```
Σ_{x ∈ V} P(X = x) = 1
```

For continuous quantities (like neural network weights at initialization), we use a **probability density function** such as the **normal (Gaussian) distribution** `N(μ, σ²)`, parameterized by its mean `μ` and variance `σ²`. The bell curve above illustrates how changing `μ` shifts the center while changing `σ²` widens or narrows the spread.

## Joint, conditional probability, and the chain rule of probability

Given two events `A` and `B`:

- The **joint probability** `P(A, B)` is the chance both happen together.
- The **conditional probability** `P(B | A) = P(A, B) / P(A)` is the chance of `B` *given that we already know `A`*.

Rearranging gives the **chain rule of probability**. For an entire sequence of tokens `(x₁, x₂, ..., xₜ)`, the joint probability of the whole sentence factors exactly into a product of next-token conditional probabilities:

```
P(x₁, x₂, ..., xₜ) = P(x₁) · P(x₂ | x₁) · P(x₃ | x₁, x₂) · ... · P(xₜ | x₁, ..., xₜ₋₁)
```

This single identity is the mathematical foundation of **autoregressive language modeling**. There is no approximation in that factorization: modeling the full probability of human text is mathematically identical to predicting each next token given all previous tokens.

```mermaid
flowchart LR
    T1["P(x₁)"] --> T2["× P(x₂ | x₁)"]
    T2 --> T3["× P(x₃ | x₁, x₂)"]
    T3 --> T4["× ... × P(xₜ | x₁...xₜ₋₁)"]
    T4 --> J["= Joint probability P(x₁...xₜ)"]
```

## Expectation, variance, and maximum likelihood

The **expectation** (expected value) `E[f(X)] = Σₓ P(x) f(x)` is the probability-weighted average of a quantity. The **variance** `Var(X) = E[(X - μ)²]` measures how widely values scatter around their mean. Tracking mean and variance of activations through layers is vital when initializing and normalizing deep networks.

How do we fit a parameterized probability model `P_θ` to observed data `x₁, ..., xₙ`? The standard principle is **Maximum Likelihood Estimation (MLE)**: choose parameters `θ` that maximize the probability assigned to the training data, `Πᵢ P_θ(xᵢ)`. Because products of thousands of small probabilities rapidly underflow to zero in floating-point arithmetic, we take the logarithm (which turns products into sums and is strictly increasing) and minimize the **negative log-likelihood (NLL)**:

```
NLL(θ) = - Σᵢ log P_θ(xᵢ)
```

## Logits and the softmax function

A neural network's final linear layer outputs arbitrary real numbers called **logits** `z = [z₁, ..., z_|V|]`, which can be negative, positive, and do not sum to 1. To turn logits into a valid probability distribution, we apply the **softmax** function:

```
softmax(z)ᵢ = exp(zᵢ) / Σⱼ exp(zⱼ)
```

Exponentiating makes every entry strictly positive; dividing by the sum guarantees the entries add up to 1. In practice, implementations subtract `max(z)` from every logit before exponentiating — a trick that leaves the mathematical result unchanged while preventing `exp(zᵢ)` from overflowing to infinity.

## Key ideas

- Language models output a discrete probability distribution over the vocabulary at every step.
- The chain rule of probability decomposes the joint probability of any text sequence into a product of next-token conditional probabilities.
- Maximum Likelihood Estimation trains a model by minimizing the negative log-likelihood of the observed data.
- Softmax converts unconstrained neural network logits into a valid probability distribution.

## Where this leads

- Next: [Information theory, entropy, and cross-entropy](05-information-theory-entropy-and-cross-entropy.md)
- Related: [Loss functions and empirical risk](../machine-learning/01-learning-from-data/02-loss-functions-and-empirical-risk.md), [Decoding and sampling strategies](../machine-learning/large-language-models/05-inference-and-systems/02-decoding-and-sampling-strategies.md), [Distributions](../../science/research-methods/reading-research/02-statistics/01-distributions.md) in the reading-research course
