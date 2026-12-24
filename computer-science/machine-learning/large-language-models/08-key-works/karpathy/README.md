# Andrej Karpathy's lectures and works

Andrej Karpathy's YouTube lectures and minimal open-source repositories are widely regarded as the clearest first-principles curriculum on how neural networks and Large Language Models actually work under the hood. Rather than hiding details behind high-level abstractions, Karpathy builds every layer — autograd, bigram/MLP/WaveNet language models, BPE tokenizers, GPT Transformers, and C/CUDA GPU training — from scratch on screen, while his conceptual talks (*Intro to Large Language Models*, *Deep Dive into LLMs like ChatGPT*, *How I use LLMs*, *State of GPT*) give intuitive mental models for pretraining, post-training, RL, and practical use.

**Prerequisites:** None strictly required; each guide links to the exact YouTube video, verified chapter timestamps, and matching course lessons.

## Suggested reading order

If you want to code from first principles, follow the *Neural Networks: Zero to Hero* sequence (files 01–06). If you want the big-picture conceptual and practical view first, start with *Intro to Large Language Models*, *Deep Dive into LLMs like ChatGPT*, and *How I use LLMs*.

## Contents

1. [Neural Networks: Zero to Hero (series overview)](neural-networks-zero-to-hero.md) — full curriculum map from scalar derivatives to reproducing GPT-2 (124M).
2. [micrograd — neural networks and backpropagation](micrograd.md) — scalar autograd engine, computation graphs, and the `+=` gradient bug ([YouTube](https://www.youtube.com/watch?v=VMj-3S1tku0)).
3. [makemore (Parts 1–5) — language modeling to WaveNet](makemore.md) — five lectures progressing from bigram counts to Bengio MLPs, BatchNorm diagnostics, manual backprop, and WaveNet.
4. [Let's build GPT & nanoGPT](nanogpt.md) — building a Transformer from scratch, Karpathy's 4-step attention buildup and 6 notes on attention ([YouTube](https://www.youtube.com/watch?v=kCc8FmEb1nY)).
5. [Let's build the GPT Tokenizer & minbpe](minbpe.md) — UTF-8, BPE from scratch, regex splits, SentencePiece vs. `tiktoken`, and LLM spelling/arithmetic quirks ([YouTube](https://www.youtube.com/watch?v=zduSFxRajkE)).
6. [Let's reproduce GPT-2 (124M) & llm.c](llmc.md) — live GPU optimization ladder (1,000ms → 90ms), FineWeb-Edu, DDP, and raw C/CUDA training ([YouTube](https://www.youtube.com/watch?v=l8pRSuU81PU)).
7. [Intro to Large Language Models (1hr Talk)](intro-to-large-language-models.md) — two-file LLM mental model, lossy internet compression, System 1/2, LLM OS, and LLM security ([YouTube](https://www.youtube.com/watch?v=zjkBMFhNj_g)).
8. [Deep Dive into LLMs like ChatGPT](deep-dive-into-llms-like-chatgpt.md) — 3.5-hour end-to-end mental model: FineWeb, base models, SFT, hallucinations, thinking tokens, textbook RL analogy, DeepSeek-R1, and RLHF ([YouTube](https://www.youtube.com/watch?v=7xTGNNLPyMI)).
9. [How I use LLMs](how-i-use-llms.md) — practical workflow guide: context windows, thinking models, search/deep research, Python tools, multimodality, and memory ([YouTube](https://www.youtube.com/watch?v=EWvNQjAaOHw)).
10. [State of GPT (Microsoft Build)](state-of-gpt.md) — concise 4-stage GPT training pipeline (Pretraining, SFT, RM, RLHF) and practical prompting/agent takeaways.
11. [Software 2.0 and the LLM OS](software-2-and-llm-os.md) — Karpathy's macro essays on neural weights replacing hand-coded software and LLMs emerging as an operating system kernel.

## References & further reading

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html) (Beginner–Intermediate). Official course hub with all videos, GitHub repos, and Colab notebooks.
- Andrej Karpathy's YouTube channel: https://www.youtube.com/@AndrejKarpathy (Beginner–Advanced). Primary video source for all lectures summarized here.
