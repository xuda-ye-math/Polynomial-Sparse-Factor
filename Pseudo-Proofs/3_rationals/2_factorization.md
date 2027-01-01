---
namespace: 3_rationals/2_factorization
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/3_lifting.md
  - ../1_preliminaries/4_circuits.md
  - ../2_sections/1_selection.md
  - ../2_sections/4_components.md
  - 1_heights.md
---

# Factorization over the rationals

The axis factorizations identify groups of conjugate roots over $\mathbb Q$. The section equations determine how to combine these groups without computing a multivariate factorization on any section.

---

<a id="3_rationals/2_factorization::thm::rational"></a>`thm::rational` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Theorem $1$ (Rational coefficients).**
Let $f\in\mathbb Q[X_1,\ldots,X_n]$ be nonzero and given by its $s$ terms. Let $d=\max_i\deg_{X_i}f$ and let $H$ be the maximum bit length of the numerators and denominators of its coefficients in lowest terms. A deterministic algorithm computes the complete irreducible factorization of $f$ over $\mathbb Q$, including all multiplicities and the corresponding scalar, in
$$
                        s^{O(d)}\operatorname{poly}(n,d,H)
$$
bit operations. Each factor is represented by a constant-depth division-free arithmetic circuit over $\mathbb Q$ with size and formal degree polynomial in $n,s,d$. The scalar and all circuit constants have bit length polynomial in $n,s,d,H$.

**Proof.**

Remove the variable factors by [monomial](../1_preliminaries/1_model.md#1_preliminaries/1_model::lem::monomial). For a constant remainder its value gives the scalar and no further factors are needed. Otherwise choose the points of [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points) in $\mathbb Q$. The algorithm in [sections](../2_sections/4_components.md#2_sections/4_components::prop::sections) uses at most one univariate factorization per occurring variable. It returns the exact partition, the multiplicities and the equations for the simple roots.

Construct all normalized irreducibles by [reconstruction](../1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction), restore the variable factors and take the value of the remainder at the center as scalar. If a common denominator was cleared initially, divide this scalar by that denominator. The bit estimate of [heights](1_heights.md#3_rationals/1_heights::prop::heights) and the rank bound in [sections](../2_sections/4_components.md#2_sections/4_components::prop::sections) give the displayed cost. The formal degrees of the circuits are polynomial in $n,s,d$ and their constants have bit lengths polynomial in $n,s,d,H$. $\blacksquare$

---

<a id="3_rationals/2_factorization::cor::exponents"></a>`cor::exponents` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Corollary (Few distinct exponents in each variable).**
For the rational input in [rational](#3_rationals/2_factorization::thm::rational), let $t$ be the largest number of distinct exponents of any one variable among the input terms, counting zero when it occurs. The same output can be computed in
$$
                   (2+sd)^{O(t)}\operatorname{poly}(n,H)
$$
bit operations. For example, if the exponents of each $X_i$ lie in $\{0,1,a_i\}$ with $a_i\ge2$, then $t\le3$ and the time is polynomial in $n,s,d,H$ even when the $a_i$ grow.

**Proof.**

Removing the maximal monomial translates exponents, so no axis acquires additional exponents. In [pivots](../2_sections/1_selection.md#2_sections/1_selection::lem::pivots) the Jacobian rank is at most $4t$. Apply [heights](1_heights.md#3_rationals/1_heights::prop::heights) with this bound. The direct constant and univariate cases also satisfy the estimate. $\blacksquare$
