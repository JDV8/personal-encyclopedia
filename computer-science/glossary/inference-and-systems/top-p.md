# Top-p (Nucleus sampling)

A dynamic decoding filter (Holtzman et al., 2019) that keeps only the smallest set of top-ranked tokens whose cumulative probability reaches p (e.g., 0.90), adapting candidate count automatically to model certainty.

**Learn more:** [Decoding and sampling strategies](../../machine-learning/large-language-models/05-inference-and-systems/02-decoding-and-sampling-strategies.md)

**See also:** [Top-k sampling](../inference-and-systems/top-k.md), [Greedy decoding](../inference-and-systems/greedy-decoding.md)
