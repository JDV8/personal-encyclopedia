# Intro to Large Language Models (1hr Talk)

**Prerequisites:** None — an accessible big-picture overview.

- **YouTube lecture:** [*[1hr Talk] Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g) (November 23, 2023 · 1h 00m)

```mermaid
flowchart TD
    T["Intro to LLMs (1hr Talk)"] --> F1["Two Files: Parameters (140 GB) + run.c (500 lines)"]
    T --> F2["Pretraining = Lossy Zip File of the Internet"]
    T --> F3["LLM OS: CPU (LLM) + RAM (Context) + Disk (RAG) + Tools"]
    T --> F4["Security: Jailbreaks, Prompt Injection, Data Poisoning"]
```

## Key chapters and mental models

- **The two-file demystification** ([00:00:20](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=20s)): strips away all hype by noting that Llama 2 70B is literally just two files on disk — a 140 GB binary blob of floats and ~500 lines of C with zero dependencies.
- **Lossy compression & "LLM dreams"** ([00:04:17–00:11:22](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=257s)): frames pretraining as ~100× lossy compression of 10 TB of web text and explains why base models "dream" realistic internet documents.
- **System 1 vs. System 2 & AlphaGo** ([00:35:00–00:40:45](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2100s)): presciently predicts (a year before o1 and DeepSeek-R1!) that LLMs need an AlphaGo-style RL self-improvement loop to move from System 1 intuition to System 2 deliberation.
- **The LLM OS** ([00:42:15](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2535s)) and **LLM Security** ([00:45:43–00:59:23](https://www.youtube.com/watch?v=zjkBMFhNj_g&t=2743s)): introduces the OS analogy and clearly illustrates jailbreaks (Base64/roleplay), prompt injections (hidden text on web pages), and data poisoning backdoors.

- Related lessons: [Software 2.0 and the LLM OS](../../07-history/09-software-2-and-the-llm-os.md), [Calibration, confabulation, and limits](../../06-capabilities-limits-and-interpretability/04-calibration-confabulation-and-limits.md)
