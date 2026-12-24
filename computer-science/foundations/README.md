# Foundations

Before talking about neural networks or Large Language Models, you need the mathematical and computational vocabulary they are built from. Modern language models are not mysterious brains; they are enormous compositions of linear algebra, multivariable calculus, probability, information theory, and floating-point arithmetic running in parallel on graphics hardware. This section builds those six pillars from the ground up so every equation later in the course feels concrete and inevitable.

**Prerequisites:** none. Basic high-school algebra and familiarity with reading simple code are enough.

## Suggested reading order

Read the six lessons in numerical order. Vectors and matrices give you the representation of data and computation; calculus gives you the mechanism for learning; probability and information theory give you the objective that language models optimize; floating-point arithmetic and GPUs explain what physically happens when those equations run on silicon.

## Contents

1. [Vectors and dot products](01-vectors-and-dot-products.md) — representing meaning and state as lists of numbers, geometry in high dimensions, cosine similarity, and why the dot product is the core operation of attention.
2. [Matrices and linear transformations](02-matrices-and-linear-transformations.md) — matrices as functions that warp space, matrix multiplication as batched dot products, shapes and broadcasting, and why neural layers are linear maps.
3. [Calculus, derivatives, and the chain rule](03-calculus-derivatives-and-the-chain-rule.md) — rates of change, partial derivatives, gradients pointing uphill, Jacobians, and the chain rule that powers backpropagation.
4. [Probability and distributions](04-probability-and-distributions.md) — random variables, conditional probability, expectation, softmax, and why language modeling is estimating a probability distribution over next tokens.
5. [Information theory, entropy, and cross-entropy](05-information-theory-entropy-and-cross-entropy.md) — Claude Shannon's measure of surprise, entropy, cross-entropy loss, KL divergence, perplexity, and why predicting the next token is equivalent to compression.
6. [Floating-point numbers and GPU parallelism](06-floating-point-numbers-and-gpu-parallelism.md) — how computers approximate real numbers (FP32, FP16, BF16), numerical precision, memory bandwidth versus compute, and why GPUs made deep learning possible.

## References & further reading

- Gilbert Strang, *Introduction to Linear Algebra* (Intermediate). The clearest textbook on vectors, matrices, and the geometric intuition behind linear transformations.
- 3Blue1Brown (Grant Sanderson), *Essence of Linear Algebra* and *Essence of Calculus* (Beginner). Visual video series that build geometric intuition for matrix multiplication, dot products, and derivatives.
- Sheldon Ross, *A First Course in Probability* (Intermediate). Standard introduction to distributions, conditional probability, and expectation.
- Thomas M. Cover and Joy A. Thomas, *Elements of Information Theory* (Advanced). The definitive textbook on entropy, cross-entropy, KL divergence, and data compression.
- David A. Patterson and John L. Hennessy, *Computer Organization and Design* (Intermediate). Clear grounding in floating-point arithmetic, memory hierarchies, and parallel hardware.
- David J. C. MacKay, *Information Theory, Inference, and Learning Algorithms* (Intermediate). Bridges probability, Shannon information, and neural networks in one cohesive volume.
