---
namespace: 5_prime_fields/2_descent
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/4_circuits.md
---

# Irreducible factors over the prime field

The coefficients of $F$ lie in the prime field. A larger field used to find the center can split one irreducible factor into several. We identify the conjugate factors by their values on a single coordinate line and then remove the auxiliary constants from the output circuits.

---

<a id="5_prime_fields/2_descent::lem::orbits"></a>`lem::orbits` << [1_preliminaries/1_model::def::core](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::core), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Lemma (Normalized orbit products).**
Let $k$ be a finite field in a power basis of degree $a$ over $\mathbb F_p$. Suppose $F\in\mathbb F_p[X]$ and a separating center $\alpha\in k^N$ for $F$ over $k$ is known. The inputs are the normalized irreducible factors $U_h=h/h(\alpha)$ over $k$ and their multiplicities as in [reconstruction](../1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction).

One can compute $V_r=r/r(\alpha)$ and its multiplicity for every irreducible factor $r$ of $F$ over $\mathbb F_p$, once up to association. The bit cost is polynomial in $n,s,d,a,\log p$. The circuits over $k$ retain constant depth and polynomial size and formal degree in $n,s,d$.

**Proof.**

1. **The permutation.**
   Let $\sigma$ raise coefficients to the $p$-th power while fixing all variables. It permutes the associate classes of irreducible factors over $k$ and preserves their exponents because it fixes $F$.

   Apply $\sigma$ to the constants of the circuit for $U_h$. Choose any axis of positive degree of $h$, which can be found by examining the fibers. Evaluate all other variables at the original center coordinates, keeping $\alpha$ fixed in this evaluation. The resulting univariate polynomial is proportional to the fiber of the image factor. By [specialization](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::specialization) this fiber is nonconstant, and different factors of positive degree on the same axis have disjoint root sets. Hence exactly one candidate is proportional.

   The circuit computations on a line can be done by dense univariate arithmetic of polynomial cost because the formal degrees are polynomial.

2. **The orbit products.**
   For the proof, normalize the irreducibles by leading coefficient one in a fixed monomial order. Then $\sigma$ permutes these representatives exactly. The product $r$ of the representatives in an orbit is fixed by $\sigma$ and therefore belongs to $\mathbb F_p[X]$. Any proper nonconstant divisor over $\mathbb F_p$ would select a proper nonempty invariant subset of that orbit by unique factorization over $k$. This proves irreducibility over $\mathbb F_p$.

   The product of the available circuits on the orbit gives $V_r$ without knowing $r(\alpha)$. Assign the common multiplicity $e_r$ of its members. Distinct orbits have disjoint irreducible divisors over $k$, and $F=F(\alpha)\prod_r V_r^{e_r}$. One product gate per orbit suffices and there are at most $nd$ factors in total. $\blacksquare$

---

<a id="5_prime_fields/2_descent::lem::constants"></a>`lem::constants` << [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Lemma (Coordinate circuits and descent).**
Let $k/\mathbb F_p$ have degree $a$ with a given power basis. From a division-free circuit over $k$ of constant depth and size $S$ for $V\in k[X]$ one can compute all its coordinate polynomials by division-free circuits over $\mathbb F_p$ of size polynomial in $a,S$ and depth $O(\log(2+S))$ with unbounded fan-in sums. Their construction uses $\operatorname{poly}(a,S,\log p)$ bit operations. If the original formal degree is $\Delta$, the new formal degree is at most $2\Delta$.

When $V=r/r(\alpha)$ for $r\in\mathbb F_p[X]$ and $r(\alpha)\ne0$, evaluation at the given $\alpha$ selects a coordinate which is an associate of $r$ over $\mathbb F_p$.

**Proof.**

Replace each product by a balanced binary tree. This preserves formal degree and raises depth to at most $O(\log(2+S))$. Write every gate as an $a$-tuple of coordinate polynomials over the prime field on a basis $b_1=1,b_2,\ldots,b_a$. Expand each constant on that basis and put each variable in the first coordinate. Sums are coordinatewise. If $b_i b_j=\sum_\ell m_{ij\ell} b_\ell$, one product has coordinates
$$
                      z_\ell=\sum_{i,j}m_{ij\ell}x_i y_j .
$$
All $m_{ij\ell}$ are prime field constants, and the circuit uses polynomially many wires for each original gate. At a gate of original formal degree $w$, each coordinate has formal degree at most $2w-1$. At a product the two inductive bounds sum to $2w-2$, leaving one for the structure constant, and at sums the maximum suffices.

If $V=r/r(\alpha)$, write $1/r(\alpha)=\sum_j b_j\gamma_j$ with $\gamma_j\in\mathbb F_p$. The coordinate polynomials of $V$ are $V_j=\gamma_j r$. At least one $V_j(\alpha)$ is nonzero since $V(\alpha)=1$. For any such index, $V_j=V_j(\alpha)V$ is the required prime field associate. $\blacksquare$
