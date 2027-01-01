---
namespace: 2_sections/4_components
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/3_lifting.md
  - 1_selection.md
  - 2_recombination.md
  - 3_propagation.md
---

# From connected components to irreducible factors

The identities of [identities](3_propagation.md#2_sections/3_propagation::prop::identities) hold in a truncated ring in positive characteristic. We first use them to construct ordinary polynomials of controlled individual degrees. The degree bounds ensure that no terms are lost when their product is computed in that ring.

---

<a id="2_sections/4_components::lem::square"></a>`lem::square` << [2_sections/3_propagation::def::graph](3_propagation.md#2_sections/3_propagation::def::graph), [2_sections/3_propagation::def::ratios](3_propagation.md#2_sections/3_propagation::def::ratios)

**Lemma (Interchanging two coordinates).**
For a fixed component, abbreviate $R_i=R_{C,i}$. In $\mathcal R$ one has
$$
       R_i(X)R_j(X^{[i]})=R_j(X)R_i(X^{[j]}).
$$

**Proof.**

For a unit $B$ put $\ell_i(B)=(\partial_i B)/B$. The quotient rule gives $\partial_j\ell_i(B)=\partial_i\ell_j(B)$. Take $V$ to be the left side divided by the right side. The terms with a specialized coordinate contribute zero to the mixed derivative. By [identities](3_propagation.md#2_sections/3_propagation::prop::identities),
$$
          \partial_j\ell_i(V)=
                    \partial_j\omega_{C,i}-\partial_i\omega_{C,j}=0 .
$$
The kernel of $\partial_j$ consists of series independent of $z_j$. In positive characteristic this follows from the representative with exponents below $p$. Since $V$ becomes one at $z_j=0$, its logarithmic derivative in $i$ is zero there. Hence $\ell_i(V)=0$ and $V$ is independent of $z_i$. At $z_i=0$ it is one as well. $\blacksquare$

---

<a id="2_sections/4_components::lem::global"></a>`lem::global` << [2_sections/3_propagation::def::graph](3_propagation.md#2_sections/3_propagation::def::graph), [2_sections/3_propagation::def::ratios](3_propagation.md#2_sections/3_propagation::def::ratios), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center)

**Lemma (A polynomial for each component).**
For every component $C$ there is a polynomial $G_C\in k[X]$, with $G_C(\alpha)=1$ and $\deg_iG_C=a_{C,i}$. Its fiber on axis $i$ is the product of its labels there, each once, normalized to have value one at $\alpha_i$. One has the ordinary polynomial identity
$$
                 \frac{F(X)}{F(\alpha)}=\prod_C G_C(X)^{m_C}.
$$

**Proof.**

Start at $\alpha$ and change its coordinates one by one to their variables in any order. Whenever coordinate $i$ is changed, take $R_{C,i}$ evaluated at the tuple just after the change. Multiply the resulting units in $\mathcal R$. Setting some increments to zero is well-defined in this ring. By [square](#2_sections/4_components::lem::square) the product is unchanged by an adjacent interchange, and therefore by a change of order.

In an order ending with $i$, only the last ratio depends on $X_i$. Its degree in $X_i$ is at most $a_{C,i}$ because the lifted roots in it are independent of $X_i$. Applying this to every $i$ shows that the product is represented by an ordinary polynomial $G_C$ with those individual degree bounds. On setting every other increment to zero, one obtains
$$
                 \prod_{\beta\in C_i}
                       \frac{X_i-\beta}{\alpha_i-\beta}.
$$
Thus the degrees are attained, since $a_{C,i}\le d$ and $d<p$ in positive characteristic.

Now take the product over all components with their weights. Along any fixed order the second identity of [identities](3_propagation.md#2_sections/3_propagation::prop::identities) makes successive quotients cancel, leaving $F(X)/F(\alpha)$. Both sides have degree at most $d_i$ in $X_i$, because
$$
                    \sum_C m_C a_{C,i}=d_i .
$$
Those are exactly the root counts with multiplicity on the initial line. In characteristic $p>d$ the difference has a representative of degree below $p$ in each increment and is zero in the quotient, so it vanishes in $k[X]$. In characteristic zero translation into the full series ring is injective. $\blacksquare$

---

<a id="2_sections/4_components::prop::irreducible"></a>`prop::irreducible` << [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local), [2_sections/3_propagation::def::graph](3_propagation.md#2_sections/3_propagation::def::graph), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center)

**Proposition (Exactness of the partition).**
Each $G_C$ is irreducible over $k$ and different components give nonassociate polynomials. The point separating the selected sections is a separating center for $F$.

**Proof.**

Every component has a label, so $G_C$ is nonconstant. By [global](#2_sections/4_components::lem::global), all factors of $G_C$ retain every axis degree on the corresponding line. Indeed the degree of the product on each line equals the sum of the original degrees and no factor can gain degree. Every nonconstant irreducible divisor therefore has a label. The fibers of $G_C$ have no repeated labels, so the irreducible factors of $G_C$ all have multiplicity one in it and partition the vertices of $C$ into nonempty subsets.

Take an edge of $C$ arising from a section $Q_{ij}$ and denote by $h$ the section factor giving that edge. Restrict the identity of [global](#2_sections/4_components::lem::global) to this section. No restricted factor vanishes, since the section contains $\alpha$. The prime $h$ divides the restriction of some $G_{C'}$. Each label of $h$ on the indicated axes then belongs to $C'$. In particular an endpoint of the edge belongs to $C'$, so $C'=C$.

Write $G_C$ as a product of its irreducible factors before restriction. By primality, $h$ divides the restriction of at least one of these factors. Both endpoints must be labels of that factor. Thus no edge crosses the partition into irreducible factors, and connectivity forces only one factor. Distinct components have disjoint nonempty label sets, which excludes associates.

Finally, the irreducibles $G_C$ have separable, pairwise coprime fibers on each axis on which they occur. Their fiber degrees equal their original degrees. By [generic](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::generic) in characteristic zero or greater than $d$, the distinct geometric root count on the line equals the generic count. This proves separation on all axes. $\blacksquare$

---

<a id="2_sections/4_components::prop::sections"></a>`prop::sections` << [1_preliminaries/1_model::def::core](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::core), [1_preliminaries/2_fibers::def::data](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data), [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Proposition (Reconstruction data in characteristic zero or greater than the individual degree).**
Let $F$ be nonconstant. Suppose $k$ has characteristic zero or characteristic $p>d$ and supplies the $W$ distinct points of [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points). Then all reconstruction data can be obtained deterministically with at most $N$ univariate factorizations of degrees at most $d$ over $k$ and
$$
                    (2+sd)^{O(r+1)}\operatorname{poly}(n)
                    \ \le\ s^{O(d)}\operatorname{poly}(n,d)
$$
additional field operations. Take $r=0$ when $N=1$.

**Proof.**

For $N\ge 2$ compute the center by [center](1_selection.md#2_sections/1_selection::lem::center) and factor the $N$ axis polynomials. Apply [recombination](2_recombination.md#2_sections/2_recombination::prop::recombination) to each pair. The connected components are exactly the required blocks by [irreducible](#2_sections/4_components::prop::irreducible) and their weights are the exponents by [global](#2_sections/4_components::lem::global).

If $N=1$, choose a nonroot among the first $d+1$ elements of [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points) and use a single univariate factorization.

For every label of weight $m$ one has $q_h=1$. Use the sparse equation
$$
                         S(U,Z)=(D_i^{[m-1]}F)|_{X_i=Z}.
$$
Its divisibility by $h$ follows from the product rule on $h^m$, and its derivative at the initial root is the nonzero value of $mD_i^{[m]}F$ there. At most one term is produced per input term. These equations are now known to define the actual roots in all variables, so [data](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data) holds independently of the truncated identities.

By [pivots](1_selection.md#2_sections/1_selection::lem::pivots), $r\le\min\{4(d+1),s\}$. This bounds the cost on all pairs. To obtain the last inequality, for $s\ge d$ use $\log(2+sd)=O(\log s)$. For $2\le s<d$ use
$$
        s\log d=s\log s+s\log(d/s)
                   \le d\log s+d/\ln 2 .
$$
The exponent vectors, array indices and iteration counts in these procedures use polynomially many bits in $n,s,d$, so handling them has the same bound up to a polynomial factor. $\blacksquare$
