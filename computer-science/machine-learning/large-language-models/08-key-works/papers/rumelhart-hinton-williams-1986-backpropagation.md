# Rumelhart, Hinton & Williams (1986): Backpropagation

**Prerequisites:** [Autograd and backpropagation](../../../01-learning-from-data/04-autograd-and-backpropagation.md)

```mermaid
flowchart LR
    IN["Input Layer"] --> HID["Hidden Layer<br/>(Learns internal features)"] --> OUT["Output Layer"]
    OUT -. "Error gradient propagated backward via chain rule" .-> HID -.-> IN
```

## Citation and context

- **Authors:** David E. Rumelhart, Geoffrey E. Hinton, and Ronald J. Williams (UC San Diego & Carnegie Mellon)
- **Published:** *Nature*, Vol. 323, pp. 533–536, October 1986 (*"Learning representations by back-propagating errors"*)

Following Minsky and Papert's 1969 critique of single-layer perceptrons, neural networks languished because researchers lacked a widely understood method to train hidden layers. Although reverse-mode automatic differentiation had been discovered earlier (Linnainmaa 1970; Werbos 1974), Rumelhart, Hinton, and Williams popularized backpropagation and demonstrated *why* it mattered.

## Core ideas and results

- Applied the multivariable chain rule recursively backward from the output error to compute exact weight gradients for every hidden layer.
- Demonstrated that hidden units spontaneously discover meaningful internal **distributed representations** (for example, learning family-tree relationships like "father of" or "same nationality" without being told those concepts explicitly).

## Connections and reception

The paper revitalized connectionism in the late 1980s and remains the exact gradient-computation engine inside PyTorch, JAX, and every modern LLM.

- See also: [Geoffrey Hinton](../../09-people/geoffrey-hinton.md), [Karpathy's micrograd](../karpathy/micrograd.md)
