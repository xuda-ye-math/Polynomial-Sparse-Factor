---
namespace: 2_sections/2_recombination
imports:
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/3_lifting.md
  - 1_selection.md
---

# Linear tests on a section

Fix a pair $i<j$ and let $Q=Q_{ij}$ at the point given by [center](1_selection.md#2_sections/1_selection::lem::center). We know the factorizations of $F_i$ and $F_j$ on their two lines. To recognize the labels of one irreducible factor of $Q$, we first use the degree of a logarithmic numerator on each axis. Equality of two mixed derivatives then relates the axes.

---

<a id="2_sections/2_recombination::def::branches"></a>`def::branches` << [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives)

**Definition (Local roots and values on labels).**
Let $W_{ij}=\{i,j\}\cup I_{ij}$ and $z_a=X_a-\alpha_a$. For $\ell\in\{i,j\}$ and a root $\beta$ of a label $(\ell,u)$ of weight $m$, use the unique formal solution $\widetilde\rho_{\ell,\beta}$ of
$$
             (D_\ell^{[m-1]}Q)|_{X_\ell=\widetilde\rho_{\ell,\beta}}=0,
                    \qquad \widetilde\rho_{\ell,\beta}(0)=\beta
$$
in the increments with indices in $W_{ij}\setminus\{\ell\}$. Assign an unknown $\lambda_{\ell,u}\in k$ to each label on the two axes. Define
$$
 A_\ell=Q\sum_{u}\lambda_{\ell,u}
                   \sum_{\beta:\,u(\beta)=0}\frac{1}{X_\ell-\widetilde\rho_{\ell,\beta}} .
$$
The expression is taken first in the rational function field in $X_\ell$ with series coefficients. Here and below a section factor means an irreducible factor of $Q$ over $k$.

---

<a id="2_sections/2_recombination::lem::roots"></a>`lem::roots` << [def::branches](#2_sections/2_recombination::def::branches), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center)

**Lemma (The continuation on a section).**
The defining solution exists. It is a simple root of one section factor and has multiplicity $m$ in $Q$. The numerator $A_\ell$ is a polynomial in $X_\ell$ of degree less than $d_\ell$ with formal series coefficients over $k$.

**Proof.**

The derivative of the defining equation in the root variable at the initial point is
$$
                 m(D_\ell^{[m]}Q)(\alpha_{-\ell},\beta)\ne 0,
$$
where the displayed evaluation places $\beta$ in coordinate $\ell$. This follows from the binomial identity for differentiating a Hasse derivative and from $m\le d<p$ in positive characteristic. Solving successively by total degree gives a unique series.

By the separation of the section and [specialization](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::specialization), the label belongs to a unique section factor $h$, its exponent in $h$ on the line is one, and the exponent of $h$ in $Q$ is $m$. The simple root of $h$ lifts uniquely. The product rule gives $h\mid D_\ell^{[m-1]}Q$, so the two lifts agree. Distinct roots have unit differences, and the leading coefficient of $Q$ on the axis is a unit in the series ring. Division by the resulting monic linear factors proves the multiplicity and degree assertions. The sums over all roots of each separable $u$ are traces from $k[V]/(u)$, hence their coefficients belong to $k$. $\blacksquare$

---

<a id="2_sections/2_recombination::lem::degree"></a>`lem::degree` << [def::branches](#2_sections/2_recombination::def::branches), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives)

**Lemma (A finite degree test on one axis).**
Let $L=2d^2+1$ and truncate the coefficients of $A_\ell$ modulo
$$
                 \mathfrak b_\ell=(z_a^L:a\in W_{ij}\setminus\{\ell\}).
$$
Require that in the unique representative with every exponent below $L$ in these increments, the coefficients of all monomials having any such exponent greater than $d$ vanish. These linear equations hold precisely when the values $\lambda_{\ell,u}$ are constant on the labels from each section factor on this axis.

For a solution, write $A_\ell^0$ for the representative as a polynomial in the original variables. With $\lambda_{\ell,h}$ denoting the common value for a section factor, one has
$$
                   \frac{A_\ell^0}{Q}=
                \sum_{h:\,\deg_\ell h>0}\lambda_{\ell,h}
                                    \frac{\partial_\ell h}{h} .
$$

**Proof.**

For constant values on each factor, the simple roots of that factor in [roots](#2_sections/2_recombination::lem::roots) give its logarithmic derivative. Multiplying by $Q$ gives an ordinary polynomial of individual degrees at most $d$. Translation and truncation preserve it, proving sufficiency and the formula.

Conversely, fix a factor $h$ of exponent $m$ with a label of value $\lambda$ on the given axis. Take a lifted root $\rho$ of that label. Put
$$
       B=D_\ell^{[m-1]} A_\ell^0-\lambda D_\ell^{[m]}Q .
$$
At $X_\ell=\rho$ this polynomial vanishes modulo $\mathfrak b_\ell$. Indeed the summand of $A_\ell$ for $\rho$ removes exactly one power of $X_\ell-\rho$. All other summands retain all $m$ powers. Differentiation in $X_\ell$ and substitution of the lifted root preserve congruences in the other increments.

If $B\ne 0$, take the resultant of $h$ and $B$ in $X_\ell$. The adjugate of the Sylvester matrix expresses it as a polynomial combination of $h$ and $B$. At $\rho$ this puts the resultant in $\mathfrak b_\ell$, after passing to the series ring containing the root. Its degree in any other variable is at most
$$
             (\deg_\ell h)d+(\deg_\ell B)d\le 2d^2<L .
$$
Translation preserves the bound. The only such polynomial in that ideal is zero. Thus $h$ divides $B$ over the fraction field and then in the polynomial ring by primitivity. The divisibility holds also for $B=0$.

At any other label of $h$ on this axis, take a root and set all other increments to zero. The same coefficient calculation now gives
$$
                  0=(\lambda_{\ell,u'}-\lambda)D_\ell^{[m]}Q
$$
at that root. Its weight is again $m$, so the last factor is nonzero. This proves necessity. $\blacksquare$

---

<a id="2_sections/2_recombination::prop::recombination"></a>`prop::recombination` << [def::branches](#2_sections/2_recombination::def::branches), [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center)

**Proposition (Recombination on two axes).**
Impose the degree tests on both axes and the polynomial identity
$$
    Q\partial_j A_i^0-A_i^0\partial_j Q
        =Q\partial_i A_j^0-A_j^0\partial_i Q .
$$
The solution space over $k$ consists exactly of assignments constant on all the labels from each section factor on the two axes together. Given the univariate factorizations, computing this partition costs $(d+1)^{O(r+1)}\operatorname{poly}(n,s)$ field operations.

**Proof.**

1. **The mixed derivative.**
   Divide the identity by $Q^2$ and use [degree](#2_sections/2_recombination::lem::degree). A factor involving only one of the two coordinates contributes zero to the difference. For a factor involving both, the contribution is
   $$
       (\lambda_{i,h}-\lambda_{j,h})
          \frac{h\partial_i\partial_j h-\partial_i h\partial_j h}{h^2}.
   $$
   Multiply the difference by $h^2$ and reduce modulo $h$ in the localization at the prime $(h)$. The other contributions vanish. Each partial derivative of $h$ in the numerator product is nonzero and of smaller degree in the differentiated variable. Neither is divisible by $h$. The values must therefore agree. Conversely the agreement makes each contribution zero.

   In particular the indicator of the labels of each contributing factor is a solution. Two labels come from the same factor exactly when their entries agree on every vector of a basis of the solution space.

2. **Computing the system.**
   Fix a label $u$. Put $a=|W_{ij}|-1$ and $D_0=a(L-1)$. Use the class of $V$ in $k[V]/(u)$ as the initial root. In the equation of [roots](#2_sections/2_recombination::lem::roots), scale the increments by $T$ and substitute $V+z$ for $X_\ell$. The value at $T=z=0$ is zero and the derivative in $z$ is a unit.

   Apply [residue](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::residue) through order $D_0$ modulo $\mathfrak b_\ell$ and add $V$. By uniqueness of the lift the coefficient at order $j$ is homogeneous of degree $j$ in the increments. All degrees above $D_0$ vanish in the quotient, so setting $T=1$ gives the required truncated root.

   Compute products by convolution with $L^a$ positions in the increments and polynomial degrees in $T,z,V$. Synthetic division by $X_\ell-\widetilde\rho_{\ell,\beta}$ gives the numerator for the chosen root. The trace of each coefficient gives the sum over its conjugates, since $u$ is separable. Traces are obtained from the diagonal of the multiplication matrix in the power basis.

   The number of coefficients for one label before the degree test is at most
   $$
                        (d+1)(2d^2+1)^{1+r}.
   $$
   The degree tests are linear. For the mixed derivative equation use the low-degree parts of these representatives, as the discarded coefficients are already required to vanish. Products have individual degrees at most $2d$. Comparing coefficients and solving a linear system with at most $2d$ unknowns has polynomial cost in the array size, $n$ and $s$. $\blacksquare$
