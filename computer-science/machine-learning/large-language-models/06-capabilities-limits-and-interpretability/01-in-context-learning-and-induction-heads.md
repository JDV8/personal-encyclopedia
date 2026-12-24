# In-context learning and induction heads

**Prerequisites:** [Multi-head attention](../02-the-transformer/04-multi-head-attention.md), [The residual stream and pre-norm blocks](../02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md)

One of the most astonishing discoveries of GPT-3 (Brown et al., 2020) was **in-context learning (ICL)**: without updating a **single weight** via gradient descent, you can paste three input-output examples into a prompt (say, translating English idioms into French, or classifying support tickets into custom tags) and the frozen model immediately learns the new task on the fly from the prompt alone!

How can a static set of weights "learn" during a forward pass? Mechanistic interpretability uncovered a concrete, elegant circuit inside Transformers called an **induction head**.

```mermaid
flowchart LR
    T1["Earlier in prompt:<br/>[A] followed by [B]"] --> L1["Layer 1: Previous-Token Head<br/>Copies identity of [A] into [B]'s vector"]
    L1 --> L2["Layer 2: Induction Head<br/>Current token [A] attends to [B]<br/>(whose Key now says 'I came after [A]!')"]
    L2 --> OUT["Copies [B]'s Value → Predicts [B] next!"]
```

## The two-layer induction circuit

In *In-context Learning and Induction Heads* (Olsson et al., 2022), researchers found that Transformers spontaneously assemble a two-layer cooperation between two attention heads during pretraining:

1. **Layer 1 (Previous-Token Head):** attends one position backward and copies a summary of token `[A]` into the residual stream of the immediately following token `[B]`. Now token `[B]`'s vector carries a tag saying *"I occurred right after [A]."*
2. **Layer 2 (Induction Head):** when the model encounters token `[A]` again later in the prompt (`[A][B] ... [A]`), the induction head emits a Query matching `[A]`, matches it against the Key stored on `[B]` (*"I occurred right after [A]"*), and copies `[B]`'s identity straight to the output logits — predicting **`[B]`**!

What makes this even more striking is that induction heads generalize far beyond literal string copying: they match *abstract patterns* ("English word → French translation", "function name → docstring format") and appear abruptly during pretraining right alongside a sudden phase transition (a sharp dip in the loss curve) where in-context learning suddenly turns on!

## Implicit optimization in the forward pass

Theoreticians (von Oswald et al., 2023; Garg et al., 2022) further proved that multi-layer linear self-attention can mathematically simulate **steps of gradient descent** directly inside its forward-pass activations — meaning a Transformer can effectively run a miniature internal learning algorithm on the prompt's examples without ever touching its frozen weights!

## Key ideas

- In-context learning allows a frozen LLM to adapt to new tasks purely from examples placed in the prompt, with zero weight updates.
- Two-layer **induction heads** (a previous-token head feeding a pattern-matching head) implement the core `[A][B] ... [A] → [B]` mechanism and generalize to abstract tasks.
- Self-attention's forward pass is expressive enough to emulate miniature learning algorithms inside activations.

## Where this leads

- Next: [Chain-of-thought and test-time compute](02-chain-of-thought-and-test-time-compute.md)
- Related: [Mechanistic interpretability, circuits, and SAEs](05-mechanistic-interpretability-circuits-and-saes.md)
