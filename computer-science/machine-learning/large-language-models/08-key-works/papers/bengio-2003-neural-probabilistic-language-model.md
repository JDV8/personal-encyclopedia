# Bengio et al. (2003): A Neural Probabilistic Language Model

**Prerequisites:** [N-grams and neural language models](../../../02-neural-networks/05-n-grams-and-neural-language-models.md)

```mermaid
flowchart LR
    W["Context words w_{t-n+1}..w_{t-1}"] --> C["Shared Embedding Matrix C"]
    C --> MLP["Concatenate → Hidden tanh Layer"]
    MLP --> SM["Softmax over Vocabulary V"]
```

## Citation and context

- **Authors:** Yoshua Bengio, Réjean Ducharme, Pascal Vincent, and Christian Jauvin (Université de Montréal)
- **Published:** *Journal of Machine Learning Research (JMLR)*, Vol. 3, pp. 1137–1155, 2003 (earlier NeurIPS 2000 workshop)

Classical statistical NLP relied on n-gram count tables with smoothing, which suffered catastrophically from the **curse of dimensionality**: unseen word combinations received zero counts.

## Core ideas and results

- Jointly learned a continuous **distributed feature vector (embedding)** for every word alongside a neural network predicting the next word's probability.
- Because semantically similar words map to nearby vectors, the smooth network generalizes automatically to unseen sentences (e.g., transferring knowledge from *"the cat is walking in the bedroom"* to *"a dog was running in a room"*).
- Beat state-of-the-art interpolated trigram models on the Brown and AP News corpora by 20–35% in perplexity.

## Connections and reception

Direct ancestor of Word2Vec, GPT, and Llama; Andrej Karpathy implements this exact paper line-by-line in [*Building makemore Part 2: MLP*](https://www.youtube.com/watch?v=TCH_1BHY58I).

- See also: [Yoshua Bengio](../../09-people/yoshua-bengio.md), [Karpathy's makemore](../karpathy/makemore.md)
