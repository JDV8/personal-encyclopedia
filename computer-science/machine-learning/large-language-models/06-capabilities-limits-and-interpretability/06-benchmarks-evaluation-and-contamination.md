# Benchmarks, evaluation, and contamination

**Prerequisites:** [Generalization, overfitting, and regularization](../../01-learning-from-data/06-generalization-overfitting-and-regularization.md), [Calibration, confabulation, and limits](04-calibration-confabulation-and-limits.md)

Every time a lab releases a new LLM, the announcement opens with a bar chart showing their model winning by 2–5% on half a dozen benchmarks. Yet as we explore across the [Reading scientific research](../../../../science/research-methods/reading-research/README.md) course, **a benchmark number is only as trustworthy as the measurement behind it**. Evaluating LLMs accurately has become one of the hardest open problems in AI.

```mermaid
flowchart TD
    B["How LLMs Are Evaluated"] --> S["Static Knowledge / Math Suites<br/>MMLU, GSM8K, MATH, GPQA<br/>(Risk: saturation & contamination)"]
    B --> E["Execution-Verified Tasks<br/>HumanEval, LiveCodeBench, SWE-bench<br/>(Graded by real unit tests)"]
    B --> H["Blind Human Pairwise Preference<br/>Chatbot Arena / LMArena (Elo)<br/>(Risk: style, length & verbosity bias)"]
```

## The major benchmark families

- **Multiple-choice & short-answer suites:** **MMLU** (57 academic subjects), **GSM8K** (grade-school math), **MATH** (competition math), **GPQA Diamond** (PhD-level science). Easy to grade automatically, but static public datasets saturate quickly (hitting 90%+) as models scale.
- **Execution-verified coding & agent benchmarks:** **HumanEval**, **LiveCodeBench** (continuously refreshed with brand-new competition problems), and **SWE-bench Verified** (resolving real GitHub issues inside Dockerized repositories). Harder to fake because real test suites must pass.
- **Blind human arenas:** **Chatbot Arena (LMArena)** pits two anonymous models head-to-head on real user prompts and computes chess-style **Elo ratings**. Great for capturing real-world helpfulness, yet susceptible to **style bias** (human voters consistently over-reward longer, markdown-formatted, friendly responses even when factual accuracy is identical!).

## Contamination and Goodhart's Law

The single biggest threat to static benchmarks is **data contamination**: when benchmark questions (or close paraphrases of them) leak into the trillions of tokens scraped from the public internet during pretraining or post-training! A contaminated model scores 95% by **memorizing the answer key** rather than generalizing — then collapses on a freshly written variant of the exact same problem.

When reading any model lab's release chart, apply the same critical habits taught in [Reading scientific research](../../../../science/research-methods/reading-research/README.md):
1. **Check independence:** commercial and open labs have strong financial incentives to cherry-pick favorable prompts, decoding settings, or benchmark subsets (see [Funding and conflicts of interest](../../../../science/research-methods/reading-research/08-funding-and-conflicts/README.md)).
2. **Prefer held-out, continuously refreshed, or private evaluations** (like LiveCodeBench, FrontierMath, or your own domain-specific eval suite).
3. **Inspect failure modes directly:** as Karpathy demonstrates in [*How I use LLMs*](https://www.youtube.com/watch?v=EWvNQjAaOHw), running your own real daily tasks ("vibe checks" plus personal test prompts) often reveals strengths and regressions far faster than aggregate leaderboards.

## Key ideas

- LLM evaluations span static Q&A suites (MMLU, GPQA), execution-verified engineering tasks (SWE-bench), and blind human arenas (Chatbot Arena).
- Static benchmarks suffer from saturation and **train-test contamination** when web crawls absorb public test sets.
- Blind human ratings suffer from style and verbosity bias; lab-reported charts carry inherent conflicts of interest and should be cross-checked against independent and private evaluations.

## Where this leads

- Next: [Shannon and information theory](../07-history/01-shannon-and-information-theory.md) in [History](../07-history/README.md)
- Related: [Reading scientific research](../../../../science/research-methods/reading-research/README.md) and [Conflicts of interest](../../../../science/research-methods/reading-research/08-funding-and-conflicts/README.md) in the science branch
