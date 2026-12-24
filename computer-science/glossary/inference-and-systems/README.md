# Inference and systems glossary

Autoregressive decoding, GPU memory hierarchies, KV caching, quantization, speculative decoding, serving engines, MoE, and distributed training.

**Prerequisites:** none. Browse alphabetically or follow links from lessons.

## Suggested reading order

Use this folder as a reference while studying the [Foundations](../../foundations/README.md) and [Large Language Models](../../machine-learning/large-language-models/README.md) courses.

## Contents

- [AWQ (Activation-Aware Weight Quantization)](awq.md)
- [Compute-bound](compute-bound.md)
- [Continuous batching](continuous-batching.md)
- [Data parallelism (DDP)](data-parallelism.md)
- [Decode phase](decode-phase.md)
- [FlashAttention](flashattention.md)
- [GGUF](gguf.md)
- [Greedy decoding](greedy-decoding.md)
- [Grouped-Query Attention (GQA)](gqa.md)
- [HBM (High-Bandwidth Memory)](hbm.md)
- [Kernel fusion](kernel-fusion.md)
- [KV cache](kv-cache.md)
- [Memory-bandwidth-bound](memory-bandwidth-bound.md)
- [MFU (Model FLOPs Utilization)](mfu.md)
- [Mixture of Experts (MoE)](mixture-of-experts.md)
- [Multi-Query Attention (MQA)](mqa.md)
- [PagedAttention](pagedattention.md)
- [Pipeline parallelism (PP)](pipeline-parallelism.md)
- [Prefill phase](prefill.md)
- [Quantization](quantization.md)
- [Ring Attention](ring-attention.md)
- [Speculative decoding](speculative-decoding.md)
- [SRAM (On-chip GPU memory)](sram.md)
- [Temperature (τ)](temperature.md)
- [Tensor parallelism (TP)](tensor-parallelism.md)
- [Top-k sampling](top-k.md)
- [Top-p (Nucleus sampling)](top-p.md)
- [TTFT (Time To First Token)](ttft.md)
- [YaRN (Yet another RoPE extensioN)](yarn.md)
- [ZeRO / FSDP](zero-fsdp.md)

## References & further reading

- Woosuk Kwon et al., *PagedAttention / vLLM*, SOSP 2023 (Intermediate–Advanced).
- Hugging Face, *The Ultra-Scale Playbook* (Advanced). Engineering reference on distributed parallelism and GPU roofline performance.
