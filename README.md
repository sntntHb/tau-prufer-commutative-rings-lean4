# FORM-20821: Characterization of Commutative $\tau$-Prüfer Rings (Problem 11.2)

[![Verify Lean 4](https://github.com/sntntHb/tau-prufer-commutative-rings-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/tau-prufer-commutative-rings-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25311559.svg)](https://doi.org/10.5281/zenodo.25311559)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234975-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4975)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Target Paper & Open Problem

- **Paper:** R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, Scholars Journal of Physics, Mathematics and Statistics **13**(10) (2026), 331–349. DOI: `10.36347/sjpms.2026.v13i10.002`.
- **Resolved Open Conjecture (Problem 11.2, second part, p. 343):**
  > Call $R$ $\tau$-Prüfer if every $\tau$-torsion-free module is flat. ... For a commutative ring $R$ and a torsion theory $\tau$ of finite type with $\tau(R) = 0$, is $R$ $\tau$-Prüfer if and only if the ring of quotients $`R_\tau`$ is von Neumann regular and every finitely generated ideal $I$ with $`R_\tau I = R_\tau`$ is projective?

## Resolution Summary

We prove that the answer is **YES**, in full generality (for every commutative ring $R$ with $1$ and every hereditary torsion theory $\tau$ of finite type with $\tau(R) = 0$), and formalize the complete proof from first principles in standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports).

### Main Formalized Theorem (`TauPrufer.tau_prufer_iff`)

```lean
theorem tau_prufer_iff
    {R : Type u} [CommRing R]
    (F : GabrielFilter R)
    (hFT : F.IsFiniteType)
    (hR : IsTorsionFree F R) :
    letI := RingOfQuotients.commRing hR
    IsTauPrufer F ↔
      (IsVonNeumannRegular (RingOfQuotients F) ∧
       ∀ I : Ideal R, I.IsFG → ExtIdealEqTop F hR I → IsProjective R I.asMod)
```

All objects are constructed from scratch inside `TauPrufer.lean`:
- Commutative rings, modules, linear maps, finite sums, ideals, and maximal ideals.
- Krull's theorem (`Ideal.exists_maximal_ideal_ge`) via Bourbaki–Witt fixed-point reasoning.
- Equational flatness (`IsFlat`), lifting-property projectivity (`IsProjective`), and finite dual bases (`HasDualBasis`).
- Determinant-free Nakayama elimination (`nakayama_elim_aux`) and projectivity of finitely generated flat ideals with zero annihilator (`fg_flat_ideal_zero_ann_hasDualBasis`).
- Explicit quotient-type construction of the ring of quotients $`R_\tau = \varinjlim_{I \in \mathfrak{F}} \mathrm{Hom}_R(I, R)`$ (`RingOfQuotients F`).
- Both directions of the characterization (`tau_prufer_imp`, `tau_prufer_of`) and the combined equivalence (`tau_prufer_iff`).

## Verification

- **Lean 4:**
  ```bash
  lean TauPrufer.lean
  ```
  Expected output:
  ```
  'TauPrufer.tau_prufer_iff' depends on axioms: [propext, Classical.choice, Quot.sound]
  ```
- **Python verification & static audit:**
  ```bash
  python3 verify_all.py
  ```
