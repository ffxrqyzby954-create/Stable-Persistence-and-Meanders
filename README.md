# First passage under stable limits and near-unit autoregression

**Zhouding Liu** · Research preprint · 7 pages

[Read the paper](Stable_Persistence.pdf) · [LaTeX source](Stable_Persistence.tex) · [Conjectures 6.1 and 6.2, pp. 19–20](https://pdfs.assets.alphaxiv.org/2608.17927v3.pdf#page=19)

## The two conjectures

How often does sampling miss an excursion below zero? [Mendonça and Smii](https://arxiv.org/abs/2608.17927v3) conjectured the sharp first-order survival rates for autoregressions driven by symmetric and skewed strictly stable noises as the autoregressive coefficient approaches one.

## Results

Theorem 1.1 proves both conjectures. For $X_j=a X_{j-1}+\xi_j$, write $\Lambda(a)$ for the exponential rate of survival above a fixed threshold. Suppose the i.i.d. innovations are in the domain of attraction **without centering** of a strictly stable law of index $\alpha$ with positivity parameter $0<\rho<1$. Then

$$
\lim_{a\uparrow1}\frac{\Lambda(a)}{\log(1/a)}=\alpha(1-\rho).
$$

The symmetric value is $\alpha/2$. Corollary 5.1 gives a direct proof of the equivalent stationary dense-sampling limit, including jump processes.

- For a fixed starting point at or above the threshold, Theorem 1.1 also gives the logarithmic survival asymptotic when the time horizon and the coefficient vary together at arbitrary relative speeds.
- Theorem 2.1 treats independent triangular arrays with stable limits along every growing prefix. At the critical moment order $\alpha(1-\rho)$ it gives the logarithmic rate. A higher moment gives survival probability ratios and convergence of the conditioned path to a stable meander.
- Proposition 4.1 applies this to deterministic weighted walks. Section 6 shows how a rare first increment can change the conditional limit while preserving the logarithmic rate.

This is an AI-assisted, unrefereed proof. Independent checks of the conditioning argument, the critical moment bound and the passage to general attraction domains are welcome.

Build with `latexmk -pdf Stable_Persistence.tex` using TeX Live.

**Keywords** — persistence, AR(1), near-unit root, stable innovations, stable meander, Lamperti transform, dense sampling, weighted random walks, triangular arrays.
