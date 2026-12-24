# Chain-of-thought and test-time compute

**Prerequisites:** [Autoregressive generation](../05-inference-and-systems/01-autoregressive-generation.md), [Verifiable rewards, GRPO, and reasoning models](../04-post-training-and-alignment/07-verifiable-rewards-grpo-and-reasoning-models.md)

A Transformer has a fixed number of layers `L` (say 80). That means **every single token it emits receives a fixed, finite amount of serial computation** — 80 layers of attention and MLP, no more and no less. Asking an LLM to solve a 5-step algebra problem and immediately output the final number on token #1 is like asking a human to multiply two 4-digit numbers in their head in half a second without scratch paper!

```mermaid
flowchart LR
    subgraph Direct["Direct Answer (1 Forward Pass)"]
      Q1["Hard Problem"] --> P1["80 layers"] --> A1["Immediate guess<br/>(Often wrong!)"]
    end
    subgraph CoT["Chain-of-Thought (N Forward Passes)"]
      Q2["Hard Problem"] --> T1["Token 1 (80L)"] --> T2["Token 2 (80L)"] --> TN["... Token 500 (80L)<br/>Scratchpad + self-checks"] --> A2["Verified Answer"]
    end
```

## "Models need tokens to think"

At [01:46:56 of *Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=6416s), Andrej Karpathy illustrates this hardware truth vividly: if you compare two SFT training examples for the same word problem — one that puts the final answer *first* and explains afterward, versus one that works out intermediate steps *first* and puts the final answer *last* — the first example teaches the model to guess blindly, while the second lets the model spread the calculation across dozens of sequential forward passes!

Because every emitted token is written into the context window and attended to by all subsequent tokens, **Chain-of-Thought (CoT)** turns the output token stream itself into an external **working scratchpad** — lifting a finite-depth Transformer into a far more expressive serial computer (theoretically Turing-complete given unbounded scratchpad tokens!).

## System 1 vs. System 2 and test-time compute scaling

Drawing on Daniel Kahneman's *Thinking, Fast and Slow* (as Karpathy discusses in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2100s) and [*How I use LLMs*](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=1374s)):
- **Standard LLMs** behave like **System 1**: fast, instinctive, intuitive token-by-token generation at fixed compute per query.
- **Reasoning models** (OpenAI o1/o3, DeepSeek-R1, Claude extended thinking) introduce **System 2**: deliberate **test-time compute scaling** — spending hundreds or thousands of hidden or visible thinking tokens exploring hypotheses, checking edge cases, and backtracking before committing to a final response!

This unlocked a brand-new scaling axis: alongside scaling **pretraining compute** (bigger models, more tokens), labs can now scale **test-time compute** — letting a model think longer on genuinely hard math, coding, or science problems while answering trivial questions instantly.

## Key ideas

- Because a Transformer has fixed depth, emitting an answer on the first token strictly limits serial computation.
- Chain-of-thought uses generated tokens as an external working memory scratchpad, spreading hard computation across many forward passes.
- Test-time compute scaling (reasoning models trained with RLVR) trades extra inference tokens for dramatically higher accuracy on complex multi-step problems.

## Where this leads

- Next: [Tool use, RAG, and agents](03-tool-use-rag-and-agents.md)
- Related: [Verifiable rewards, GRPO, and reasoning models](../04-post-training-and-alignment/07-verifiable-rewards-grpo-and-reasoning-models.md)
