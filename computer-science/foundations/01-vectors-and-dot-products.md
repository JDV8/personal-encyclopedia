# Vectors and dot products

**Prerequisites:** none. This is the first lesson in the [Foundations](README.md) sequence.

Computers do not understand words, pixels, or sounds directly. Everything inside a machine learning system must first be converted into numbers. When a single number is not enough to describe something — say, a point in space, a color, or the meaning of a word — we pack several numbers into an ordered list called a **vector**.

```mermaid
flowchart LR
    A["Vector u = [2, 1]"] --> C["Element-wise multiply: (2×3) + (1×2)"]
    B["Vector v = [3, 2]"] --> C
    C --> D["Dot product u · v = 8 (scalar)"]
    D --> E["High when u and v point in the same direction"]
```

## Two views of a vector

It helps to hold two mental models of a vector at the same time:

1. **The computer-science view:** a vector is a 1-dimensional array of numbers, such as `[0.12, -0.84, 0.55]`. Its **dimension** is how many numbers it holds. In GPT-2 Small, each token is represented by a vector of 768 numbers; in larger models, that dimension reaches 4,096 or 12,288.
2. **The geometric view:** a vector is an arrow starting at the origin and pointing to a location in space. In two dimensions, `[3, 4]` is an arrow 3 units right and 4 units up. Its length — called its **Euclidean norm** or **L2 norm**, written `||v||` — comes from the Pythagorean theorem: `sqrt(3² + 4²) = 5`.

Even though humans cannot picture 4,096-dimensional space, the algebraic rules for adding arrows, scaling them, and measuring the angle between them work identically in 2 dimensions and in 4,096 dimensions.

## Vector arithmetic

Two operations form the basis of all linear algebra:

- **Addition:** add corresponding entries. `[1, 2] + [3, -1] = [4, 1]`. Geometrically, you place the tail of the second arrow at the tip of the first. In a Transformer, every layer *adds* a small update vector into a running representation called the residual stream.
- **Scalar multiplication:** multiply every entry by a single number (a **scalar**). `2 * [3, -1] = [6, -2]`. This stretches, shrinks, or flips the arrow without rotating it off its line.

Combining these gives a **linear combination**: `a·u + b·v`. Much of deep learning consists of taking weighted sums (linear combinations) of vectors.

## The dot product

The single most important operation in a Large Language Model is the **dot product** between two vectors of the same dimension. Algebraically, you multiply matching entries and sum the results:

```
u · v = u₁v₁ + u₂v₂ + ... + uₙvₙ
```

For example, `[2, 1, -1] · [3, 2, 4] = (2)(3) + (1)(2) + (-1)(4) = 6 + 2 - 4 = 4`. Notice the output is a single scalar, not a vector.

Geometrically, the dot product obeys a remarkable identity:

```
u · v = ||u|| ||v|| cos(θ)
```

where `θ` is the angle between the two arrows. This single equation explains why dot products are everywhere in machine learning:

- When `u` and `v` point in the **same direction** (`θ = 0°`, `cos(θ) = 1`), the dot product is large and positive.
- When they are **perpendicular** (orthogonal, `θ = 90°`, `cos(θ) = 0`), the dot product is zero — they share no direction.
- When they point in **opposite directions** (`θ = 180°`, `cos(θ) = -1`), the dot product is large and negative.

## Cosine similarity and high-dimensional intuition

Because `u · v` grows with the lengths of `u` and `v`, we often divide by their norms to measure pure directional agreement:

```
cosine_similarity(u, v) = (u · v) / (||u|| ||v||) = cos(θ)
```

Cosine similarity always lies between `-1` and `+1`. When a model compares a query vector against a key vector in [self-attention](../machine-learning/large-language-models/02-the-transformer/02-self-attention-queries-keys-and-values.md), or compares two word [embeddings](../machine-learning/02-neural-networks/07-embeddings-and-representation-learning.md), it is using a dot product to ask: *how closely do these two vectors align?*

High-dimensional spaces have a counterintuitive property that helps neural networks tremendously: if you pick two random vectors in 1,000 dimensions, they are almost guaranteed to be nearly perpendicular (`cos(θ) ≈ 0`). That means a high-dimensional space has room for far more nearly-independent "directions" (features or concepts) than its dimension count might suggest — a geometric fact that later reappears as [superposition](../machine-learning/large-language-models/06-capabilities-limits-and-interpretability/05-mechanistic-interpretability-circuits-and-saes.md).

## Key ideas

- A vector is both a list of numbers and a directional arrow in `d`-dimensional space.
- Vector addition and scalar multiplication build linear combinations (weighted sums).
- The dot product multiplies matching entries and sums them; geometrically it measures alignment scaled by length.
- Dividing the dot product by both norms yields cosine similarity, which lies in `[-1, 1]`.
- In high dimensions, random vectors are nearly orthogonal, giving neural networks vast geometric capacity.

## Where this leads

- Next: [Matrices and linear transformations](02-matrices-and-linear-transformations.md)
- Related: [Embeddings and representation learning](../machine-learning/02-neural-networks/07-embeddings-and-representation-learning.md), [Self-attention: queries, keys, and values](../machine-learning/large-language-models/02-the-transformer/02-self-attention-queries-keys-and-values.md)
