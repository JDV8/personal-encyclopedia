# N-grams and neural language models

**Prerequisites:** [Perceptrons to multilayer perceptrons](01-perceptrons-to-multilayer-perceptrons.md), [Loss functions and empirical risk](../01-learning-from-data/02-loss-functions-and-empirical-risk.md)

Now we connect neural networks directly to **language**. How do you build a model that predicts the next character or word in a sequence? Following Parts 1 and 2 of Andrej Karpathy's `makemore` series (training a name generator on 32,000 human names), we start with the simplest statistical table and discover *why* neural networks became indispensable.

```mermaid
flowchart LR
    C["3 previous tokens<br/>(e.g., e, m, m)"] --> E["Embedding Table C<br/>(lookup dense vectors)"]
    E --> CAT["Concatenate vectors"]
    CAT --> H["Hidden Layer<br/>tanh(W₁x + b₁)"]
    H --> O["Output Logits<br/>W₂h + b₂"]
    O --> S["Softmax → P(next token)"]
```

## The bigram table: counting pairs

In [*Building makemore Part 1*](https://www.youtube.com/watch?v=PaCmpygFfXo), Karpathy starts with a **bigram** language model: predict the next character looking *only* at the single immediately preceding character. With 27 characters (`a–z` plus a special start/end boundary token `.`), you simply count how often every pair appears in the dataset, creating a `27 × 27` table of counts, and normalize each row to sum to 1.

Karpathy then builds a 1-layer neural network that takes a **one-hot** vector (27 zeros with a single 1) and multiplies it by a `27 × 27` weight matrix `W`, followed by softmax and cross-entropy loss. Remarkably, after gradient descent, `exp(W)` converges to the **exact same probability table** as counting! And multiplying a one-hot vector by `W` literally just plucks out a single row of `W`.

## The curse of dimensionality in N-grams

A bigram model only remembers 1 character, so it generates gibberish like *"mor"* and *"axx"*. What if we condition on the previous 3 characters (a 4-gram) or previous 10 words?

Here classical counting hits a wall called the **curse of dimensionality**:

- With 27 characters and context length 3, the table has `27³ = 19,683` rows.
- With a 10,000-word vocabulary and context length 5, the table has `10,000⁵ = 10²⁰` rows — far more entries than all words ever written by humanity!

Almost every 5-word sequence you encounter in real text has never appeared verbatim in your training corpus, so a count table has zero observations to go on.

## Bengio et al. (2003): the neural probabilistic language model

In 2003, Yoshua Bengio and colleagues solved this curse in a landmark paper — which Karpathy implements line by line in [*Building makemore Part 2: MLP*](https://www.youtube.com/watch?v=TCH_1BHY58I). Instead of treating every word or character as an isolated table index, Bengio's model:

1. Assigns every token in the vocabulary a learnable continuous vector (an **embedding**) in a shared lookup table `C`.
2. Concatenates the embeddings of the previous `k` context tokens into one vector.
3. Feeds that vector through a hidden MLP layer (`tanh`) and an output linear + softmax layer.

Why does this defeat the curse of dimensionality? Because if the model learns that *"cat"* and *"dog"* occur in similar contexts, backpropagation pushes their embedding vectors close together in space. Then even if the model has only seen *"The cat was walking in the bedroom"* and never *"A dog was running in a room"*, the smooth MLP automatically transfers probability mass to the unseen sentence!

On `makemore`'s 32,000 names, upgrading from bigrams (loss ~2.45) to Bengio's 3-character MLP immediately drops validation loss to ~2.12 and starts producing plausible-sounding names. Yet one limitation remains: the context window `k` is fixed and small, and concatenating 1,000 token embeddings directly into one giant MLP layer does not scale.

## Key ideas

- Bigram and N-gram models predict the next token by counting exact histories, which explodes exponentially with context length (the curse of dimensionality).
- A 1-layer neural network with one-hot inputs is mathematically identical to a bigram count table.
- Bengio et al. (2003) introduced learned continuous token embeddings fed into an MLP, enabling smooth generalization to unseen word combinations.
- Fixed-window MLPs still struggle with long, variable-length contexts — motivating sequence architectures like RNNs, WaveNet, and Transformers.

## Where this leads

- Next: [Recurrent networks, LSTMs, and WaveNet](06-recurrent-networks-lstms-and-wavenet.md)
- Related: [Bengio et al. (2003) paper overview](../large-language-models/08-key-works/papers/bengio-2003-neural-probabilistic-language-model.md), [Karpathy's makemore overview](../large-language-models/08-key-works/karpathy/makemore.md)
