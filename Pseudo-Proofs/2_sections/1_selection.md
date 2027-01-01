---
namespace: 2_sections/1_selection
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/3_lifting.md
---

# Choosing a coordinate section for each pair of axes

Suppose $k$ has characteristic zero or characteristic $p>d$. Then every $q_h$ in [weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights) equals one. Two roots on the same axis may belong to the same irreducible factor even when their univariate minimal polynomials differ. To detect such relations we retain two axes and a few other coordinates chosen by a Jacobian. All sections pass through one point.

---

<a id="2_sections/1_selection::def::sections"></a>`def::sections` << [1_preliminaries/1_model::def::core](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::core), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Definition (Selected coordinates).**
Assume $N\ge 2$, the characteristic condition above and the supply of points in [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points). For each $i$ write
$$
         F=\sum_{a=0}^{d_i} P_{i,a}(X_{-i})X_i^a,
         \qquad t=\max_i |\{a:P_{i,a}\ne 0\}|.
$$
For $i<j$ let $Z$ consist of the coordinates other than $i,j$. Form the Jacobian with respect to $Z$ of the following list, omitting zero entries,
$$
    \mathcal L_{ij}=
       (P_{i,a},\partial_jP_{i,a})_{a=0}^{d_i},
       \quad (P_{j,b},\partial_iP_{j,b})_{b=0}^{d_j}.
$$
Choose a nonzero minor of largest order over $k(X)$. Denote its determinant by $\Delta_{ij}$, its column set by $I_{ij}$ and the remaining coordinates of $Z$ by $J_{ij}$. An empty minor has determinant one. Put $r=\max_{i<j}|I_{ij}|$.

For $\alpha\in k^N$ the section $Q_{ij}$ is obtained by setting $X_c=\alpha_c$ for $c\in J_{ij}$. It retains the variables indexed by $\{i,j\}\cup I_{ij}$.

---

<a id="2_sections/1_selection::lem::pivots"></a>`lem::pivots` << [def::sections](#2_sections/1_selection::def::sections), [1_preliminaries/1_model::def::core](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::core)

**Lemma (Dimension and sparse computation).**
One has
$$
                r\le \min\{4t,s,N-2\},\qquad t\le d+1 .
$$
All minors needed to select the coordinates can be computed in $(s+1)^{O(r+1)}\operatorname{poly}(n,d)$ operations on field elements and exponent vectors. Each selected determinant has individual degrees at most $rd$.

**Proof.**

The list has at most $4t$ rows. Multiply each column over the rational function field by its variable. Each scaled row is a linear combination of the vectors of $Z$-exponents of the $s$ input terms. Indeed, taking $\partial_i$ or $\partial_j$ does not change those exponents, and a scaled $Z$-derivative multiplies a monomial by its corresponding exponent. The rank bound follows also in positive characteristic.

Start with the empty minor. For a current invertible submatrix, test all enlargements by one row and one column. After the chosen rows and columns are put first, each enlarged determinant is the current determinant times the corresponding entry of the Schur complement. If all vanish, the remaining rank is zero. Thus only polynomially many determinants of order at most $r+1$ are tested.

For a fixed order $l$, compute minors for successive row prefixes and all column subsets of the corresponding size by expansion in the last row. There are at most $2^l$ such minors.

In a prefix minor of order $a$, choose one monomial from each row function before applying the column derivatives. There are at most $s^a$ choices. Every permutation term for a fixed choice has the same resulting exponent, since the derivatives subtract each selected column vector once. The support therefore has size at most $s^a$. The degree bound follows by multiplying at most $l$ entries of individual degrees at most $d$. Sparse addition and multiplication give the claimed cost. $\blacksquare$

---

<a id="2_sections/1_selection::def::local"></a>`def::local` << [def::sections](#2_sections/1_selection::def::sections), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center)

**Definition (Separation on the selected sections).**
A point $\alpha$ passes the permanent tests if
$$
 F(\alpha)\ne 0,\qquad
 P_{i,d_i}(\alpha_{-i})\ne 0\ \text{ for all }i,\qquad
 \Delta_{ij}(\alpha)\ne 0\ \text{ for all }i<j .
$$
It separates the selected sections if it passes these tests and, for each section $Q_{ij}$ and each $\ell\in\{i,j\}$, the number of distinct geometric roots of $Q_{ij}$ in $X_\ell$ over the field of the other free variables equals that of $F_\ell$. This requirement concerns only the two named axes of each section.

---

<a id="2_sections/1_selection::lem::center"></a>`lem::center` << [def::sections](#2_sections/1_selection::def::sections), [def::local](#2_sections/1_selection::def::local), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Lemma (A common point).**
A point separating the selected sections can be found deterministically without univariate factorization. Including the computation of the sections, the cost is
$$
                      (2+sd)^{O(r+1)}\operatorname{poly}(n).
$$
Over $\mathbb Q$ the point and the trial points can be taken integral with bit lengths polynomial in $n,d$.

**Proof.**

1. **Permanent tests.**
   Use [pivots](#2_sections/1_selection::lem::pivots). Starting with no assigned coordinates, choose one coordinate at a time so every permanent test remains a nonzero polynomial in the remaining variables. A nonzero polynomial excludes at most its degree in the next coordinate, by viewing it over the rational function field in the others. The sum of these degrees is at most $(1+N+N^2)(r+1)d<W$. Evaluate sparse tables and combine equal exponents after each trial.

2. **Detecting a larger root count.**
   At a current point let $\nu_\ell$ be the number of distinct geometric roots of $F_\ell$. For a full degree polynomial $G$ in $X_\ell$, this number is
   $$
                  d_\ell-\deg\gcd(G,\partial_\ell G).
   $$
   All multiplicities are invertible. The degree of the gcd is the nullity of the Sylvester map
   $$
       (A,B)\longmapsto AG+B\partial_\ell G,\qquad
       \deg A<d_\ell-1,\quad \deg B<d_\ell .
   $$
   Indeed after division by the gcd, each relation is a multiple of the coprime relation given by the two quotients in reverse order with opposite signs. The multiplier has degree less than the gcd degree. The square matrix has order $2d_\ell-1$, so the root count equals its rank minus $d_\ell-1$.

   For the axis $\ell$ on $Q_{ij}$ the generic count is at least $\nu_\ell$ by [specialization](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::specialization). A nonzero maximal Sylvester minor times the leading coefficient has degree at most $2d_\ell d$ in each remaining free variable. It is nonzero at some point of a grid with $2d^2+1$ values per variable, by successive univariate interpolation. Take the largest numerical rank on that grid among specializations retaining full degree. It is exactly the generic rank, since specialization cannot increase rank. At most $(2d^2+1)^{1+r}$ trials are needed per axis of a section.

3. **Moving the point.**
   If a larger count is attained on an axis $\ell$, let $\beta$ be a witnessing point of the section with $\beta_\ell=\alpha_\ell$. On the line
   $$
                       \alpha+v(\beta-\alpha)
   $$
   retain all permanent tests and all current counts as lower bounds, requiring the larger count on $\ell$. For each current count one witnessing minor is nonzero at $v=0$. A witnessing minor for the improvement is nonzero at $v=1$. Each permanent test is nonzero at zero. These univariate polynomials have sum of degrees at most
   $$
       (1+N+N^2)N(r+1)d+(N+1)2Nd^2<W .
   $$
   Thus polynomially many trials suffice. We test numerical ranks at each trial, so the witnessing minors for the counts need never be expanded.

   Start the search over sections again after each move. The sum of the counts strictly increases and is at most $Nd$. Upon termination all required equalities hold. The number of scans, sections and trials on a line is polynomial in $n,d$, giving the asserted cost. Over $\mathbb Q$, the initial coordinates, the new grid entries and the parameters $v$ have absolute value at most $W$. Each move multiplies the maximum of $W$ and the old coordinate magnitudes by at most $2W+1$. Thus all coordinates have $O((1+nd)\log W)$ bits. $\blacksquare$
