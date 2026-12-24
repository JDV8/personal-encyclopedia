# Backpropagation and the deep learning resurgence

**Prerequisites:** [Perceptrons and the AI winters](03-perceptrons-and-the-ai-winters.md), [Autograd and backpropagation](../../01-learning-from-data/04-autograd-and-backpropagation.md)

Through the 1990s and early 2000s, neural networks were widely dismissed by the mainstream machine learning community (which favored Support Vector Machines, kernel methods, and random forests) as finicky, theoretically messy, and impractical. A small, stubborn group of researchers — especially **Geoffrey Hinton**, **Yann LeCun**, and **Yoshua Bengio** (later dubbed the "Godfathers of Deep Learning," winning the 2018 Turing Award) — kept the flame alive until three ingredients finally converged in 2012.

```mermaid
flowchart LR
    A["1. Algorithm<br/>Backprop (1986), CNNs (1989),<br/>ReLU, Dropout, Bengio NLM (2003)"] --> X["2012 AlexNet Inflection Point<br/>(Crushed ImageNet by >10%)"]
    B["2. Big Data<br/>ImageNet (14M labeled images)<br/>& Web-scale text"] --> X
    C["3. Parallel Hardware<br/>NVIDIA CUDA GPUs (2006+)"] --> X
```

## Key milestones from 1986 to 2012

- **1986 — Backpropagation popularized:** David Rumelhart, Geoffrey Hinton, and Ronald Williams published their *Nature* paper showing that backpropagation could train hidden layers of multi-layer neural networks to discover useful internal representations automatically (building on earlier reverse-mode AD work by Linnainmaa 1970 and Werbos 1974).
- **1989–1998 — LeNet:** Yann LeCun combined backpropagation with **Convolutional Neural Networks (CNNs)** to read handwritten zip codes and bank checks commercially — proving deep learning worked on real-world pixels.
- **2003 — Neural Language Models:** Yoshua Bengio et al. introduced learned word embeddings in a neural network predicting next words — the direct ancestor of every LLM.
- **2012 — AlexNet (the Big Bang of modern AI):** Alex Krizhevsky, **Ilya Sutskever**, and **Geoffrey Hinton** at the University of Toronto trained a deep 8-layer CNN with ReLU and Dropout on **two consumer NVIDIA GTX 580 gaming GPUs** in CUDA, smashing the ImageNet visual recognition benchmark by **more than 10 percentage points** over every hand-engineered computer vision system!

Overnight, the entire field pivoted to deep learning on GPUs. Within five years, the same recipe — deep architectures + backprop + massive datasets + GPUs — would sweep speech recognition, board games (AlphaGo, 2016), and natural language processing.

## Key ideas

- Rumelhart, Hinton & Williams (1986) showed backpropagation could train hidden representations in deep networks.
- Hinton, LeCun, and Bengio advanced deep architectures through decades of skepticism.
- AlexNet (2012) united deep neural nets, large datasets (ImageNet), and CUDA GPUs — triggering the modern deep learning era.

## Where this leads

- Next: [Word2Vec and Seq2Seq](05-word2vec-and-seq2seq.md)
- Related: [Rumelhart, Hinton & Williams (1986) overview](../08-key-works/papers/rumelhart-hinton-williams-1986-backpropagation.md), [Geoffrey Hinton profile](../09-people/geoffrey-hinton.md)
