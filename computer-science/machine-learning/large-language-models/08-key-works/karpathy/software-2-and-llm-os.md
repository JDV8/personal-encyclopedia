# Software 2.0 and the LLM OS

**Prerequisites:** [Software 2.0 and the LLM OS (history lesson)](../../07-history/09-software-2-and-the-llm-os.md)

- **Key works:** *"Software 2.0"* (Medium essay, November 2017) and *"LLM OS"* (talk/diagram in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2535s), November 2023)

```mermaid
flowchart TD
    S1["Software 1.0: Code written by humans"] --> S2["Software 2.0: Weights written by gradient descent"]
    S2 --> OS["LLM OS: General-purpose neural CPU + Context RAM + Tool Peripherals"]
```

## Core ideas

1. **Software 2.0 (2017):** Framed neural network weights not merely as a statistical "model" sitting inside a traditional app, but as a **new way of writing software** — where engineers curate datasets and loss functions and gradient descent compiles the program into floating-point matrices.
2. **The LLM OS (2023):** Extended that vision once LLMs gained tool use and large context windows: the LLM plays the role of a **CPU**, the context window plays **RAM**, files/RAG play **disk storage**, and browsers/interpreters play **peripherals** — creating a new computing stack parallel to the classic operating systems of the 1970s–1990s.

- Related lesson: [Software 2.0 and the LLM OS](../../07-history/09-software-2-and-the-llm-os.md)
