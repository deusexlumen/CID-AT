# CID-AT: Condensation-Information-Density + Assembly Theory

A focused exploration of whether Assembly Theory's assembly index can be coupled to non-equilibrium statistical mechanics to describe information-condensing systems near critical points.

**Status:** Work in progress — mathematically explicit in parts, heuristic in others. See [LIMITATIONS.md](LIMITATIONS.md) for an honest self-assessment.

---

## What this is

The core question: can the **assembly index** (AI) — a measure of historical path-complexity from Assembly Theory — act as a **quenched disorder field** in a Landau-Ginzburg statistical mechanics framework? If so, does historical path-dependence modify critical exponents near phase transitions in a physically meaningful way?

This leads to a concrete technical problem: coupling an Assembly-Index gradient to a relaxational order-parameter dynamics produces non-gradient terms that break detailed balance. This repository explores strategies to restore thermodynamic consistency.

**This is a hobby project.** No institutional affiliation. The goal is rigorous thinking about a hard question, not a claim to a solved theory of everything.

---

## Repository contents

| Document | Content | Maturity |
|----------|---------|----------|
| `OTU_K1.md` | Non-gradient dynamics — four strategies for thermodynamic consistency | Most developed — mathematically explicit, but proofs remain sketches |
| `OTU_K2.md` | Regularization at C=1 — how assembly index modulates critical divergence | Physically motivated, but the combined regularization is ad-hoc |
| `OTU_K3.md` | Hierarchical multiscale structure — slaving and temporal consistency | Structural proposal, inter-level couplings are parameterized, not derived |
| `OTU_K4.md` | Holographic entropy bounds — preventing superlinear entropy production | Motivated by analogy to Bekenstein and Planck limits |
| `OTU_K5.md` | Gravitational component — speculative derivation from causal-set DAG | Highly speculative — see [LIMITATIONS.md](LIMITATIONS.md) |
| `LIMITATIONS.md` | Honest self-assessment of what works, what doesn't, and what's open | Living document |
| `SCIENCE.md` | Guided reading path for scientists — 15-minute overview | Entry point for researchers |

---

## For scientists

**Start with [SCIENCE.md](SCIENCE.md).** It separates what is technically defensible from what is exploratory, and identifies one concrete falsifiable prediction.

The most rigorous component is **OTU K1** (non-gradient stochastic PDEs with information-theoretic couplings). If you work on non-equilibrium critical phenomena, active matter, or coupled stochastic dynamics, this is a recognizable problem in unfamiliar language.

---

## What we are asking

Not a review of a finished theory. One narrow question:

> **Has the coupling of Assembly Index to Landau-Ginzburg order parameters been explored? And if not, is there a fundamental reason why historical path-complexity and continuous phase transitions should not mix?**

If you know of existing work, or see a category error, we would genuinely appreciate a pointer.

---

## Honest note on scope

This repository deliberately **does not** claim to unify matter, life, consciousness, and gravity. Those directions exist in the author's earlier work (archived elsewhere), but they are excluded here because they are not defensible at the same level as the core statistical mechanics problem.

If you are looking for a theory of everything, this is the wrong repository.

---

*Last updated: 2025-05-23*
*No version number — this is a sandbox.*

---

© 2025 deusexlumen. All Rights Reserved. / Alle Rechte vorbehalten.
