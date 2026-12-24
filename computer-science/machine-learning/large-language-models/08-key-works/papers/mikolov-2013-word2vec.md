# Mikolov et al. (2013): Word2Vec

**Prerequisites:** [Embeddings and representation learning](../../../02-neural-networks/07-embeddings-and-representation-learning.md)

```mermaid
flowchart LR
    subgraph CBOW["CBOW"]
      C1["Context words"] --> T1["Predict center word"]
    end
    subgraph SG["Skip-Gram"]
      T2["Center word"] --> C2["Predict surrounding context words"]
    end
```

## Citation and context

- **Authors:** Tomas Mikolov, Kai Chen, Greg Corrado, and Jeffrey Dean (Google)
- **Published:** arXiv:1301.3781 & NeurIPS 2013 (*"Efficient Estimation of Word Representations in Vector Space"* and *"Distributed Representations of Words and Phrases"*)

Earlier neural language models like Bengio (2003) were slow to train on huge corpora because of their hidden nonlinear layers and full softmax over large vocabularies.

## Core ideas and results

- Stripped away the hidden nonlinear layer to create ultra-fast log-linear models (**CBOW** and **Skip-Gram**) trained with **Negative Sampling**, scaling to billions of words in hours on CPUs.
- Revealed striking linear algebraic regularities in learned vector space: `vec("King") - vec("Man") + vec("Woman") ≈ vec("Queen")`, plus country-capital and verb-tense offsets.

## Connections and reception

Became the standard building block of mid-2010s NLP before being superseded by contextual Transformer embeddings (BERT, GPT).

- See also: [Word2Vec and Seq2Seq](../../07-history/05-word2vec-and-seq2seq.md)
