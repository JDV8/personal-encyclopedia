# The residual stream and pre-norm blocks

**Prerequisites:** [Residual connections and deep signal flow](../../02-neural-networks/04-residual-connections-and-deep-signal-flow.md), [Feed-forward blocks and SwiGLU](06-feed-forward-blocks-and-swiglu.md)

When you look at a textbook diagram of a 32-layer Transformer, it is tempting to imagine token vectors passing sequentially from Layer 1 into Layer 2 into Layer 3 like an assembly line. Mechanistic interpretability researchers (Elhage et al., 2021) proposed a far cleaner mental model: think of the Transformer as a **shared communication bus** called the **residual stream**.

```mermaid
flowchart TD
    IN["Token Embedding x₀"] --> S1(("+"))
    IN --> LN1["LayerNorm / RMSNorm"] --> ATT["Multi-Head Self-Attention"] --> S1
    S1 --> S2(("+"))
    S1 --> LN2["LayerNorm / RMSNorm"] --> MLP["Feed-Forward (MLP / SwiGLU)"] --> S2
    S2 --> OUT["Next Block (x₁) → ... → Final Norm → lm_head"]
```

## Reading from and writing to the residual stream

In a Pre-Norm Transformer block, the equations are just two lines:

```
x = x + Attention(Norm(x))
x = x + MLP(Norm(x))
```

Look at what happens to the vector `x` of shape `(T, d_model)` as it travels from Layer 0 to Layer `L`:

- Nothing ever *overwrites* `x`.
- Every attention block **reads** a normalized snapshot of the stream, computes an update vector, and **adds** it back into the stream.
- Every MLP block **reads** the updated stream, computes its own update vector, and **adds** it back in.
- At the very end, a final normalization layer and linear unembedding matrix `lm_head` read out the accumulated vector to produce next-token logits!

This explains why early layers and late layers can communicate directly across dozens of blocks: Layer 2 can write a signal into a particular subspace of the residual stream, and Layer 28 can read that exact signal untouched — just like passing notes on a shared whiteboard.

## Pre-Norm vs. Post-Norm: why GPT-2 moved LayerNorm

In the original 2017 *Attention Is All You Need* paper, LayerNorm sat **outside** the residual addition (**Post-Norm**):

```
Post-Norm (2017):  x = Norm(x + Sublayer(x))
Pre-Norm  (GPT-2): x = x + Sublayer(Norm(x))
```

Post-Norm worked for 6-layer translation models, but became notoriously brittle and hard to train at 24+ layers, requiring fragile learning-rate warmup schedules to avoid diverging. Why? Because in Post-Norm, the backward gradient along the skip connection still has to pass *through* a LayerNorm at every single block!

Moving LayerNorm **inside** the residual branch (**Pre-Norm**, adopted by GPT-2, GPT-3, Llama, and virtually all modern LLMs — and highlighted by Karpathy in [*Let's build GPT*](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=5571s) and [*Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=827s)) leaves the central residual spine **100% pure addition from input embeddings to final output**. That clean, unobstructed gradient superhighway is why 80- and 120-layer LLMs train smoothly without collapsing.

## Key ideas

- The residual stream acts as a shared additive bus: every attention and MLP block reads from it and adds its update back in.
- Moving LayerNorm/RMSNorm inside the residual branch (**Pre-Norm**) keeps the central skip path pure addition, dramatically stabilizing deep Transformer training compared to 2017 **Post-Norm**.
- Because the residual stream accumulates updates across layers, one final LayerNorm/RMSNorm is placed right before the output `lm_head`.

## Where this leads

- Next: [Encoder, decoder, and decoder-only architectures](08-encoder-decoder-and-decoder-only-architectures.md)
- Related: [Mechanistic interpretability, circuits, and SAEs](../06-capabilities-limits-and-interpretability/05-mechanistic-interpretability-circuits-and-saes.md)
