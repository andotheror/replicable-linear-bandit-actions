# The Minimax Cost of Replicating Linear Bandit Actions

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/the-minimax-cost-of-replicating-linear-bandit-actions.html) | [DOI](https://doi.org/10.5281/zenodo.25627444) | [alphaXiv](https://www.alphaxiv.org/abs/2701.replicating-linear-bandit-actions)

How much regret does it cost to reproduce every action in a stochastic linear bandit? For unit actions and parameters in dimension $d$, horizon $T$ and a small disagreement allowance $\rho$, we prove the minimax rate $\min\{T,d^{3/2}\sqrt T/\rho\}$ up to universal constants. The upper bound applies to every fixed compact action set. The lower bound holds on the Euclidean ball with Gaussian noise, even for fully adaptive policies. It uses a different geometry for each possible action sequence. A determinant bound converts the trace budget of that sequence into a perimeter cost, while replicability limits the total perimeter that the policy can afford. We also characterize the minimax regret on every centered ellipsoid in terms of its ordered semiaxes. The full replication price persists even in small neighborhoods of a strong signal, down to a critical angular scale. For $d\ge2$ and a prescribed small failure probability $\delta$, the sharp path-regret quantile on the ball is of order $\min\{T,d^{3/2}\sqrt T/\rho+\sqrt{dT\log(1/\delta)}\}$. We also characterize the tradeoff with expected regret.

Research question: How much extra regret is needed to reproduce the same sequence of stochastic linear bandit actions across independent runs with shared randomness?

Keywords: linear bandits, replicability, ellipsoids, minimax regret
