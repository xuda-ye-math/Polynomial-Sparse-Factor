---
namespace: 5_prime_fields/1_arithmetic
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/3_lifting.md
---

# Finite field arithmetic

Even at a nonzero value of the input, a prime-field point may fail to separate the roots. For example, $(X^p-Y)(Y^p-X)$ has two distinct geometric roots in $X$ over $\mathbb F_p(Y)$, since $Y^{p^2}\ne Y$. At every $Y=b\in\mathbb F_p$ both specialize to $b$. We therefore supply enough points for separation and interpolation and account for the univariate work explicitly.

---

<a id="5_prime_fields/1_arithmetic::lem::field"></a>`lem::field` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Lemma (Supplying the points).**
For a prime $p$, a finite field $k$ containing $\mathbb F_p$, a power basis of degree $a$ over $\mathbb F_p$, and $W$ distinct elements of $k$ can be obtained deterministically in $\operatorname{poly}(n,d,\log p)$ bit operations. We can use
$$
             a=\max\{1,\lceil\log_p W\rceil\}.
$$
When $p\ge W$ take $k=\mathbb F_p$. Otherwise $|k|<W^2$.

**Proof.**

For $p\ge W$ take the first $W$ residues. Otherwise $p^{a-1}<W$ gives $p^a<pW<W^2$. Enumerate monic polynomials of degree $a$ over $\mathbb F_p$ and test irreducibility by trial division by all monic polynomials of positive degrees at most $\lfloor a/2\rfloor$. The numbers of candidates and of trial divisors are polynomial in $W$.

For existence, the roots of $Z^{p^a}-Z$ in an algebraic closure form a field of size $p^a$. The derivative is $-1$ and the roots are closed under the field operations. A proper subfield has order $p^i$ with $i\mid a$ and $i\le a/2$. There is at most one for each $i$ since its elements satisfy $Z^{p^i}=Z$. Their union has size at most $\sum_{i=1}^{\lfloor a/2\rfloor}p^i<p^a$. Any element outside the union has degree $a$. Thus the search succeeds.

Use the first irreducible found to present $k$ as a quotient of a polynomial ring. Its power basis gives the points by enumeration, and multiplication modulo the defining polynomial gives the multiplication table in polynomial bit time. $\blacksquare$

---

<a id="5_prime_fields/1_arithmetic::lem::univariate"></a>`lem::univariate`

**Lemma (Deterministic univariate factorization).**
For a finite field $k$ in a power basis of degree $a$ over $\mathbb F_p$, the complete monic factorization of a nonzero univariate polynomial of degree at most $d$ over $k$ can be computed deterministically in $\operatorname{poly}(d,a,p)$ bit operations.

**Proof.**

Extract the leading coefficient. For a nonconstant monic input $g$ form $R=k[Y]/(g)$. Compute the kernel of the $\mathbb F_p$-linear map $x\mapsto x^p-x$ on $R$ by powering each basis vector and solving the resulting linear equations.

For the proof write $g=\prod_j u_j^{b_j}$ in distinct monic irreducibles. The Chinese remainder theorem identifies the kernel with a product of one copy of $\mathbb F_p$ per primary component $k[Y]/(u_j^{b_j})$. Indeed reduction of a fixed element modulo $u_j$ lies in the prime field. After subtraction of this scalar the remaining element is nilpotent and fixed by the power map. Iteration forces it to vanish.

For each basis vector of the kernel, represented by $v(Y)$, and each $c\in\mathbb F_p$, split the current factors by taking their gcd with $v(Y)-c$ and the complementary quotient. A primary component is retained in full if its value is $c$ and is otherwise absent. Any two different components are distinguished by at least one basis vector, since the full kernel permits independent values on them. Discard constant factors. The remaining polynomials are precisely the powers $u_j^{b_j}$.

While the derivative of one of these powers vanishes, take its $p$-th root by dividing exponents by $p$ and applying $x\mapsto x^{p^{a-1}}$ to the coefficients. When the derivative is nonzero, dividing by the gcd with that derivative gives $u_j$, since an irreducible over a finite field is separable and the remaining multiplicity is prime to $p$. The original degree divided by $\deg u_j$ gives $b_j$ for this primary component. The linear system has dimension at most $ad$ and only the loop over $c$ needs a number of trials depending on the numerical value of $p$. $\blacksquare$
