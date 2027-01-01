---
namespace: 4_positive_characteristic/4_specialization
imports:
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/3_lifting.md
  - 1_poles.md
  - 2_residues.md
  - 3_separation.md
---

# Preserving roots under specialization

To build small circuits from the residue coordinates, we need one center where no distinct roots merge. Computing large symbolic discriminants could lose the logarithmic dependence on $d$ for fixed $p$. We use a polynomial witnessing separation only to bound the number of trials. The test for each trial compares sparse numerators.

---

<a id="4_positive_characteristic/4_specialization::def::sums"></a>`def::sums` << [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [4_positive_characteristic/2_residues::def::space](2_residues.md#4_positive_characteristic/2_residues::def::space)

**Definition (Sum for one multiplicity).**
On one axis $Y$, for $1\le M\le m$ put $Q_M=p^{\nu_p(M)}$, the largest power of $p$ dividing $M$. Define
$$
 C_M(F)=\sum_{h:\,M_h=M} A_{Q_M,h}
       =F\sum_{\beta:\,\operatorname{mult}_\beta F=M}
                                    \frac{1}{(Y-\beta)^{Q_M}} .
$$
Each distinct geometric root is counted once. An empty sum is zero. Indeed $q_h$ divides $Q_M$ for every factor in the first sum. The equality follows from [coordinates](2_residues.md#4_positive_characteristic/2_residues::prop::coordinates), and [units](3_separation.md#4_positive_characteristic/3_separation::prop::units) computes these polynomials from the weights alone and the corresponding unit numerators. The definition also applies after specializing some other coordinates, using the factors and weights of that polynomial.

---

<a id="4_positive_characteristic/4_specialization::lem::collision"></a>`lem::collision` << [def::sums](#4_positive_characteristic/4_specialization::def::sums), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights)

**Lemma (A test for collision of roots).**
Let a bar denote assignment of a constant in $k$ to one of the parameters $U$, retaining $\deg_Y F=m$. The number of distinct geometric roots on this axis is preserved if and only if
$$
                    \overline{C_M(F)}=C_M(\overline F)
                               \qquad(1\le M\le m).
$$

**Proof.**

Fix an old factor $h$ of weight $M$ and put $q=Q_M$. By [common](2_residues.md#4_positive_characteristic/2_residues::lem::common) and [coordinates](2_residues.md#4_positive_characteristic/2_residues::prop::coordinates),
$$
        \frac{A_{q,h}}{F}
             =\frac{(\partial_Z G_{h,q})(U,Y^q)}{G_{h,q}(U,Y^q)} .
$$
The denominator remains nonzero after specialization, since it is a power of $h$ and $\overline F$ retains its degree. The roots of the specialized $G_{h,q}$ with repetition are the $(q/q_h)$-th powers of the roots of the specialized $H_h$ with repetition. Hence the specialized logarithmic derivative, evaluated at $Y^q$, contributes one term $(Y-\beta)^{-q}$ for each old entry of weight $M$ in the grouping of [specialization](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::specialization). This argument also accounts for repeated entries when their number vanishes in $k$.

If no entries merge, the two sums for every weight agree. If some entries merge at $\delta$, let $M$ be their new weight. Every contributing old weight at $\delta$ is strictly smaller than $M$. Thus $\overline{C_M(F)}/\overline F$ is regular at $\delta$, whereas $C_M(\overline F)/\overline F$ has a pole of order $Q_M$ there with coefficient one. $\blacksquare$

---

<a id="4_positive_characteristic/4_specialization::lem::witness"></a>`lem::witness` << [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights)

**Lemma (Number of exceptional values).**
For a polynomial of individual degrees at most $d$ on an axis of positive degree, at most $d+2d^3$ values of one other coordinate can lower the axis degree or the number of distinct geometric roots.

**Proof.**

Use the factorization for this existence argument only. Over the distinct $h$ of positive $Y$-degree put $q_*=\max_h q_h$ and $P(U,Z)=\prod_h G_{h,q_*}(U,Z)$ as in [common](2_residues.md#4_positive_characteristic/2_residues::lem::common). Defining $G_{h,q_*}$ requires only $q_h\le q_*$, with no condition on $e_h$.

Its roots are the $q_*$-th powers of all distinct geometric roots of $F$ in $Y$, each once, by [generic](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::generic). They are distinct by injectivity of the power map. The degree of $P$ in $Z$ is at most $d$. Its degree in each parameter is at most $d^2$ since $q_*\le d$ and the sum of the individual degrees of the distinct factors is at most $d$ in that parameter. The polynomial
$$
            \bigl([Y^m]F\bigr)\operatorname{Res}_Z(P,\partial_ZP)
$$
is nonzero and has degree at most $d+2d^3$ in the coordinate being assigned. For the resultant bound use its Sylvester determinant of order at most $2d-1$.

If the witness remains nonzero, the degree of $F$ is preserved, so every factor and also $P$ retain their degrees. The resultant identity prevents a common root of the specialized $P$ and its derivative. The same description of its roots, now with possible repetitions, shows that no merger occurred. A nonzero polynomial in one parameter over the field of the others excludes at most its degree many values. $\blacksquare$

---

<a id="4_positive_characteristic/4_specialization::prop::center"></a>`prop::center` << [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Proposition (A common separating center).**
Assume the points of [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points) are available in $k$. One can find a separating center for $F$ deterministically in $\operatorname{poly}(n,d,a,\log p,s^L)$ bit operations, without factoring univariate polynomials.

**Proof.**

Choose the coordinates successively. Keep a copy of $F$ with all assigned coordinates specialized and keep it nonzero in the remaining variables. In addition, for each axis keep a copy in which its own variable stays free even if a value has already been assigned to that coordinate.

For a proposed assignment, retain the degrees on the affected axes. Compute the sums in [sums](#4_positive_characteristic/4_specialization::def::sums) for the old and proposed copies by [units](3_separation.md#4_positive_characteristic/3_separation::prop::units). Use [collision](#4_positive_characteristic/4_specialization::lem::collision) to test preservation of the distinct root counts. Each comparison uses explicit coefficient tables. Every specialized input has at most $s$ terms and individual degrees at most $d$, so the same upper bounds apply throughout.

By [witness](#4_positive_characteristic/4_specialization::lem::witness), at most $N(d+2d^3)+d$ values are excluded at a step, including the separate test that the first copy stays nonzero. This is less than $W$. Testing that many values plus one therefore suffices. At the end the first copy gives $F(\alpha)\ne 0$ and the other copies are the required axis polynomials. Only a polynomial number of applications of the sparse tests is needed. $\blacksquare$
