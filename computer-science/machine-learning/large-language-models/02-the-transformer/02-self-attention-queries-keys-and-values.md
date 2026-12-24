# Self-attention: queries, keys, and values

**Prerequisites:** [Why attention replaced recurrence](01-why-attention-replaced-recurrence.md), [Vectors and dot products](../../../foundations/01-vectors-and-dot-products.md)

What *is* self-attention mathematically? In [*Let's build GPT: from scratch*](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=2533s), Andrej Karpathy builds it up in four concrete versions so it never feels like magic:

1. **Version 1 (simple average):** every token just averages the embeddings of all previous tokens using a `for` loop. That mixes past context, but treats every past token equally — throwing away who matters most.
2. **Version 2 (matrix multiplication):** replace the `for` loop with multiplying by a lower-triangular weight matrix `W` whose rows sum to 1: `out = W @ X`.
3. **Version 3 (softmax):** construct `W` by taking a matrix of raw scores, masking future entries to `-∞`, and applying row-wise softmax.
4. **Version 4 (data-dependent self-attention):** instead of fixed uniform averages, let **every token decide dynamically** how much to pay attention to every earlier token based on their actual content!

```mermaid
flowchart TD
    X["Token vectors X (T × C)"] --> Q["Query Q = X W_Q<br/>'What am I looking for?'"]
    X --> K["Key K = X W_K<br/>'What do I contain?'"]
    X --> V["Value V = X W_V<br/>'What will I share if selected?'"]
    Q --> DOT["Affinities = Q @ Kᵀ / √d_k<br/>(T × T dot products)"]
    K --> DOT
    DOT --> SM["Causal Mask + Softmax<br/>→ Attention Weights (T × T)"]
    SM --> OUT["Weighted Sum: Weights @ V<br/>(T × d_v)"]
    V --> OUT
```

## The Q, K, V intuition

Every token vector `xᵢ` (dimension `C`) is projected by three learned linear layers into three smaller vectors (typically of dimension `d_k = head_size`):

- **Query (`qᵢ = xᵢ W_Q`):** *"What am I looking for?"* (For example, a pronoun like *"it"* emits a query searching for a singular noun earlier in the sentence.)
- **Key (`kⱼ = xⱼ W_K`):** *"What kind of information do I contain?"* (For example, *"trophy"* or *"suitcase"* advertises that it is a singular noun.)
- **Value (`vⱼ = xⱼ W_V`):** *"If you decide to pay attention to me, here is the actual information I will send you."*

To compute how strongly token `i` should attend to token `j`, we take the **dot product** of token `i`'s query with token `j`'s key: `score(i, j) = qᵢ · kⱼ`. If the query and key point in the same direction, their dot product is large and positive; softmax turns those scores into weights summing to 1; and token `i`'s output is the **weighted average of the Value vectors** `Σⱼ wᵢⱼ vⱼ`.

Notice the resemblance to a soft Python dictionary lookup: in an ordinary dictionary, a query matches *one* exact key and returns its value. In self-attention, a query softly matches *all* keys via dot products and returns a blended combination of their values.

## Karpathy's six notes on attention

At [01:11:38 of *Let's build GPT*](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=4298s), Karpathy summarizes six essential properties of attention that clear up almost every common misconception:

1. **Attention is a communication mechanism:** view tokens as nodes in a directed graph. Every node holds a vector and aggregates a data-dependent weighted sum of vectors from nodes pointing to it.
2. **Attention has no notion of space:** unlike convolutions, attention operates over an unordered *set* of vectors — which is why we must explicitly inject [positional encodings](05-positional-encoding-sinusoidal-rope-and-alibi.md).
3. **Zero communication across the batch dimension:** examples in a batch of size `B` are processed completely independently in parallel.
4. **Encoder vs. decoder is just one line of masking:** deleting the causal mask lets every token talk to both past and future tokens (an encoder block like BERT); keeping the mask restricts communication to past tokens only (a decoder block like GPT).
5. **Self-attention vs. cross-attention:** in *self-attention*, Q, K, and V all come from the same input `X`. In *cross-attention* (used in translation or multimodal models), Q comes from one sequence while K and V come from an external source (such as an image or source-language sentence).
6. **Scaling by `1/√d_k` preserves variance:** keeping softmax inputs well-behaved — the topic of our very next lesson!

## Key ideas

- Self-attention lets every token dynamically gather information from earlier tokens via data-dependent weighted averaging.
- Each token projects into a Query ("what I want"), a Key ("what I offer"), and a Value ("what I communicate").
- Dot products `Q @ Kᵀ` score query-key alignment, softmax normalizes them into weights, and multiplying by `V` aggregates the communicated information.
- Attention is fundamentally a permutation-invariant communication mechanism over a directed graph of tokens.

## Where this leads

- Next: [Scaled dot-product and causal masking](03-scaled-dot-product-and-causal-masking.md)
- Related: [Multi-head attention](04-multi-head-attention.md)
