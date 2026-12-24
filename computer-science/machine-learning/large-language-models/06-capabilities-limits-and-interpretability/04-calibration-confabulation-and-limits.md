# Calibration, confabulation, and limits

**Prerequisites:** [Hallucinations and knowledge boundaries](../04-post-training-and-alignment/03-hallucinations-and-knowledge-boundaries.md), [Tokenizer failure modes and quirks](../01-tokenization/05-tokenizer-failure-modes-and-quirks.md)

Understanding how LLMs *fail* is just as important as understanding how they succeed. Unlike a human student whose skills rise smoothly together across related topics, modern LLMs display what Andrej Karpathy calls **jagged intelligence** ([*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=7493s)): a model can solve Olympiad-level physics problems on one turn and then confidently claim that `9.11 > 9.9` or miscount letters on the very next turn!

```mermaid
flowchart TD
    L["Structural Limits of Current LLMs"] --> J["Jagged Intelligence<br/>Superhuman on hard math/code,<br/>fragile on weird edge cases"]
    L --> C["Confabulation & Mis-calibration<br/>Fluent tone even when uncertain"]
    L --> R["Reversal Curse & World-Model Gaps<br/>Asymmetric factual recall"]
    L --> S["Security: Prompt Injection<br/>No hard wall between instructions & data"]
```

## Key structural failure modes

1. **Jagged intelligence:** Because capabilities are stitched together from statistical patterns, tokenizer boundaries, and specific post-training datasets rather than a unified human cognitive architecture, competence has sharp, unintuitive cliffs. Always verify outputs on high-stakes tasks!
2. **Confabulation and calibration drift:** Interestingly, raw pretrained *base* models are often surprisingly **well-calibrated** (when they assign 70% probability to an answer, they are right ~70% of the time). Post-training (SFT/RLHF) sharpens probabilities aggressively to sound decisive, which often *worsens* probability calibration unless explicitly trained against it.
3. **The Reversal Curse** (Berglund et al., 2023): if a model is trained heavily on sentences of the form *"A is B"* (e.g., *"Tom Cruise's mother is Mary Lee Pfeiffer"*), it often fails completely when asked the reverse (*"Who is Mary Lee Pfeiffer's son?"*) unless both directions appeared in training or inside the context window! Autoregressive next-token gradients only flow left-to-right.
4. **Prompt injection and jailbreaks:** In classical computers, executable instructions and untrusted user data are strictly separated in memory. Inside an LLM, the developer's system prompt, the user's message, and untrusted text scraped from a random webpage are **all concatenated into the exact same flat 1D token stream**! As Karpathy warns in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2743s), that makes **prompt injection** (hidden instructions on a webpage hijacking an AI agent) a deep architectural security problem, not just a surface bug.

## Key ideas

- **Jagged intelligence** describes the uneven frontier of LLM ability: brilliant on hard benchmarks yet unexpectedly fragile on simple edge cases.
- Post-training can make models sound overly confident even when uncertain, harming calibration.
- Left-to-right autoregressive training creates directional blind spots like the reversal curse.
- Mixing instructions and untrusted data inside one flat token stream makes prompt injection a fundamental security challenge for LLM agents.

## Where this leads

- Next: [Mechanistic interpretability, circuits, and SAEs](05-mechanistic-interpretability-circuits-and-saes.md)
- Related: [Tokenizer failure modes and quirks](../01-tokenization/05-tokenizer-failure-modes-and-quirks.md)
