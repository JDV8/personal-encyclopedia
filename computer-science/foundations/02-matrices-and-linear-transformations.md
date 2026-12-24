# Matrices and linear transformations

**Prerequisites:** [Vectors and dot products](01-vectors-and-dot-products.md)

If a vector is a single piece of data — one token, one image patch, one internal state — then a **matrix** is a grid of numbers that either stores a batch of vectors or acts as a machine that transforms one vector into another. Practically all of the compute in training and running a Large Language Model is spent multiplying matrices.

```mermaid
flowchart LR
    X["Input vector x (shape d_in)"] --> M["Matrix W (shape d_out × d_in)"]
    M --> Y["Output vector y = Wx (shape d_out)"]
    subgraph Inside["Each output entry y_i"]
      D["y_i = row_i(W) · x"]
    end
    M -.-> Inside
```

## Matrices as grids and as functions

An `m × n` matrix `W` has `m` rows and `n` columns. Multiplying `W` by an `n`-dimensional column vector `x` produces an `m`-dimensional vector `y = Wx`. Each entry `yᵢ` of the output is simply the **dot product** of row `i` of `W` with the vector `x`.

Think about what this means:

- A matrix `W` is a **bank of `m` dot-product detectors**. Each row asks a different question about `x` ("how much does `x` align with my direction?"), and the output vector `y` collects all `m` answers at once.
- Equivalently, `W` is a **linear transformation** that maps vectors from `n`-dimensional space into `m`-dimensional space. "Linear" means straight lines remain straight lines and the origin stays fixed: `W(ax + bz) = aWx + bWz`. Rotations, stretches, reflections, and projections into lower or higher dimensions are all linear transformations.

In a neural network, a matrix of learnable numbers is called a **weight matrix**. When a Transformer projects a 768-dimensional token vector into a 3,072-dimensional hidden layer, it multiplies by a `3072 × 768` weight matrix.

## Matrix-matrix multiplication

Suppose we do not have just one token vector `x`, but a whole sequence of `T` tokens (say `T = 1024`), stacked as rows into an input matrix `X` of shape `(T, d_in)`. To apply the same linear transformation to every token at once, we multiply `X` by a weight matrix `Wᵀ` of shape `(d_in, d_out)`:

```
(T, d_in) @ (d_in, d_out) -> (T, d_out)
```

The rule for shapes is strict and worth memorizing: the **inner dimensions must match** (`d_in = d_in`), and the result takes the **outer dimensions** (`T, d_out`). Each entry `(i, j)` of the output is the dot product of row `i` of the left matrix with column `j` of the right matrix.

This batching is not just notational convenience — it is the reason modern hardware works at all. Multiplying two matrices performs `O(T · d_in · d_out)` arithmetic operations while loading only `O(T·d_in + d_in·d_out)` numbers from memory, which lets GPUs reuse loaded weights across many tokens simultaneously.

## Transpose, tensors, and broadcasting

Three practical concepts appear constantly in PyTorch and ML codebases like Andrej Karpathy's `nanoGPT`:

- **Transpose (`Wᵀ`):** flips a matrix across its diagonal, turning rows into columns. If `W` has shape `(m, n)`, then `Wᵀ` has shape `(n, m)`. In attention, multiplying `Q` of shape `(T, d_k)` by `Kᵀ` of shape `(d_k, T)` produces a `(T, T)` grid of every token's dot product with every other token.
- **Tensors:** generalizations of scalars (0D), vectors (1D), and matrices (2D) to arbitrary dimensions. During LLM training, activations are typically 3D tensors of shape `(B, T, C)` — **Batch** size (how many sequences at once), **Time** (sequence length), and **Channels** (embedding dimension). Multi-head attention reshapes this into a 4D tensor `(B, nh, T, hs)`.
- **Broadcasting:** a rule for element-wise operations (like adding a 1D bias vector of shape `(C,)` to a 3D tensor of shape `(B, T, C)`) where smaller dimensions of size 1 are conceptually stretched without copying memory.

## Why linearity alone is not enough

If you apply one matrix `W₁` and then immediately apply a second matrix `W₂`, you get `W₂(W₁x) = (W₂W₁)x`. Because the product of two matrices is just another single matrix `W₃ = W₂W₁`, stacking a hundred linear layers without anything between them collapses mathematically into a single linear layer. This is why neural networks must sandwich a nonlinear [activation function](../machine-learning/02-neural-networks/02-activation-functions-and-nonlinearity.md) between matrix multiplications.

## Key ideas

- Multiplying a matrix by a vector computes one dot product per row and performs a linear transformation of space.
- Matrix-matrix multiplication batches those transformations across entire sequences and examples; inner dimensions must match.
- Neural network tensors extend matrices to 3D `(B, T, C)` and 4D `(B, nh, T, hs)` shapes.
- Composing two linear transformations yields another linear transformation, so depth only adds expressive power when paired with nonlinearities.

## Where this leads

- Next: [Calculus, derivatives, and the chain rule](03-calculus-derivatives-and-the-chain-rule.md)
- Related: [Floating-point numbers and GPU parallelism](06-floating-point-numbers-and-gpu-parallelism.md), [Perceptrons to multilayer perceptrons](../machine-learning/02-neural-networks/01-perceptrons-to-multilayer-perceptrons.md)
