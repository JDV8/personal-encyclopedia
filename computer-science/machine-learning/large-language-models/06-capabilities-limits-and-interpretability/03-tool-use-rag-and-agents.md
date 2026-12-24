# Tool use, RAG, and agents

**Prerequisites:** [Hallucinations and knowledge boundaries](../04-post-training-and-alignment/03-hallucinations-and-knowledge-boundaries.md), [Chain-of-thought and test-time compute](02-chain-of-thought-and-test-time-compute.md)

An isolated LLM inside a chat box has glaring blind spots: its weights freeze at its pretraining knowledge cutoff, it cannot reliably multiply two 12-digit numbers in its head, and it cannot read your private files or run code. Yet once you connect an LLM to **external tools** — a web browser, a Python interpreter, a search database, a terminal — it stops being a passive text generator and becomes the core of an interactive software system.

```mermaid
flowchart LR
    U["User Goal"] --> LLM["LLM (Reasoning Core)"]
    LLM -->|"Emit structured tool call<br/>(e.g., python / web_search / bash)"| ENV["External Tool / Environment"]
    ENV -->|"Inject real observation<br/>back into Context Window"| LLM
    LLM -->|"Loop until goal complete"| OUT["Verified Final Output"]
```

## How tool calling actually works under the hood

Tool use is not magic — it is just **special tokens and a tiny harness loop** (as Karpathy walks through in [*Deep Dive into LLMs*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=5400s) and [*How I use LLMs*](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=1860s)):
1. Post-training teaches the model that when it needs up-to-date facts or exact arithmetic, it can emit a special structured call (such as `<|tool_call|>{"name": "python", "code": "17382 * 94811"}<|/tool_call|>`) and pause generation.
2. The outer host application catches that stop token, executes the Python code or web search in a real sandbox, and pastes the exact result back into the prompt (`<|tool_result|>1648004802<|/tool_result|>`).
3. Generation resumes with the verified fact sitting right inside the model's **working memory (context window)**!

## Retrieval-Augmented Generation (RAG)

When you want an LLM to answer questions over millions of private documents (company wikis, legal contracts, codebases) that cannot fit into one prompt or aren't in pretraining weights, **RAG** bridges the gap:
1. Chunk documents and embed them with an encoder model into a **vector database** (often paired with keyword BM25 search).
2. At query time, retrieve the top-`k` most relevant chunks.
3. Paste those chunks into the LLM's context window and instruct it to ground its answer strictly in the retrieved evidence.

## Agents and Karpathy's "LLM OS"

Wrap tool use in a loop — **observe → think → act → observe error → revise** — and you get an **AI agent** (such as coding agents that edit files, run test suites, read stack traces, and iterate until tests pass).

In [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2535s), Andrej Karpathy coined the **LLM OS** analogy:
- The **LLM** acts as the **CPU** (the general-purpose reasoning kernel).
- The **context window** acts as **RAM** (fast, finite working memory).
- **Vector databases / filesystems** act as the **hard disk**.
- **Web browsers, Python interpreters, and APIs** act as **peripheral devices**.

## Key ideas

- Tool calling uses special tokens to pause generation, invoke external software (search, Python, APIs), and inject exact results into the model's context window.
- RAG retrieves relevant external documents into working memory, grounding answers without retraining weights.
- Agents place an LLM in a multi-step observe-think-act loop; Karpathy's **LLM OS** frames the LLM as a CPU orchestrating RAM (context), disk (RAG/files), and peripherals (tools).

## Where this leads

- Next: [Calibration, confabulation, and limits](04-calibration-confabulation-and-limits.md)
- Related: [Software 2.0 and the LLM OS](../07-history/09-software-2-and-the-llm-os.md)
