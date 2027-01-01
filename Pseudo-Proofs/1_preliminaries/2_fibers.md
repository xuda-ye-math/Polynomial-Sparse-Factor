---
namespace: 1_preliminaries/2_fibers
imports:
  - 1_model.md
---

# Information from coordinate lines

Fix a variable $Y=X_i$ of $F$<sup>[core](1_model.md#1_preliminaries/1_model::def::core)</sup> and write $U$ for the other variables. The root and specialization statements in this module apply to any nonzero polynomial over $k$ of positive degree in $Y$, including a coordinate section that has a variable factor. A specialization of $U$ can merge roots that belong to different irreducible factors. To recognize a suitable point we count distinct roots over an algebraic closure and keep track of their multiplicities.

---

<a id="1_preliminaries/2_fibers::def::derivatives"></a>`def::derivatives`

**Definition (Hasse derivatives).**
For a rational function $R$ in $Y$ over a field, let
$$
 D_Y^{[a]}R=[T^a]R(Y+T).
$$
We expand with coefficients in the rational function field. Thus $D_Y^{[1]}=\partial_Y$ and $D_Y^{[a]}Y^j=\binom jaY^{j-a}$ for $j\ge a$, with value zero for $0\le j<a$. Coefficient comparison gives the product rule
$$
 D_Y^{[a]}(RS)=\sum_{b=0}^a D_Y^{[b]}R\cdot D_Y^{[a-b]}S.
$$
We also write $D_i^{[a]}$ when $Y=X_i$.

---

<a id="1_preliminaries/2_fibers::def::weights"></a>`def::weights` << [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core)

**Definition (Geometric multiplicities).**
For the proof, write $F=c\prod_h h^{e_h}$ over $k$ where the $h$ are pairwise nonassociate irreducibles in $k[U,Y]$ and the $e_h$ are positive integers. Only factors of positive $Y$-degree occur in the following notation. In characteristic $p$ let $q_h$ be the largest power of $p$ dividing all positive $Y$-exponents in $h$. In characteristic zero take $q_h=1$. Write
$$
             h(U,Y)=H_h(U,Y^{q_h}),\qquad H_h\in k[U,Z],\qquad M_h=e_h q_h .
$$
The dependence of $q_h,H_h,M_h$ on $i$ is implicit. A geometric root is a root in an algebraic closure of the current coefficient field, initially $k(U)$.

---

<a id="1_preliminaries/2_fibers::lem::generic"></a>`lem::generic` << [def::weights](#1_preliminaries/2_fibers::def::weights), [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core)

**Lemma (Roots over the rational function field).**
The polynomial $H_h$ is separable and irreducible in $k(U)[Z]$. Each distinct geometric root of $h$ has multiplicity $M_h$ in $F$, and two different factors have disjoint root sets.

**Proof.**

The irreducible $h$ is primitive in $Y$, so Gauss's lemma gives irreducibility over $k(U)$. Substitution of $Y^{q_h}$ in a factorization of $H_h$ would factor $h$. Maximality of $q_h$ gives $\partial_ZH_h\ne 0$, also immediate in characteristic zero. Each root $\gamma$ of $H_h$ therefore contributes one factor $Y^{q_h}-\gamma=(Y-\beta)^{q_h}$ over the algebraic closure. Distinct primitive factors of positive $Y$-degree remain nonassociate over $k(U)$ and have no common root. $\blacksquare$

---

<a id="1_preliminaries/2_fibers::def::center"></a>`def::center` << [def::weights](#1_preliminaries/2_fibers::def::weights), [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core)

**Definition (Separating center and labels).**
At a point $\alpha\in k^N$ write
$$
      F_i(Y)=F(\alpha_1,\ldots,\alpha_{i-1},Y,\alpha_{i+1},\ldots,\alpha_N).
$$
A separating center satisfies $F(\alpha)\ne 0$. Each $F_i$ must retain degree $d_i$ and the number of distinct geometric roots of $F$ on that axis over $k(U)$. An axis label is a pair $(i,u)$ where $u$ is a distinct monic irreducible factor of $F_i$ over $k$. Its weight is its multiplicity in $F_i$.

---

<a id="1_preliminaries/2_fibers::lem::specialization"></a>`lem::specialization` << [def::weights](#1_preliminaries/2_fibers::def::weights), [def::center](#1_preliminaries/2_fibers::def::center), [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core)

**Lemma (Specialization of roots).**
For any nonzero polynomial of positive $Y$-degree over $k$, specializing a subset of $U$ to constants while preserving the degree in $Y$ preserves the degree of each factor. The old multiplicities form a multiset of positive integers. The new multiplicities are obtained by partitioning that multiset into groups and adding within each group.

In particular, at a separating center each label belongs to exactly one $h$. Its weight is $M_h$, and its exponent in the specialized $h$ is $q_h$.

**Proof.**

Every specialized factor is nonzero. None can increase its degree, and their degrees with multiplicities still add to the original degree. This proves degree preservation separately. By [generic](#1_preliminaries/2_fibers::lem::generic), the old multiset contains $\deg_ZH_h$ copies of $M_h$ for each $h$.

Factor the specialized $H_h$ into linear factors over an algebraic closure of the remaining coefficient field, listing roots with repetitions. The number of entries is still $\deg_ZH_h$. Replacing an entry $\gamma$ by its unique $q_h$-th root produces a contribution of weight $M_h$. Equal resulting entries are exactly the groups in the assertion. If the distinct root count stays fixed, all groups have size one. At a fully specialized point the field $k$ is perfect, so every irreducible $u$ is separable. If one root belongs to a specialized $h$, then $u$ divides that polynomial and all its roots belong to it. $\blacksquare$

---

<a id="1_preliminaries/2_fibers::def::data"></a>`def::data` << [def::weights](#1_preliminaries/2_fibers::def::weights), [def::center](#1_preliminaries/2_fibers::def::center), [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core)

**Definition (Data for reconstruction).**
At a separating center the labels are partitioned by the irreducible factors $h$ of $F$ over $k$. For every block we require $e_h$ and, on each axis of the block, the integer $q_h$. For each label $(i,u)$ in the block we also require a polynomial $S(U,Z)$ over $k$ with at most $s$ terms and individual degrees at most $d$ satisfying
$$
 H_h\mid S,\qquad
 \partial_Z S(\alpha_{-i},\beta^{q_h})\ne 0
               \quad\text{for every root }\beta\text{ of }u .
$$
Here $\alpha_{-i}$ is the tuple of coordinates other than $i$. The block records the labels. The algorithm has no expression for $h$ at this stage. Each nonconstant $h$ has positive degree on some axis, so it occurs in the partition. The number of labels is at most $\sum_i d_i\le nd$.
