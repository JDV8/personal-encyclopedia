# Perceptrons and the AI winters

**Prerequisites:** [Turing and symbolic AI](02-turing-and-symbolic-ai.md), [Perceptrons to multilayer perceptrons](../../02-neural-networks/01-perceptrons-to-multilayer-perceptrons.md)

The history of AI is not a smooth upward climb; it is punctuated by dramatic boom-and-bust cycles called **AI winters**, when over-promised breakthroughs hit mathematical or hardware walls and government and corporate funding dried up for a decade at a time.

```mermaid
timeline
    title Boom-and-Bust Cycles in Early AI
    1957 : Frank Rosenblatt builds the Mark I Perceptron
    1969 : Minsky & Papert publish Perceptrons (proving XOR limit)
    1973–1980 : First AI Winter (Lighthill Report & DARPA cuts)
    1980–1986 : Expert Systems boom (LISP machines, hand-coded rules)
    1987–1993 : Second AI Winter (brittle expert systems collapse)
```

## Rosenblatt's Perceptron and the 1969 freeze

In 1957, psychologist **Frank Rosenblatt** built the **Mark I Perceptron** at Cornell Aeronautical Laboratory — an analog hardware machine with 400 photocells wired to motor-driven potentiometers that learned to classify simple shapes! Excited press coverage (including *The New York Times* predicting machines that would soon "walk, talk, see, write, reproduce itself and be conscious of its existence") set expectations sky-high.

In 1969, symbolic AI leaders **Marvin Minsky and Seymour Papert** published *Perceptrons*, proving mathematically that a single-layer perceptron cannot compute simple non-linearly separable functions like **XOR** — and conjecturing that multi-layer perceptrons would be sterile because nobody knew how to train their hidden layers. That critique, combined with the 1973 British Lighthill Report and US DARPA budget cuts after machine translation failed to deliver on Cold War promises, triggered the **First AI Winter (1974–1980)** — freezing neural network research for nearly fifteen years.

## The Expert Systems boom and Second AI Winter

In the 1980s, AI boomed again around **Expert Systems** — giant hand-crafted databases of thousands of `IF ... THEN ...` rules elicited from human doctors, engineers, and geologists (like MYCIN and XCON). By the late 1980s, expert systems collapsed under their own maintenance weight: every new edge case contradicted earlier rules, they could not learn from data, and specialized LISP hardware was crushed by cheap desktop workstations. The **Second AI Winter (1987–1993)** taught researchers a lasting lesson later named **"The Bitter Lesson"** by Rich Sutton: hand-coding human knowledge loses in the long run to general learning algorithms paired with scalable compute.

## Key ideas

- Minsky and Papert (1969) exposed single-layer perceptron limits (XOR), halting connectionist funding during the First AI Winter.
- The 1980s Expert Systems boom collapsed into the Second AI Winter because hand-coded rule bases were too brittle and expensive to maintain.
- Both winters set the stage for data-driven statistical learning and multi-layer neural networks.

## Where this leads

- Next: [Backpropagation and the deep learning resurgence](04-backpropagation-and-deep-learning-resurgence.md)
- Related: [Perceptrons to multilayer perceptrons](../../02-neural-networks/01-perceptrons-to-multilayer-perceptrons.md)
