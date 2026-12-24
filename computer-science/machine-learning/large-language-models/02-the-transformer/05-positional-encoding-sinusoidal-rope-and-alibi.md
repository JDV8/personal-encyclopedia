# Positional encoding: sinusoidal, RoPE, and ALiBi

**Prerequisites:** [Self-attention: queries, keys, and values](02-self-attention-queries-keys-and-values.md), [Vectors and dot products](../../../foundations/01-vectors-and-dot-products.md)

Remember Karpathy's second note on attention: **self-attention has no built-in notion of word order**. If you feed *"Dog bites man"* and *"Man bites dog"* into pure unmasked self-attention, both contain the exact same set of vectors and produce the exact same outputs (just shuffled). To understand order — who bit whom, or which token came right before this one — a Transformer must explicitly inject **positional information**.

```mermaid
flowchart TD
    P["How to encode token position?"] --> A["Absolute Positional Embeddings<br/>(Sinusoidal in 2017; Learned table in GPT-2)<br/>Added once at Layer 0: x = wte[id] + wpe[pos]"]
    P --> R["Relative Positional Methods<br/>Injected directly inside every attention layer"]
    R --> ROPE["RoPE (Rotary Position Embedding)<br/>Rotate Q & K by angle m·θ<br/>(Llama, Qwen, DeepSeek, Gemma)"]
    R --> ALIBI["ALiBi (Attention with Linear Biases)<br/>Subtract m·|i-j| from attention scores"]
```

## Absolute positional encodings (2017–2020)

Early Transformers stamped each token with its absolute index `0, 1, 2, ..., T-1` right at the input before Layer 0:

1. **Sinusoidal encodings** (*Attention Is All You Need*, 2017): fixed sine and cosine waves of different frequencies — like a continuous binary clock where fast-oscillating dimensions track nearby positions and slow-oscillating dimensions track long distances.
2. **Learned positional embeddings** (GPT-1, GPT-2, GPT-3, BERT): a plain trainable lookup table `wpe` of shape `(context_length, d_model)` added directly to the token embedding: `x = wte[token_id] + wpe[pos]`.

Absolute embeddings work well inside the trained context window, but have two clear drawbacks:
- Learned tables have a **hard ceiling**: GPT-2 trained with 1,024 rows in `wpe` literally cannot index position 1,025.
- What usually matters in language is **relative distance** ("2 tokens ago"), not absolute index ("position 743 vs. position 745").

## Rotary Position Embeddings (RoPE): the modern standard

Introduced by Jianlin Su et al. (2021) and adopted by Llama, Mistral, Qwen, Gemma, and DeepSeek, **RoPE** encodes position with a beautiful geometric trick from 2D rotation matrices:

- Pair up consecutive dimensions of each Query vector `q_m` (at position `m`) and Key vector `k_n` (at position `n`).
- **Rotate** each 2D pair by an angle proportional to its position: `m · θᵢ` for the query and `n · θᵢ` for the key (using geometric frequencies `θᵢ` from fast to slow, just like a clock's second, minute, and hour hands).

Now watch what happens when you take the dot product `(R_m q) · (R_n k)`: because rotating one vector by angle `mθ` and another by angle `nθ` only changes the angle *between* them by **`(m - n)θ`**, the dot product depends **purely on the relative distance `(m - n)`**!

RoPE adds zero trainable parameters, works naturally with [FlashAttention](../03-pretraining/07-flashattention-and-hardware-aware-kernels.md) and [KV caching](../05-inference-and-systems/04-kv-cache-mqa-and-gqa.md), and can be stretched cleanly to much longer context lengths (e.g., 8k → 128k tokens) by adjusting its base frequency (NTK-aware scaling / YaRN).

## ALiBi (Attention with Linear Biases)

Another clever relative method (Press et al., 2022) skips modifying Q and K entirely and instead adds a simple static penalty `-m · |i - j|` directly to the attention scores before softmax, where each head gets a different slope `m`. Closer tokens receive almost no penalty; distant tokens decay smoothly, allowing strong length extrapolation at zero parameter cost.

## Key ideas

- Pure self-attention treats tokens as an unordered set; positional encoding restores word order.
- Early Transformers added absolute sinusoidal or learned vectors at Layer 0, limiting length extrapolation.
- RoPE rotates Q and K pairs by position-dependent angles so their dot product naturally depends only on relative distance `(m - n)`.
- ALiBi achieves relative bias by subtracting distance penalties directly from attention scores.

## Where this leads

- Next: [Feed-forward blocks and SwiGLU](06-feed-forward-blocks-and-swiglu.md)
- Related: [Long-context techniques](../05-inference-and-systems/09-long-context-techniques.md)
