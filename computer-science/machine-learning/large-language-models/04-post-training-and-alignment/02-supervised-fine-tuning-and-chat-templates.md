# Supervised fine-tuning and chat templates

**Prerequisites:** [Base models versus assistants](01-base-models-versus-assistants.md), [Byte Pair Encoding from scratch](../01-tokenization/03-byte-pair-encoding-from-scratch.md)

The first stage of post-training — **Supervised Fine-Tuning (SFT)** — uses the **exact same Transformer architecture, exact same optimizer, and exact same next-token cross-entropy loss** as pretraining! The only two things that change are **the dataset** (swapping trillions of messy web pages for thousands to millions of clean User/Assistant conversations) and **a tiny bit of token-level formatting**.

```mermaid
flowchart LR
    C["Multi-Turn Chat<br/>System / User / Assistant"] --> T["Chat Template<br/>Inserts special role tokens<br/>&lt;|im_start|&gt;user ... &lt;|im_end|&gt;"]
    T --> TOK["Flat 1D Token Stream"]
    TOK --> M["Loss Masking:<br/>Mask User tokens (loss=0)<br/>Compute Cross-Entropy ONLY on Assistant tokens"]
```

## Chat templates: turning conversations into 1D token streams

Remember: an LLM only ever reads and writes a **flat 1-dimensional list of token IDs**. It has no native concept of "chat bubbles" or "system prompts." To represent a conversation, every lab defines a **chat template** using dedicated special tokens (such as ChatML's `<|im_start|>` and `<|im_end|>`):

```
<|im_start|>system
You are a helpful, concise assistant.<|im_end|>
<|im_start|>user
What is 2 + 2?<|im_end|>
<|im_start|>assistant
4<|im_end|>
```

When you send a message to ChatGPT or Claude, the web app literally formats your entire chat history into a single flat string like the one above, appends `<|im_start|>assistant
` at the very end, and asks the Transformer to predict the next token until it emits the stop token `<|im_end|>`!

## Loss masking and parameter-efficient fine-tuning (LoRA)

During SFT, we do **not** want to waste gradient updates training the model to predict what the *user* typed. Therefore, training masks out the cross-entropy loss on system and user prompt tokens (setting their target label to `-100` in PyTorch) and computes gradients **exclusively on the Assistant's response tokens** (including the closing `<|im_end|>` token so it learns when to stop talking!).

When fine-tuning huge models on limited GPUs, engineers frequently use **LoRA (Low-Rank Adaptation)** (Hu et al., 2021): freeze the giant pretrained weight matrix `W` and add a tiny trainable low-rank bypass `ΔW = A · B` (where `A` has shape `d × r` and `B` has shape `r × d` with rank `r = 8..64`). LoRA cuts trainable parameters and optimizer VRAM by 95%+ while matching full fine-tuning on many downstream tasks.

## Where SFT conversations come from

Early instruction tuning (InstructGPT, 2022) hired human labelers armed with detailed 50-page style guidelines ("be helpful, truthful, harmless") to write ~13,000 high-quality prompt-response pairs by hand. Today, frontier SFT datasets blend human expert demonstrations (especially in coding, science, and writing) with massive volumes of **synthetic conversations** generated, verified, and filtered by stronger LLMs — a shift Karpathy notes at [01:01:06 of *Deep Dive into LLMs*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=3666s) means the "assistant persona" you chat with is fundamentally a statistical simulation of the lab's human labelers and curation guidelines.

## Key ideas

- SFT runs the exact same next-token prediction algorithm as pretraining, swapping web text for curated User/Assistant conversations.
- Chat templates serialize multi-turn dialogue into a flat 1D token stream using special role and stop tokens.
- Loss masking restricts gradients to Assistant tokens only; LoRA allows fine-tuning giant models with tiny low-rank adapter matrices.

## Where this leads

- Next: [Hallucinations and knowledge boundaries](03-hallucinations-and-knowledge-boundaries.md)
- Related: [LoRA (2021) paper overview](../08-key-works/papers/hu-2021-lora.md)
