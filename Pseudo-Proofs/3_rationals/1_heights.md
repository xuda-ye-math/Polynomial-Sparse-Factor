---
namespace: 3_rationals/1_heights
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/3_lifting.md
  - ../1_preliminaries/4_circuits.md
  - ../2_sections/1_selection.md
  - ../2_sections/2_recombination.md
  - ../2_sections/4_components.md
---

# Bit lengths over the rationals

Counting field operations alone would leave open the size of the rational numbers used during reconstruction. We control the coefficients of the section equations before solving them. The large linear systems pass only a partition of the axis labels to the final circuit construction.

---

<a id="3_rationals/1_heights::lem::arithmetic"></a>`lem::arithmetic`

**Lemma (Exact rational computations).**
Rational matrix ranks, solutions of linear systems, kernel bases, determinants and interpolation have deterministic bit cost polynomial in the dimensions and entry bit lengths. The same applies to dense univariate factorization over $\mathbb Q$ with multiplicities, and to the computation of inverses and traces in a specified finite separable quotient algebra.

**Proof.**

Clear all denominators by their product. Its bit length is at most the sum of their bit lengths plus one. An integer minor of order $a$ with entries of magnitude at most $2^b$ has magnitude at most $a!2^{ab}$. At each stage of elimination with row and column pivoting, a Schur complement entry is a bordered minor divided by the current pivot minor. This follows by applying the block determinant formula to the bordered matrix. Reduced fractions consequently have polynomial bit length. Independent rows and columns followed by Cramer's rule give the same bound for a solution or a kernel basis. Interpolation is a Vandermonde solve.

For a monic modulus of degree $m$, products of two power basis elements have degree below $2m$. Equating coefficients gives a linear system for the quotient and remainder. The resulting multiplication matrices give traces by summing diagonal entries and inverses of units by a linear solve.

For dense univariate factorization, clear denominators, take the primitive part and use [LLL](../references.md#references::ref::LLL). Recover multiplicities by testing divisibility by successive powers of each monic factor through the input degree. If an integer factor has leading coefficient $c$ and sum of absolute coefficients $A$, its $j$-th power has sum at most $A^j$. Dividing by $c^j$ makes this power monic. Since $|c|\le A$, its coefficients have bit length $O(j\log(2A))$. $\blacksquare$

---

<a id="3_rationals/1_heights::lem::weight"></a>`lem::weight` << [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Lemma (Division-free arithmetic).**
Consider a division-free arithmetic circuit with $S$ wires and rational inputs of at most $b$ bits. With degree one at every input, suppose all formal degrees are at most $\Delta$. Every gate value in reduced form has bit length $O((S+1)(b+1)\Delta)$.

**Proof.**

Fix one gate and consider the subcircuit feeding it. It uses at most $S+1$ inputs. Replacing sums and products by binary trees preserves formal degree and uses at most $S$ binary gates.

Let $Q$ be the product of the input denominators. At formal degree $w$ the denominator divides $Q^w$, by induction at sums and products. At depth $j$ the absolute value is at most $2^{w(b+j)}$. Multiplication adds input degrees and a binary sum costs a factor at most two in the magnitude estimate. Use $j\le S$ and $Q\le 2^{(S+1)b}$. Computing and reducing each fraction takes polynomial time in the resulting bit bound. $\blacksquare$

---

<a id="3_rationals/1_heights::prop::heights"></a>`prop::heights` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output), [2_sections/1_selection::def::sections](../2_sections/1_selection.md#2_sections/1_selection::def::sections), [1_preliminaries/2_fibers::def::data](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Proposition (Rational cost of the section algorithm).**
For the nonconstant remainder $F$ over $\mathbb Q$, let $H$ be the coefficient height parameter in [input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input). The reconstruction data and the output circuits for $F$ are computable in
$$
                        (2+sd)^{O(r+1)}\operatorname{poly}(n,H)
$$
bit operations, with $r=0$ for $N=1$. The scalar $F(\alpha)$ and all circuit constants have bit lengths polynomial in $n,s,d,H$.

**Proof.**

1. **Determinants and centers.**
   If $N=1$, a nonroot in $\{0,\ldots,d\}$ takes $O(\log(d+1))$ bits. Use [arithmetic](#3_rationals/1_heights::lem::arithmetic) for the univariate factorization and pass directly to the output step. In the section algorithm assume $N\ge2$.

   Over $\mathbb Q$ first clear the input denominators by one common multiple of bit length at most $1+sH$, retaining the scalar. A partial determinant in [pivots](../2_sections/1_selection.md#2_sections/1_selection::lem::pivots) has order $l\le r+1$. Each coefficient is a sum of at most $l!s^l$ products of $l$ input coefficients multiplied by integers of magnitude at most $d^2$ per entry. This bounds its bit length by a polynomial in $n,s,d,H$. The bound applies also to partial sums in the determinant expansion.

   The integer trial points in [center](../2_sections/1_selection.md#2_sections/1_selection::lem::center) have $O((1+nd)\log W)$ bits. Each monomial of a tested minor has total degree at most $lnd$. Substitution adds polynomially many bits to a product. Summing even $s^{O(r+1)}$ integer terms incurs only an additional $O((r+1)\log s)$ bits. Evaluate tests at the current point from their fixed polynomials. Numerical ranks and the at most $N$ univariate factorizations in [sections](../2_sections/4_components.md#2_sections/4_components::prop::sections) now have polynomial bit cost per call by [arithmetic](#3_rationals/1_heights::lem::arithmetic). The same estimates cover the sections and all coefficients of the axis labels.

2. **Truncated roots and linear systems.**
   For one label $u$ in [recombination](../2_sections/2_recombination.md#2_sections/2_recombination::prop::recombination), write $a=|W_{ij}|-1$, $L=2d^2+1$ and $D_0=a(L-1)$. The inverse of the initial derivative modulo $u$ has degree below $\deg u$ and polynomial bit length by [arithmetic](#3_rationals/1_heights::lem::arithmetic). Before reduction modulo $u$, the lift has $V$-degree at most $(4D_0+3)d+1$ by the count in [lift](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::lift).

   In the circuit for the rational entries the formal degree of a convolution is bounded by the sum of the two input degrees, since summation takes the maximum. The formula in [residue](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::residue) uses powers at most $2D_0+1$ of the precomputed inverse and of polynomials of polynomial formal degree.

   In synthetic division one can use explicit sums of coefficients of the section times powers of the lifted root of orders at most $d$. Reducing each resulting power of $V$ modulo $u$ is a precomputed linear map on polynomially many powers, and trace is another such map. The mixed derivative equation adds only one multiplication by known input data.

   Hence the scalar computation producing the equation entries has polynomial formal degree in $n,s,d$ and size at most $(d+1)^{O(r+1)}\operatorname{poly}(n,s)$. By [weight](#3_rationals/1_heights::lem::weight) all entries and intermediate values have bit lengths polynomial in this size and $H$. The same bit cost bound, with a change of absolute exponent, follows for solving the systems by [arithmetic](#3_rationals/1_heights::lem::arithmetic). Only equality of entries of the resulting basis vectors is needed to build the graph.

3. **Constants of the output.**
   Use [sections](../2_sections/4_components.md#2_sections/4_components::prop::sections) and [reconstruction](../1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction). The sparse equations are derivatives of the remainder $F$. Neither the large arrays nor the vectors obtained by elimination supply circuit constants. The derivative inverses, the interpolation weights and the label polynomials have polynomial bit length by [arithmetic](#3_rationals/1_heights::lem::arithmetic). Evaluating the cleared polynomial at $\alpha$ and dividing by the common multiplier gives $F(\alpha)$, also of polynomial bit length.

   For the scalar deformations in [product](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::product), use [residue](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::residue) on two-variable arrays of polynomial degrees. The same convolution bound and [weight](#3_rationals/1_heights::lem::weight) now apply with polynomial size in $n,s,d$. Finally the nonzero constant denominator in [reconstruction](../1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction) is evaluated by such a polynomial-size circuit and inverted once. This proves both the bit cost and the separate bound on the constants. $\blacksquare$
