# Software 2.0 and the LLM OS

**Prerequisites:** [Open weights, LLaMA, and reasoning models](08-open-weights-llama-and-reasoning-models.md), [Tool use, RAG, and agents](../06-capabilities-limits-and-interpretability/03-tool-use-rag-and-agents.md)

Where do Large Language Models sit in the larger arc of computer science? Andrej Karpathy — drawing on his experience leading Tesla Autopilot vision and co-founding OpenAI — proposed two influential mental models that frame how software engineering itself is evolving: **Software 2.0** (2017, later extended to **Software 3.0**) and the **LLM OS** (2023).

```mermaid
flowchart LR
    S1["Software 1.0<br/>Explicit human code<br/>(C++, Python, SQL)"] --> S2["Software 2.0<br/>Neural network weights<br/>(Optimized by gradient descent on data)"]
    S2 --> S3["Software 3.0 (LLMs)<br/>Natural-language prompts & agents<br/>(English becomes a programming language)"]
```

## Software 1.0 → 2.0 → 3.0

- **Software 1.0:** humans write explicit step-by-step instructions in C, Python, or SQL. Deterministic, exact, fast — ideal for compilers, databases, and physics kernels.
- **Software 2.0** (Karpathy's 2017 essay): instead of writing rules, humans curate datasets and loss functions, and gradient descent writes the "program" as millions of neural network weights. At Tesla, Karpathy watched massive stacks of hand-written C++ perception heuristics get steadily eaten and replaced by neural networks.
- **Software 3.0 (LLMs):** with programmable, instruction-following LLMs, you often do not even need to train new weights — you "program" a general-purpose neural computer directly in **English** (prompts, system instructions, tool schemas, and verification harnesses), seamlessly orchestrating Software 1.0 tools (calculators, compilers, databases) underneath!

## The LLM OS

As Karpathy sketches in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2535s), we are watching an operating-system-like layer crystallize around LLMs:
- **CPU:** the LLM itself, executing serial reasoning steps.
- **RAM:** the finite context window holding active working memory.
- **Disk:** vector databases, filesystems, and external knowledge bases.
- **I/O & Peripherals:** browsers, terminals, Python interpreters, vision/audio streams, and APIs.
- **Proprietary vs. Open Ecosystems:** mirroring Windows/macOS (closed APIs like OpenAI, Anthropic, Google) alongside Linux (open weights like Llama, DeepSeek, Qwen).

Understanding every layer of this stack from first principles — from dot products and Shannon entropy up to FlashAttention, GRPO, and prompt injection — turns LLMs from a magical black box into an intelligible engineering medium.

## Key ideas

- Software 1.0 is hand-written code; Software 2.0 is learned neural weights; Software 3.0 programs general-purpose LLMs in natural language.
- The **LLM OS** frames the LLM as a reasoning CPU connected to working memory (context window), storage (RAG/files), and peripherals (tools).
- Mastering LLMs means combining Software 1.0 rigor (verification, tooling, systems) with Software 2.0/3.0 fluency.

## Where this leads

- Next: Explore the [Landmark papers and Karpathy lecture overviews](../08-key-works/README.md) and [Key pioneers](../09-people/README.md)
- Related: [Karpathy's Software 2.0 and LLM OS overview](../08-key-works/karpathy/software-2-and-llm-os.md)
