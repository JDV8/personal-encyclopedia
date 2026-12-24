# Multi-head attention

**Prerequisites:** [Scaled dot-product and causal masking](03-scaled-dot-product-and-causal-masking.md)

A single self-attention head computes one attention weight matrix per layer — meaning each token gets only *one* blended average of past tokens at that layer. Yet in a real sentence, a single token often needs to track **multiple distinct relationships at the same time**:
- Who is the grammatical subject of this verb?
- Which nearby adjective modifies this noun?
- What opening bracket or indentation level matches this line of code?
- Did this exact phrase appear earlier in the prompt?

**Multi-head attention** solves this by splitting the embedding dimension `C` into `h` smaller parallel attention heads that run simultaneously, each with its own `W_Q, W_K, W_V` projections.

```mermaid
flowchart TD
    X["Input X (B, T, C)"] --> S["Split C into h heads of size d_k = C / h"]
    S --> H1["Head 1: Attention(Q₁, K₁, V₁)<br/>(e.g., syntax/agreement)"]
    S --> H2["Head 2: Attention(Q₂, K₂, V₂)<br/>(e.g., previous token)"]
    S --> H3["Head h: Attention(Q_h, K_h, V_h)<br/>(e.g., long-range entity)"]
    H1 --> CAT["Concatenate heads → (B, T, C)"]
    H2 --> CAT
    H3 --> CAT
    CAT --> PROJ["Output projection W_O<br/>(mixes information across heads)"]
```

## How the shapes work

Suppose `d_model = C = 768` and we use `h = 12` heads (exact GPT-2 Small dimensions). Then each head has dimension `d_k = 768 / 12 = 64`.

Remarkably, running 12 heads of size 64 costs the **exact same number of parameters and matrix-multiply FLOPs** as running 1 giant head of size 768! In practice (as Karpathy shows in [*Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=827s)), PyTorch computes all 12 heads in a **single fused batched matrix multiply**:

1. Project `X` of shape `(B, T, 768)` once into `(B, T, 3 × 768)` and split into Q, K, V.
2. Reshape and transpose each from `(B, T, 12, 64)` to `(B, 12, T, 64)` — treating the 12 heads just like an extra batch dimension!
3. Run scaled dot-product attention in parallel across all `B × 12` heads.
4. Transpose and reshape back to `(B, T, 768)` (concatenating the 12 heads).
5. Multiply by a final linear **output projection** matrix `W_O` of shape `(768, 768)`, which mixes insights across all 12 heads and writes the combined result back into the residual stream.

## Specialization of heads

Interpretability researchers inspecting trained Transformers consistently find that different heads specialize spontaneously without any supervision:
- **Previous-token heads** attend sharply to position `t - 1`.
- **Syntactic heads** link verbs to subjects or pronouns to antecedents.
- **Duplicate-token and [induction heads](../06-capabilities-limits-and-interpretability/01-in-context-learning-and-induction-heads.md)** search backward for repeated patterns (`[A][B] ... [A] → predict [B]`), powering in-context learning!

Think of multi-head attention like having 12 independent communication channels — or 12 readers scanning the same document with different highlighters — whose notes are then synthesized by `W_O`.

## Key ideas

- Multi-head attention splits `d_model` into `h` parallel heads of dimension `d_k = d_model / h`, costing the same total FLOPs as one full-width head.
- Each head learns its own Q/K/V subspace, allowing tokens to attend to syntactic, positional, and semantic patterns simultaneously.
- A final output projection `W_O` fuses the concatenated head outputs back into the shared residual stream.

## Where this leads

- Next: [Positional encoding: sinusoidal, RoPE, and ALiBi](05-positional-encoding-sinusoidal-rope-and-alibi.md)
- Related: [KV cache, MQA, and GQA](../05-inference-and-systems/04-kv-cache-mqa-and-gqa.md)
