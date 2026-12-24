# Let's build GPT & nanoGPT

**Prerequisites:** [The Transformer](../../02-the-transformer/README.md)

- **YouTube lecture:** [*Let's build GPT: from scratch, in code, spelled out*](https://www.youtube.com/watch?v=kCc8FmEb1nY) (January 17, 2023 · 1h 56m)
- **Companion repo:** `github.com/karpathy/nanoGPT` (~300 lines of clean PyTorch capable of training and loading GPT-2)

```mermaid
flowchart LR
    V1["v1: For-loop past average"] --> V2["v2: Lower-triangular matmul"] --> V3["v3: Mask -∞ + Softmax"] --> V4["v4: Data-dependent Q, K, V Self-Attention"] --> GPT["Multi-Head + FFN + Residual + Pre-Norm LayerNorm"]
```

## Landmark teaching moments

- **The 4-version attention buildup** ([00:42:13–01:11:38](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=2533s)): rather than dropping the `softmax(QKᵀ/√d_k)V` equation from the sky, Karpathy starts with a naive `for` loop averaging past embeddings, turns it into a lower-triangular matrix multiply, introduces `-∞` masking + softmax, and finally replaces fixed weights with data-dependent Query/Key dot products.
- **Karpathy's 6 notes on attention** ([01:11:38–01:19:11](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=4298s)): communication graph, set/no-space property, batch independence, encoder vs. decoder as one line of masking, self- vs. cross-attention, and dividing by `√d_k` to keep softmax from collapsing to one-hot vectors.
- **Attention = communication, FFN = thinking** ([01:24:25](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=5065s)) and **residual connections as gradient superhighways** ([01:26:48](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=5208s)).
- **Pre-Norm LayerNorm** ([01:32:51](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=5571s)): explains the single major departure from the 2017 *Attention Is All You Need* paper.

## Core takeaway

A complete, working GPT Transformer — trained live on Tiny Shakespeare to generate recognizable theatrical dialogue — fits into roughly 150 lines of readable PyTorch.

- Related lesson: [Building GPT from scratch](../../02-the-transformer/09-building-gpt-from-scratch.md)
