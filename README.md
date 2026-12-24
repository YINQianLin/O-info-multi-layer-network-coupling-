# Higher-Order Coupling in Multilayer Socio-Economic Networks via O-Information

A model-free information-theoretic framework to quantify higher-order **synergy** and **redundancy** across multilayer enterprise and urban networks using Python and [JIDT (Java Information Dynamics Toolkit)](https://github.com/jlizier/jidt).

## Motivation
Conventional coupling metrics in regional and economic studies (e.g., Coupling Coordination Degree Models or Haken's synergetic models) either capture mere numerical dispersion or rely on adiabatic elimination assumptions that rarely hold in fast-evolving economic systems. Following Rosas et al. (2019), this repository explores **O-information ($\Omega$)** as a non-parametric measure of higher-order interdependencies across aligned multilayer resource flows (e.g., innovation, supply-chain, and financial networks):

$$\Omega(X^n) = \text{TC}(X^n) - \text{DTC}(X^n)$$

- $\Omega > 0$: **Redundancy-dominated** coupling (functional buffering / substitutability)
- $\Omega < 0$: **Synergy-dominated** coupling (emergent complementarity)

## Repository Structure
- `local_o_information_jidt.ipynb`: Core pipeline calling JIDT's continuous KSG (Kraskov–Stögbauer–Grassberger) $k$-NN mutual information estimator via `jpype` to compute system-level and local (pointwise) O-information.

## Requirements
- Python 3.9+ (`numpy`, `pandas`, `jpype1`)
- Java Runtime Environment (JRE)
- JIDT (`infodynamics.jar`)

## Methodological Notes & Ongoing Work
Empirical experiments on sparse, continuous economic time-series reveal that local $k$-NN (KSG) estimation is sensitive to sample noise and network sparsity. Future iterations explore:
1. Gaussian Copula Mutual Information (GCMI) estimators for improved robustness under continuous distributions;
2. Triadic Partial Information Decomposition (PID) to separate pure synergy, redundancy, and unique information in production and innovation networks.

## Reference
- Rosas, F. E., Mediano, P. A. M., Gastpar, M., & Jensen, H. J. (2019). Quantifying high-order interdependencies via multivariate extensions of the mutual information. *Physical Review E*, 100(3), 032305.
