# Mixture of Experts (MoE)

**Prerequisites:** [Feed-forward blocks and SwiGLU](../02-the-transformer/06-feed-forward-blocks-and-swiglu.md), [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md)

In a standard **dense** Transformer (like GPT-2 or Llama 3), every single token activates **100% of the model's parameters** on every forward pass. That tightly couples two very different things: **knowledge capacity** (total parameters) and **inference cost** (FLOPs and memory bandwidth per token). Want 10× more knowledge capacity? You must pay 10× more compute on every word, even for *"the"* or *"and"*!

**Sparse Mixture of Experts (MoE)** — used in Mixtral 8×7B, DeepSeek-V3 (671B total / 37B active), Qwen-MoE, and modern frontier models — breaks that coupling cleanly.

```mermaid
flowchart TD
    X["Token vector x"] --> R["Lightweight Router (Softmax over E experts)<br/>Picks top-k experts (e.g., k = 2 of 8)"]
    R -->|"w₁"| E2["Expert 2 (SwiGLU FFN)"]
    R -->|"w₂"| E5["Expert 5 (SwiGLU FFN)"]
    R -. "Skipped (0 FLOPs!)" .-> E1["Experts 1, 3, 4, 6, 7, 8"]
    E2 --> SUM["Weighted Sum: w₁·E₂(x) + w₂·E₅(x)"]
    E5 --> SUM
```

## Replacing one giant FFN with many specialized FFNs

An MoE Transformer keeps self-attention identical, but replaces each layer's single giant Feed-Forward MLP with:
1. A bank of **`E` independent FFN "experts"** (for example, 8 experts in Mixtral, or 256 fine-grained experts + 1 always-on "shared expert" in DeepSeek-V3).
2. A tiny linear **Router (gating network)** `g(x) = softmax(x W_router)` that scores all `E` experts for the current token and routes the token to only the **top-`k`** experts (e.g., `k = 2` or `k = 8`)!

Look at the result on **DeepSeek-V3**: the model holds **671 billion total parameters** of knowledge capacity across its weights, yet activates only **37 billion parameters per token** — achieving frontier-level intelligence at the training FLOPs and inference speed of a 37B dense model!

## Two practical challenges of MoE

- **Load balancing (routing collapse):** if left unchecked, a router can enter a rich-get-richer feedback loop where it sends 95% of tokens to Expert #1 while Experts #2–#8 starve and stay untrained! Labs prevent collapse with an auxiliary **load-balancing loss** (or DeepSeek-V3's auxiliary-loss-free dynamic bias) that gently encourages balanced token traffic across all experts.
- **VRAM footprint:** even though only 37B parameters *run* for a given token, **all 671B parameters must still sit loaded in GPU VRAM** (often across multiple nodes via **Expert Parallelism**) because you never know which experts the next token will request! Thus MoE trades higher memory capacity for vastly lower compute per token and faster decoding.

## Key ideas

- Mixture of Experts replaces each layer's dense FFN with many parallel FFN experts and a learned top-`k` router per token.
- MoE decouples **total parameter count** (knowledge capacity) from **active parameters per token** (compute & decode latency).
- Preventing routing collapse requires load balancing, and serving MoE models still requires enough VRAM to hold all experts simultaneously.

## Where this leads

- Next: [Long-context techniques](09-long-context-techniques.md)
- Related: [Feed-forward blocks and SwiGLU](../02-the-transformer/06-feed-forward-blocks-and-swiglu.md)
