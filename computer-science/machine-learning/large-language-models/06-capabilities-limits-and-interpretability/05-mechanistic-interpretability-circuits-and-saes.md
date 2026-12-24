# Mechanistic interpretability, circuits, and SAEs

**Prerequisites:** [The residual stream and pre-norm blocks](../02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md), [Vectors and dot products](../../../foundations/01-vectors-and-dot-products.md)

We know every single line of code that *trains* an LLM, yet after billions of gradient updates, nobody knows directly what algorithm the trained weights actually learned. **Mechanistic interpretability** is the scientific effort to reverse-engineer trained neural networks — treating a Transformer's weights the way biologists treat a genome or programmers disassemble a compiled binary, aiming to map out the internal features and **circuits** that produce its behavior.

```mermaid
flowchart LR
    ACT["Dense MLP Activation Vector<br/>(d = 4,096 polysemantic neurons)"] --> ENC["Sparse Autoencoder (SAE)<br/>Projects to wider sparse space<br/>(e.g., 100,000+ monosemantic features)"]
    ENC --> F1["Feature #1402: 'Golden Gate Bridge'"]
    ENC --> F2["Feature #8831: 'SQL injection vulnerability'"]
    ENC --> F3["Feature #41902: 'Sycophantic agreement'"]
    F1 & F2 & F3 --> DEC["Reconstruct original activation<br/>(or clamp feature to steer behavior!)"]
```

## Polysemanticity and superposition

Early interpretability work tried looking at individual neurons inside an MLP and asking, *"What concept does Neuron #42 represent?"* Researchers quickly hit a puzzle: most individual neurons are **polysemantic** — Neuron #42 might fire for academic citations, *and* English dialogue, *and* HTTP requests, *and* Korean text!

Why? Remember the high-dimensional geometry fact from [Vectors and dot products](../../../foundations/01-vectors-and-dot-products.md): in a 4,096-dimensional space, you can pack **far more than 4,096 nearly-orthogonal directions**! Because any given token only activates a tiny fraction of all possible human concepts (concepts are **sparse**), the network packs tens or hundreds of thousands of features into 4,096 dimensions as overlapping linear directions — a phenomenon called **superposition** (Elhage et al., 2022). Individual neurons are merely arbitrary basis axes slicing across those superposed concepts.

## Sparse Autoencoders (SAEs) and feature steering

To untangle superposition, researchers (Bricken et al., 2023; Templeton et al., 2024; Gao et al., 2024) train a **Sparse Autoencoder (SAE)** on an LLM's internal activations:
1. Map the 4,096-dimensional activation vector *up* into a much wider latent space (say 100,000+ dimensions) with a strict **sparsity penalty** forcing only ~20–50 latents to fire per token.
2. Reconstruct the original 4,096-dimensional vector from those sparse latents.

Amazingly, those recovered sparse directions turn out to be richly **monosemantic** and human-interpretable — revealing dedicated internal features inside frontier models (like Anthropic's Claude 3 Sonnet and OpenAI's GPT-4) for specific cities, programming bugs, deception, sycophancy, and even the Golden Gate Bridge! Even more compellingly, artificially **clamping** (boosting or suppressing) a discovered feature during inference causally steers the model's output (e.g., turning Claude into "Golden Gate Claude," obsessed with the bridge).

Interpretability is still young and cannot yet fully audit every computation inside a 100B+ model, yet it provides tangible evidence that LLMs build structured internal world representations rather than merely memorizing surface n-grams.

## Key ideas

- Individual neurons in LLMs are usually **polysemantic** because networks pack far more concepts than dimensions via **superposition**.
- **Sparse Autoencoders (SAEs)** decompose dense activations into wider, sparse, human-interpretable **monosemantic features**.
- Clamping discovered features causally steers model outputs, offering a promising tool for safety auditing and debugging.

## Where this leads

- Next: [Benchmarks, evaluation, and contamination](06-benchmarks-evaluation-and-contamination.md)
- Related: [In-context learning and induction heads](01-in-context-learning-and-induction-heads.md)
