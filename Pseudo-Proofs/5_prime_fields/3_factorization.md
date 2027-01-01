---
namespace: 5_prime_fields/3_factorization
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/3_lifting.md
  - ../1_preliminaries/4_circuits.md
  - ../2_sections/4_components.md
  - ../4_positive_characteristic/1_poles.md
  - ../4_positive_characteristic/5_branches.md
  - 1_arithmetic.md
  - 2_descent.md
---

# Factorization over prime fields

In characteristic $p$ the support calculation uses $p-1$ choices of input terms per base-$p$ digit of the degree. For fixed $p$ the number of digits is logarithmic in the individual degree. In asymptotic running time statements we abbreviate $\log(d+1)$ to $\log d$, with the former understood for $d=0,1$.

---

<a id="5_prime_fields/3_factorization::thm::prime"></a>`thm::prime` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Theorem $2$ (Prime field coefficients).**
Fix a prime $p$. Let $f\in\mathbb F_p[X_1,\ldots,X_n]$ be nonzero and given by its $s$ terms, and let $d=\max_i\deg_{X_i}f$. A deterministic algorithm computes the complete irreducible factorization of $f$ over $\mathbb F_p$, including all multiplicities and the corresponding scalar, in
$$
                    s^{O_p(\log d)}\operatorname{poly}(n,d)
$$
bit operations. Each factor is represented by a division-free arithmetic circuit over $\mathbb F_p$ of depth $O(\log(2+nsd))$ with size and formal degree polynomial in $n,s,d$.

**Proof.**

Apply [monomial](../1_preliminaries/1_model.md#1_preliminaries/1_model::lem::monomial). A constant remainder supplies the scalar and requires no further factorization. Otherwise $d\ge 1$ and $s\ge 2$. Use [field](1_arithmetic.md#5_prime_fields/1_arithmetic::lem::field) to supply the points. The degree $a$ of the resulting field over $\mathbb F_p$ is $O(\log(2+n+d))$.

The algorithm of [positive](../4_positive_characteristic/5_branches.md#4_positive_characteristic/5_branches::prop::positive) computes the factorization over this field at a separating center. There are at most $n$ univariate factorizations, which cost $\operatorname{poly}(n,d,a,p)$ bit operations in total by [univariate](1_arithmetic.md#5_prime_fields/1_arithmetic::lem::univariate).

Compute the normalized products $V_r$ and multiplicities $e_r$ by [orbits](2_descent.md#5_prime_fields/2_descent::lem::orbits). For each product choose a coordinate polynomial $W_r$ with $W_r(\alpha)\ne0$ by [constants](2_descent.md#5_prime_fields/2_descent::lem::constants). Since $W_r=W_r(\alpha)V_r$, the scalar is $F(\alpha)/\prod_r W_r(\alpha)^{e_r}$. It lies in $\mathbb F_p$ since $F$ and the $W_r$ have prime field coefficients. Restore the removed variable factors. The coordinate circuits have the stated size, formal degree and depth.

In fact, even for a variable prime, this calculation uses
$$
              s^{O((p-1)\lceil\log_p(d+1)\rceil)}
                          \operatorname{poly}(n,d,\log p)
$$
bit operations, with an absolute exponent constant. Indeed for a nonconstant remainder the exponent parameter $L$ in [digits](../4_positive_characteristic/1_poles.md#4_positive_characteristic/1_poles::def::digits) satisfies $p\le s^L$, absorbing the univariate cost. A monomial is handled directly in time polynomial in $n,d,\log p$. For fixed $p$ the resulting bound is $s^{O_p(\log(d+1))}\operatorname{poly}(n,d)$. $\blacksquare$

---

<a id="5_prime_fields/3_factorization::cor::uniform"></a>`cor::uniform` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Corollary (The prime as part of the input).**
For any prime $p$ given in binary the same factorization can be computed deterministically in
$$
                    s^{O(d)}\operatorname{poly}(n,d,p)
$$
bit operations. More precisely, apart from at most $n$ factorizations of univariate polynomials of degrees at most $d$ over $\mathbb F_p$ itself, the bit cost is
$$
                    s^{O(d)}\operatorname{poly}(n,d,\log p).
$$
The constants in these bounds are independent of $p$.

**Proof.**

The monomial case is direct. Otherwise put $J=\lceil\log_p(d+1)\rceil$. If $p\le d$, then $J\ge 2$, $p^{J-1}\le d$ and $J\le 2p^{J-2}$ by induction starting at two. Hence
$$
                   (p-1)J\le 2p^{J-1}\le 2d .
$$
Use the explicit bound in the proof of [prime](#5_prime_fields/3_factorization::thm::prime), including the univariate operations in the stated overhead.

If $p>d$, use [field](1_arithmetic.md#5_prime_fields/1_arithmetic::lem::field) and [sections](../2_sections/4_components.md#2_sections/4_components::prop::sections) instead. The section method uses at most one univariate factorization per occurring variable. Apply [reconstruction](../1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction), [orbits](2_descent.md#5_prime_fields/2_descent::lem::orbits) and [constants](2_descent.md#5_prime_fields/2_descent::lem::constants). All remaining field operations are in a field of bit length $O(\log p+\log(2+n+d))$, and their number is $s^{O(d)}\operatorname{poly}(n,d)$. If $p<W$ with $W$ as in [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points), the univariate work over the auxiliary field takes $\operatorname{poly}(n,d)$ bit operations by [univariate](1_arithmetic.md#5_prime_fields/1_arithmetic::lem::univariate). If $p\ge W$, the field is $\mathbb F_p$ itself. This proves the reduction. Charging the latter calls by [univariate](1_arithmetic.md#5_prime_fields/1_arithmetic::lem::univariate) proves the first bound. $\blacksquare$


---

<a id="5_prime_fields/3_factorization::prop::length"></a>`prop::length` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Proposition (Output length for binary exponents).**
Fix a prime $p$. Let $\ell$ be the total input bit length, including the binary header, in the term table encoding of [input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input). The worst-case bit cost of complete factorization with an explicit list of irreducibles is at most $2^{O_p(\ell)}$. There is a family of two-term inputs in one variable for which every such list requires $2^{\Omega_p(\ell)}$ bits.

**Proof.**

For a nonconstant input the table uses at least $sn\log_2(d+1)$ bits. The logarithm of the time bound in [prime](#5_prime_fields/3_factorization::thm::prime) is
$$
     O_p\bigl(\log(2s)\log(d+1)+\log(2n)\bigr)=O_p(\ell).
$$
A constant input is immediate.

For $m\ge 1$ let $f(Y)=Y^{p^m}-Y$. The input has length $\Theta_p(m)$ in binary, including a binary header. Its derivative is $-1$, so all $p^m$ roots are distinct. They form the field with $p^m$ elements, since the solutions of $x^{p^m}=x$ are closed under the field operations. The degree over $\mathbb F_p$ of every root is at most $m$. Each irreducible factor therefore has degree at most $m$, and there are at least $p^m/m$ different factors. Even one bit per entry gives the lower bound. $\blacksquare$
