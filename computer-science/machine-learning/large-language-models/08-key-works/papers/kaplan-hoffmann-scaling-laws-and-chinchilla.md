# Kaplan (2020) & Hoffmann (2022): Scaling Laws and Chinchilla

**Prerequisites:** [Scaling laws: Kaplan and Chinchilla](../../03-pretraining/03-scaling-laws-kaplan-and-chinchilla.md)

```mermaid
flowchart LR
    K["Kaplan et al. (OpenAI, 2020)<br/>Smooth power-law loss vs. N, D, C<br/>Favored huge N"] --> CH["Hoffmann et al. (DeepMind, 2022)<br/>Chinchilla: D ≈ 20 × N<br/>70B/1.4T beat 280B/300B Gopher"]
```

## Citation and context

- **Kaplan et al. (OpenAI, 2020):** *"Scaling Laws for Neural Language Models"* (arXiv:2001.08361)
- **Hoffmann et al. (Google DeepMind, 2022):** *"Training Compute-Optimal Large Language Models"* (NeurIPS 2022, arXiv:2203.15556)

Training a 100B+ model costs millions of dollars; labs needed predictive quantitative laws to choose model size `N` and dataset size `D` before launching.

## Core ideas and results

- **Kaplan (2020)** showed that validation cross-entropy loss follows clean power laws over seven orders of magnitude in compute, parameters, and data.
- **Chinchilla (2022)** corrected Kaplan's fixed-schedule bias, proving that for a fixed training compute budget `C ≈ 6ND`, parameters and tokens should scale **equally** at roughly **20 tokens per parameter**. Their 70B Chinchilla model (1.4T tokens) handily beat 280B Gopher (300B tokens) at equal training compute while being 4× cheaper to serve!

## Connections and reception

Turned LLM pretraining from guesswork into predictable quantitative engineering — and prompted the subsequent "over-training" wave (LLaMA) optimizing for inference cost.

- See also: [LLaMA (2023)](touvron-2023-llama.md)
