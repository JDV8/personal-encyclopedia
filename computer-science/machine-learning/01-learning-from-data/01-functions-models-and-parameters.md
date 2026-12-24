# Functions, models, and parameters

**Prerequisites:** [Matrices and linear transformations](../../foundations/02-matrices-and-linear-transformations.md), [Probability and distributions](../../foundations/04-probability-and-distributions.md)

Every machine learning system — from a 2-parameter line fit to a 70-billion-parameter Large Language Model — is a mathematical function `f_θ(x)`. You hand it an input `x` (pixels, numbers, or token IDs), it runs a fixed sequence of arithmetic operations using a stored list of tunable numbers `θ` called **parameters** (or **weights**), and it returns a prediction `ŷ`.

```mermaid
flowchart LR
    X["Input x<br/>(text, tokens, numbers)"] --> F["Model f_θ(x)<br/>(fixed architecture)"]
    P["Parameters θ<br/>(tunable weights)"] --> F
    F --> Y["Prediction ŷ"]
    Y --> L["Compare with target y<br/>→ Loss L(θ)"]
    L -. "Adjust θ to lower L" .-> P
```

## Software 1.0 vs. Software 2.0

In conventional programming — what Andrej Karpathy calls **Software 1.0** — a human engineer writes explicit instructions: if the email contains certain keywords, mark it as spam; if a word ends in *-ed*, treat it as past tense. That approach works wonderfully for sorting algorithms and compilers, but collapses on messy real-world tasks like recognizing a handwritten digit or predicting the next word in a conversation. There are simply too many edge cases for any human to enumerate.

In **Software 2.0** (machine learning), you do not write the rules. Instead, you specify:

1. An **architecture**: the shape of the computation `f_θ(x)` (for instance, a linear model, a multilayer perceptron, or a Transformer).
2. A **dataset**: examples of inputs paired with desired outputs.
3. An **objective**: a numerical score measuring how well `f_θ` matches the data.

An optimization algorithm then searches through the space of possible parameter vectors `θ` to find settings that make the score as good as possible. As Karpathy puts it in [*Intro to Large Language Models*](https://www.youtube.com/watch?v=zjkBMFhNj_g), a trained LLM reduces to just two files on disk: a tiny piece of code implementing the architecture `f_θ` (a few hundred lines of C or Python) and a gigantic binary file holding the learned numbers `θ`.

## A concrete example: linear regression

The simplest parameterized model is a straight line:

```
ŷ = w · x + b
```

Here `x` is the input, and `θ = (w, b)` are the two parameters — slope `w` (weight) and intercept `b` (bias). Changing `w` and `b` tilts and shifts the line across the plane. The set of all functions reachable by varying `θ` is called the **hypothesis space**. A straight line has a tiny hypothesis space; a deep neural network with billions of weights has an astronomically vast hypothesis space capable of approximating nearly any continuous function.

## Supervised vs. self-supervised learning

Where do the target labels `y` come from?

- **Supervised learning:** humans (or an external process) provide explicit input-output pairs `(xᵢ, yᵢ)` — an image paired with the label *"cat"*, or a medical scan paired with a diagnosis. Collecting high-quality human labels is expensive, which limits dataset size.
- **Self-supervised learning:** the data labels *itself*. In language modeling, you take any raw text from the internet — say *"The quick brown fox"* — and slide a window across it: given *"The"*, predict *"quick"*; given *"The quick"*, predict *"brown"*; given *"The quick brown"*, predict *"fox"*. Every single token in trillions of words of web text automatically becomes a training example with zero human annotation.

Self-supervised next-token prediction is what unlocked internet-scale pretraining for Large Language Models.

## Key ideas

- A machine learning model is a fixed architecture `f_θ(x)` whose behavior is controlled by a vector of tunable parameters `θ`.
- Training means searching parameter space for values of `θ` that perform well on data rather than hand-coding rules.
- Supervised learning requires human-provided labels; self-supervised learning constructs targets directly from raw data (such as predicting the next token).

## Where this leads

- Next: [Loss functions and empirical risk](02-loss-functions-and-empirical-risk.md)
- Related: [Software 2.0 and the LLM OS](../large-language-models/07-history/09-software-2-and-the-llm-os.md)
