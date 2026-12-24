# Large Language Models

A complete, first-principles course on how Large Language Models (LLMs) work — from raw UTF-8 bytes and Byte Pair Encoding, through the Transformer architecture, web-scale pretraining, GPU systems engineering, SFT/RLHF/DPO/GRPO post-training, fast autoregressive inference, and mechanistic interpretability, to the 80-year intellectual history, landmark papers, pioneer profiles, and Andrej Karpathy's YouTube lectures.

**Prerequisites:** [Foundations](../../foundations/README.md), [Learning from data](../01-learning-from-data/README.md), and [Neural networks](../02-neural-networks/README.md).

## Suggested reading order

Read sections 01 through 07 sequentially to see each layer of a modern LLM emerge naturally from the layer below it: **Tokenization → The Transformer → Pretraining → Post-training & Alignment → Inference & Systems → Capabilities, Limits & Interpretability → History**. Dip into [Key works](08-key-works/README.md), [Key pioneers](09-people/README.md), and the [Glossary](../../glossary/README.md) whenever a paper, lecture, or person catches your interest.

## Contents

1. [Tokenization](01-tokenization/README.md) (5 lessons)
   - [From text to numbers](01-tokenization/01-from-text-to-numbers.md)
   - [UTF-8 and byte-level encoding](01-tokenization/02-utf8-and-byte-level-encoding.md)
   - [Byte Pair Encoding from scratch](01-tokenization/03-byte-pair-encoding-from-scratch.md)
   - [Vocabulary size and compression tradeoffs](01-tokenization/04-vocabulary-size-and-compression-tradeoffs.md)
   - [Tokenizer failure modes and quirks](01-tokenization/05-tokenizer-failure-modes-and-quirks.md)
2. [The Transformer](02-the-transformer/README.md) (9 lessons)
   - [Why attention replaced recurrence](02-the-transformer/01-why-attention-replaced-recurrence.md)
   - [Self-attention: queries, keys, and values](02-the-transformer/02-self-attention-queries-keys-and-values.md)
   - [Scaled dot-product and causal masking](02-the-transformer/03-scaled-dot-product-and-causal-masking.md)
   - [Multi-head attention](02-the-transformer/04-multi-head-attention.md)
   - [Positional encoding: sinusoidal, RoPE, and ALiBi](02-the-transformer/05-positional-encoding-sinusoidal-rope-and-alibi.md)
   - [Feed-forward blocks and SwiGLU](02-the-transformer/06-feed-forward-blocks-and-swiglu.md)
   - [The residual stream and pre-norm blocks](02-the-transformer/07-the-residual-stream-and-pre-norm-blocks.md)
   - [Encoder, decoder, and decoder-only architectures](02-the-transformer/08-encoder-decoder-and-decoder-only-architectures.md)
   - [Building GPT from scratch](02-the-transformer/09-building-gpt-from-scratch.md)
3. [Pretraining](03-pretraining/README.md) (8 lessons)
   - [Next-token prediction as compression](03-pretraining/01-next-token-prediction-as-compression.md)
   - [Web-scale datasets and data curation](03-pretraining/02-web-scale-datasets-and-data-curation.md)
   - [Scaling laws: Kaplan and Chinchilla](03-pretraining/03-scaling-laws-kaplan-and-chinchilla.md)
   - [Training dynamics, schedules, and loss spikes](03-pretraining/04-training-dynamics-schedules-and-loss-spikes.md)
   - [Mixed precision: BF16 and FP8](03-pretraining/05-mixed-precision-bf16-and-fp8.md)
   - [Distributed training: DP, TP, PP, and ZeRO](03-pretraining/06-distributed-training-dp-tp-pp-and-zero.md)
   - [FlashAttention and hardware-aware kernels](03-pretraining/07-flashattention-and-hardware-aware-kernels.md)
   - [GPU realities and llm.c](03-pretraining/08-gpu-realities-and-llmc.md)
4. [Post-training and alignment](04-post-training-and-alignment/README.md) (8 lessons)
   - [Base models versus assistants](04-post-training-and-alignment/01-base-models-versus-assistants.md)
   - [Supervised fine-tuning and chat templates](04-post-training-and-alignment/02-supervised-fine-tuning-and-chat-templates.md)
   - [Hallucinations and knowledge boundaries](04-post-training-and-alignment/03-hallucinations-and-knowledge-boundaries.md)
   - [Reward models and human preferences](04-post-training-and-alignment/04-reward-models-and-human-preferences.md)
   - [RLHF and PPO](04-post-training-and-alignment/05-rlhf-and-ppo.md)
   - [Direct Preference Optimization (DPO)](04-post-training-and-alignment/06-direct-preference-optimization.md)
   - [Verifiable rewards, GRPO, and reasoning models](04-post-training-and-alignment/07-verifiable-rewards-grpo-and-reasoning-models.md)
   - [Constitutional AI, synthetic data, and sycophancy](04-post-training-and-alignment/08-constitutional-ai-synthetic-data-and-sycophancy.md)
5. [Inference and systems](05-inference-and-systems/README.md) (9 lessons)
   - [Autoregressive generation](05-inference-and-systems/01-autoregressive-generation.md)
   - [Decoding and sampling strategies](05-inference-and-systems/02-decoding-and-sampling-strategies.md)
   - [Prefill, decode, and memory bandwidth](05-inference-and-systems/03-prefill-decode-and-memory-bandwidth.md)
   - [KV cache, MQA, and GQA](05-inference-and-systems/04-kv-cache-mqa-and-gqa.md)
   - [Quantization: INT8, INT4, and GGUF](05-inference-and-systems/05-quantization-int8-int4-and-gguf.md)
   - [Speculative decoding](05-inference-and-systems/06-speculative-decoding.md)
   - [Continuous batching and PagedAttention](05-inference-and-systems/07-continuous-batching-and-pagedattention.md)
   - [Mixture of Experts (MoE)](05-inference-and-systems/08-mixture-of-experts.md)
   - [Long-context techniques](05-inference-and-systems/09-long-context-techniques.md)
6. [Capabilities, limits, and interpretability](06-capabilities-limits-and-interpretability/README.md) (6 lessons)
   - [In-context learning and induction heads](06-capabilities-limits-and-interpretability/01-in-context-learning-and-induction-heads.md)
   - [Chain-of-thought and test-time compute](06-capabilities-limits-and-interpretability/02-chain-of-thought-and-test-time-compute.md)
   - [Tool use, RAG, and agents](06-capabilities-limits-and-interpretability/03-tool-use-rag-and-agents.md)
   - [Calibration, confabulation, and limits](06-capabilities-limits-and-interpretability/04-calibration-confabulation-and-limits.md)
   - [Mechanistic interpretability, circuits, and SAEs](06-capabilities-limits-and-interpretability/05-mechanistic-interpretability-circuits-and-saes.md)
   - [Benchmarks, evaluation, and contamination](06-capabilities-limits-and-interpretability/06-benchmarks-evaluation-and-contamination.md)
7. [History](07-history/README.md) (9 lessons)
   - [Shannon and information theory](07-history/01-shannon-and-information-theory.md)
   - [Turing and symbolic AI](07-history/02-turing-and-symbolic-ai.md)
   - [Perceptrons and the AI winters](07-history/03-perceptrons-and-the-ai-winters.md)
   - [Backpropagation and the deep learning resurgence](07-history/04-backpropagation-and-deep-learning-resurgence.md)
   - [Word2Vec and Seq2Seq](07-history/05-word2vec-and-seq2seq.md)
   - [Attention Is All You Need](07-history/06-attention-is-all-you-need.md)
   - [The GPT lineage and scaling](07-history/07-the-gpt-lineage-and-scaling.md)
   - [Open weights, LLaMA, and reasoning models](07-history/08-open-weights-llama-and-reasoning-models.md)
   - [Software 2.0 and the LLM OS](07-history/09-software-2-and-the-llm-os.md)
8. [Key works](08-key-works/README.md) (24 overviews)
   - [Landmark papers](08-key-works/papers/README.md) (13 overviews)
   - [Andrej Karpathy's lectures and works](08-key-works/karpathy/README.md) (11 overviews)
9. [Key pioneers](09-people/README.md) (8 profiles)
   - [Claude Shannon](09-people/claude-shannon.md)
   - [Alan Turing](09-people/alan-turing.md)
   - [Geoffrey Hinton](09-people/geoffrey-hinton.md)
   - [Yoshua Bengio](09-people/yoshua-bengio.md)
   - [Yann LeCun](09-people/yann-lecun.md)
   - [Ilya Sutskever](09-people/ilya-sutskever.md)
   - [Ashish Vaswani and the Transformer authors](09-people/ashish-vaswani-and-transformer-authors.md)
   - [Andrej Karpathy](09-people/andrej-karpathy.md)

## References & further reading

- Andrej Karpathy, [*Neural Networks: Zero to Hero*](https://karpathy.ai/zero-to-hero.html) and [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI) (Beginner–Intermediate). The clearest end-to-end video curriculum from derivatives to reasoning RL.
- Sebastian Raschka, *Build a Large Language Model (From Scratch)* (Intermediate). Clean, step-by-step PyTorch implementation of a GPT-style LLM.
- Daniel Jurafsky and James H. Martin, *Speech and Language Processing* (Intermediate). Comprehensive modern NLP and LLM textbook.
- Nathan Lambert, *RLHF Book* (Intermediate–Advanced). In-depth reference on post-training, reward modeling, PPO, DPO, and GRPO.
- See also [Reading scientific research](../../../science/research-methods/reading-research/README.md) in the science branch for evaluating benchmark claims and lab conflicts of interest.
