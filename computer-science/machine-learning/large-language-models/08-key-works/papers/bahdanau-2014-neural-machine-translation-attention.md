# Bahdanau, Cho & Bengio (2014): Neural Machine Translation with Attention

**Prerequisites:** [Recurrent networks, LSTMs, and WaveNet](../../../02-neural-networks/06-recurrent-networks-lstms-and-wavenet.md)

```mermaid
flowchart LR
    E["Bidirectional Encoder RNN<br/>Hidden states h₁, h₂, ..., h_T"] --> A["Soft Attention Alignment<br/>Weighted sum c_t = Σ α_{ti} h_i"]
    A --> D["Decoder RNN<br/>Emits translated word y_t"]
```

## Citation and context

- **Authors:** Dzmitry Bahdanau, Kyunghyun Cho, and Yoshua Bengio (Jacobs University & Université de Montréal)
- **Published:** ICLR 2015 (arXiv:1409.0473, *"Neural Machine Translation by Jointly Learning to Align and Translate"*)

Early Seq2Seq models compressed an entire source sentence into one fixed-length vector, causing translation quality to collapse on sentences longer than ~20 words.

## Core ideas and results

- Allowed the decoder at every output step to compute a differentiable **soft attention** distribution over *all* encoder hidden states, dynamically retrieving whichever source words were relevant right now.
- Eliminated the length degradation curve on WMT'14 English-to-French translation and produced human-interpretable word alignment heatmaps.

## Connections and reception

Introduced neural attention — the decisive mechanism that Vaswani et al. (2017) soon separated from recurrence to create the Transformer.

- See also: [Why attention replaced recurrence](../../02-the-transformer/01-why-attention-replaced-recurrence.md)
