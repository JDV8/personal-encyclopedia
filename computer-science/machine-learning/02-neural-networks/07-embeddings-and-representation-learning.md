# Embeddings and representation learning

**Prerequisites:** [Vectors and dot products](../../foundations/01-vectors-and-dot-products.md), [N-grams and neural language models](05-n-grams-and-neural-language-models.md)

A discrete symbol — like character ID `4` or token ID `15496` — carries no intrinsic meaning. Token `15496` (*"king"*) is not numerically closer to `15497` than to `203`. How does a neural network turn arbitrary integer IDs into rich geometric representations where similar concepts live near each other and relationships correspond to directions in space? Through **embeddings**.

```mermaid
flowchart LR
    ID["Token ID: 42"] --> LUT["Embedding Matrix E<br/>(shape V × d_model)"]
    LUT --> VEC["Dense vector E[42]<br/>(e.g., 768 floats)"]
    VEC --> GEO["Semantic geometry:<br/>similar tokens cluster;<br/>relations form directions"]
```

## One-hot vectors vs. dense embeddings

The naive way to feed token ID `i` into a network is a **one-hot vector** of length `V` (say 50,257): all zeros except a `1` at index `i`. In one-hot space, *every* pair of distinct tokens is completely perpendicular (dot product = 0). *"cat"* is just as unrelated to *"dog"* as it is to *"microprocessor"*.

An **embedding layer** replaces that sparse 50,257-dimensional vector with a dense, learnable vector of dimension `d` (say 768 or 4,096), stored as row `i` of an embedding matrix `E` of shape `(V, d)`. Mathematically, looking up row `i` is identical to multiplying a one-hot vector by `E` — just without wasting compute multiplying by 50,256 zeros.

## Learning geometry from context

Nobody hand-designs the numbers inside `E`. They are initialized randomly and trained end-to-end by backpropagation!

In [*Building makemore Part 2*](https://www.youtube.com/watch?v=TCH_1BHY58I&t=3927s), Karpathy trains a tiny 2-dimensional embedding for the 27 English characters and plots them on an `(x, y)` plane. Without ever being told what a vowel is, the network places `a, e, i, o, u` together in a tight cluster, separates `q` far off in a corner (because `q` behaves unlike almost any other letter), and puts the boundary token `.` on its own.

At word scale, Tomas Mikolov and colleagues demonstrated in **Word2Vec (2013)** that training simple embeddings to predict surrounding words produces astonishing **linear structure** — directions in vector space correspond to semantic relationships:

```
vec("king") - vec("man") + vec("woman") ≈ vec("queen")
vec("Paris") - vec("France") + vec("Italy") ≈ vec("Rome")
```

This phenomenon echoes linguist J. R. Firth's 1957 distributional hypothesis: *"You shall know a word by the company it keeps."*

## Static vs. contextual embeddings

Word2Vec and GloVe produce **static embeddings**: the word *"bank"* gets one single fixed vector whether it appears in *"river bank"* or *"savings bank"*.

In a Transformer LLM, the token embedding table `E` is only the *starting point* at layer 0. As the token vector passes through dozens of self-attention and MLP layers, it continuously absorbs context from surrounding tokens — transforming a static token lookup into a **contextual representation** where *"river bank"* and *"savings bank"* end up in completely different regions of space.

## Key ideas

- An embedding matrix `E` of shape `(V, d)` maps discrete integer IDs to dense continuous vectors via a simple row lookup.
- Backpropagation arranges embeddings geometrically so symbols used in similar contexts cluster together and relationships form linear directions.
- Static embeddings (Word2Vec) assign one vector per word; Transformers refine initial embeddings into rich contextual representations layer by layer.

## Where this leads

- Next: [From text to numbers](../large-language-models/01-tokenization/01-from-text-to-numbers.md) — entering the [Large Language Models](../large-language-models/README.md) course
- Related: [Word2Vec (2013) paper overview](../large-language-models/08-key-works/papers/mikolov-2013-word2vec.md), [Mechanistic interpretability](../large-language-models/06-capabilities-limits-and-interpretability/05-mechanistic-interpretability-circuits-and-saes.md)
