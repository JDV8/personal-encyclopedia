# Tokenizer failure modes and quirks

**Prerequisites:** [Byte Pair Encoding from scratch](03-byte-pair-encoding-from-scratch.md), [Vocabulary size and compression tradeoffs](04-vocabulary-size-and-compression-tradeoffs.md)

Why could frontier LLMs write sophisticated essays and pass bar exams yet famously claim there are only two *r*'s in **"strawberry"**? As Andrej Karpathy demonstrates in both [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE&t=6701s) and [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=7271s), most seemingly baffling LLM quirks are not failures of reasoning — they are **artifacts of tokenization**.

```mermaid
flowchart TD
    Q["User sees: 'strawberry' (10 letters)"] --> T["Tokenizer splits into:<br/>['str', 'aw', 'berry'] (3 opaque integers)"]
    T --> M["LLM only sees IDs [496, 675, 15717]"]
    M --> E["Cannot count letters directly —<br/>must rely on memorized spelling associations!"]
```

## A catalog of tokenization-induced bugs

1. **Spelling and character counting:** The model never sees the letters `s-t-r-a-w-b-e-r-r-y`. It sees 2 or 3 arbitrary integer IDs (like `[496, 675, 15717]`). Asking an LLM how many *r*'s are in *"strawberry"* or to reverse the string `".DefaultCellStyle"` is like asking a human who only sees opaque pictograms to count strokes inside them — unless the model first explicitly spells the word out with spaces (`s t r a w b e r r y`), turning each letter into its own token!
2. **Arithmetic inconsistency:** Numbers split arbitrarily based on corpus frequency. `"380"` might be 1 token while `"381"` splits into `["38", "1"]` or `["3", "81"]`! Aligning digits across columns for addition becomes vastly harder when digit boundaries shift unpredictably. (Some newer models, such as Llama 3 and Gemma, force single-digit tokenization to fix this.)
3. **Trailing whitespace warnings:** Because BPE merges leading spaces onto words (`" hello"` is one token, while `"hello"` is another), leaving a trailing space at the end of a prompt — `"The capital of France is " + " "__` — forces the model to generate a *space-less* continuation token, which is completely out-of-distribution and degrades completions.
4. **Partial-token boundaries:** Asking a model to complete `"DefaultCellSty"` breaks the usual single token `"DefaultCellStyle"` into unfamiliar fragments, throwing off its predictions.
5. **Non-English inefficiency:** Languages underrepresented in the tokenizer's training mix shatter into 2–4× more tokens per sentence, effectively shrinking the model's context window and hurting reasoning quality for those languages.
6. **JSON vs. YAML & Python indentation:** Older tokenizers (like GPT-2) tokenized each indentation space separately, burning context on Python or YAML, while verbose JSON punctuation eats extra tokens compared to compact schemas.
7. **Glitch tokens (`SolidGoldMagikarp`):** One of the strangest discoveries in GPT-2/GPT-3 interpretability: the tokenizer's training data included Reddit user lists containing usernames like `SolidGoldMagikarp`, earning them dedicated single-token IDs. Later, Reddit usernames were filtered out of the *LLM's* pretraining dataset! As a result, the embedding row for `SolidGoldMagikarp` never received a single gradient update — remaining pure random initialization noise that caused GPT-3 to hallucinate wildly whenever prompted with it.

## Will we ever delete tokenization?

Karpathy openly "daydreams" about deleting tokenization altogether ([00:22:47](https://www.youtube.com/watch?v=zduSFxRajkE&t=1367s)) and feeding raw bytes directly into hierarchical architectures (such as Megabyte or Byte Latent Transformers). So far, BPE remains the pragmatic winner because it compresses sequence length by ~4× for free — but understanding its seams is essential for both training and prompting LLMs effectively.

## Key ideas

- Because LLMs operate on opaque subword IDs, they cannot inspect characters inside a token directly, causing spelling, reversal, and arithmetic glitches.
- Trailing spaces, broken token boundaries, and inconsistent number splitting degrade completion quality.
- Mismatches between tokenizer training data and LLM pretraining data create untrained "glitch tokens" like `SolidGoldMagikarp`.
- Asking a model to spell words out character-by-character bypasses subword blindness by giving each character its own token.

## Where this leads

- Next: [Why attention replaced recurrence](../02-the-transformer/01-why-attention-replaced-recurrence.md) in [The Transformer](../02-the-transformer/README.md)
- Related: [Calibration, confabulation, and limits](../06-capabilities-limits-and-interpretability/04-calibration-confabulation-and-limits.md)
