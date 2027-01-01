---
namespace: 1_preliminaries/3_lifting
imports:
  - 1_model.md
  - 2_fibers.md
---

# Simple roots and products over conjugates

The equation $S$ supplied for a label in [data](2_fibers.md#1_preliminaries/2_fibers::def::data) has a simple root after specialization. We need the continuation of that root and the product over its conjugates. A finite formula computes all orders in parallel and also controls the bit lengths over $\mathbb Q$.

---

<a id="1_preliminaries/3_lifting::def::points"></a>`def::points` << [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core)

**Definition (Interpolation points).**
For interpolation and the choice of a center, we use a field $k$ with at least
$$
                       W=(2+n+d)^8
$$
distinct available elements. Over $\mathbb Q$ use $0,1,\ldots,W-1$. For the degree bounds below, $4(nd+1)\le(2+n+d)^2$. The number of points is independent of the number of terms in an expanded factor.

---

<a id="1_preliminaries/3_lifting::lem::interpolation"></a>`lem::interpolation` << [def::points](#1_preliminaries/3_lifting::def::points), [1_preliminaries/1_model::def::output](1_model.md#1_preliminaries/1_model::def::output)

**Lemma (One coefficient operation).**
Let $P(V)$ have degree at most $b<W$ in an auxiliary variable $V$, with coefficients in a polynomial ring over $k$. Any prescribed $k$-linear combination of its coefficients can be computed from $b+1$ evaluations at distinct elements of $k$. For a division-free circuit the depth increases by at most two, and a circuit of size $a$ gives one of size $O((a+1)(b+1))$.

**Proof.**

The evaluation matrix on the first $b+1$ powers of $V$, beginning at exponent zero, is an invertible Vandermonde matrix. Multiply the desired row functional by its inverse before constructing the circuit. Use copies of the circuit with scalar substitutions, multiply by the resulting constants and add. This also implements truncation followed by evaluation at one. $\blacksquare$

---

<a id="1_preliminaries/3_lifting::lem::residue"></a>`lem::residue`

**Lemma (A finite formula for a simple root).**
Let $A$ be a commutative algebra over a field. Suppose $P(T,z)\in A[T,z]$ satisfies $P(0,0)=0$ and $c=\partial_z P(0,0)\in A^\times$. There is a unique $\delta\in T A[[T]]$ satisfying $P(T,\delta)=0$. For every integer $D\ge 1$,
$$
 \delta\equiv
 \sum_{j=1}^{2D}c^{-j-1}[z^{j-1}]
 \bigl(\partial_z P\cdot(cz-P)^j\bigr)
 \pmod{T^{D+1}}.
$$

**Proof.**

At each positive order $a$, the unknown coefficient $[T^a]\delta$ in the equation is multiplied by $c$, and the remaining terms use only lower orders. This proves existence and uniqueness. Division by the monic polynomial $z-\delta$ gives $P=(z-\delta)V$ with $V(0,0)=c$. In $A((z))[[T]]$ the identity
$$
       \frac{z\partial_z P}{P}
       =\sum_{a\ge 0}\frac{\delta^a}{z^a}+\frac{z\partial_z V}{V}
$$
shows that the coefficient of $z^{-1}$ is $\delta$. The last term has no negative powers of $z$.

For the same coefficient expand the left side as
$$
 \frac{\partial_z P}{c}\sum_{j\ge 0}
               \left(\frac{cz-P}{cz}\right)^j .
$$
Assign weight two to $T$ and one to $z$. As $cz-P\in (T,z^2)$, every monomial of the ratio has weight at least one. Every coefficient thus receives finitely many contributions, and multiplication by one minus the ratio verifies the expansion. The monomial $T^a z^{-1}$ has weight $2a-1$. No $j>2D$ contributes for $a\le D$, and $j=0$ contributes nothing. Extracting the coefficient proves the formula in every characteristic. $\blacksquare$

---

<a id="1_preliminaries/3_lifting::lem::lift"></a>`lem::lift` << [1_preliminaries/2_fibers::def::data](2_fibers.md#1_preliminaries/2_fibers::def::data), [def::points](#1_preliminaries/3_lifting::def::points), [1_preliminaries/1_model::def::output](1_model.md#1_preliminaries/1_model::def::output)

**Lemma (Simultaneous lifting).**
Let $S(U,Z)$ be the equation for a label $(i,u)$ with power $q_h$ in [data](2_fibers.md#1_preliminaries/2_fibers::def::data). Let $u_*(V)$ be the monic polynomial whose roots are $\beta^{q_h}$ for the distinct roots $\beta$ of $u$. Put $D=nd$. Given indeterminates or zeros $B$ for the coordinates of $U$, a division-free circuit over $k$ computes a polynomial $R(T,V)$ such that for each root $\gamma$ of $u_*$,
$$
 R(0,\gamma)=\gamma,\qquad
 S(\alpha_{-i}+TB,R(T,\gamma))\equiv 0\pmod{T^{D+1}}.
$$
The circuit has constant depth, size and formal degree polynomial in $n,s,d$, and can be constructed in $\operatorname{poly}(n,s,d)$ field operations.

**Proof.**

In characteristic zero $u_*=u$. In characteristic $p$ raise the coefficients of $u$ to $q_h$-th powers, leaving the exponents fixed. The power map is an automorphism on the finite field and injective on its algebraic closure. Thus $u_*$ is separable of degree $\deg u$.

Write $P=S(\alpha_{-i}+TB,V+z)$ and $c(V)=\partial_Z S(\alpha_{-i},V)$. The polynomial $c$ is invertible modulo $u_*$. Compute its inverse $b(V)$ of degree below $\deg u_*$ by a scalar linear solve. Take
$$
 R(T,V)=V+\sum_{j=1}^{2D} b(V)^{j+1}[z^{j-1}]
       \bigl(\partial_z P\cdot(c(V)z-P)^j\bigr).
$$
For $V=\gamma$ the hypotheses of [residue](#1_preliminaries/3_lifting::lem::residue) hold, so the formula has the required precision.

Compute $P$ and its derivative from the terms of $S$, with the derivative taken before substitution. Each power uses one product gate. The $z$-degree before extraction is at most $(2D+1)d$. Apply [interpolation](#1_preliminaries/3_lifting::lem::interpolation) to all summands in parallel. The resulting bounds are
$$
                  \deg_V R\le (4D+3)d+1,\qquad
                  \deg_T R\le (2D+1)nd .
$$
Every gate has polynomial fan-in and only an absolute constant number of layers is used. $\blacksquare$

---

<a id="1_preliminaries/3_lifting::lem::product"></a>`lem::product` << [def::points](#1_preliminaries/3_lifting::def::points), [1_preliminaries/1_model::def::output](1_model.md#1_preliminaries/1_model::def::output)

**Lemma (A product over conjugates).**
Let $u_*(V)\in k[V]$ be monic separable of degree $1\le m\le d$, and let $b$ be a positive integer with $m^2b^2<W$. Let $J(V)$ be a polynomial of $V$-degree at most $b$ given by a division-free circuit over $k$ with other indeterminates allowed. The product of $J(\gamma)$ over all roots $\gamma$ of $u_*$ has a circuit over $k$ with a constant increase in depth and polynomial increase in size and formal degree. The extra scalar computations cost $\operatorname{poly}(n,d)$ field operations.

**Proof.**

Choose distinct $c_1,\ldots,c_m\in k$ and put
$$
 u_\xi(V)=(1-\xi)\prod_{a=1}^m(V-c_a)+\xi u_*(V).
$$
Let $C_\xi$ represent multiplication by $V$ modulo $u_\xi$ in the power basis. Its entries are affine in $\xi$. The polynomial $\det J(C_\xi)$ has $\xi$-degree at most $L=mb$. At $\xi=1$, evaluation at the distinct roots diagonalizes $C_1$ over a splitting field, so the determinant is the required product.

At $\xi=0$ each $c_a$ lifts to a root $v_a(\xi)\in k[[\xi]]$ by [residue](#1_preliminaries/3_lifting::lem::residue). The pairwise differences are units. Evaluation at these roots gives an invertible Vandermonde matrix over $k[[\xi]]$. It follows that
$$
                   \det J(C_\xi)=\prod_{a=1}^m J(v_a(\xi)).
$$
Compute all $v_a$ through order $L$ using the finite formula on scalar polynomials. Substitute these truncations into the product. The result agrees with the determinant through order $L$ and has $\xi$-degree at most $mbL<W$. Truncate through order $L$ and evaluate at one by [interpolation](#1_preliminaries/3_lifting::lem::interpolation). The degree bound on the determinant makes this exact.

The scalar computations use polynomial degrees in two variables. Each truncated $v_a$ is a sum of scalar multiples of powers of $\xi$. The circuit uses substitution, a parallel product and one coefficient operation. No determinant gate is needed. $\blacksquare$
