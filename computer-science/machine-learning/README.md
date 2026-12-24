# Machine learning

How computers learn functions directly from data rather than relying on hand-coded rules. This branch builds up from the universal training loop (parameters, loss, gradient descent, backpropagation via Andrej Karpathy's `micrograd`, AdamW, and generalization), through deep neural architectures (MLPs, activations, normalization, residual highways, Bengio language models, RNNs/LSTMs, WaveNet via `makemore`, and embeddings), and directly into the full [Large Language Models](large-language-models/README.md) course.

**Prerequisites:** [Foundations](../foundations/README.md) (vectors, matrices, calculus, probability, cross-entropy, and GPU arithmetic).

## Suggested reading order

1. [Learning from data](01-learning-from-data/README.md) (6 lessons) — the core optimization loop.
2. [Neural networks](02-neural-networks/README.md) (7 lessons) — deep architectures and pre-Transformer language models.
3. [Large Language Models](large-language-models/README.md) (9 sections) — tokenization, the Transformer, pretraining, post-training, inference systems, interpretability, history, landmark papers, Karpathy's lectures, and pioneers.

## Contents

- [Learning from data](01-learning-from-data/README.md) (6 lessons)
  - [Functions, models, and parameters](01-learning-from-data/01-functions-models-and-parameters.md)
  - [Loss functions and empirical risk](01-learning-from-data/02-loss-functions-and-empirical-risk.md)
  - [Gradient descent and learning rates](01-learning-from-data/03-gradient-descent-and-learning-rates.md)
  - [Autograd and backpropagation](01-learning-from-data/04-autograd-and-backpropagation.md)
  - [Optimization: momentum and AdamW](01-learning-from-data/05-optimization-momentum-and-adamw.md)
  - [Generalization, overfitting, and regularization](01-learning-from-data/06-generalization-overfitting-and-regularization.md)
- [Neural networks](02-neural-networks/README.md) (7 lessons)
  - [Perceptrons to multilayer perceptrons](02-neural-networks/01-perceptrons-to-multilayer-perceptrons.md)
  - [Activation functions and nonlinearity](02-neural-networks/02-activation-functions-and-nonlinearity.md)
  - [Initialization and normalization](02-neural-networks/03-initialization-and-normalization.md)
  - [Residual connections and deep signal flow](02-neural-networks/04-residual-connections-and-deep-signal-flow.md)
  - [N-grams and neural language models](02-neural-networks/05-n-grams-and-neural-language-models.md)
  - [Recurrent networks, LSTMs, and WaveNet](02-neural-networks/06-recurrent-networks-lstms-and-wavenet.md)
  - [Embeddings and representation learning](02-neural-networks/07-embeddings-and-representation-learning.md)
- [Large Language Models](large-language-models/README.md) (9 sections)
  - [Tokenization](large-language-models/01-tokenization/README.md)
  - [The Transformer](large-language-models/02-the-transformer/README.md)
  - [Pretraining](large-language-models/03-pretraining/README.md)
  - [Post-training and alignment](large-language-models/04-post-training-and-alignment/README.md)
  - [Inference and systems](large-language-models/05-inference-and-systems/README.md)
  - [Capabilities, limits, and interpretability](large-language-models/06-capabilities-limits-and-interpretability/README.md)
  - [History](large-language-models/07-history/README.md)
  - [Key works](large-language-models/08-key-works/README.md)
  - [Key pioneers](large-language-models/09-people/README.md)

## References & further reading

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html) (Beginner–Intermediate). Hands-on video progression from `micrograd` through `makemore` to GPT-2.
- Gareth James, Daniela Witten, Trevor Hastie, and Robert Tibshirani, *An Introduction to Statistical Learning* (Beginner). Accessible grounding in learning from data and generalization.
- Ian Goodfellow, Yoshua Bengio, and Aaron Courville, *Deep Learning* (Intermediate). Deep mathematical reference on neural architectures and optimization.
