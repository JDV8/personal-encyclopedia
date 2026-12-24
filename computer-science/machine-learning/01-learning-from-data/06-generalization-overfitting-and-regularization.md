# Generalization, overfitting, and regularization

**Prerequisites:** [Loss functions and empirical risk](02-loss-functions-and-empirical-risk.md), [Optimization: momentum and AdamW](05-optimization-momentum-and-adamw.md)

Driving training loss to zero is surprisingly easy: give a big enough neural network a small dataset and it will happily memorize every single example verbatim. Yet a model that memorizes training examples and fails on new inputs is useless. The real goal of machine learning is **generalization** — performing well on data the model has never seen before.

```mermaid
flowchart LR
    D["Full Dataset"] --> TR["Training Split (~80%)<br/>Used to update weights θ"]
    D --> VA["Validation Split (~10%)<br/>Used to tune hyperparameters & detect overfitting"]
    D --> TE["Test Split (~10%)<br/>Touched sparingly for final unbiased score"]
```

## Train, validation, and test splits

As Andrej Karpathy emphasizes in [*Building makemore Part 2*](https://www.youtube.com/watch?v=TCH_1BHY58I&t=3200s), you never judge a model by its training loss alone. You partition data into three disjoint splits:

1. **Training split (~80%):** used to compute gradients and optimize parameters `θ`.
2. **Validation (dev) split (~10%):** used to compare architectures, learning rates, and regularization strength.
3. **Test split (~10%):** locked away and evaluated only at the very end. If you tune decisions repeatedly on the test set, you silently overfit to it too!

Watch the gap between training loss and validation loss:

- **Underfitting:** both training loss and validation loss are high and nearly equal. The model is too small, under-trained, or lacks expressive capacity to capture the real patterns in the data.
- **Overfitting:** training loss keeps dropping while validation loss flattens out or starts *rising*. The model has begun memorizing quirks and noise specific to the training set.

## Regularization: constraining complexity

**Regularization** is any technique that discourages memorization and nudges the model toward simpler, smoother solutions:

- **Weight decay (L2 regularization):** penalizes large weights, pulling them gently toward zero. In [*Building makemore Part 1*](https://www.youtube.com/watch?v=PaCmpygFfXo&t=6618s), Karpathy shows a beautiful mathematical equivalence: adding fake counts ("smoothing") to a bigram probability table is algebraically equivalent to adding an L2 penalty `λ ||W||²` to a neural network's loss — both act like a gravity force pulling probabilities toward uniform when evidence is weak.
- **Dropout:** during training, randomly zeroes out a fraction (say 10%) of hidden activations on each forward pass. Because no neuron can rely on any single partner always being present, the network is forced to learn redundant, distributed representations. (Large frontier LLMs trained for a single epoch on trillions of tokens often set dropout to 0, because they rarely see the same text twice.)
- **Early stopping:** halt training once validation loss stops improving.
- **More and cleaner data:** the single most powerful regularizer in modern AI. It is far harder to memorize 15 trillion tokens of diverse text than 10 megabytes.

## Modern LLMs and the single-epoch regime

In classical machine learning, datasets were tiny and models iterated over them for 100 epochs, making overfitting the dominant worry. In frontier LLM pretraining, the regime flips: datasets are so vast (trillions of tokens) that the model often sees each document only **once** (or a few times for high-quality subsets). In this near-single-epoch regime, training loss and validation loss track closely together, and **underfitting** (not enough parameters or compute) is often the primary bottleneck — though overfitting still strikes rapidly during small-dataset [supervised fine-tuning](../large-language-models/04-post-training-and-alignment/02-supervised-fine-tuning-and-chat-templates.md) and shows up as benchmark [contamination](../large-language-models/06-capabilities-limits-and-interpretability/06-benchmarks-evaluation-and-contamination.md).

## Key ideas

- Generalization — low loss on unseen data — is the true goal of learning, not low training loss.
- Always separate data into training, validation, and test splits; compare train vs. validation loss to diagnose underfitting vs. overfitting.
- Weight decay, dropout, early stopping, and larger/cleaner datasets are the main tools of regularization.
- Frontier LLM pretraining often runs near a single epoch where data scale itself regularizes, whereas fine-tuning on small datasets easily overfits.

## Where this leads

- Next: [Perceptrons to multilayer perceptrons](../02-neural-networks/01-perceptrons-to-multilayer-perceptrons.md) in [Neural networks](../02-neural-networks/README.md)
- Related: [Benchmarks, evaluation, and contamination](../large-language-models/06-capabilities-limits-and-interpretability/06-benchmarks-evaluation-and-contamination.md), [Bias and confounding](../../../science/research-methods/reading-research/04-causation/README.md) in the reading-research course
