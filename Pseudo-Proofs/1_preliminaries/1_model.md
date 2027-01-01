---
namespace: 1_preliminaries/1_model
imports: []
---

# Sparse input and exact factorization

A sparse polynomial can have many more terms in a factor than in the input. We give the input by its terms and represent each output factor by a circuit. In particular, the running time can be stated without a parameter for the number of terms of an unknown factor.

---

<a id="1_preliminaries/1_model::def::input"></a>`def::input`

**Definition (Input and bit cost).**
Let $K=\mathbb Q$ or $K=\mathbb F_p$ for a prime $p$. The input consists of the $s$ nonzero terms of a formal polynomial in $n\ge 1$ variables,
$$
 f=\sum_{j=1}^s c_j X^{a(j)},\qquad
 c_j\in K^\times,\qquad a(j)\in\mathbb Z_{\ge 0}^n,\qquad
 d=\max_{1\le i\le n}\deg_{X_i}f .
$$
The exponent vectors are distinct and $s\ge 1$. Degrees in the time bounds are numerical degrees. For the term table, store each exponent in a binary slot of $\lceil\log_2(d+1)\rceil$ bits. A constant polynomial requires no exponent bits.

Over $\mathbb Q$, let $H$ be the maximum bit length of the numerators and positive denominators of the reduced input coefficients. Each integer uses a sign bit and its binary magnitude, with one magnitude bit for zero. Over $\mathbb F_p$, the prime and the least nonnegative representatives of the coefficients are given in binary. We count bit operations.

The binary header specifies $n,s,d$ and the field in $O(\log(2+ns(d+1)))$ bits for a fixed field, with $O(\log p)$ additional bits when $p$ is part of the input. Apart from the header, the length of this encoding in bits is
$$
     \ell_{\mathrm{in}}=sn\lceil\log_2(d+1)\rceil+
                          \sum_{j=1}^s\operatorname{bits}(c_j).
$$
Here the coefficient length includes any delimiters. It is $O(H)$ per rational, using a length prefix for each signed integer, and $\lceil\log_2 p\rceil$ per prime field element using fixed-width residues. The corresponding dense table on the exponent box has $(d+1)^n$ coefficient slots.

The individual degree $d$ can be much smaller than the total degree, which is at most $nd$. In positive characteristic we retain the formal exponents even if $d\ge p$.

---

<a id="1_preliminaries/1_model::def::output"></a>`def::output` << [def::input](#1_preliminaries/1_model::def::input)

**Definition (Complete factorization).**
The output is a scalar $c\in K^\times$, positive integer multiplicities $e_j$ and a list of pairwise nonassociate irreducible polynomials $g_j$ over $K$ such that
$$
                 f=c\prod_{j=1}^r g_j^{e_j}.
$$
An empty product equals one. Write each $e_j$ in binary and return the scalar corresponding to the chosen representatives $g_j$. Each $g_j$ is represented by a division-free arithmetic circuit with inputs in $K$ and the variables. Its designated output may itself be an input.

Sums and products may have arbitrary finite fan-in. Size counts wires with repetitions. Depth counts the maximum number of arithmetic gates on an input-to-output path. Formal degree assigns one to every input, including a scalar, takes the maximum at a sum and adds degrees at a product. A bound on formal degree applies to every gate. We count the bits used to describe the circuits.

---

<a id="1_preliminaries/1_model::lem::monomial"></a>`lem::monomial` << [def::input](#1_preliminaries/1_model::def::input), [def::output](#1_preliminaries/1_model::def::output)

**Lemma (Removing the variable factors).**
The complete list of variable factors and their multiplicities can be read from the input. The remaining polynomial $F$ has $s$ terms, has no variable factor and has individual degree at most $d$.

**Proof.**

For $d=0$ return the given constant, the monomial $1$ and an empty list of factors without traversing the $n$ zero-width slots. Otherwise put
$$
 b_i=\min_j a(j)_i,\qquad M(f)=\prod_{i=1}^n X_i^{b_i},\qquad F=f/M(f).
$$
At least one term of $F$ has exponent zero in any prescribed coordinate. Translation of the exponent vectors by $-b$ preserves distinctness. Thus the variable $X_i$ occurs with multiplicity exactly $b_i$. All operations take polynomial time in the input length.

For each $b_i>0$, output the input $X_i$ as a depth-zero circuit with multiplicity $b_i$. If $F$ is constant, it gives the scalar. Otherwise remove the variables absent from $F$ and renumber the remaining variables. No factor of $F$ depends on an absent variable, by additivity of degree in a product. The total degree bounds the number of nonconstant factors counted with multiplicity by $nd$. $\blacksquare$

---

<a id="1_preliminaries/1_model::def::core"></a>`def::core` << [def::input](#1_preliminaries/1_model::def::input)

**Definition (Polynomial used in the proof).**
For the intermediate calculations, $k$ denotes $\mathbb Q$ or a finite field of characteristic $p$. We work with the nonconstant polynomial $F$ of [monomial](#1_preliminaries/1_model::lem::monomial), viewed over $k$. Write $N$ for the number of remaining variables and $d_i=\deg_{X_i}F$. Thus $N\le n$, $s\ge 2$ and $1\le d_i\le d$. A field operation includes an equality test. A univariate factorization returns the distinct monic irreducible factors and their multiplicities.

The notation $\operatorname{poly}$ has absolute exponents. All logarithms without a subscript have base two.

---

<a id="1_preliminaries/1_model::rem::scope"></a>`rem::scope` << [def::input](#1_preliminaries/1_model::def::input), [def::output](#1_preliminaries/1_model::def::output)

**Remark (Comparison of output problems).**
The factor sparsity estimate of [BSV](../references.md#references::ref::BSV) leads to deterministic algorithms that expand the factors. In the notation here, [CS](../references.md#references::ref::CS) gives a $\operatorname{poly}(n,d!,s^d)$ algorithm for finding the divisors with at most $s$ terms after removal of $M(f)$. Its bound for complete factorization is $\operatorname{poly}(n,s^{d^2\log n})$ for $n\ge 2$. These comparisons suppress the separate field costs in the cited works.

In characteristic zero or greater than $d$, [BKRS](../references.md#references::ref::BKRS) gives a $\operatorname{poly}(n,d!,s^d)$ algorithm producing a list of constant-depth circuits covering every divisor of $F$ up to a scalar. The circuits may use an extension field, and the list may contain nondivisors.

The [complete factorization](#1_preliminaries/1_model::def::output) identifies each irreducible over the input field and its multiplicity, even when its expanded support is unknown. The degree parameter bounds the input itself. A separate result of [BKRS](../references.md#references::ref::BKRS) permits a higher individual degree for the input than for the factors sought.
