# Autoregressive generation

**Prerequisites:** [Building GPT from scratch](../02-the-transformer/09-building-gpt-from-scratch.md), [Supervised fine-tuning and chat templates](../04-post-training-and-alignment/02-supervised-fine-tuning-and-chat-templates.md)

During training, we already possess the entire document, so the Transformer processes all 1,024 tokens in parallel in a single pass. During **inference** (when you type a prompt and wait for a reply), the model does not know token #2 until it has chosen token #1, and cannot choose token #3 until it sees token #2. Therefore, text generation runs in an **autoregressive loop** — feeding each newly generated token right back into the input!

```mermaid
flowchart LR
    P["Prompt tokens<br/>['The', ' sky', ' is']"] --> F["Transformer Forward Pass"]
    F --> L["Logits at final position<br/>(shape V)"]
    L --> S["Sample next token<br/>e.g., ' blue'"]
    S --> C{"Is token == &lt;|im_end|&gt;<br/>or max_tokens?"}
    C -->|"No: append to sequence"| P
    C -->|"Yes"| DONE["Return generated text"]
```

## One token at a time

Walk through one complete generation cycle:
1. Tokenize the user's prompt (wrapped in the chat template) into token IDs `[t₁, t₂, ..., t_n]`.
2. Run the Transformer forward pass and extract the logits vector `z_n` at the **very last position** (a vector of `V` scores, one per token in the vocabulary).
3. Convert `z_n` into probabilities via softmax and pick one token ID `t_{n+1}` using a [decoding strategy](02-decoding-and-sampling-strategies.md).
4. Append `t_{n+1}` to the sequence so the new context is `[t₁, ..., t_n, t_{n+1}]`.
5. Repeat until the model emits a special **End-of-Sequence / stop token** (such as `<|endoftext|>` or `<|im_end|>`) or hits the user's `max_tokens` limit.

## Why autoregressive models have "no backspace key"

Notice a profound cognitive consequence that Andrej Karpathy highlights in [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=6416s):
- Every generated token gets **the exact same fixed amount of computation** (one pass through the `L` layers of the Transformer).
- Once a token is sampled and emitted, it is **committed permanently** into the context window — the model cannot silently go back and erase it!

That is why asking an LLM to output the final answer to a hard math problem on the *very first token* forces it to cram an entire multi-step calculation into a single forward pass (where it usually guesses wrong), whereas letting it generate step-by-step [chain-of-thought tokens](../06-capabilities-limits-and-interpretability/02-chain-of-thought-and-test-time-compute.md) gives it dozens of forward passes of scratchpad compute before committing to the final answer!

## Key ideas

- Autoregressive generation predicts one token per loop iteration, appends it to the sequence, and feeds it back in until a stop token appears.
- Because token `t+1` depends on token `t`, standard decoding is inherently sequential rather than parallel across time.
- Every token receives one fixed forward pass of compute and cannot be silently erased once emitted.

## Where this leads

- Next: [Decoding and sampling strategies](02-decoding-and-sampling-strategies.md)
- Related: [Chain-of-thought and test-time compute](../06-capabilities-limits-and-interpretability/02-chain-of-thought-and-test-time-compute.md)
