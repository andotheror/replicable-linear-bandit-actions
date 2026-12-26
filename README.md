# The Minimax Cost of Replicating Linear Bandit Actions

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/the-minimax-cost-of-replicating-linear-bandit-actions.html) | [DOI](https://doi.org/10.5281/zenodo.25627444)

How much regret is required to replicate every action of a stochastic linear bandit on independent data with the same random seed?

For dimension d, horizon T and small disagreement tolerance ρ, the minimax expected regret is Θ(min{T, d√(dT)/ρ}), so the price of replicating actions grows inversely with ρ until the linear cap. The upper bound covers fixed compact action sets under the stated norm constraints. The matching lower bound holds on the Euclidean ball with Gaussian noise, even for adaptive policies. For ellipsoidal action sets, the ordered semiaxes determine the rate. The paper also characterizes how a high-probability guarantee on realized action sequences trades off against expected regret.

Keywords: linear bandits, replicability, ellipsoids, minimax regret
