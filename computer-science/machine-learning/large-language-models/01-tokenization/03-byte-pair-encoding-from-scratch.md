# Byte Pair Encoding from scratch

**Prerequisites:** [UTF-8 and byte-level encoding](02-utf8-and-byte-level-encoding.md)

Raw UTF-8 bytes solve the unknown-token problem, but leave sequences too long. **Byte Pair Encoding (BPE)** — originally invented by Philip Gage in 1994 for data compression and adapted to neural networks by Sennrich et al. (2016) and OpenAI's GPT-2 (2019) — compresses a byte stream into a compact vocabulary of subword tokens using a remarkably simple greedy algorithm.

```mermaid
flowchart TD
    S1["Start: sequence of UTF-8 bytes (tokens 0..255)"] --> S2["Count all adjacent pairs (a, b)"]
    S2 --> S3["Pick most frequent pair (a*, b*)"]
    S3 --> S4["Mint new token ID (e.g., 256)<br/>Replace every (a*, b*) with 256"]
    S4 --> S5{"Reached target vocab size V?"}
    S5 -->|"No"| S2
    S5 -->|"Yes"| S6["Save ordered merge table (vocab + merges)"]
```

## The BPE training loop (Karpathy's `minbpe`)

In [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE&t=1430s), Andrej Karpathy implements BPE from scratch in ~50 lines of Python (his `minbpe` repository). Walk through it on a toy string `"aaabdaaabac"`:

1. Most frequent adjacent pair is `"aa"` (occurs 4 times). Mint a new token `Z = "aa"` → `"ZabdZabac"` (length shrinks from 11 to 9).
2. Next most frequent pair is `"ab"` (occurs 2 times). Mint `Y = "ab"` → `"ZYdZYac"` (length 7).
3. Next most frequent pair is `"ZY"` (occurs 2 times). Mint `X = "ZY"` → `"XdXac"` (length 5).

On real UTF-8 text, tokens `0..255` are the raw bytes. Each merge iteration mints token `256, 257, ..., V-1` and records the rule `(a, b) → new_id` in an ordered merge table. Running 50,000 merges on English web text typically achieves a **~3.5× to 4× compression ratio** (roughly 4 UTF-8 bytes per token).

- **Decoding** is trivial: concatenate the byte strings stored in `vocab[id]` for each token ID and run `.decode("utf-8", errors="replace")`.
- **Encoding** new text replays the learned merge table in the **exact priority order** it was learned: among all adjacent pairs currently present in the sequence, merge the pair with the lowest merge index, repeating until no mergeable pair remains.

## Regex pre-tokenization: why GPT-2 and GPT-4 split first

If you run naive BPE directly on raw text, punctuation gets glued onto common words — creating redundant separate tokens for `"dog"`, `"dog."`, `"dog!"`, `"dog?"`, and `"dog,"`. That wastes precious vocabulary slots!

GPT-2 solved this with a **regular expression (regex) pre-tokenization step** before BPE runs: split the raw text into separate chunks (letters, numbers, punctuation, whitespace, contractions like `'s` or `'t`), run BPE *independently inside each chunk*, and concatenate the results. Merges can **never cross chunk boundaries**.

GPT-4's `cl100k_base` tokenizer refined this regex in two revealing ways that Karpathy highlights at [01:11:38](https://www.youtube.com/watch?v=zduSFxRajkE&t=4298s):
- Case-insensitive contraction matching (`'s` and `'S`).
- Limiting digits to chunks of 1–3 digits (preventing arbitrary 8-digit numbers from merging randomly).
- Merging runs of consecutive whitespace (crucial for **Python indentation**! GPT-2 spent 1 token per space, wasting huge context on indented code, whereas GPT-4 merges 4 or 8 spaces into a single token).

## Special tokens and `tiktoken` vs. SentencePiece

Beyond byte-derived tokens, tokenizers reserve **special tokens** that never come from BPE merges, such as:
- `<|endoftext|>` — delimits unrelated documents during pretraining.
- `<|im_start|>`, `<|im_end|>` — demarcate user, assistant, and tool turns in [chat templates](../04-post-training-and-alignment/02-supervised-fine-tuning-and-chat-templates.md).

Two major implementations dominate in practice: OpenAI's **`tiktoken`** (fast Rust implementation of byte-level BPE for inference) and Google's **SentencePiece** (used by Llama 1/2 and Mistral, which runs BPE directly on Unicode code points with optional byte fallback for rare characters).

## Key ideas

- BPE iteratively replaces the most frequent adjacent token pair with a new token ID until reaching the desired vocabulary size.
- Encoding replays learned merges in their original priority order; decoding simply concatenates each token's byte string.
- Regex pre-tokenization prevents merges across categories (letters, digits, punctuation) and dramatically improves Python code efficiency by merging whitespace runs.
- Special tokens sit outside BPE to mark document boundaries and chat roles.

## Where this leads

- Next: [Vocabulary size and compression tradeoffs](04-vocabulary-size-and-compression-tradeoffs.md)
- Related: [Karpathy's GPT Tokenizer / minbpe overview](../08-key-works/karpathy/minbpe.md)
