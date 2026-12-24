# Next-token prediction as compression

**Prerequisites:** [Information theory, entropy, and cross-entropy](../../../foundations/05-information-theory-entropy-and-cross-entropy.md), [Building GPT from scratch](../02-the-transformer/09-building-gpt-from-scratch.md)

A frequent objection from newcomers is: *"An LLM is just predicting the next word — how could next-word prediction possibly produce real reasoning, coding, or world knowledge?"* Information theory gives a direct, non-mystical answer: **predicting the next token well is mathematically identical to lossless compression**, and compressing human text deeply requires modeling the world that generated it.

```mermaid
flowchart LR
    T["Trillions of tokens<br/>of human text & code"] --> N["Next-token prediction<br/>(Minimize Cross-Entropy)"]
    N --> L1["Surface syntax & spelling"]
    N --> L2["Facts, dates & entities"]
    N --> L3["Logic, math & code execution"]
    N --> L4["Theory of mind & author intent"]
    L1 & L2 & L3 & L4 --> W["Compressed into Weights θ<br/>('Lossy Zip File of the Internet')"]
```

## The compression equivalence

Recall from [Information theory](../../../foundations/05-information-theory-entropy-and-cross-entropy.md) that a probability model `Q` assigning cross-entropy `H(P, Q)` bits per token can be paired with arithmetic coding to compress text to exactly `H(P, Q)` bits per token.

As Andrej Karpathy illustrates in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=257s), pretraining Llama 2 70B took roughly 10 terabytes of raw internet text and compressed it into a **140-gigabyte** file of neural network weights — roughly a **100× lossy compression** of the internet. Unlike a standard `.zip` file (which only spots literal repeated strings), a neural network compresses *conceptually*:

- To predict the next token in *"The 16th President of the United States was ___"*, it must store historical facts.
- To predict the next token in a Python function with a subtle off-by-one bug, it must mentally trace variable states and control flow.
- To predict the final word of a murder mystery *"And so the detective pointed at the killer: ___"*, it must track motives, timelines, and alibis across earlier paragraphs!

Ilya Sutskever summarized this insight concisely: *predicting the next token well means you understand the underlying reality that led to the creation of that token.*

## Why pretraining produces a "document simulator," not an assistant

Crucially, next-token prediction trains the model to imitate **whatever kind of document it is currently reading**. Feed a pretrained **base model** the prompt *"What is 2 + 2?"* and it might not answer *"4"* — it might continue with *"What is 3 + 3? What is 4 + 4?"* because it thinks it is completing a math worksheet!

In [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=2572s), Karpathy demonstrates this live on the Llama 3.1 405B base model: it is an **internet document simulator** — it "dreams" realistic Wikipedia articles, forum threads, and code files, and can even be tricked into acting like an assistant via few-shot prompting, but turning it into a reliable, helpful conversational partner requires [Post-training and alignment](../04-post-training-and-alignment/README.md).

## Key ideas

- Minimizing next-token cross-entropy is mathematically equivalent to learning a probabilistic compressor of human text.
- Achieving ever-lower loss forces the network to internalize grammar, facts, code semantics, and multi-step reasoning.
- Pretraining yields a **base model** — a powerful internet document simulator, not yet a helpful chat assistant.

## Where this leads

- Next: [Web-scale datasets and data curation](02-web-scale-datasets-and-data-curation.md)
- Related: [Base models versus assistants](../04-post-training-and-alignment/01-base-models-versus-assistants.md)
