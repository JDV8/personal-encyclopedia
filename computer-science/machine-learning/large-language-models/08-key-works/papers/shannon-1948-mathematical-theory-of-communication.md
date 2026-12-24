# Shannon (1948): A Mathematical Theory of Communication

**Prerequisites:** [Information theory, entropy, and cross-entropy](../../../../foundations/05-information-theory-entropy-and-cross-entropy.md)

```mermaid
flowchart LR
    SRC["Information Source"] --> TX["Transmitter (Encoder)"]
    TX --> CH["Noisy Channel"]
    CH --> RX["Receiver (Decoder)"]
    RX --> DST["Destination"]
```

## Citation and context

- **Author:** Claude E. Shannon (Bell Telephone Laboratories)
- **Published:** *Bell System Technical Journal*, Vol. 27, July & October 1948

Before 1948, engineers treated telegraphy, telephony, and radio as separate physical problems with no universal unit for measuring "information." Shannon unified all communication into a single mathematical framework, establishing the field of **information theory**.

## Core ideas

1. **The bit and entropy:** Defined entropy `H(P) = -Σ p(x) log₂ p(x)` as the exact average number of bits needed to encode symbols from source `P`.
2. **Source coding theorem:** No lossless compression algorithm can beat entropy `H(P)` on average — establishing the direct mathematical link between prediction and compression.
3. **Channel capacity:** Proved that error-free communication is possible over noisy channels up to a sharp capacity limit `C` using error-correcting codes.
4. **Statistical language models:** Introduced Markov n-gram approximations of English text, laying the direct conceptual groundwork for language modeling.

## Connections and reception

Widely regarded as one of the most consequential papers of the 20th century ("the Magna Carta of the Information Age"). Every modern LLM minimizes Shannon's cross-entropy loss.

- See also: [Claude Shannon](../../09-people/claude-shannon.md), [Shannon and information theory](../../07-history/01-shannon-and-information-theory.md)
