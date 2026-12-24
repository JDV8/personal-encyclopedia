# How I use LLMs

**Prerequisites:** [Deep Dive into LLMs like ChatGPT](deep-dive-into-llms-like-chatgpt.md)

- **YouTube lecture:** [*How I use LLMs*](https://www.youtube.com/watch?v=EWvNQjAaOHw) (February 27, 2025 · 2h 11m)

```mermaid
flowchart LR
    M["Match Task to Model"] --> S1["Fast Standard Models<br/>(Quick lookups, drafting)"]
    M --> S2["Thinking / Reasoning Models<br/>(Hard math, architecture, debugging)"]
    M --> T["Tool-Augmented Workflows<br/>Search · Deep Research · Python · Code Editors · Audio/Vision"]
```

## Key chapters and practical mental models

- **What happens inside a chat window** ([00:02:54](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=174s)): reminds users that every chat thread is a growing **context window** — start fresh chats when switching topics so stale context does not pollute attention!
- **When to use thinking models** ([00:22:54](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=1374s)): reserve slower, pricier RL-trained reasoning models for genuinely hard logic, coding, and math rather than trivial fact lookups.
- **Tools & grounding** ([00:31:00–01:14:02](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=1860s)): demonstrates web search, Deep Research reports, uploading primary documents directly into context (moving facts from blurry weight memory into exact working memory!), Python code interpreters for calculation/plots, and AI coding editors (Cursor).
- **Multimodality & memory** ([01:22:28–01:58:38](https://www.youtube.com/watch?v=EWvNQjAaOHw&t=4948s)): contrasts audio transcription pipelines vs. native speech-to-speech models, NotebookLM audio overviews, vision/OCR, and custom instructions/memory.

- Related lesson: [Tool use, RAG, and agents](../../06-capabilities-limits-and-interpretability/03-tool-use-rag-and-agents.md)
