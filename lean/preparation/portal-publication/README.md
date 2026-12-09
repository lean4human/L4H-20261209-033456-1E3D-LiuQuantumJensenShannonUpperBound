# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Liu’s upper bound for base-2 quantum Jensen–Shannon divergence by quantum triangular discrimination

## Original statement

    Does the inequality
    $$
    \operatorname{QJS}_2(\rho_0,\rho_1)\le \operatorname{QTD}(\rho_0,\rho_1)
    $$
    hold for every pair of density matrices $\rho_0,\rho_1$ on a common finite-dimensional complex Hilbert space? Here
    $$
    \operatorname{QJS}_2(\rho_0,\rho_1)
    = S_2\!\left(\frac{\rho_0+\rho_1}{2}\right)
    -\frac{S_2(\rho_0)+S_2(\rho_1)}{2},
    \qquad S_2(\rho)=-\operatorname{Tr}(\rho\log_2\rho).
    $$
    With $\Delta=\rho_0-\rho_1$ and $B=(\rho_0+\rho_1)^{-1/2}$, the quantum triangular discrimination in Definition 3.1 is
    $$
    \operatorname{QTD}(\rho_0,\rho_1)=\tfrac12\operatorname{Tr}(\Delta B\Delta B).
    $$
    Orthogonal supports give equality at one.

## Source or original work

    Yupan Liu, Quantum state testing beyond the polarizing regime and quantum triangular discrimination, arXiv:2303.01952v5, 31 August 2025. §1.3, “Improved inequalities on the quantum triangular discrimination,” p. 7 (PDF p. 9), upper inequality.

## Definitions and assumptions

    Both matrices are positive semidefinite and have trace one. The inverse square root is evaluated on the support of $\rho_0+\rho_1$ and extended by zero on its kernel. In the entropy, the summand $x\log_2 x$ at $x=0$ is zero.
