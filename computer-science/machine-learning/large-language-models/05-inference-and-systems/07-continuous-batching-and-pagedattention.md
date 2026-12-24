# Continuous batching and PagedAttention

**Prerequisites:** [Prefill, decode, and memory bandwidth](03-prefill-decode-and-memory-bandwidth.md), [KV cache, MQA, and GQA](04-kv-cache-mqa-and-gqa.md)

Running an LLM locally for one user is about latency; serving ChatGPT or Claude to millions of concurrent users is about **throughput** (tokens per second per dollar of GPU). Two systems breakthroughs — **Continuous Batching** (Orca, 2022) and **PagedAttention** (vLLM, Kwon et al., 2023) — multiplied production LLM serving throughput by **10× to 24×** without changing a single neural network weight!

```mermaid
flowchart TD
    subgraph Static["Static Batching (Wasteful)"]
      S1["Req A (10 tokens) → done early, sits IDLE waiting!"]
      S2["Req B (500 tokens) → blocks entire batch"]
    end
    subgraph Cont["Continuous Batching + PagedAttention (vLLM)"]
      C1["Req A finishes at step 10 → Req C slots in IMMEDIATELY at step 11!"]
      C2["KV Cache stored in non-contiguous 16-token physical blocks<br/>(just like OS virtual memory pages!)"]
    end
```

## Continuous (iteration-level) batching

In naive **static batching**, a server waits until 8 requests arrive, runs them together until *every* request finishes, and returns the batch. If Request A only needs 12 output tokens ("Yes.") while Request B writes a 1,000-token essay, Request A's GPU slot sits **98.8% idle**!

**Continuous batching** schedules at the granularity of a **single forward pass (one token iteration)**: the exact millisecond Request A emits `<|im_end|>`, the scheduler evicts it and immediately slots waiting Request C into the active batch on the very next token step! Combined with **chunked prefill** (mixing small slices of new prefills with ongoing decodes), GPUs stay saturated continuously.

## PagedAttention: OS virtual memory for KV caches

Even with continuous batching, naive serving engines wasted **60–80% of KV-cache VRAM** to fragmentation! Why? Because you do not know in advance whether a user's reply will be 20 tokens or 4,096 tokens, naive engines had to pre-allocate one giant **contiguous** 4,096-token slab of VRAM per request — leaving most of it unused and blocking new requests from joining the batch.

Inspired by operating-system **virtual memory paging**, UC Berkeley's **vLLM** introduced **PagedAttention**:
1. Divide each sequence's KV cache into tiny fixed-size **blocks** (e.g., 16 tokens per block).
2. Store those physical blocks **anywhere** in free GPU VRAM (non-contiguously) and maintain a lightweight **Block Table** mapping each request's logical token blocks to physical VRAM blocks.
3. Allocate new blocks dynamically **only as tokens are actually generated** — cutting memory waste to under **4%**!
4. **Copy-on-write prefix sharing:** if 50 users share the exact same 4,000-token system prompt (or you sample 5 parallel responses from the same prompt), all 50 requests point their Block Tables to the **same single physical copy** of the prompt's KV blocks in VRAM — saving gigabytes and enabling instant **prefix caching**!

## Key ideas

- Continuous (iteration-level) batching swaps finished requests out and new requests in on every single token step, eliminating idle bubbles.
- PagedAttention borrows virtual memory paging from operating systems, storing KV caches in small non-contiguous blocks allocated on demand.
- Eliminating KV fragmentation allows far larger active batch sizes and enables automatic prefix caching across shared prompts.

## Where this leads

- Next: [Mixture of Experts (MoE)](08-mixture-of-experts.md)
- Related: [KV cache, MQA, and GQA](04-kv-cache-mqa-and-gqa.md)
