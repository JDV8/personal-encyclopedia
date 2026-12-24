# Capabilities, limits, and interpretability

Once an LLM is pretrained, post-trained, and deployed, it exhibits surprising emergent capabilities — learning new tasks directly from a few examples in the prompt, solving hard problems by "thinking out loud," and orchestrating external tools — alongside striking failure modes like confabulation, jagged intelligence, and benchmark overfitting. This section examines *how* those capabilities arise inside the weights, where the hard limits lie, how researchers peer inside the black box, and how to read AI benchmark claims critically.

**Prerequisites:** [Post-training and alignment](../04-post-training-and-alignment/README.md) and [Inference and systems](../05-inference-and-systems/README.md).

## Suggested reading order

Read lessons 01 through 06 in order: in-context learning and induction heads, chain-of-thought and test-time compute, tool use/RAG/agents, calibration and jagged intelligence, mechanistic interpretability (circuits, superposition, SAEs), and finally benchmarks, evaluation, and contamination (cross-linked to our [reading scientific research](../../../../science/research-methods/reading-research/README.md) course).

## Contents

1. [In-context learning and induction heads](01-in-context-learning-and-induction-heads.md) — how frozen weights learn on the fly from prompt examples, and the two-layer attention circuit (induction heads) that powers pattern completion.
2. [Chain-of-thought and test-time compute](02-chain-of-thought-and-test-time-compute.md) — why "models need tokens to think" (Karpathy), System 1 vs. System 2 computation, and scaling compute at inference time.
3. [Tool use, RAG, and agents](03-tool-use-rag-and-agents.md) — giving LLMs calculators, Python interpreters, web search, Retrieval-Augmented Generation, agentic loops, and Karpathy's "LLM OS" framing.
4. [Calibration, confabulation, and limits](04-calibration-confabulation-and-limits.md) — Karpathy's "jagged intelligence," reversal curse, sycophancy, prompt injection, and why LLMs lack a built-in truth verifier.
5. [Mechanistic interpretability, circuits, and SAEs](05-mechanistic-interpretability-circuits-and-saes.md) — reverse-engineering neural networks: polysemantic neurons, superposition, and Sparse Autoencoders (SAEs) uncovering human-interpretable features.
6. [Benchmarks, evaluation, and contamination](06-benchmarks-evaluation-and-contamination.md) — MMLU, GSM8K, SWE-bench, Chatbot Arena (Elo), benchmark saturation, train-test contamination, and reading lab claims with scientific skepticism.

## Key studies & sources

- Catherine Olsson et al. (Anthropic, 2022), *"In-context Learning and Induction Heads"* — identified the two-layer attention circuit driving abrupt jumps in in-context learning.
- Jason Wei et al. (Google Research, 2022), *"Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"*.
- Nelson Elhage et al. (Anthropic, 2022), *"Toy Models of Superposition"* and Templeton et al. (Anthropic, 2024), *"Scaling Monosemanticity"* — foundational mechanistic interpretability work on superposition and sparse autoencoders.
- Carlos E. Jimenez et al. (Princeton, 2024), *"SWE-bench: Can Language Models Resolve Real-World GitHub Issues?"* — shift toward realistic, execution-verified benchmarks.

## References & further reading

- Andrej Karpathy, [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI) and [*How I use LLMs*](https://www.youtube.com/watch?v=EWvNQjAaOHw) (Beginner). Concrete, grounded demonstrations of jagged intelligence, thinking tokens, tool use, and practical LLM strengths and failure modes.
- Chris Olah et al., *Transformer Circuits Thread* (https://transformer-circuits.pub/) (Intermediate–Advanced). The primary open research venue for mechanistic interpretability.
- See also [Reading scientific research](../../../../science/research-methods/reading-research/README.md) in the science branch for evaluating benchmark methodology, confounding, and conflicts of interest.
