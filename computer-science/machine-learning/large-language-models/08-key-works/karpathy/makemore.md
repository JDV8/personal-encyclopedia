# makemore (Parts 1–5) — language modeling to WaveNet

**Prerequisites:** [micrograd](micrograd.md), [Neural networks](../../../02-neural-networks/README.md)

- **YouTube lectures (September–November 2022):**
  - Part 1 (Bigrams): [https://www.youtube.com/watch?v=PaCmpygFfXo](https://www.youtube.com/watch?v=PaCmpygFfXo)
  - Part 2 (MLP / Bengio 2003): [https://www.youtube.com/watch?v=TCH_1BHY58I](https://www.youtube.com/watch?v=TCH_1BHY58I)
  - Part 3 (Activations, Gradients & BatchNorm): [https://www.youtube.com/watch?v=P6sfmUTpUmc](https://www.youtube.com/watch?v=P6sfmUTpUmc)
  - Part 4 (Becoming a Backprop Ninja): [https://www.youtube.com/watch?v=q8SA3rM6ckI](https://www.youtube.com/watch?v=q8SA3rM6ckI)
  - Part 5 (Building a WaveNet): [https://www.youtube.com/watch?v=t3YJ5hKiMQ0](https://www.youtube.com/watch?v=t3YJ5hKiMQ0)

```mermaid
flowchart LR
    P1["Part 1: Bigram<br/>Loss ~2.45"] --> P2["Part 2: Bengio MLP<br/>Loss ~2.12"] --> P3["Part 3: Kaiming + BatchNorm<br/>Healthy gradients"] --> P4["Part 4: Manual Backprop<br/>Fused dL/dz = p - y"] --> P5["Part 5: WaveNet<br/>Context 8, Loss ~1.99"]
```

## What each lecture unlocks

- **Part 1 (Bigrams):** Builds a character-level name generator on 32,000 names via counting, derives negative log-likelihood loss, and proves that a 1-layer neural network with one-hot inputs converges to the exact same table — with fake-count smoothing mathematically equivalent to L2 regularization ([01:50:18](https://www.youtube.com/watch?v=PaCmpygFfXo&t=6618s)).
- **Part 2 (MLP):** Implements Bengio et al. (2003), introduces `F.cross_entropy`, minibatches, learning-rate sweeps, train/dev/test splits, and plots learned 2D character embeddings showing vowels clustering spontaneously ([01:05:27](https://www.youtube.com/watch?v=TCH_1BHY58I&t=3927s)).
- **Part 3 (Activations & BatchNorm):** Diagnoses hockey-stick initial loss, saturated `tanh` dead neurons, Kaiming initialization, BatchNorm's subtle batch-coupling bugs, and Karpathy's four live diagnostic histograms including the **`10⁻³` update-to-data ratio** ([01:39:55](https://www.youtube.com/watch?v=P6sfmUTpUmc&t=5995s)).
- **Part 4 (Backprop Ninja):** Hand-derives tensor gradients through cross-entropy and BatchNorm (including Bessel's correction) so students never treat autograd as a leaky black box.
- **Part 5 (WaveNet):** Expands context from 3 to 8 characters using hierarchical binary fusion (dilated causal convolutions), dropping validation loss under 2.0 and illustrating disciplined iterative engineering.

- Related lessons: [N-grams and neural language models](../../../02-neural-networks/05-n-grams-and-neural-language-models.md), [Initialization and normalization](../../../02-neural-networks/03-initialization-and-normalization.md), [Recurrent networks, LSTMs, and WaveNet](../../../02-neural-networks/06-recurrent-networks-lstms-and-wavenet.md)
