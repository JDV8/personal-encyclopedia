# UTF-8 and byte-level encoding

**Prerequisites:** [From text to numbers](01-from-text-to-numbers.md)

Before running a subword algorithm like Byte Pair Encoding, you must choose your **base alphabet** — the indivisible atomic symbols you start from. Modern LLMs (GPT-2, GPT-3, GPT-4, Llama 3) do not start from English letters or raw Unicode code points; they start from the **256 raw bytes of UTF-8**.

```mermaid
flowchart LR
    S["Python String<br/>'Hello 👋'"] --> U["Unicode Code Points<br/>U+0048 ... U+1F44B"]
    U --> B["UTF-8 Byte Stream (0–255)<br/>[72, 101, 108, 108, 111, 32, 240, 159, 145, 139]"]
    B --> BPE["BPE merges frequent byte pairs<br/>into tokens 256..V-1"]
```

## Unicode code points vs. encodings

Every character in every human writing system — English letters, Chinese characters, Arabic script, mathematical symbols, and emojis — is assigned an abstract integer called a **Unicode code point** (currently ~150,000 defined characters). In Python, `ord("h")` is `104` and `ord("👋")` is `128075`.

Why not use raw Unicode code points directly as our base vocabulary? As Karpathy walks through in [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE&t=896s):

1. There are ~150,000 code points — far too large a base vocabulary, with most symbols appearing rarely.
2. The Unicode standard itself keeps changing as new characters and emojis are added.

Instead, computers serialize Unicode code points into binary bytes using an **encoding**:

- **UTF-32:** every character takes 4 bytes — wasteful, full of leading zero bytes for English text.
- **UTF-16:** 2 or 4 bytes — still inserts zero bytes for ASCII characters.
- **UTF-8:** variable-length (1 to 4 bytes). Every standard ASCII character (0–127) takes **1 byte** and is backward-compatible with ASCII; accented Latin characters take 2 bytes; CJK characters take 3 bytes; emojis take 4 bytes.

## Why byte-level UTF-8 eliminates `<UNK>`

By encoding every input string with `text.encode("utf-8")` first, *any* string in *any* language on Earth turns into a sequence of integers between `0` and `255`. Those 256 byte values become tokens `0..255` of the vocabulary.

Now a byte-level tokenizer has two extraordinary guarantees:

- **Zero unknown tokens:** even a brand-new emoji, a typo in Cyrillic, or raw binary-like text can always be represented cleanly by falling back to its individual UTF-8 bytes.
- **Decoding safety:** when an LLM generates raw bytes, it is occasionally possible for a partially trained model to emit an invalid UTF-8 byte sequence (for example, half of a 4-byte emoji). Standard decoders call `bytes.decode("utf-8", errors="replace")`, emitting the Unicode replacement character `` rather than crashing.

One side effect to notice: because non-Latin scripts take 2–3 UTF-8 bytes per character before merging, a tokenizer trained mostly on English assigns far more tokens per sentence to languages like Korean, Hindi, or Arabic — making those languages slower and more expensive to process inside the same context window.

## Key ideas

- Unicode assigns ~150,000 code points; UTF-8 encodes them into variable-length streams of bytes (0–255), backward-compatible with 1-byte ASCII.
- Starting tokenization from the 256 UTF-8 bytes guarantees zero out-of-vocabulary (`<UNK>`) tokens for any text.
- Multi-byte UTF-8 encodings contribute to higher token counts for non-English scripts unless the tokenizer vocabulary explicitly merges them.

## Where this leads

- Next: [Byte Pair Encoding from scratch](03-byte-pair-encoding-from-scratch.md)
- Related: [Vocabulary size and compression tradeoffs](04-vocabulary-size-and-compression-tradeoffs.md)
