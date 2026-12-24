# Decoding and sampling strategies

**Prerequisites:** [Autoregressive generation](01-autoregressive-generation.md), [Probability and distributions](../../../foundations/04-probability-and-distributions.md)

At each generation step, the Transformer hands us a vector of raw logits `z = [z₁, ..., z_V]` across 100,000+ vocabulary tokens. How should we pick the single next token from those logits? That choice — called **decoding** or **sampling** — dramatically shapes whether an LLM sounds robotic and repetitive, crisp and factual, or creative and unhinged.

```mermaid
flowchart LR
    Z["Raw Logits z"] --> T["Divide by Temperature τ<br/>z' = z / τ"]
    T --> SM["Softmax → Probabilities p"]
    SM --> TR["Truncate Long Tail:<br/>Top-k / Top-p (Nucleus) / Min-p"]
    TR --> RN["Renormalize & Sample token"]
```

## Greedy decoding vs. Temperature scaling

- **Greedy decoding (`τ = 0`):** always pick `argmax(z)`, the single highest-probability token. Deterministic and great for factual extraction or unit-tested code, but often bland and prone to **degeneration loops** (*"I don't know, I don't know, I don't know..."*) in open-ended writing.
- **Temperature (`τ > 0`):** divide every logit by `τ` *before* applying softmax:
```
P(i) = exp(zᵢ / τ) / Σⱼ exp(zⱼ / τ)
```
  - **Low temperature (`τ = 0.1–0.3`):** sharpens the distribution, pushing nearly all probability mass onto the top 1–2 tokens (focused, conservative).
  - **Unit temperature (`τ = 1.0`):** samples faithfully from the exact distribution the model learned.
  - **High temperature (`τ > 1.2`):** flattens the distribution toward uniform, making unlikely tokens more probable (creative, eventually incoherent).

## Cutting off the long tail: Top-k, Top-p, and Min-p

Even at `τ = 1.0`, a 100,000-token vocabulary has 99,950 terrible tokens whose individual probabilities are `0.000005` — yet summed together, that "long tail" might hold 5–10% of total probability mass! Over a 500-token paragraph, sampling from the full tail almost guarantees hitting a nonsensical word that derails the entire response. Three truncation filters slice off the tail cleanly:

1. **Top-k sampling:** keep only the `k` highest-probability tokens (e.g., `k = 40`), zero out the rest, renormalize, and sample. Simple, but rigid: when the model is 99% sure the next token is *"Paris"*, forcing `k = 40` lets 39 bad tokens sneak in; when brainstorming story openings, 40 might be too narrow.
2. **Top-p (Nucleus) sampling** (Holtzman et al., 2019): sort tokens from highest to lowest probability and keep the **smallest set whose cumulative probability reaches `p`** (e.g., `p = 0.90` or `0.95`). When the model is confident, the nucleus shrinks automatically to 1–2 tokens; when uncertain, it widens dynamically to 50+ tokens!
3. **Min-p sampling:** keep only tokens whose probability is at least `p_min × p_max` (a fraction of the top token's probability), scaling cleanly even at higher temperatures.

## Key ideas

- Greedy decoding picks `argmax` deterministically; temperature `τ` sharpens (`τ < 1`) or flattens (`τ > 1`) the softmax distribution.
- Unfiltered sampling lets tiny probabilities in a 100k-token tail accumulate and derail generations.
- Top-k fixes candidate count; **top-p (nucleus)** and **min-p** adapt candidate count dynamically to the model's confidence at each step.

## Where this leads

- Next: [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md)
- Related: [Speculative decoding](06-speculative-decoding.md)
