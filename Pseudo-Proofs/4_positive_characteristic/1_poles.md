---
namespace: 4_positive_characteristic/1_poles
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/2_fibers.md
---

# Simple poles in positive characteristic

A repeated factor can disappear from an ordinary logarithmic derivative in characteristic $p$. We instead solve for numerators of rational functions with prescribed types of poles. The Frobenius map gives a short list of possible numerator exponents even when the factors themselves have unknown support.

---

<a id="4_positive_characteristic/1_poles::def::digits"></a>`def::digits` << [1_preliminaries/1_model::def::core](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::core), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives)

**Definition (Digit parameters and projected support).**
Here $k$ is a finite field of characteristic $p$ with a given basis over $\mathbb F_p$ and an explicit multiplication table. Write $a=[k:\mathbb F_p]$. For an axis $Y=X_i$ write $U=X_{-i}$, $m=\deg_Y F>0$ and $K_U=k(U)$. Set
$$
             J=\lceil\log_p(d+1)\rceil,\qquad B=p^J,\qquad L=(p-1)J .
$$
Let $\mathcal V$ consist of the $U$-exponents of terms of $F$. Define
$$
 \mathcal U=\left\{\left\lceil\frac{1}{B}
            \sum_{j=0}^{J-1}p^j\sum_{\ell=1}^{p-1}v_{j\ell}
                  \right\rceil:v_{j\ell}\in\mathcal V\right\}.
$$
The ceiling is taken coordinatewise. There are at most $s^L$ choices and all coordinates lie between zero and $d$, since the sum of the weights is $B-1$. If $U$ is empty, $\mathcal U$ contains just the empty vector. The same construction will be used for partial specializations of $F$ with $s,d$ retained as upper bounds.

---

<a id="4_positive_characteristic/1_poles::lem::poles"></a>`lem::poles` << [def::digits](#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives)

**Lemma (Simple poles with prime field residues).**
Let $P,A\in k[U,Z]$ with $P\ne 0$ and $\deg_Z A<\deg_Z P$, where $\deg 0=-\infty$. The identity
$$
              D_Z^{[p-1]}\bigl(AP^{p-1}\bigr)=A^p
$$
holds precisely when, over an algebraic closure of $K_U$,
$$
           \frac{A}{P}=\sum_\theta\frac{c_\theta}{Z-\theta},
                \qquad c_\theta\in\mathbb F_p
$$
with distinct poles and a possibly empty sum.

Suppose further that the $U$-support of $P$ is contained in $\mathcal V$ and each individual $U$-degree of $A$ is at most $d$. Whenever the identity holds, the $U$-support of $A$ lies in $\mathcal U$.

**Proof.**

Put $R=A/P$. For any power $b>1$ of $p$, all positive Hasse derivatives of $P^b$ of orders below $b$ vanish. The product rule gives
$$
        D_Z^{[b-1]}\bigl(AP^{b-1}\bigr)=P^b D_Z^{[b-1]}R .
$$
For the displayed partial fractions, $D_Z^{[b-1]}R=R^b$, since $(-1)^{b-1}=1$ in $k$ and the residues satisfy $c_\theta^b=c_\theta$.

Conversely the identity for $p$ gives $D_Z^{[p-1]}R=R^p$. At a pole of order $t>1$ the left side has order at most $t+p-1<pt$, which is impossible. At a simple pole the coefficients of order $-p$ give $c_\theta=c_\theta^p$. The strict degree inequality excludes a polynomial part.

Now take $b=B$. For every $U$-exponent $v$ of $A$, the exponent $Bv$ occurs in $A^B$. Differentiation in $Z$ preserves the $U$-exponents of surviving terms, and
$$
                   P^{B-1}=\prod_{j=0}^{J-1}(P^{p^j})^{p-1}.
$$
Consequently $Bv=v'+\sum_j p^j\sum_\ell v_{j\ell}$ for some $U$-exponent $v'$ of $A$ and some $v_{j\ell}\in\mathcal V$. Each entry of $v'$ is less than $B$. Subtracting $v'$, dividing by $B$ and rounding up recovers $v$. $\blacksquare$

---

<a id="4_positive_characteristic/1_poles::lem::division"></a>`lem::division` << [def::digits](#4_positive_characteristic/1_poles::def::digits)

**Lemma (Linear divisibility test).**
Given a polynomial $P(U,Y)$ with $b_0$ terms and individual degrees at most $d(d+1)$, one can test $F\mid P$ in $K_U[Y]$ deterministically in
$$
                  \operatorname{poly}(n,d,a,\log p,b_0,s^L)
$$
bit operations. For a linear combination of given polynomials one obtains linear equations for its coefficients at cost polynomial in the same parameters, with $b_0$ replaced by the total number of input terms.

**Proof.**

Put $D=d(d+1)$ and $b=B^2=p^{2J}>D$. With $c=[Y^m]F$, define
$$
 F^*=Y^m F(U,Y^{-1}),\qquad P^*=Y^D P(U,Y^{-1}),\qquad
 R=P^*(F^*)^{b-1}\bmod Y^{D-m+1}.
$$
The remainder is taken with degree at most $D-m$. If $P=FQ$ in $K_U[Y]$, then $\deg_YQ\le D-m$ and
$$
        P^*(F^*)^{b-1}=(F^*)^bY^{D-m}Q(U,Y^{-1}).
$$
The constant coefficient of $(F^*)^b$ is $c^b$ and its other exponents are at least $b$. Thus $R=c^bY^{D-m}Q(U,Y^{-1})$. The required test is exactly
$$
                    c^b P=F Y^{D-m}R(U,Y^{-1}).
$$
The converse follows since $c\ne 0$ is a unit in $K_U$. The test also covers the zero dividend.

The digit expansion in [poles](#4_positive_characteristic/1_poles::lem::poles) expresses $(F^*)^{b-1}$ as a product of $2L$ Frobenius powers, each with at most $s$ terms. Thus at most $s^{2L}$ products of terms occur before collection. Here $b\le(pd)^2$ and the exponent lengths are $O(\log(2pd))$. Arithmetic in $k$ takes polynomial time in $a,\log p$ by the multiplication table and linear algebra. The calculation is linear in $P$. Apply it to the individual inputs and compare coefficients on the union of the resulting supports. $\blacksquare$
