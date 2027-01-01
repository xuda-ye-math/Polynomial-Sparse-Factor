---
namespace: 4_positive_characteristic/2_residues
imports:
  - ../1_preliminaries/2_fibers.md
  - 1_poles.md
---

# Recovering a space of logarithmic derivatives

For a factor $h$ on the axis $Y$, a geometric root can have multiplicity $q_h>1$ even in a single copy of $h$<sup>[weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights)</sup>. We can study this root as a simple root in the variable $Z=Y^{q_h}$. Since $q_h$ is unknown, we perform one calculation for each power of $p$ up to $m=\deg_YF$.

---

<a id="4_positive_characteristic/2_residues::def::space"></a>`def::space` << [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives)

**Definition (Residue space).**
For a power $q$ of $p$ with $1\le q\le m$, decompose
$$
      F=\sum_{r=0}^{q-1}Y^rP_r(U,Y^q),
      \qquad A=\sum_{r=0}^{q-1}Y^rA_r(U,Y^q).
$$
Let $V_q$ be the following $\mathbb F_p$-vector space of numerators $A\in k[U,Y]$. Put $A_r=0$ whenever $P_r=0$. For each nonzero $P_r$ require
$$
 \deg_Z A_r<\deg_Z P_r,\qquad
 \operatorname{supp}_U A_r\subseteq\mathcal U,\qquad
 D_Z^{[p-1]}\bigl(A_rP_r^{p-1}\bigr)=A_r^p .
$$
Here $P_r,A_r$ are polynomials in $U,Z$. Require also $A_rP_t=A_tP_r$ for every pair $r,t$. Thus $R_A=A_r/P_r$ is independent of the nonzero denominator chosen, and $A/F=R_A(U,Y^q)$. Every numerator has $Y$-degree less than $m$ and individual $U$-degrees at most $d$.

---

<a id="4_positive_characteristic/2_residues::lem::common"></a>`lem::common` << [def::space](#4_positive_characteristic/2_residues::def::space), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Lemma (Common separable denominators).**
The common separable irreducible factors of the nonzero $P_r$ in $K_U[Z]$, up to scalars, correspond bijectively to
$$
                       I_q=\{h:q_h\le q\le M_h\}.
$$
For any $h$ of positive $Y$-degree with $q_h\le q$, write $H_h(U,Z)=\sum_j h_j(U)Z^j$ and put
$$
       G_{h,q}(U,Z)=\sum_j h_j(U)^{q/q_h}Z^j,\qquad
       G_{h,q}(U,Y^q)=h(U,Y)^{q/q_h}.
$$
The correspondence sends each $h\in I_q$ to the class of $G_{h,q}$.

**Proof.**

For any $G\in K_U[Z]$, the divisibility of every $P_r$ by $G$ is equivalent to $G(U,Y^q)\mid F$ over $K_U$. The reverse implication follows by decomposing the quotient according to the exponent of $Y$ modulo $q$.

Take a root $\theta$ of a separable irreducible common factor $G$. Its unique $q$-th root $\beta$ is a root of exactly one $h$ by [generic](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::generic). If $q<q_h$, then $H_h(U,Z^{q_h/q})$ is irreducible by substitution back into $h$. It is inseparable and vanishes at $\theta$, contradicting separability of $G$.

Thus $q_h\mid q$. The element $\eta=\beta^{q_h}$ is separable over $K_U$ and $\eta^{q/q_h}=\theta$. Its minimal polynomial over $K_U(\theta)$ is separable and divides $Z^{q/q_h}-\theta$, which has only one distinct root. Consequently $K_U(\eta)=K_U(\theta)$. The polynomial $G_{h,q}$ has $\theta$ as a root and its degree equals $[K_U(\eta):K_U]$. It is therefore associated to $G$. Substituting $Z=Y^q$ shows that $q/q_h\le e_h$, as required.

Conversely, for $h\in I_q$ the same field equality proves irreducibility of $G_{h,q}$. Its roots are distinct by [generic](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::generic) and injectivity of the power map. Its substitution divides $F$, proving common divisibility. Different $h$ have disjoint sets of geometric roots even after raising the roots to the $q$-th power. $\blacksquare$

---

<a id="4_positive_characteristic/2_residues::prop::coordinates"></a>`prop::coordinates` << [def::space](#4_positive_characteristic/2_residues::def::space), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Proposition (One coordinate for each factor in range).**
For the index set $I_q$ of [common](#4_positive_characteristic/2_residues::lem::common), there is a linear isomorphism
$$
          V_q\longrightarrow\mathbb F_p^{I_q},
          \qquad A\longmapsto(c_h(A))_{h\in I_q}
$$
determined by
$$
             \frac{A}{F}=\sum_{h\in I_q}c_h(A)
                         \sum_{\beta:\,h(U,\beta)=0}
                                      \frac{1}{(Y-\beta)^q}.
$$
Each inner sum runs over distinct geometric roots. Write $A_{q,h}$ for the numerator corresponding to the unit vector at $h$.

**Proof.**

By [poles](1_poles.md#4_positive_characteristic/1_poles::lem::poles), $R_A$ has only simple poles with residues in the prime field, and no polynomial part. Its reduced denominator over $K_U$ is a product of distinct separable irreducibles. Indeed any repeated or inseparable factor would give a pole of order greater than one because the reduced numerator is coprime to the denominator. The denominator divides every nonzero $P_r$. Conjugate roots have the same residue because the residue is in $\mathbb F_p$. By [common](#4_positive_characteristic/2_residues::lem::common) the contribution of one irreducible is thus
$$
                        c_h(A)\frac{\partial_ZG_{h,q}}{G_{h,q}} .
$$
Substitution gives the stated fractions. Disjoint pole sets and the absence of a polynomial part give injectivity.

For surjectivity, the coefficients of $G_{h,q}$ have no common nonconstant factor in $k[U]$, since those of $H_h$ are primitive and all were raised to the same power. By Gauss's lemma $G_{h,q}$ divides each $P_r$ in $k[U,Z]$. Put
$$
                 A_r=(P_r/G_{h,q})\,\partial_ZG_{h,q}.
$$
For nonzero $P_r$, the $Z$-degree drops and no individual $U$-degree increases. The ratio has only simple poles of residue one. Both the differential identity and the support condition follow from [poles](1_poles.md#4_positive_characteristic/1_poles::lem::poles), so the numerator belongs to $V_q$. These choices give each unit vector. $\blacksquare$

---

<a id="4_positive_characteristic/2_residues::lem::basis"></a>`lem::basis` << [def::space](#4_positive_characteristic/2_residues::def::space), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Lemma (Computing a basis without specialization).**
A basis of each $V_q$ can be computed deterministically in $\operatorname{poly}(n,d,a,\log p,s^L)$ bit operations.

**Proof.**

On the allowed monomials introduce one prime field unknown for each coordinate of a coefficient in the given basis of $k$. There are at most $am s^L$ unknowns since the sum of the $Z$-degrees of the nonzero $P_r$ is at most $m$. The map $x\mapsto x^p$ on $k$ is linear over $\mathbb F_p$. Its matrix is obtained by powering basis elements. Therefore the differential identities and the cross products in [space](#4_positive_characteristic/2_residues::def::space) give linear equations over $\mathbb F_p$ by coefficient comparison.

Each $P_r^{p-1}$ has at most $s^{p-1}\le s^L$ terms, and the support of $A_r^p$ is obtained by scaling exponents. The supports and the linear system can be formed within the stated cost. Solve over $\mathbb F_p$ by elimination. This computation does not require the factors indexing the coordinates in [coordinates](#4_positive_characteristic/2_residues::prop::coordinates). $\blacksquare$
