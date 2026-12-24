# Deep Dive into LLMs like ChatGPT

**Prerequisites:** None — Karpathy's definitive general-audience technical deep dive.

- **YouTube lecture:** [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI) (February 5, 2025 · 3h 31m)

```mermaid
flowchart LR
    S1["1. Pretraining<br/>FineWeb → BPE → Transformer<br/>(Internet Document Simulator)"] --> S2["2. SFT Post-Training<br/>Chat Templates, Hallucinations,<br/>Working Memory & Tool Use"]
    S2 --> S3["3. Reinforcement Learning<br/>Verifiable RL (DeepSeek-R1 / AlphaGo)<br/>vs. Unverifiable RLHF"]
```

## Key chapters and signature analogies

1. **Pretraining data & tokenization** ([00:01:00–00:14:27](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=60s)): walks through FineWeb curation from Common Crawl and live tokenization on `tiktokenizer`.
2. **Base models live** ([00:42:52](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=2572s)): demonstrates Llama 3.1 405B base as an internet document simulator — and shows few-shot prompting tricking it into acting like an assistant.
3. **Hallucinations & knowledge vs. working memory** ([01:20:32](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=4832s)): explains how SFT causes confident bluffing, contrasts vague weight memory with sharp context-window working memory, and walks through Llama 3.1's knowledge-probing mitigation.
4. **"Models need tokens to think"** ([01:46:56](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=6416s)) and **Jagged intelligence** ([02:04:53](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=7493s)): explains fixed compute per token, why chain-of-thought works, spelling bugs, and `9.11 > 9.9`.
5. **The Textbook Analogy & DeepSeek-R1** ([02:14:42–02:48:26](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=8082s)): maps Pretraining = exposition, SFT = worked examples, RL = practice problems; highlights DeepSeek-R1's emergent "aha moment" and draws the AlphaGo parallel.
6. **RLHF vs. verifiable RL** ([02:48:26](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=10106s)): explains clearly why RLHF optimizes a gameable simulated human judge (capped upside) whereas RLVR on math/code runs freely without reward hacking.

- Related section: [Post-training and alignment](../../04-post-training-and-alignment/README.md)
