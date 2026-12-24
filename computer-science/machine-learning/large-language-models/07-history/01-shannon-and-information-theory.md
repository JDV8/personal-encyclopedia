# Shannon and information theory

**Prerequisites:** [Information theory, entropy, and cross-entropy](../../../foundations/05-information-theory-entropy-and-cross-entropy.md)

The story of Large Language Models begins in 1948 at Bell Telephone Laboratories, where electrical engineer and mathematician **Claude Shannon** published *"A Mathematical Theory of Communication."* Trying to understand how reliably messages could be sent over noisy telephone wires, Shannon defined the **bit**, invented **entropy**, and — almost as an aside — built the **very first statistical language models of English**!

```mermaid
timeline
    title From Shannon's Entropy to Neural Language Models
    1948 : Shannon publishes A Mathematical Theory of Communication
    1951 : Shannon estimates English entropy (~1.0–1.3 bits/char) using human guessing
    1980s : Statistical n-gram models power early speech recognition (IBM)
    2003 : Bengio replaces n-gram count tables with neural embeddings
    2017–2025 : Transformers minimize Shannon cross-entropy across trillions of tokens
```

## Shannon's 1948 paper and the "Shannon Game"

In Section 3 of his 1948 paper, Shannon demonstrated how English text could be approximated sequentially:
- **Zero-order:** random letters — *"XFOML RXKHRJFFJUJ"*
- **First-order (unigram):** match letter frequencies — *"OCRO HLI RGWR NMIELWIS EU"*
- **Second-order (bigram):** match pairs of letters — *"ON IE ANTSOUTINYS ARE T INCTORE"*
- **Third-order (trigram):** *"IN NO IST LAT WHEY CRATICT FROURE BIRS GROCID"*
- **Second-order word approximation:** *"THE HEAD AND IN FRONTAL ATTACK ON AN ENGLISH WRITER THAT THE CHARACTER OF THIS POINT IS THEREFORE ANOTHER METHOD..."*

Notice that Shannon invented the exact **bigram → trigram → word-level autoregressive sampling loop** that Andrej Karpathy opens `makemore` with 74 years later! In 1951 (*"Prediction and Entropy of Printed English"*), Shannon went even further: he had his wife Betty guess the next letter of a hidden book passage one character at a time (**the Shannon Game**), using human predictive accuracy to bound the true entropy of English at roughly **1.0 to 1.3 bits per character**.

Every time a modern GPU computes `F.cross_entropy` on a batch of web tokens, it is literally playing the Shannon Game at a scale of trillions of bits per second.

## Key ideas

- Claude Shannon (1948) founded information theory and introduced the first statistical n-gram language models of English.
- In 1951, Shannon framed language understanding directly as next-character prediction (the Shannon Game).
- Modern LLM pretraining is the direct mathematical descendant of Shannon's cross-entropy and compression theorems.

## Where this leads

- Next: [Turing and symbolic AI](02-turing-and-symbolic-ai.md)
- Related: [Claude Shannon profile](../09-people/claude-shannon.md), [Shannon (1948) overview](../08-key-works/papers/shannon-1948-mathematical-theory-of-communication.md)
