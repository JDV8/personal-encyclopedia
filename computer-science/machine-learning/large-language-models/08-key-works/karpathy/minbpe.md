# Let's build the GPT Tokenizer & minbpe

**Prerequisites:** [Tokenization](../../01-tokenization/README.md)

- **YouTube lecture:** [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE) (February 20, 2024 · 2h 13m)
- **Companion repo:** `github.com/karpathy/minbpe` (clean, minimal Python implementation of GPT-4's BPE tokenizer)

```mermaid
flowchart LR
    S["String"] --> R["Regex Pre-Split<br/>(GPT-2 / GPT-4 cl100k)"]
    R --> U["UTF-8 Bytes (0..255)"]
    U --> BPE["Greedy BPE Merges<br/>(minbpe)"]
    BPE --> Q["Explains LLM Quirks:<br/>Spelling, Arithmetic, Indentation, Glitch Tokens"]
```

## Key chapters and insights

- **Live `tiktokenizer` demo** ([00:05:50](https://www.youtube.com/watch?v=zduSFxRajkE&t=350s)): contrasts GPT-2 vs. GPT-4 tokenization on Python indentation, non-English scripts (Korean), numbers, and leading spaces.
- **Unicode & UTF-8 bytes** ([00:14:56–00:22:47](https://www.youtube.com/watch?v=zduSFxRajkE&t=896s)): explains why UTF-8 beats UTF-16/UTF-32 and raw Unicode code points as the base alphabet.
- **BPE from scratch** ([00:23:50–00:57:36](https://www.youtube.com/watch?v=zduSFxRajkE&t=1430s)): live-codes pair counting, iterative merging, compression ratios, `decode()`, and priority-ordered `encode()`.
- **Regex splitting, `tiktoken`, and SentencePiece** ([00:57:36–01:43:27](https://www.youtube.com/watch?v=zduSFxRajkE&t=3456s)): compares OpenAI's byte-level BPE against SentencePiece (used in Llama 2/Mistral) and shows how special tokens are registered.
- **Grand tour of tokenizer quirks** ([01:51:41](https://www.youtube.com/watch?v=zduSFxRajkE&t=6701s)): connects tokenization directly to spelling failures, string reversal, arithmetic errors, trailing-space bugs, YAML vs. JSON efficiency, and the `SolidGoldMagikarp` glitch token.

- Related lesson: [Tokenizer failure modes and quirks](../../01-tokenization/05-tokenizer-failure-modes-and-quirks.md)
