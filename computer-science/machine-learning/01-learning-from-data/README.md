# Learning from data

Classical programming ("Software 1.0") asks a human to write explicit rules for every case. Machine learning flips that workflow: you choose a flexible family of mathematical functions with adjustable knobs (**parameters**), define a single scalar score measuring how poorly the function performs (**loss**), and use calculus to turn the knobs automatically until the error drops. This section builds that entire learning loop from first principles, following the progression of Andrej Karpathy's `micrograd` lecture.

**Prerequisites:** [Foundations](../../foundations/README.md) — especially [vectors](../../foundations/01-vectors-and-dot-products.md), [matrices](../../foundations/02-matrices-and-linear-transformations.md), [calculus and the chain rule](../../foundations/03-calculus-derivatives-and-the-chain-rule.md), and [cross-entropy](../../foundations/05-information-theory-entropy-and-cross-entropy.md).

## Suggested reading order

Read lessons 01 through 06 in order. Start by seeing what a parameterized model and loss function are, then learn how gradient descent optimizes them, how backpropagation computes every gradient in one backward sweep, how modern optimizers like AdamW accelerate convergence, and finally why low training loss is meaningless unless the model generalizes to unseen data.

## Contents

1. [Functions, models, and parameters](01-functions-models-and-parameters.md) — mapping inputs to predictions via tunable weights, hypothesis spaces, and supervised vs. self-supervised learning.
2. [Loss functions and empirical risk](02-loss-functions-and-empirical-risk.md) — turning "good vs. bad" into a differentiable number: MSE, cross-entropy, negative log-likelihood, and initial-loss sanity checks.
3. [Gradient descent and learning rates](03-gradient-descent-and-learning-rates.md) — walking downhill on a loss landscape, stochastic minibatches, learning rate sensitivity, and why step size makes or breaks training.
4. [Autograd and backpropagation](04-autograd-and-backpropagation.md) — computation graphs, reverse-mode automatic differentiation, Karpathy's `micrograd` engine, and the classic gradient accumulation bug.
5. [Optimization: momentum and AdamW](05-optimization-momentum-and-adamw.md) — why plain SGD struggles in narrow valleys, exponential moving averages, adaptive step sizes, and decoupled weight decay.
6. [Generalization, overfitting, and regularization](06-generalization-overfitting-and-regularization.md) — train/validation/test splits, memorization vs. generalization, weight decay, dropout, and smoothing as regularization.

## References & further reading

- Andrej Karpathy, [*The spelled-out intro to neural networks and backpropagation: building micrograd*](https://www.youtube.com/watch?v=VMj-3S1tku0) (Beginner). Builds a working scalar autograd engine and MLP trainer in ~150 lines of Python from scratch.
- Ian Goodfellow, Yoshua Bengio, and Aaron Courville, *Deep Learning* (Intermediate). Chapters 4–8 give a thorough mathematical treatment of numerical optimization, regularization, and generalization.
- Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani, *An Introduction to Statistical Learning* (Beginner). Clear explanation of empirical risk, bias-variance tradeoff, and train/validation/test discipline.
- Christopher M. Bishop, *Pattern Recognition and Machine Learning* (Advanced). Classical probabilistic framing of regression, classification, and maximum likelihood.
