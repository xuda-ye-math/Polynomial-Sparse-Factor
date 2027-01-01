---
namespace: 4_positive_characteristic/3_separation
imports:
  - ../1_preliminaries/2_fibers.md
  - 1_poles.md
  - 2_residues.md
---

# Separating and matching the residue coordinates

A basis of $V_q$ gives linear combinations of the desired numerators. We recover the unknown coordinate functionals by identifying their values on this basis. Divisibility by $F$ in one variable tests whether a pole survives, and this test also matches two numerators on different axes.

---

<a id="4_positive_characteristic/3_separation::def::filtration"></a>`def::filtration` << [4_positive_characteristic/2_residues::def::space](2_residues.md#4_positive_characteristic/2_residues::def::space), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Definition (Filtration by root multiplicity).**
For a fixed $q$ use the coordinates in [coordinates](2_residues.md#4_positive_characteristic/2_residues::prop::coordinates). When $q\le M\le m+1$, let
$$
 V_{\ge M}=\{A\in V_q:c_h(A)=0\text{ for every }h\in I_q
                                      \text{ with } M_h<M\}.
$$
In particular $V_{\ge q}=V_q$ and $V_{\ge m+1}=0$. All divisibility tests on this axis take place in $K_U[Y]$.

---

<a id="4_positive_characteristic/3_separation::lem::tests"></a>`lem::tests` << [def::filtration](#4_positive_characteristic/3_separation::def::filtration), [4_positive_characteristic/2_residues::def::space](2_residues.md#4_positive_characteristic/2_residues::def::space), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives)

**Lemma (A linear test for multiplicities and values).**
Fix $q\le M\le m$, $A\in V_q$ and $b\in\mathbb F_p$. For $N_0\in V_{\ge M}$ the test
$$
      F\mid N_0\bigl(D_Y^{[M-q]}A-b D_Y^{[M]}F\bigr)^q
$$
holds exactly when $c_h(N_0)=0$ for every $h\in I_q$ with $M_h=M$ and $c_h(A)\ne b$. In particular the solution space for $A=0$ and $b=1$ is $V_{\ge M+1}$.

**Proof.**

By [coordinates](2_residues.md#4_positive_characteristic/2_residues::prop::coordinates), the poles of $N_0/F$ are the geometric roots of the $h$ with $c_h(N_0)\ne0$, each of order $q$. For any $P\in K_U[Y]$, the divisibility $F\mid N_0P^q$ therefore holds exactly when $P$ vanishes at all these roots.

At such a root $\beta$ we have $M_h\ge M$ and $\operatorname{ord}_\beta A\ge M_h-q$. If $M_h>M$, both derivatives vanish at $\beta$. If $M_h=M$, multiply the expansion of $A/F$ by $F$ and take the coefficient of $(Y-\beta)^{M-q}$. This gives
$$
     (D_Y^{[M-q]}A)(\beta)=c_h(A)(D_Y^{[M]}F)(\beta),
            \qquad (D_Y^{[M]}F)(\beta)\ne 0 .
$$
Thus the test retains precisely the coordinates of weight $M$ with $c_h(A)=b$, together with all higher weights. For $A=0$ and $b=1$ only the higher weights survive. $\blacksquare$

---

<a id="4_positive_characteristic/3_separation::prop::units"></a>`prop::units` << [def::filtration](#4_positive_characteristic/3_separation::def::filtration), [4_positive_characteristic/2_residues::def::space](2_residues.md#4_positive_characteristic/2_residues::def::space), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights)

**Proposition (Computing the unit numerators).**
For all powers $q\le m$ of $p$, the unit numerators $A_{q,h}$ of [coordinates](2_residues.md#4_positive_characteristic/2_residues::prop::coordinates) and their weights $M_h$ can be computed deterministically in $\operatorname{poly}(n,d,a,\log p,s^L)$ bit operations. No representation of $h$ is required.

**Proof.**

Fix $q$ and compute a basis $A_1,\ldots,A_t$ of $V_q$ by [basis](2_residues.md#4_positive_characteristic/2_residues::lem::basis). A zero-dimensional space contributes no numerator. Otherwise start with $V_{\ge q}=V_q$. Apply [tests](#4_positive_characteristic/3_separation::lem::tests) with $A=0$ and $b=1$ successively for $M=q,\ldots,m$ to compute the filtration.

For each $M$ from $q$ to $m$ start with $V_{\ge M}$, keeping it only if it strictly contains $V_{\ge M+1}$. At each stage $1\le j\le t$ form $p$ separate intersections for every retained space, one with the solution space of the same test for $A=A_j$ and each prescribed value $b\in\mathbb F_p$. Append $b$ to the sequence of its intersection. Every intersection contains $V_{\ge M+1}$. Retain it only when the inclusion is strict.

After stage $j$, the space for each surviving sequence is spanned by the higher weight coordinates and the weight $M$ coordinates with precisely those values on $A_1,\ldots,A_j$. This holds for the empty sequence initially. Each intersection selects the next value, proving the assertion by induction. The nonempty classes of weight $M$ are disjoint, and there are at most $t\le m$ surviving sequences across all weights.

After the last stage two distinct coordinates cannot remain together, since agreement on a basis would make their functionals equal on $V_q$. Over all weights the surviving sequences give the rows of the invertible matrix $(c_h(A_j))_{h,j}$, each with its weight. Invert this matrix to obtain the unit numerators as linear combinations of the $A_j$.

Every test is linear in $N_0$. The tested polynomials have individual degrees at most $d+qd\le d(d+1)$. They are products of a bounded number of sparse tables or their Frobenius powers, with at most $(d+1)s^L$ terms per table. Apply [division](1_poles.md#4_positive_characteristic/1_poles::lem::division) to basis vectors and use linear algebra over $\mathbb F_p$. The number of stages and spaces is polynomial in $m$ and there are $p$ trials per space. Since $s\ge 2$ and $L\ge p-1$, we have $p\le s^L$. This proves the cost bound. $\blacksquare$

---

<a id="4_positive_characteristic/3_separation::prop::matching"></a>`prop::matching` << [4_positive_characteristic/2_residues::def::space](2_residues.md#4_positive_characteristic/2_residues::def::space), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Proposition (Matching the same irreducible factor).**
The computed unit numerators on all axes can be grouped by their underlying irreducible factors over $k$ in $\operatorname{poly}(n,d,a,\log p,s^L)$ bit operations. For each factor $h$ the grouping gives $e_h$, its axes of positive degree, and on each such axis $i$ the power $q_{i,h}$ of [weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights) and the polynomial
$$
                     N_{i,h}=\frac{F}{h}D_i^{[q_{i,h}]}h .
$$

**Proof.**

1. **Within one axis.**
   Compare $A_{q,h}$ and $A_{q',g}$ from [units](#4_positive_characteristic/3_separation::prop::units). Unequal weights preclude equality of the underlying factors. For equal weight $M$, test
   $$
           F\nmid A_{q,h}\bigl(D_Y^{[M-q']}A_{q',g}\bigr)^q .
   $$
   The nondivisibility holds exactly for the same factor. At every geometric root of $h$, the fraction $A_{q,h}/F$ has a pole of order $q$. If $g=h$, the other numerator has order exactly $M-q'$ by [coordinates](2_residues.md#4_positive_characteristic/2_residues::prop::coordinates). Its indicated derivative is nonzero at the root. If $g\ne h$, the other numerator has order at least $M$, so the derivative vanishes and its $q$-th power cancels the pole.

   The smallest power in a group is $q_h$ by [common](2_residues.md#4_positive_characteristic/2_residues::lem::common), and $e_h=M/q_h$. At this power $G_{h,q_h}=H_h$. Taking the coefficient of $T^{q_h}$ in $H_h(U,Y^{q_h}+T^{q_h})$ gives
   $$
      D_Y^{[q_h]}h=(\partial_ZH_h)(U,Y^{q_h}).
   $$
   Thus the unit numerator at the smallest power is precisely $N_{i,h}$.

2. **Between distinct axes.**
   Compare $N_{i,h}$ and $N_{j,g}$ in $Y=X_i$. Put $q=q_{i,h}$ and $M=e_hq$. The test for equality up to associates is
   $$
             F\nmid N_{i,h}\bigl(D_i^{[M-q]}N_{j,g}\bigr)^q
                           \quad\text{in } k(X_{-i})[X_i].
   $$
   If $g\ne h$, the polynomial $N_{j,g}$ is divisible by $h^{e_h}$. Its order at each geometric root of $h$ in $X_i$ is at least $M$. The displayed derivative then vanishes there, which cancels every pole after taking the power.

   If $g=h$, the polynomial $D_j^{[q_{j,h}]}h$ is nonzero and has lower $X_j$-degree than $h$. Hence $h$ does not divide it. Primitivity of $h$ in $X_i$ and Gauss's lemma show that this derivative is nonzero at every geometric $X_i$-root of $h$. Thus $N_{j,h}$ has order exactly $M-q$ there, and the test gives nondivisibility.

   All comparisons use the known numerators and weights. The products have individual degrees at most $d+qd$ on the corresponding test with power $q\le d$, and [division](1_poles.md#4_positive_characteristic/1_poles::lem::division) applies. There are polynomially many pairs in $n,d$. Each nonconstant factor has positive degree on some axis and occurs there at least at its smallest power. Consequently the groups exhaust the irreducible factors and give all stated data. $\blacksquare$
