# From text to numbers

**Prerequisites:** [Embeddings and representation learning](../../02-neural-networks/07-embeddings-and-representation-learning.md)

A Transformer never sees letters, words, or punctuation. It only sees a 1-dimensional sequence of integer IDs — such as `[15496, 11, 995, 0]` — which index into its embedding table. **Tokenization** is the bidirectional translation layer that converts raw strings into integer IDs (**encode**) and converts generated integer IDs back into strings (**decode**).

```mermaid
flowchart LR
    T["Raw String<br/>'Hello, world!'"] -->|"Tokenizer.encode()"| IDs["Token IDs<br/>[15496, 11, 995, 0]"]
    IDs --> LLM["Transformer LLM<br/>(operates purely on IDs)"]
    LLM --> OUT["Next Token ID<br/>[198]"]
    OUT -->|"Tokenizer.decode()"| STR["Output Text<br/>'\n'"]
```

## A separate stage from the LLM

As Andrej Karpathy stresses in [*Let's build the GPT Tokenizer*](https://www.youtube.com/watch?v=zduSFxRajkE&t=2360s), the tokenizer is **not** trained with backpropagation inside the neural network. It is an entirely separate object trained *before* the LLM on its own corpus (which may have a different language or code mixture than the main pretraining set), and then frozen permanently. Once the tokenizer is frozen, the LLM lives entirely in "token space."

## Why not characters or whole words?

There are three naive ways to slice text into integer IDs, and the two extremes both break down at scale:

1. **Character-level tokenization** (used in Karpathy's tiny `makemore` and Shakespeare GPT demos):
   - *Pros:* Tiny vocabulary (~100 ASCII characters), zero out-of-vocabulary words, the model sees every letter directly.
   - *Cons:* Sequences become painfully long! Since Transformer self-attention scales quadratically with sequence length (`O(T²)`), representing a 1,000-word essay as ~5,500 characters instead of ~1,300 tokens increases attention compute by nearly **18×** and shrinks how much real text fits in the context window.

2. **Word-level tokenization:**
   - *Pros:* Short sequences.
   - *Cons:* Human languages have hundreds of thousands of words, morphological variants (*run, runs, running, runner*), typos, URLs, code identifiers, and multilingual scripts. Any fixed word list misses rare or novel words, forcing them into a blind `<UNK>` (unknown) token that destroys information.

3. **Subword tokenization** (the modern solution):
   - Frequent words like `" the"` or `" function"` get their own single token.
   - Rare or compound words split cleanly into meaningful chunks — for example, `"unhappiness"` → `["un", "happ", "iness"]` or `"tokenization"` → `["token", "ization"]`.
   - Any arbitrary string — including emojis, typos, or non-English scripts — can still be represented with zero `<UNK>` tokens by falling back to raw bytes.

## Key ideas

- Tokenization translates strings to integer IDs and back; it is trained separately and frozen before LLM pretraining.
- Character-level tokenization creates excessively long sequences; word-level tokenization explodes vocabulary size and fails on unseen words.
- Subword tokenization strikes a middle ground: common words stay whole, rare words split into reusable pieces, and nothing is ever unknown.

## Where this leads

- Next: [UTF-8 and byte-level encoding](02-utf8-and-byte-level-encoding.md)
- Related: [Karpathy's GPT Tokenizer lecture overview](../08-key-works/karpathy/minbpe.md)
