# Feed-forward blocks and SwiGLU

**Prerequisites:** [Multi-head attention](04-multi-head-attention.md), [Activation functions and nonlinearity](../../02-neural-networks/02-activation-functions-and-nonlinearity.md)

Every Transformer block alternates between two sublayers: **Multi-Head Self-Attention** followed by a position-wise **Feed-Forward Network (FFN / MLP)**. Why do we need both? As Andrej Karpathy puts it in [*Let's build GPT*](https://www.youtube.com/watch?v=kCc8FmEb1nY&t=5065s):

> Attention is the **communication** step where tokens talk to each other and gather context. The feed-forward MLP is the **thinking** step where each token individually processes what it just gathered!

```mermaid
flowchart LR
    subgraph Classic["Classic FFN (GPT-2 / 2017)"]
      X1["x (d_model)"] --> U1["Up-project W₁<br/>(4 × d_model)"] --> G1["GELU"] --> D1["Down-project W₂<br/>(d_model)"]
    end
    subgraph SwiGLU["Modern SwiGLU (Llama / Qwen / DeepSeek)"]
      X2["x (d_model)"] --> VG["Gate W_gate → SiLU"]
      X2 --> VU["Value W_up"]
      VG --> MUL["Element-wise ×"]
      VU --> MUL
      MUL --> D2["Down-project W_down"]
    end
```

## The classic 4× expansion MLP

In the original 2017 Transformer and GPT-2/GPT-3, the feed-forward block is simply a 2-layer MLP applied identically and independently to every token vector `xₜ` of dimension `d_model`:

```
FFN(x) = W₂ · GELU(W₁ x + b₁) + b₂
```

Notice the hidden dimension: `W₁` expands the vector by **4×** (for GPT-2 Small, from 768 up to 3,072), applies the nonlinearity, and `W₂` projects it back down to 768.

Because there are two huge matrices of size `(d_model × 4·d_model)`, the FFN holds **`8 · d_model²`** parameters per layer — compared to only **`4 · d_model²`** for multi-head attention (Q, K, V, and output projection). Thus **two-thirds of an LLM's weights live inside its MLPs**!

## MLPs as key-value factual memories

Interpretability studies (Geva et al., 2021; Meng et al., 2022) revealed a striking role for these MLP layers: they act like **giant associative key-value memories** storing world facts and linguistic patterns! Each row of `W₁` acts as a pattern detector ("is this token following *The Eiffel Tower is in*?"); when activated, it writes the corresponding column of `W₂` ("*Paris*") directly into the residual stream.

## SwiGLU: the modern gated upgrade

In 2020, Noam Shazeer introduced **SwiGLU** (*GLU Variants Improve Transformer*), which replaced the classic 2-matrix GELU MLP in almost all post-2022 models (PaLM, Llama 1/2/3, Mistral, Gemma, DeepSeek, Qwen):

```
SwiGLU(x) = W_down · ( SiLU(W_gate x) ⊙ (W_up x) )
```

Instead of one upward projection, SwiGLU uses **two**: one branch computes a smooth multiplicative **gate** `SiLU(W_gate x)`, which element-wise multiplies (`⊙`) the value branch `W_up x` before projecting back down. To keep the total parameter count identical to a 4× classic MLP (which has 2 matrices of size 4×), SwiGLU shrinks the hidden width from `4·d_model` to roughly `(8/3)·d_model` (rounded to a GPU-friendly multiple of 128 or 256) so 3 matrices of size `8/3` equal 2 matrices of size 4. Empirically, SwiGLU consistently lowers validation perplexity for the exact same compute budget.

## Key ideas

- In every Transformer block, attention lets tokens communicate across positions while the FFN lets each token process information independently.
- Classic FFNs expand `d_model` by 4× with GELU and hold roughly two-thirds of the Transformer's parameters.
- Research suggests FFN layers function partly as key-value factual memory stores.
- Modern LLMs use **SwiGLU** (three matrices with a multiplicative SiLU gate at ~`8/3 × d_model` width), delivering lower perplexity at equal parameter count.

## Where this leads

- Next: [The residual stream and pre-norm blocks](07-the-residual-stream-and-pre-norm-blocks.md)
- Related: [Mixture of Experts](../05-inference-and-systems/08-mixture-of-experts.md)
