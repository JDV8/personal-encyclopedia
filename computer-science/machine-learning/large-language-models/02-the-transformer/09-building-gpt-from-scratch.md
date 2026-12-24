# Building GPT from scratch

**Prerequisites:** [The residual stream and pre-norm blocks](07-the-residual-stream-and-pre-norm-blocks.md), [Encoder, decoder, and decoder-only architectures](08-encoder-decoder-and-decoder-only-architectures.md)

We have now assembled every single piece of a modern Large Language Model. Nothing is hidden. Following Andrej Karpathy's [*Let's build GPT: from scratch, in code, spelled out*](https://www.youtube.com/watch?v=kCc8FmEb1nY) and [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU) (his `nanoGPT` codebase), let us trace a single batch of tokens all the way through GPT-2 Small (124M parameters) and account for **every single weight**.

```mermaid
flowchart TD
    IN["Input Token IDs: (B, T)"] --> EMB["wte[ids] + wpe[pos]<br/>Shape: (B, T, 768)"]
    EMB --> BLK["Repeat N = 12 Transformer Blocks:<br/>x = x + CausalSelfAttention(LayerNorm(x))<br/>x = x + MLP(LayerNorm(x))"]
    BLK --> LNF["Final LayerNorm<br/>Shape: (B, T, 768)"]
    LNF --> HEAD["lm_head (weight-tied with wte)<br/>Shape: (B, T, 50257)"]
    HEAD --> LOSS["Cross-Entropy Loss vs. shifted targets<br/>(or Softmax → Sample next token)"]
```

## Tracing tensor shapes end-to-end

Configure GPT-2 Small: vocabulary `V = 50,257`, context length `T = 1,024`, embedding dimension `C = 768`, `N = 12` layers, `h = 12` heads (`d_k = 64`).

1. **Input:** integer token IDs `idx` of shape `(B, T)`.
2. **Embeddings:** look up token embeddings `wte(idx)` of shape `(B, T, 768)` and add positional embeddings `wpe(0..T-1)` of shape `(T, 768)` (broadcast across `B`).
3. **12 Transformer blocks:** each block preserves shape `(B, T, 768)`:
   - `LayerNorm` → fused QKV linear projection `(768 → 2304)` → split into 12 heads `(B, 12, T, 64)` → scaled causal dot-product attention → reassemble `(B, T, 768)` → output projection `W_O (768 → 768)` → add to residual stream.
   - `LayerNorm` → MLP up-projection `(768 → 3072)` → `GELU` → down-projection `(3072 → 768)` → add to residual stream.
4. **Final readout:** `LayerNorm` → linear `lm_head (768 → 50,257)` producing raw logits of shape `(B, T, 50257)`.

## Accounting for every parameter in GPT-2 (124M)

Let us do the exact arithmetic (as Karpathy verifies in `nanoGPT`):

- **Token embeddings (`wte`):** `50,257 × 768 = 38,597,376` (~38.6M)
- **Position embeddings (`wpe`):** `1,024 × 768 = 786,432` (~0.8M)
- **Per Transformer block (× 12 layers):**
  - Attention Q, K, V, and `W_O`: `4 × (768 × 768) ≈ 2.36M`
  - MLP up + down: `2 × (768 × 3,072) ≈ 4.72M`
  - LayerNorms + biases: ~0.01M
  - Total per block: **~7.09M** → × 12 blocks = **~85.05M**
- **Output `lm_head`:** **0 extra parameters** because GPT-2 **ties weights** between `wte` and `lm_head` (Karpathy explains at [01:06:14 of *Let's reproduce GPT-2*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=3974s) why sharing input and output embeddings both saves 38.6M parameters and improves symmetry: two tokens with similar embeddings ought to receive similar output logits!).
- **Grand total:** `38.6M + 0.8M + 85.0M ≈ 124.4M` parameters!

## From 124M to 100B+: what actually changes?

Remarkably little changes architecturally between Karpathy's 100-line `nanoGPT` and a frontier model like Llama 3 405B: swap learned `wpe` for **RoPE**, swap LayerNorm for **RMSNorm**, swap GELU MLP for **SwiGLU**, replace full multi-head attention with **Grouped-Query Attention (GQA)**, and scale up width `C`, depth `N`, dataset size, and GPU count. The fundamental blueprint stays identical.

## Key ideas

- A complete GPT-2 Transformer is just embeddings, `N` repeated Pre-Norm Attention + MLP residual blocks, a final LayerNorm, and a vocabulary projection.
- Tying input embedding weights (`wte`) and output projection weights (`lm_head`) saves ~30% of parameters in small models and encourages geometric consistency.
- Modern frontier LLMs (Llama 3, DeepSeek, Qwen) use the exact same core skeleton with targeted upgrades (RoPE, RMSNorm, SwiGLU, GQA).

## Where this leads

- Next: [Next-token prediction as compression](../03-pretraining/01-next-token-prediction-as-compression.md) in [Pretraining](../03-pretraining/README.md)
- Related: [Karpathy's nanoGPT / Let's build GPT overview](../08-key-works/karpathy/nanogpt.md)
