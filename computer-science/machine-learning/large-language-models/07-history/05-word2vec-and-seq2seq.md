# Word2Vec and Seq2Seq

**Prerequisites:** [Backpropagation and the deep learning resurgence](04-backpropagation-and-deep-learning-resurgence.md), [Recurrent networks, LSTMs, and WaveNet](../../02-neural-networks/06-recurrent-networks-lstms-and-wavenet.md)

Between 2013 and 2016, three breakthroughs transformed Natural Language Processing (NLP) from brittle linguistic pipelines into end-to-end neural systems — and accidentally invented the exact mechanism (**attention**) that would soon swallow the entire architecture!

```mermaid
flowchart LR
    W["2013: Word2Vec<br/>Dense word embeddings<br/>(king - man + woman = queen)"] --> S["2014: Seq2Seq<br/>Encoder LSTM → fixed vector → Decoder LSTM"]
    S --> B["2014: Bahdanau Attention<br/>Decoder looks directly back at ALL encoder states!"]
    B --> T["2017: Transformer<br/>Keep attention, delete the RNN!"]
```

## Word2Vec (2013): meaning as geometry

Building on Bengio (2003), **Tomas Mikolov** and colleagues at Google released **Word2Vec** (Skip-gram & CBOW), showing how to train dense word vectors across *billions* of words in hours on a single machine. The famous linear analogies (`king - man + woman ≈ queen`) convinced the NLP community that continuous vector spaces could capture rich semantic structure purely from unlabeled text.

## Seq2Seq (2014): mapping sequences to sequences

In 2014, **Ilya Sutskever**, Oriol Vinyals, and Quoc Le (Google) alongside Kyunghyun Cho et al. (Bengio's lab) introduced **Sequence-to-Sequence (Seq2Seq)** learning: feed a French sentence into an **Encoder LSTM** to compress it into a single final hidden vector, then feed that vector into a **Decoder LSTM** to emit the English translation word by word.

## Bahdanau Attention (2014): breaking the bottleneck

Compressing an entire 50-word paragraph into one fixed vector worked poorly on long sentences. Later in 2014, **Dzmitry Bahdanau, Kyunghyun Cho, and Yoshua Bengio** added **soft attention**: at every output word, the decoder computes a weighted relevance score over *every* encoder hidden state so it can dynamically focus on whichever source words it is translating right now! Google Translate switched to Neural Machine Translation (LSTM + attention) in 2016 — and researchers immediately began wondering: *if attention is doing the heavy lifting, do we even need the slow sequential LSTM underneath it?*

## Key ideas

- Word2Vec (2013) popularized dense, geometry-rich word embeddings learned from massive unlabeled text.
- Seq2Seq (2014) demonstrated end-to-end neural translation using Encoder-Decoder LSTMs.
- Bahdanau et al. (2014) invented neural attention to eliminate Seq2Seq's fixed-vector bottleneck, paving the road straight to the Transformer.

## Where this leads

- Next: [Attention Is All You Need](06-attention-is-all-you-need.md)
- Related: [Word2Vec (2013) overview](../08-key-works/papers/mikolov-2013-word2vec.md), [Bahdanau Attention (2014) overview](../08-key-works/papers/bahdanau-2014-neural-machine-translation-attention.md)
