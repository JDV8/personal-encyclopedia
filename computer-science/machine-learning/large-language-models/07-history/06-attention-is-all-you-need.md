# Attention Is All You Need

**Prerequisites:** [Word2Vec and Seq2Seq](05-word2vec-and-seq2seq.md), [The Transformer](../02-the-transformer/README.md)

In June 2017, eight researchers at Google Brain and Google Research — **Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin** — posted a 15-page paper to arXiv with a bold, playful title: ***"Attention Is All You Need."***

```mermaid
flowchart TD
    P["Attention Is All You Need (June 2017)<br/>Original task: English ↔ German / French translation"] --> B["2018: BERT (Google)<br/>Encoder-only bidirectional pretraining"]
    P --> G["2018: GPT-1 (OpenAI)<br/>Decoder-only generative pretraining"]
    P --> T["2019: T5 (Google)<br/>Text-to-text encoder-decoder"]
    P --> M["2020+: Vision (ViT), Audio (Whisper),<br/>Biology (AlphaFold 2), & Frontier LLMs"]
```

## What made 2017 a watershed moment

The paper did not merely tweak an LSTM — it **eliminated recurrence and convolutions completely**, building a pure stack of Multi-Head Self-Attention, Position-Wise Feed-Forward networks, Residual Connections, LayerNorm, and Positional Encodings.

On the WMT 2014 English-to-German and English-to-French translation benchmarks, the Transformer not only set new state-of-the-art BLEU scores — it trained in a **small fraction of the GPU hours** required by recurrent competitors because every token in a batch multiplied in parallel on GPUs!

## Beyond translation: a universal architecture

Even the authors initially framed the Transformer as a better machine-translation model. Within three years, researchers realized that self-attention was a **universal, general-purpose differentiable computer over sequences of tokens** — whether those tokens are subwords of text (GPT, BERT), patches of images (Vision Transformer, ViT), audio frames (Whisper), or amino acids (AlphaFold 2). Nearly every one of the eight authors went on to found or lead major AI labs and startups (Character.ai, Cohere, Adept, Essential AI, Sakana AI, NEAR), and the paper became one of the most cited computer science works in history.

## Key ideas

- *Attention Is All You Need* (2017) introduced the Transformer, replacing recurrence with parallel multi-head self-attention.
- Its massive GPU training parallelism made internet-scale pretraining physically feasible.
- Within a few years, the Transformer unified NLP, vision, audio, and scientific modeling under a single architecture.

## Where this leads

- Next: [The GPT lineage and scaling](07-the-gpt-lineage-and-scaling.md)
- Related: [Vaswani et al. (2017) paper overview](../08-key-works/papers/vaswani-2017-attention-is-all-you-need.md), [Ashish Vaswani and the Transformer authors](../09-people/ashish-vaswani-and-transformer-authors.md)
