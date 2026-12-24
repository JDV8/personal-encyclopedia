# Recurrent networks, LSTMs, and WaveNet

**Prerequisites:** [N-grams and neural language models](05-n-grams-and-neural-language-models.md), [Residual connections and deep signal flow](04-residual-connections-and-deep-signal-flow.md)

Bengio's MLP language model could only look back a fixed handful of tokens. Human language, however, has long-range dependencies: a subject mentioned in paragraph one can determine a verb or pronoun fifty words later. Before the Transformer arrived in 2017, researchers tackled arbitrary-length sequences in two major ways: **Recurrent Neural Networks (RNNs / LSTMs)** and **hierarchical dilated convolutions (WaveNet)**.

## Recurrent Neural Networks (RNNs)

An RNN processes a sequence one token at a time while maintaining a fixed-size **hidden state** vector `hₜ` that acts as its running memory:

```
hₜ = tanh(W_hh · hₜ₋₁ + W_xh · xₜ + b)
```

At each step `t`, the RNN blends the new token `xₜ` with its previous memory `hₜ₋₁` using the *same* shared weight matrices `W_hh` and `W_xh`. In principle, `hₜ` can summarize arbitrarily long histories. Andrej Karpathy's famous 2015 blog post, *"The Unreasonable Effectiveness of Recurrent Neural Networks"*, showed that even a small character-level RNN could learn to generate Shakespeare, LaTeX proofs, and syntactically valid C code one character at a time.

Yet vanilla RNNs struggle over long distances: during **Backpropagation Through Time (BPTT)**, gradients get multiplied by `W_hh` over and over at every step, causing gradients from 100 tokens ago to vanish exponentially to zero or explode to infinity.

## LSTMs: gated memory cells

In 1997, Sepp Hochreiter and Jürgen Schmidhuber introduced the **Long Short-Term Memory (LSTM)** network (later refined with a forget gate in 2000). Instead of overwriting memory blindly at every step, an LSTM introduces a dedicated **cell state** highway `cₜ` controlled by three learned sigmoid gates (values between 0 and 1):

![Long short-term memory (LSTM) cell diagram showing forget, input, and output gates](images/06-lstm-cell.png)

*LSTM cell diagram showing the cell state highway and the forget, input, and output gates. Credit: Tokenzero. License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0). Source: [File:Long short-term memory (LSTM) cell.svg](https://commons.wikimedia.org/wiki/File:Long_short-term_memory_(LSTM)_cell.svg).*

- **Forget gate:** decides what fraction of old cell memory `cₜ₋₁` to erase or preserve.
- **Input gate:** decides what new information from `xₜ` to write into the cell state.
- **Output gate:** decides what part of the cell state to expose as hidden state `hₜ`.

Notice the resemblance to residual connections: when the forget gate stays near 1, information and gradients travel down the cell state `cₜ` across many time steps almost unimpeded!

## WaveNet: hierarchical dilated convolutions

In [*Building makemore Part 5: Building a WaveNet*](https://www.youtube.com/watch?v=t3YJ5hKiMQ0), Karpathy takes a different route inspired by DeepMind's 2016 audio model **WaveNet**: instead of squashing 8 context tokens all at once into a single flat MLP layer, fuse them *progressively* in a binary tree — pairs of characters into bigrams, pairs of bigrams into 4-grams, pairs of 4-grams into 8-grams.

```mermaid
flowchart BT
    X1["x₁"] --> P1["Pair (x₁,x₂)"]
    X2["x₂"] --> P1
    X3["x₃"] --> P2["Pair (x₃,x₄)"]
    X4["x₄"] --> P2
    P1 --> Q1["Quad (x₁..x₄)"]
    P2 --> Q1
    Q1 --> OUT["Next-token prediction"]
```

Using **dilated causal convolutions**, WaveNet processes every time step in parallel during training — much faster on GPUs than a sequential RNN!

## The twin bottlenecks that led to Transformers

Despite their ingenuity, both RNNs/LSTMs and CNNs/WaveNet hit ceilings when scaled to internet-sized datasets:

1. **Sequential bottleneck (RNNs/LSTMs):** you cannot compute `h₁₀₀` until you finish computing `h₉₉`, which starves massively parallel GPUs during training.
2. **Information bottleneck (RNNs/LSTMs):** cramming an entire 10,000-word document into one fixed-size hidden vector `hₜ` forces lossy compression before the model even knows what question will be asked later.
3. **Rigid receptive field (WaveNet):** two tokens far apart can only talk through many hops up and down a fixed convolution tree.

What if every token could look directly at *every earlier token* in a single parallel step? That question leads straight to [self-attention and the Transformer](../large-language-models/02-the-transformer/01-why-attention-replaced-recurrence.md).

## Key ideas

- RNNs reuse shared weights step by step to maintain a running hidden state `hₜ`, but suffer from vanishing/exploding gradients over long sequences.
- LSTMs add a gated cell-state highway (forget, input, output gates) that preserves long-range gradients.
- WaveNet uses hierarchical dilated causal convolutions to fuse context progressively in parallel.
- RNNs cannot parallelize across time during training and compress all history into one fixed vector — the exact limitations attention was invented to overcome.

## Where this leads

- Next: [Embeddings and representation learning](07-embeddings-and-representation-learning.md)
- Related: [Why attention replaced recurrence](../large-language-models/02-the-transformer/01-why-attention-replaced-recurrence.md), [Word2Vec and Seq2Seq](../large-language-models/07-history/05-word2vec-and-seq2seq.md)
