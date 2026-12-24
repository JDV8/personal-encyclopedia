# Hallucinations and knowledge boundaries

**Prerequisites:** [Supervised fine-tuning and chat templates](02-supervised-fine-tuning-and-chat-templates.md)

Ask an early SFT model *"Who is Orson Kovacs?"* (a completely invented person) and it will smoothly invent a biography, birth year, and list of published books in confident, authoritative prose. Why do LLMs **hallucinate** (confabulate) so naturally? As Andrej Karpathy explains in [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=4832s), hallucinations are not a random glitch — they are a **direct consequence of how SFT trains the model**.

```mermaid
flowchart TD
    SFT["SFT Training Data:<br/>Every question has a confident,<br/>factual-sounding answer"] --> B["Model learns style: 'Always sound confident!'"]
    Q["User asks about obscure or invented entity"] --> B
    B --> H["Model guesses statistically plausible<br/>continuation → Hallucination!"]
    FIX["Fixes:<br/>1. Probe model's own knowledge & train 'I don't know'<br/>2. Give model Web Search / RAG tools"] -.-> H
```

## Why SFT accidentally rewards bluffing

During SFT, almost every example in the dataset shows a User asking a factual question and an Assistant answering smoothly and authoritatively. The model never sees what it feels like inside its own neural activations to *not know* something — it only learns that the statistically right assistant persona always emits a confident answer! So when asked about something missing from or fuzzy inside its weights, it simply continues the confident assistant pattern using plausible-sounding tokens.

## Karpathy's distinction: vague weight memory vs. working memory

To understand what an LLM actually knows reliably, Karpathy draws a razor-sharp analogy ([01:20:32](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=4832s)):

- **Knowledge in the weights (Parameters):** like a human's **vague long-term recollection** of a book read a month ago. Common, frequently repeated facts ("capital of France") are sharp and solid; obscure facts seen once during pretraining are blurry and easily confabulated.
- **Knowledge in the context window (Tokens):** like **working memory** — having the actual page open right in front of your eyes. Because self-attention can attend directly to every token in the prompt, information placed in the context window is retrieved with vastly higher fidelity!

## Teaching a model its own knowledge boundaries

How do modern labs (such as Meta's Llama 3.1 post-training recipe, which Karpathy walks through at [01:26:00](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=5160s)) dramatically reduce hallucinations?

1. **Interrogating the model's own knowledge:** Take thousands of factual questions (e.g., from Wikipedia), ask the base/SFT model multiple times to check whether *this specific model* actually knows the answer. For questions where the model consistently fails, add SFT training examples where the target answer is explicitly **"I don't know / I don't have reliable information about that."** This teaches the model to link its internal uncertainty activations to honest abstention!
2. **Tool use (Web Search & RAG):** Even better than abstaining, teach the model special tool tokens (e.g., `<|search|>Orson Kovacs<|/search|>`) so when it detects uncertainty or needs fresh facts, it fetches real documents into its **working memory (context window)** before answering.

## Key ideas

- SFT inadvertently trains models to bluff confidently because training demonstrations almost always provide authoritative answers.
- Model weights act like vague long-term memory, whereas the context window acts like sharp working memory.
- Reducing hallucinations requires calibrating models to their own knowledge boundaries (training honest "I don't know" responses) and equipping them with search/retrieval tools.

## Where this leads

- Next: [Reward models and human preferences](04-reward-models-and-human-preferences.md)
- Related: [Tool use, RAG, and agents](../06-capabilities-limits-and-interpretability/03-tool-use-rag-and-agents.md), [Calibration, confabulation, and limits](../06-capabilities-limits-and-interpretability/04-calibration-confabulation-and-limits.md)
