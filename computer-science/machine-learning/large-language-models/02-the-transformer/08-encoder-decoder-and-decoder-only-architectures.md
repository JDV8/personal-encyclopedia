# Encoder, decoder, and decoder-only architectures

**Prerequisites:** [Scaled dot-product and causal masking](03-scaled-dot-product-and-causal-masking.md), [The residual stream and pre-norm blocks](07-the-residual-stream-and-pre-norm-blocks.md)

The original 2017 Transformer was built for **machine translation** (English → German) and had *two* stacks: an **Encoder** that read the whole source sentence bidirectionally, and a **Decoder** that generated the target sentence left-to-right while cross-attending to the Encoder. Within two years, researchers split the Transformer into three distinct families — and one of them came to dominate Large Language Models.

![Full encoder-decoder Transformer architecture diagram](images/08-transformer-architecture.png)

*Full encoder-decoder Transformer architecture from Vaswani et al. (2017), showing bidirectional encoder (left) and causal + cross-attention decoder (right). Credit: dvgodoy. License: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0). Source: [File:Transformer, full architecture.png](https://commons.wikimedia.org/wiki/File:Transformer,_full_architecture.png).*

## The three Transformer families

| Family | Attention Mask | Classic Models | Best Suited For |
| --- | --- | --- | --- |
| **Encoder-Only** | Bidirectional (every token sees past & future) | BERT, RoBERTa, DeBERTa, modern embedding models | Text classification, semantic search embeddings, retrieval |
| **Encoder-Decoder** | Bidirectional encoder + causal decoder + cross-attention | Original Transformer (2017), T5, BART, Whisper | Translation, speech-to-text, fixed input→output seq2seq |
| **Decoder-Only** | Strictly causal (each token sees only past & self) | GPT-1/2/3/4, Claude, Llama, Gemini, DeepSeek, Qwen | General-purpose text generation, chat, coding, reasoning |

## Why decoder-only won for LLMs

In 2018–2020, it was genuinely unclear whether BERT-style bidirectional encoders, T5-style encoder-decoders, or GPT-style decoder-only models would win. By 2022–2023, decoder-only had overwhelmingly won the scaling race for four practical reasons:

1. **Every token provides a training signal:** BERT masks only ~15% of tokens per sequence (wasting 85% of forward-pass tokens for loss computation). A causal decoder computes cross-entropy loss on **100% of tokens** in every single sequence simultaneously!
2. **Simplicity and unified scaling:** One homogeneous stack of identical blocks with no split between encoder and decoder parameter budgets makes scaling laws, distributed parallelism, and hardware kernels much simpler.
3. **Natural fit for open-ended generation and in-context learning:** Framing *every* task — translation, summarization, Q&A, coding, tool use — as "continue this prompt" unifies all of NLP under a single interface without task-specific heads.
4. **KV-cache efficiency at inference:** Because earlier tokens never attend to future tokens, their keys and values never change as new tokens are generated — enabling fast incremental [KV caching](../05-inference-and-systems/04-kv-cache-mqa-and-gqa.md).

Encoder-only models have not disappeared, however: they remain the workhorse for compact semantic search embeddings in [Retrieval-Augmented Generation (RAG)](../06-capabilities-limits-and-interpretability/03-tool-use-rag-and-agents.md).

## Key ideas

- The original 2017 Transformer combined a bidirectional encoder with a causal cross-attending decoder for translation.
- Encoder-only models (BERT) excel at embeddings and classification; encoder-decoder models (T5, Whisper) excel at structured sequence-to-sequence tasks.
- Decoder-only models (GPT, Llama, Claude) dominated LLMs because they train on 100% of tokens per pass, scale cleanly, unify all tasks via prompting, and support fast KV-cached generation.

## Where this leads

- Next: [Building GPT from scratch](09-building-gpt-from-scratch.md)
- Related: [The GPT lineage and scaling](../07-history/07-the-gpt-lineage-and-scaling.md)
