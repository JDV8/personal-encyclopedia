# Why attention replaced recurrence

**Prerequisites:** [Recurrent networks, LSTMs, and WaveNet](../../02-neural-networks/06-recurrent-networks-lstms-and-wavenet.md), [Floating-point numbers and GPU parallelism](../../../foundations/06-floating-point-numbers-and-gpu-parallelism.md)

By 2016, LSTMs paired with additive attention (Bahdanau et al., 2014) were the state of the art for machine translation and language modeling. Yet scaling LSTMs to billions of words hit a hard wall. In 2017, *Attention Is All You Need* made a radical proposal: **throw away recurrence completely** and rely solely on attention. Three structural properties explain why that bet reshaped artificial intelligence.

```mermaid
flowchart TD
    subgraph RNN["Recurrent Network (Sequential)"]
      R1["t=1"] --> R2["t=2"] --> R3["t=3"] --> R4["t=4"]
    end
    subgraph TR["Self-Attention (Parallel)"]
      T1["t=1"] <--> T2["t=2"]
      T1 <--> T3["t=3"]
      T1 <--> T4["t=4"]
      T2 <--> T3
      T2 <--> T4
      T3 <--> T4
    end
```

## 1. Training parallelism on GPUs

In an RNN or LSTM, hidden state `hₜ` depends on `hₜ₋₁`. To process a 1,000-token training document, the GPU must execute 1,000 sequential steps one after another. You can parallelize across *different documents* in a batch, but never across *time* within a document.

In a Transformer, every token position in a 1,000-token (or 100,000-token) document is processed **simultaneously** in a handful of massive matrix multiplications during training. GPUs — built to multiply giant matrices in parallel — go from under-utilized to running near peak FLOPs. That single change made training on trillions of tokens physically feasible.

## 2. Constant `O(1)` path length between distant tokens

Suppose token #5 defines a variable `tax_rate = 0.13` and token #500 uses it. In an RNN, information from token #5 must survive **495 sequential state updates** without getting overwritten or corrupted, and during backpropagation the gradient must survive 495 steps backward without vanishing.

In self-attention, token #500 computes a direct dot product with token #5 in a **single hop** — path length `O(1)` regardless of distance! Long-range dependencies stop being an exponential uphill battle.

## 3. No fixed-size memory bottleneck

An RNN compresses the entire past into one fixed-dimension vector `hₜ` (say 2,048 floats). Whether the history is 10 words or 10,000 words, everything must squeeze through the same narrow pipe. Self-attention keeps every past token's representation available on demand, so the model can look back and retrieve exact names, numbers, or code lines verbatim.

## The price paid: quadratic `O(T²)` cost

Nothing in computer science is free. Because every token compares itself against every preceding token, standard self-attention requires computing a `T × T` affinity matrix — costing **`O(T²)`** compute and memory in sequence length `T`. Doubling context length quadruples attention cost. Much of modern LLM systems engineering ([FlashAttention](../03-pretraining/07-flashattention-and-hardware-aware-kernels.md), [KV caching](../05-inference-and-systems/04-kv-cache-mqa-and-gqa.md), and [long-context methods](../05-inference-and-systems/09-long-context-techniques.md)) exists specifically to tame that quadratic term while preserving attention's strengths.

## Key ideas

- RNNs process tokens sequentially (`O(T)` steps), starving parallel GPUs and forcing long-range signals through many hops and a fixed-size bottleneck.
- Self-attention processes all training tokens in parallel and connects any two tokens directly in `O(1)` hops.
- The tradeoff is `O(T²)` scaling in sequence length `T`, which is affordable for moderate contexts and managed via hardware-aware algorithms for long ones.

## Where this leads

- Next: [Self-attention: queries, keys, and values](02-self-attention-queries-keys-and-values.md)
- Related: [Attention Is All You Need (2017) overview](../08-key-works/papers/vaswani-2017-attention-is-all-you-need.md)
