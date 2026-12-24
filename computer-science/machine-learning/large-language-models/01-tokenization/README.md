# Tokenization

Before a single matrix multiplication runs inside a Large Language Model, raw text must be converted into a sequence of integers called **tokens**. As Andrej Karpathy emphasizes in [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE), tokenization is a completely separate preprocessing stage with its own training algorithm and vocabulary — and it is the root cause of a surprising number of weird LLM failure modes, from spelling errors and arithmetic glitches to Python indentation bugs.

**Prerequisites:** [Embeddings and representation learning](../../02-neural-networks/07-embeddings-and-representation-learning.md), [Information theory, entropy, and cross-entropy](../../../foundations/05-information-theory-entropy-and-cross-entropy.md).

## Suggested reading order

Read lessons 01 through 05 in sequence: why we cannot feed raw characters or whole words directly, how UTF-8 encodes Unicode text into bytes, how Byte Pair Encoding (BPE) compresses bytes into subword tokens from scratch, how vocabulary size trades off sequence length against embedding cost, and why tokenizer quirks explain famous LLM failure modes.

## Contents

1. [From text to numbers](01-from-text-to-numbers.md) — character-level vs. word-level vs. subword tokenization, and why tokenization is an independent translation layer outside the Transformer.
2. [UTF-8 and byte-level encoding](02-utf8-and-byte-level-encoding.md) — Unicode code points, why UTF-8 beats UTF-16/UTF-32 as a base alphabet, and how byte-level fallback eliminates unknown tokens forever.
3. [Byte Pair Encoding from scratch](03-byte-pair-encoding-from-scratch.md) — iterative pair-merging, encoding and decoding, regex pre-tokenization (GPT-2/GPT-4), special tokens, SentencePiece vs. `tiktoken`, and Karpathy's `minbpe`.
4. [Vocabulary size and compression tradeoffs](04-vocabulary-size-and-compression-tradeoffs.md) — how vocabulary size affects sequence length, attention cost, embedding matrix size, multilingual fairness, and hardware alignment (50,257 vs. 50,304).
5. [Tokenizer failure modes and quirks](05-tokenizer-failure-modes-and-quirks.md) — why LLMs struggle with spelling ("strawberry"), reversing strings, arithmetic, trailing spaces, JSON vs. YAML, and glitch tokens like `SolidGoldMagikarp`.

## References & further reading

- Andrej Karpathy, [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE) (Beginner–Intermediate). Two-hour end-to-end walkthrough of UTF-8, BPE, `tiktoken`, SentencePiece, and tokenizer quirks, paired with the `minbpe` repo.
- Rico Sennrich, Barry Haddow, and Alexandra Birch, *"Neural Machine Translation of Rare Words with Subword Units"*, ACL 2016 (Intermediate). The paper that adapted Byte Pair Encoding from compression into neural NLP.
- Alec Radford et al., *"Language Models are Unsupervised Multitask Learners"* (GPT-2), OpenAI 2019 (Intermediate). Introduced byte-level BPE with regex pre-tokenization.
- Daniel Jurafsky and James H. Martin, *Speech and Language Processing* (Beginner–Intermediate). Chapter 2 covers text normalization and subword tokenization cleanly.
