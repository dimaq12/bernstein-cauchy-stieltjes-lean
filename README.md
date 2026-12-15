# Power conjugations of Bernstein functions and products of generalised Stieltjes transforms

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25173381.svg)](https://doi.org/10.5281/zenodo.25173381)

Author: Dmitry Serikov (dmitry.serikoff@gmail.com) · Repository: https://github.com/dimaq12/bernstein-cauchy-stieltjes-lean · Zenodo DOI: [10.5281/zenodo.25173381](https://doi.org/10.5281/zenodo.25173381) (all versions: [10.5281/zenodo.25173380](https://doi.org/10.5281/zenodo.25173380))

Lean 4 formalisation accompanying the paper
[*Power conjugations of Bernstein functions and products of generalised Stieltjes transforms*](paper/bernstein_cauchy_stieltjes.pdf).

For a Bernstein function $\psi \in \mathcal{BF}$, with Lévy–Khintchine representation
$\psi(z) = a + bz + \int_{(0,\infty)} (1 - e^{-tz})\,\nu(\mathrm dt)$, and $\alpha \in (0,1)$, let
$T_\alpha\psi(z) = \psi(z^\alpha)^{1/\alpha}$. It is known that $T_\alpha(\mathcal{BF}) \subseteq \mathcal{BF}$
for $\alpha \le 1/2$. We show that $T_\alpha(1 - e^{-z})$ is not a Bernstein function for all
$\alpha < 1$ sufficiently close to $1$. We also show that the class $\mathcal F_X$ of Batty, Gomilko
and Tomilov is not closed under geometric means on Banach spaces with a conditional basis
(Remark 4.5(1) of their paper). For the generalised Cauchy–Stieltjes transforms
$\mathcal C_\alpha[\mu]$ we prove that for all even orders $(2k, 2l)$ and all
$\mu_1 \in \mathcal M^+_{2k}(\mathbb R)$, $\mu_2 \in \mathcal M^+_{2l}(\mathbb R)$ there is
$\nu \in \mathcal M^+_{2k+2l}(\mathbb R)$ with $\mathcal C_{2k}[\mu_1]\,\mathcal C_{2l}[\mu_2] = \mathcal C_{2k+2l}[\nu]$.

## Main results

| Result | Lean declaration |
|---|---|
| first-order coefficient at $\alpha = 1$ is positive | `BernsteinPowerSubstitutionCounterexample.first_order_coefficient_pos` |
| explicit inequality used in the proof | `BernsteinPowerSubstitutionCounterexample.integral_test_weight_lt` |
| combinatorial identities | `KolmogorovLevySokal.comb_telescope` |
| geometric means and sectoriality | `SectorialGeometricMeanCounterexample.geometric_mean_npPlus_without_limit` |
| products at all even orders | `CauchyProductAllEvenCorners.exists_cauchyTransform_even_mul_even_eq` |
| integer orders with an odd entry: sign of the renormalised profile | `CauchyProductIntegerLatticeComplete.integer_profile_nonneg_outside_iff_even_even` |
| no positive measure modulo polynomials of lower degree (lacunary step) | `CauchyProductIntegerLatticeComplete.no_nonneg_measure_of_neg_profile_mod_poly` |
| positivity for $\alpha_1 + \alpha_2 < 1$ (kernel bounds) | `CauchyProductPositivity.feynman_mass_bound` |
| obstruction exponents | `CauchyProductPositivity.exists_obstruction_exponents` |
| Hankel functionals are nonnegative for functions with completely monotone derivative | `BernsteinExplicitRationalAlphaBound.hankelFunctional_nonneg` |
| conditional obstruction at $\alpha = 961/1000$ (sign certified by interval arithmetic, see `scripts/`) | `BernsteinExplicitRationalAlphaBound.not_hasLaplaceBernsteinRep_powerSubst_of_certificate` |
| $g=(1-e^{-x^{\alpha}})^{1/\alpha}$ is $C^\infty$ on $(0,\infty)$; Lean derivatives are classical | `BernsteinExplicitRationalAlphaBound.hasDerivAt_iteratedDeriv_powerSubst` |

All names are in the namespace `OperatorTheoryNotes`; the first component is the module. The
appendix of the paper lists the declarations for each formalised step; the remaining steps
(in particular the perturbation argument at $\alpha = 1$) are proved in the paper. On the positive
integer lattice the paper proves that the product of two generalised Cauchy transforms of positive
measures is always such a transform exactly when both orders are even; the even direction is
formalised at measure level, the odd direction through its algebraic and elementary analytic
ingredients: `CauchyProductIntegerLatticeComplete` formalises the regularised-kernel
tail-vanishing step of Lemma 4.9 and the profile/polynomial-domination steps, while the
Stieltjes–Poisson inversion and the full assembly
$\mathcal U\cap\mathbb N_+^2=(2\mathbb N_+)^2$ are proved analytically in Section 4 of the paper.

## Building

The library uses Lean `leanprover/lean4:v4.36.0` and Mathlib (`v4.36.0`, pinned in `lake-manifest.json`).

```
lake exe cache get && lake build
```

The axiom audit prints the axioms of every public theorem and definition of the library:

```
lake env lean AxiomAudit.lean
```

All 414 entries depend at most on the standard axioms `propext`, `Classical.choice` and
`Quot.sound`; there is no `sorry` and no use of `native_decide` (`Lean.ofReduceBool`).

## Contents

| Path | Description |
|---|---|
| `OperatorTheoryNotes/` | Lean 4 library, 11 modules (namespace `OperatorTheoryNotes`) |
| `OperatorTheoryNotes.lean` | root file importing all modules |
| `AxiomAudit.lean` | `#print axioms` for every public declaration |
| `scripts/` | Python script verifying the interval certificate at $\alpha=961/1000$ (see `scripts/README.md`) |
| `paper/bernstein_cauchy_stieltjes.tex`, `.pdf` | the paper (with `refs_34.bib`, `extra_refs_34.bib`) |

The modules are the minimal set closed under `import` containing the modules cited in the
paper.

## License

Apache License 2.0, see `LICENSE`.
