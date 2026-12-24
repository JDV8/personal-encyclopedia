# Neural networks

With the learning loop (parameters, loss, gradients, AdamW) in place, the next question is **architecture**: what exact shape should the function `f_θ(x)` take? This section builds neural networks from a single artificial neuron up to deep sequence models — following the exact progression of Andrej Karpathy's `makemore` YouTube series (Parts 1 through 5), where each new architectural idea solves a concrete failure of the previous one.

**Prerequisites:** [Learning from data](../01-learning-from-data/README.md) — especially [autograph and backpropagation](../01-learning-from-data/04-autograd-and-backpropagation.md) and [regularization](../01-learning-from-data/06-generalization-overfitting-and-regularization.md).

## Suggested reading order

Read lessons 01 through 07 in order. Lessons 01–04 explain the universal building blocks of deep networks (layers, nonlinearities, initialization/normalization, and residual highways). Lessons 05–07 apply those blocks specifically to **language modeling** — from bigram counts and Bengio's 2003 neural language model to RNNs, LSTMs, WaveNet, and learned vector embeddings — setting the stage directly for the Transformer.

## Contents

1. [Perceptrons to multilayer perceptrons](01-perceptrons-to-multilayer-perceptrons.md) — artificial neurons, linear decision boundaries, the XOR limitation, and stacking hidden layers into an MLP.
2. [Activation functions and nonlinearity](02-activation-functions-and-nonlinearity.md) — why networks need nonlinearities: sigmoid, tanh, ReLU, GELU, SiLU/Swish, and dead or saturated neurons.
3. [Initialization and normalization](03-initialization-and-normalization.md) — activation variance, Kaiming initialization, BatchNorm, LayerNorm, RMSNorm, and Karpathy's `makemore` Part 3 diagnostic plots.
4. [Residual connections and deep signal flow](04-residual-connections-and-deep-signal-flow.md) — why very deep plain networks degrade, how skip connections create gradient superhighways, and why Transformers rely on them.
5. [N-grams and neural language models](05-n-grams-and-neural-language-models.md) — bigram tables, the curse of dimensionality, Bengio et al. (2003), and Karpathy's `makemore` Parts 1 and 2.
6. [Recurrent networks, LSTMs, and WaveNet](06-recurrent-networks-lstms-and-wavenet.md) — variable-length memory, vanishing gradients through time, LSTM gating, dilated causal convolutions (`makemore` Part 5), and why sequential bottlenecks limited scale.
7. [Embeddings and representation learning](07-embeddings-and-representation-learning.md) — one-hot vectors vs. dense lookup tables, semantic geometry, Word2Vec analogies, and why representations make generalization possible.

## References & further reading

- Andrej Karpathy, [*Building makemore* Parts 1–5](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) (Beginner–Intermediate). Hands-on video progression from bigram tables to MLP, BatchNorm diagnostics, manual backprop, and WaveNet.
- Michael Nielsen, *Neural Networks and Deep Learning* (Beginner). Free online textbook with clear geometric explanations of MLPs and backpropagation.
- Ian Goodfellow, Yoshua Bengio, and Aaron Courville, *Deep Learning* (Intermediate). Chapters 6–10 cover feedforward networks, normalization, and recurrent sequence models.
- Yoshua Bengio, Réjean Ducharme, Pascal Vincent, and Christian Jauvin, *"A Neural Probabilistic Language Model"*, JMLR 2003 (Intermediate). The landmark paper introducing learned word embeddings for language modeling.
