# Limitations and Open Problems

This document exists because a repository that claims to be flawless is a repository that cannot be trusted.

---

## What is rigorous (or close to it)

### OTU K1: Non-gradient dynamics
The Landau-Ginzburg master equation, when coupled to Assembly-Index gradients, contains non-gradient terms (η·Φ, ξ·∇AI, ζ·∇K) that break detailed balance. OTU K1 explores four strategies to restore thermodynamic consistency:

1. **GENERIC embedding** — reformulate non-gradient terms as reversible Poisson flows
2. **Multiplicative noise** — absorb residual non-conservative effects into fluctuation dynamics
3. **MFT path measures** — modify the Martin-Siggia-Rose action to include off-diagonal response
4. **Extended gradient structure** — meta-functionals on an extended thermodynamic manifold

These are mathematically meaningful directions. However, **none of them is proven to work for the specific coupled system described here.** They are research programs, not theorems.

### OTU K2: Regularization at C = 1
The information condensation point C = 1 naively produces a diverging correlation length ξ ~ |C−1|^{−ν}. OTU K2 proposes four physical regularization mechanisms:

1. Intrinsic coherence cutoff (mean free path of information carriers)
2. Dynamical regularization (critical slowing prevents equilibrium divergence)
3. Fractal effective dimension (anomalous diffusion at C = 1)
4. Assembly-Index Modulation of Criticality (AIMK)

The synthesis combining all four is **physically motivated but mathematically ad-hoc.** We do not have a microscopic derivation of the combined cutoff function.

---

## What is heuristic

### The "Toast Efficiency"
The function η_thermo = 4C / (1+C)^2 is postulated, not derived. It is a convenient one-parameter function with a maximum at C = 1. There is no microscopic argument from statistical mechanics, information theory, or thermodynamics that selects this specific form.

**Verdict:** Useful as a phenomenological ansatz, but not a fundamental principle.

### OTU K5: Gravitational component
The causal-set-DAG derivation of a modified Einstein field equation is **highly speculative.** It is presented as a research vision, not a theory. See below under "What is problematic."

---

## What is problematic

### Kolmogorov complexity as an observable
The framework uses Kolmogorov complexity K(x) as a fundamental quantity. K(x) is **uncomputable by definition.** The practical workaround uses gzip compression length as an upper-bound proxy. This is pragmatic but not rigorous.

**Mitigation:** K(x) is treated as a limiting concept and gzip-KID as an operational approximation. The distinction is explicit.

### Double-counting of Landauer costs
The master equation contains three terms that each imply information processing (LG relaxation, FEP coupling, Assembly gradient). Each incurs Landauer erasure costs, but the framework does not provide a consistent joint accounting. The total entropy production is not guaranteed to satisfy the Second Law for all parameter regimes.

**Status:** Open. Identified as a hard problem, not swept under the rug.

### OTU K5: Gravity
OTU K5 proposes that a modified Einstein equation emerges from the path entropy of a causal-set DAG via a generalized Verlinde principle. This is the weakest component of the repository because:

- No existence proof for the inter-level Poisson structure
- No convergence proof for the causal-set coarse-graining to a non-local gravitational kernel
- The MOND acceleration a_0 ~ cH_0 is reproduced as an emergent limit, but the numerical coefficient is not predicted from DAG parameters
- The modified Einstein equation is presented as an approximation of a deeper kernel, but the kernel itself is not derived from first principles

**Action taken:** OTU K5 is explicitly labeled as speculative. It is not presented as part of the "core" statistical mechanics work.

---

## What we do not know

| Question | Why it matters | Current status |
|----------|---------------|----------------|
| Does the GENERIC embedding of non-gradient terms admit a stationary distribution? | Without this, dynamics may exhibit limit cycles or chaos | Open — no existence proof |
| What is the correct inter-level coupling λ_{nm} for hierarchical slaving? | Needed to make the multiscale structure predictive | Open — ad-hoc parameterization |
| Can the holographic brake and Planck saturation be derived from a microscopic model? | Otherwise they are phenomenological cutoffs | Open — motivated by analogy |
| Does the causal-set DAG coarse-grain to a non-local kernel with MOND behavior? | Central claim of OTU K5 | Open — no simulation exists |
| What is the experimental signature of AI-modulated criticality? | Needed to turn the framework into science | Partially addressed — see SCIENCE.md |

---

## Bottom line

This repository contains **one genuinely interesting mathematical physics problem** (non-gradient SPDEs with information-theoretic couplings), **one falsifiable prediction** (AI-dependent critical exponents in hierarchical systems), and **one speculative research vision** (OTU K5, gravity). The speculation is labeled as such. Do not confuse the two.

---

*This document is a living file. If you find an inaccuracy in our self-assessment, please open an issue.*
