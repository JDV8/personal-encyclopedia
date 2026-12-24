# Ashish Vaswani and the Transformer authors

**Prerequisites:** [Attention Is All You Need](../07-history/06-attention-is-all-you-need.md)

```mermaid
flowchart TD
    P["Attention Is All You Need (2017)<br/>8 Equal-Contribution Authors at Google"]
    P --> A1["Ashish Vaswani & Niki Parmar<br/>(Essential AI)"]
    P --> A2["Noam Shazeer<br/>(SwiGLU, MQA, MoE; Character.ai → Google)"]
    P --> A3["Jakob Uszkoreit<br/>(Inceptive; originated self-attention idea)"]
    P --> A4["Llion Jones<br/>(Sakana AI; coined 'Transformer')"]
    P --> A5["Aidan N. Gomez<br/>(Cohere)"]
    P --> A6["Łukasz Kaiser<br/>(OpenAI o1/reasoning)"]
    P --> A7["Illia Polosukhin<br/>(NEAR Protocol)"]
```

## The eight co-authors

In June 2017, eight researchers at Google Brain and Google Research — **Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, and Illia Polosukhin** — co-authored *"Attention Is All You Need"* with equal contribution notes.

## Why their collaboration mattered

Each author brought a distinct piece: Jakob Uszkoreit pushed the radical idea of replacing recurrence entirely with self-attention; Ashish Vaswani, Niki Parmar, and Łukasz Kaiser drove architecture design and tensor-to-tensor engineering; Noam Shazeer designed scaled dot-product and multi-head attention (and later invented **SwiGLU**, **Multi-Query Attention**, and sparse **MoE**); Llion Jones named the architecture "Transformer"; Aidan Gomez and Illia Polosukhin implemented and scaled the experiments. Remarkably, almost every co-author went on to found or lead a major AI lab, shaping the decade that followed.

## Connections

- Key work: [Vaswani et al. (2017) overview](../08-key-works/papers/vaswani-2017-attention-is-all-you-need.md)
