# Jacobian matrix

The m × n matrix of all first-order partial derivatives ∂yᵢ/∂xⱼ of a vector-valued function mapping ℝⁿ to ℝᵐ. Autograd frameworks rarely materialize full Jacobians explicitly, instead computing vector-Jacobian products (VJPs) during reverse-mode backpropagation.

**Learn more:** [Calculus, derivatives, and the chain rule](../../foundations/03-calculus-derivatives-and-the-chain-rule.md)

**See also:** [Backpropagation](../neural-networks-and-training/backpropagation.md), [Chain rule](../math-and-information/chain-rule.md)
