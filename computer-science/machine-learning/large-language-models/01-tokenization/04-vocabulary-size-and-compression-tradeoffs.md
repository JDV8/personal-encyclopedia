# Vocabulary size and compression tradeoffs

**Prerequisites:** [Byte Pair Encoding from scratch](03-byte-pair-encoding-from-scratch.md), [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md)

How big should a tokenizer's vocabulary `V` be? GPT-2 used `50,257` tokens; Llama 2 used `32,000`; GPT-4 used `~100,000` (`cl100k_base`); Llama 3 jumped to `128,256`; GPT-4o (`o200k_base`) and Gemma 2 reached `200,000–256,000`. Choosing `V` is a classic systems tradeoff across sequence length, parameter efficiency, training dynamics, and GPU hardware alignment.

```mermaid
flowchart LR
    Small["Small Vocab (e.g., 32k)<br/>✓ Tiny embedding & lm_head<br/>✓ Every token seen often<br/>✗ Longer sequences → slower O(T²) attention"]
    Large["Large Vocab (e.g., 128k–256k)<br/>✓ Shorter sequences (more text per context)<br/>✓ Much better multilingual & code compression<br/>✗ Huge embedding/softmax cost & rarer tokens"]
    Small <-->|"Tradeoff"| Large
```

## Where vocabulary size hits the Transformer

As Andrej Karpathy inspects in [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE&t=5007s), vocabulary size `V` enters a Transformer in **exactly two places**:

1. **Input token embedding table (`wte`):** shape `(V, d_model)`.
2. **Output language-modeling head (`lm_head`):** shape `(d_model, V)`, followed by softmax over all `V` logits at every position.

In a small model like GPT-2 Small (124M parameters, `d_model = 768`), a 50,257-token embedding matrix alone contains `50,257 × 768 ≈ 38.6M` parameters — **over 30% of the entire model**! (GPT-2 ties `wte` and `lm_head` to share those weights.) In a huge 70B model, however, even a 128k vocabulary is only a tiny fraction of total parameters, while the shorter sequence lengths save enormous amounts of quadratic self-attention compute and [KV cache](../05-inference-and-systems/04-kv-cache-mqa-and-gqa.md) memory.

## Why modern vocabularies grew from 32k to 128k+

Three trends pushed newer models toward larger vocabularies:

- **Effective context length:** compressing text 15–20% tighter lets the model pack more words, code, and reasoning into the same token budget and generate responses faster (fewer autoregressive steps per paragraph).
- **Multilingual equity:** with only 32k tokens dominated by English, Chinese, Hindi, or Arabic text splits into raw UTF-8 bytes, costing 3–5× more tokens per sentence. Expanding to 128k–256k gives major world languages dedicated subword tokens.
- **Better code handling:** merging multi-space indents and common programming idioms cuts token counts on source code dramatically.

Going *too* large (say 1,000,000 tokens) backfires: ultra-rare tokens appear so infrequently during pretraining that their embeddings stay under-trained, and each single token compresses too much information into one forward pass, giving the Transformer fewer sequential "thinking steps" per sentence.

## Hardware alignment: Karpathy's "ugly vs. nice numbers"

A memorable practical detail from Karpathy's [*Let's reproduce GPT-2 (124M)*](https://www.youtube.com/watch?v=l8pRSuU81PU&t=7614s): GPT-2's vocabulary size of **50,257** is an "ugly" odd number with no factors of 2. GPU matrix multiplication kernels tile matrices in powers of 2 (multiples of 64 or 128). By padding the vocabulary slightly with unused dummy tokens from **50,257 → 50,304** (divisible by 128), Karpathy shaved **~4% off every single training step** — even though the matrix technically got *larger*! Modern open models (like Llama 3's 128,256 = 128 × 1,002) deliberately choose multiples of 64 or 128 for the same reason.

## Key ideas

- Vocabulary size `V` governs the size of the embedding table and final softmax projection, while inversely controlling sequence length.
- Larger models benefit more from larger vocabularies (100k–256k) because embedding overhead shrinks as a share of total parameters while shorter sequences speed up attention and inference.
- Oversized vocabularies starve rare tokens of training gradients and pack too much text into a single forward pass.
- Rounding `V` up to a multiple of 64 or 128 aligns matrix tiles with GPU Tensor Cores and speeds up training.

## Where this leads

- Next: [Tokenizer failure modes and quirks](05-tokenizer-failure-modes-and-quirks.md)
- Related: [GPU realities and llm.c](../03-pretraining/08-gpu-realities-and-llmc.md)
