---
namespace: 6_divisors/1_enumeration
imports:
  - ../1_preliminaries/1_model.md
  - ../3_rationals/2_factorization.md
  - ../5_prime_fields/3_factorization.md
---

# Listing all divisors

Once the irreducibles and their multiplicities are known, each divisor is determined up to a scalar by a tuple of exponents. We keep the variable factors separate because even a single monomial can have exponentially many divisors. The count below is the full individual degree case of the bound in [BKRS](../references.md#references::ref::BKRS). We include a direct argument for the output cost.

---

<a id="6_divisors/1_enumeration::lem::count"></a>`lem::count` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input)

**Lemma (Divisor count after removing the monomial).**
Let $F=f/M(f)$ as in [monomial](../1_preliminaries/1_model.md#1_preliminaries/1_model::lem::monomial), and write $F=c\prod_h h^{e_h}$ with pairwise nonassociate irreducibles $h$ over the input field and positive integer multiplicities $e_h$. Then
$$
           \sum_h e_h\le d\log_2s,\qquad
           \tau(F)=\prod_h(e_h+1)\le s^d ,
$$
where $\tau(F)$ counts divisors up to multiplication by a nonzero field element.

**Proof.**

Let $Z=(Z_1,\ldots,Z_n)$ be uniform on the exponent vectors of $F$, and let $\mathsf H$ denote entropy in bits. For a finite distribution with probabilities $p_x$ this is $-\sum_{p_x>0}p_x\log_2p_x$. Conditional entropy is the average of the entropies of the conditional laws.

For each $h$ let $I_h$ be its nonempty set of variables. Fix any value of $Z_{I_h^c}$ of positive probability. The remaining terms form the nonzero coefficient of an outside monomial, viewed as a polynomial in the variables of $I_h$. This coefficient is divisible by $h$, since $h$ is independent of every outside variable. It cannot be a monomial, because an irreducible divisor of a monomial is a variable up to a scalar. The conditional distribution is uniform on at least two points. Hence
$$
                  \mathsf H(Z_{I_h}\mid Z_{I_h^c})\ge 1 .
$$
The chain rule follows by writing a joint probability as a product of successive conditional probabilities and taking expected negative logarithms. Removing conditioning variables can only increase conditional entropy, by concavity of $-x\log_2 x$. Expanding in coordinate order and dropping the conditions on later outside variables gives
$$
        \mathsf H(Z_{I_h}\mid Z_{I_h^c})
                      \le \sum_{i\in I_h}\mathsf H(Z_i\mid Z_1,\ldots,Z_{i-1}).
$$
Each variable belongs to at most $d$ of the sets $I_h$ counted with multiplicity, by additivity of degree. Thus
$$
   \log_2\tau(F)\le\sum_h e_h
       \le\sum_{i=1}^n\left(\sum_{h:\,i\in I_h}e_h\right)
               \mathsf H(Z_i\mid Z_1,\ldots,Z_{i-1})
       \le d\,\mathsf H(Z)=d\log_2 s .
$$
The formula for $\tau(F)$ is unique factorization, and the first inequality uses $e+1\le 2^e$. The empty product covers the constant case. $\blacksquare$

---

<a id="6_divisors/1_enumeration::cor::enumeration"></a>`cor::enumeration` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Corollary (Exact list up to scalars).**
Over $\mathbb Q$ or $\mathbb F_p$, one can compute $M(f)$ and one representative of every divisor of $f/M(f)$ up to scalars, with no other entries. After complete factorization the additional bit cost is
$$
 \begin{cases}
       \tau(F)\operatorname{poly}(n,s,d,H) &\text{over }\mathbb Q,\\
       \tau(F)\operatorname{poly}(n,s,d,\log p) &\text{over }\mathbb F_p .
 \end{cases}
$$
The total bit costs, including factorization, are $s^{O(d)}\operatorname{poly}(n,d,H)$ over $\mathbb Q$ and $s^{O(d)}\operatorname{poly}(n,d,p)$ over $\mathbb F_p$, uniformly in $p$. Each representative is given by a division-free circuit over the input field of size polynomial in $n,s,d$, with constant depth over $\mathbb Q$ and depth $O(\log(2+nsd))$ over $\mathbb F_p$.

**Proof.**

Use [rational](../3_rationals/2_factorization.md#3_rationals/2_factorization::thm::rational) or [prime](../5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::thm::prime), with [uniform](../5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::cor::uniform) when the prime is part of the input. Omit the variable factors and enumerate all tuples $(b_h)_h$ with $0\le b_h\le e_h$. For each tuple output the product of $b_h$ copies of the representative of $h$ for every $h$. Unique factorization gives one entry per class and no duplicates.

At most $nd$ copies and one additional product gate suffice, so the depth increases by at most one. Use the constant one for the empty product. The bounds on the factor circuits, their constants and [count](#6_divisors/1_enumeration::lem::count) give the cost. To include the monomial divisors as well, multiply each entry by each monomial divisor of $M(f)$ and charge the additional output separately. $\blacksquare$

---

<a id="6_divisors/1_enumeration::rem::sharp"></a>`rem::sharp` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Remark (Why enumeration has a separate cost).**
For a prime $p$ put $d=p-1$ and take
$$
                     F=\prod_{i=1}^n (X_i^{p-1}-1)
                              \quad\text{over }\mathbb F_p .
$$
There are $s=2^n$ terms and $nd$ distinct monic linear factors $X_i-c$ with $c\in\mathbb F_p^\times$. Thus $\tau(F)=2^{nd}=s^d$. This realizes the bound of [count](#6_divisors/1_enumeration::lem::count) over prime fields. A list of all divisors can therefore require $s^d$ entries, while the irreducible factorization has only $nd$ entries in this example.
