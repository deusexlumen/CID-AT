# For Scientists: A Guided Path

This document is written for the working scientist who has 15 minutes and wants to know whether anything in this repository is worth their time. We respect your time and will not waste it.

---

## The 30-second summary

This repository explores whether **Assembly Theory** (historical path-complexity quantified by the assembly index, AI) can be coupled to **statistical mechanics** (specifically Landau-Ginzburg order-parameter theory) to describe how information-condensing systems behave near critical points.

The most defensible content is **OTU K1** (non-gradient stochastic dynamics) and **OTU K2** (regularization at C = 1). OTU K3–K5 grow progressively more speculative.

**If you read nothing else, read `OTU_K1.md`.**

---

## What we actually know how to do

### 1. Framing a well-defined mathematical problem

When you couple an Assembly-Index gradient to a Landau-Ginzburg order parameter, the resulting Langevin equation contains non-gradient terms:

∂ψ/∂t = −δF/δψ + η·Φ + ξ·∇AI + ζ·∇K + noise

where Φ is a variational free energy (not a functional of ψ), and ∇AI, ∇K are spatial gradients of non-local information measures. These terms break detailed balance. The question — *can detailed balance be restored, and if so, how?* — is a legitimate problem in non-equilibrium statistical mechanics.

OTU K1 treats this problem seriously and explores four strategies: GENERIC embedding, multiplicative noise, MFT path measures, and extended gradient structures.

**Why you might care:** If you work on non-equilibrium critical phenomena, active matter, or coupled stochastic PDEs, this is a recognizable problem dressed in unfamiliar language.

### 2. Identifying a regularization mechanism

At the "information condensation point" C = 1, the correlation length ξ ~ |C−1|^{−ν} appears to diverge. In a finite biological system this would be regularized by system size, but that is unsatisfying. OTU K2 proposes that the assembly index itself acts as a **quenched historical disorder field** that modifies the critical exponent:

ξ_eff(C, AI) = ξ_0 [ |C−1|^{ν_0} + Δ_0 exp(−AI / AI_ref) ]^{−1}

For systems with high AI (e.g., evolved biological networks), the divergence is regularized by the frozen historical structure. This is physically plausible because high-AI systems break translation symmetry by construction.

**Why you might care:** If you work on disordered critical phenomena, random-field Ising models, or biological criticality, this is a concrete claim about how disorder strength correlates with path-complexity.

---

## One falsifiable prediction

Here is the only prediction in this repository that we believe is concrete enough to be tested without buying into the entire framework:

> **Prediction:** In hierarchical systems with high assembly index (AI ~ 10^3–10^4), the effective correlation length at the information-condensation point should be finite and AI-dependent, not diverging with the 3D Ising exponent ν ≈ 0.63. If measured across spatial scales (e.g., multi-electrode arrays at different resolutions), the avalanche critical exponents should vary with the scale-dependent effective AI of the network structure.

**How to test it:**
- Measure neuronal avalanche size distributions on micro-scale (60-electrode MEA, ℓ ~ 0.2 mm) and meso-scale (512-electrode MEA, ℓ ~ 2 mm).
- Quantify the effective assembly index of the recorded network topology.
- Check whether the power-law exponent α differs between scales in a way that correlates with AI.

**Why this matters:** If α is the same across scales (universal Ising), the prediction is falsified. If α decreases with increasing AI (as the regularization formula predicts), it warrants further investigation.

**Note:** We are not claiming this has been observed. We are claiming it is observable.

---

## What we are asking from you

We are not asking you to review a 200-page theory of everything. We are asking a narrow technical question:

> **Is the coupling of Assembly Index to Landau-Ginzburg order parameters a direction that has been explored, or is there a fundamental reason why historical path-complexity and continuous phase transitions should not mix?**

If the answer is "this has been done by X in 20XX, see [ref]" — that is a gift.

If the answer is "this is a category error because of Y" — that is also a gift.

If the answer is "nobody has done it, and it is not obviously wrong" — then OTU K1 and OTU K2 might be worth developing into a real paper.

---

## What you should ignore

Unless you enjoy reading speculative notebooks, we recommend skipping OTU K5 (gravitational component). It is labeled as highly speculative in [LIMITATIONS.md](LIMITATIONS.md) and is not part of the core statistical mechanics work.

---

## Reading order (15-minute path)

1. **This document** (3 minutes — you are here)
2. `OTU_K1.md` — Sections 1 and 2 (10 minutes)
3. `OTU_K2.md` — Section 5 (AIMK) and the synthetic equation in Section 7 (2 minutes)

If after those 15 minutes you think "this is either wrong or already known," you can stop. If you think "this is not obviously wrong and possibly new," then the rest of the OTU documents are there.

---

## Context about the author

This is a spare-time project by a single person with no institutional affiliation in physics or neuroscience. The author is aware that this carries a high "crank risk" signal. The repository is structured to make that risk explicit: speculative content is quarantined in OTU K5 with explicit caveats, and this document exists to prevent you from wasting time unless you want to.

If you choose to engage, thank you. If you choose not to, also fine.

---

*Last updated: 2025-05-23*
