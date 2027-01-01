---
namespace: 6_divisors/2_output_bounds
imports:
  - ../1_preliminaries/1_model.md
  - ../3_rationals/1_heights.md
  - ../3_rationals/2_factorization.md
  - ../5_prime_fields/3_factorization.md
  - 1_enumeration.md
---

# Output size and the degree parameter

A large output on a two-term input can force a large dependence on the degree. An output-size obstruction to fixed-parameter tractability in the individual degree $d$ can be stronger. It suffices to exhibit arbitrarily large fixed degrees at which the necessary exponent of the input length is unbounded.

---

<a id="6_divisors/2_output_bounds::def::parameter"></a>`def::parameter` << [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Definition (Parameter and output conventions).**
Use the bit length $\ell$ of the term table including its binary header. Work over $\mathbb Q$ or a fixed prime field. A fixed-parameter bound in $d$ is $g(d)\ell^C$ for a computable function $g$ and a constant $C$ independent of $d$. The lower bounds for expanded factors and lists of all divisors apply to every positive function $g$ and every constant $C>0$.

We distinguish the list of irreducibles as circuits in [output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output), the same list with each polynomial expanded into a table of nonzero terms, and the list of all divisors up to scalars in [enumeration](1_enumeration.md#6_divisors/1_enumeration::cor::enumeration). In the last convention each divisor can be given by a circuit, but each class gets its own entry.

---

<a id="6_divisors/2_output_bounds::prop::rational"></a>`prop::rational` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Proposition (Many irreducible factors over the rationals).**
For infinitely many degrees $d$, there are two-term polynomials of degree $d$ over $\mathbb Q$ of bit length $\ell=\Theta(\log d)$ with at least
$$
          \exp\left(\Omega\left(\frac{\log d}{\log\log d}\right)\right)
$$
distinct irreducible factors. Consequently, no algorithm lists all the irreducibles as circuits in worst-case quasipolynomial time in $\ell$.

**Proof.**

Let $d$ be the product of the first $k$ primes and take $f(X)=X^d-1$. For each positive divisor $b$ of $d$ the primitive $b$-th roots of unity give a nonconstant monic polynomial $\Phi_b$ over $\mathbb Q$.

Partitioning the roots of $X^b-1$ by their orders gives the recurrence
$$
             \Phi_b(X)=\frac{X^b-1}{\prod_{j\mid b,\ j<b}\Phi_j(X)},
                        \qquad \Phi_1=X-1 .
$$
The division is exact over $\mathbb C$ and hence over $\mathbb Q$ by induction. Distinct orders give disjoint root sets. Hence the $2^k$ polynomials $\Phi_b$ dividing $f$ supply at least $2^k$ distinct irreducibles over $\mathbb Q$.

For the size estimate, let $\pi(x)$ count primes up to $x$. For a positive integer $t$,
$$
                \frac{4^t}{2t+1}\le\binom{2t}{t}\le(2t)^{\pi(2t)}.
$$
The central term is largest in the expansion of $(1+1)^{2t}$. For the upper bound, the exponent of a prime $v$ in that binomial coefficient is the sum over $j\ge 1$ of
$$
               \left\lfloor\frac{2t}{v^j}\right\rfloor
                   -2\left\lfloor\frac{t}{v^j}\right\rfloor .
$$
Each term is zero or one and vanishes for $v^j>2t$. Thus each prime power contribution is at most $2t$. Taking $t=k^2$ shows that at least $k$ primes lie below $2k^2$ for sufficiently large $k$. Therefore
$$
                k!\le d\le (2k^2)^k,\qquad
                \log d=\Theta(k\log k).
$$
This gives $k=\Theta(\log d/\log\log d)$. Since $\ell=\Theta(\log d)$, the output lower bound exceeds every $\exp((\log\ell)^C)$ with fixed $C$. $\blacksquare$

---

<a id="6_divisors/2_output_bounds::prop::expanded"></a>`prop::expanded` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input)

**Proposition (Expanded irreducible factors).**
Over every field, for $d\ge 2$ and $s=2^{m+1}$ with $m\ge1$, there is an $s$-term polynomial of individual degree $d$ with an irreducible factor having $(s/2)^{\log_2 d}+1$ terms. Its coefficients belong to $\{1,-1\}$ and no variable divides it. Over $\mathbb Q$ and over each fixed $\mathbb F_p$, no fixed-parameter algorithm in $d$ can therefore output all the irreducible factors as explicit term tables.

**Proof.**

For $d\ge 2$ and $m\ge 1$ take the polynomial in $m+1$ variables
$$
        f=Y\prod_{i=1}^m(X_i-1)+\prod_{i=1}^m(X_i^d-1).
$$
Its two products have disjoint supports by their $Y$-degrees. Thus $s=2^{m+1}$. Dividing $f$ by $\prod_i(X_i-1)$ gives
$$
            h=Y+\prod_{i=1}^m(1+X_i+\cdots+X_i^{d-1}).
$$
It is irreducible since it is monic of degree one in $Y$. In every characteristic its expansion has exactly
$$
                    d^m+1=(s/2)^{\log_2 d}+1
$$
terms. In particular the example requires one large irreducible, independently of the number of other factors.

For a proposed bound $g(d)\ell^C$, fix $d$ such that $\log_2 d>C$. As $m$ grows the input length is $O_d(m2^m)$, whereas the term count is at least $2^{m\log_2 d}$. The latter exceeds the proposed bound for all sufficiently large $m$. $\blacksquare$

---

<a id="6_divisors/2_output_bounds::prop::one"></a>`prop::one` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input)

**Proposition (One proper divisor).**
Fix a prime $p$, $m\ge2$ and $k\ge0$. Let $L=X_1+\cdots+X_m$, $d=p^{2k+1}+1$ and $f=Y^{p+1}-L^d$. Over every extension of $\mathbb F_p$, the minimum number of terms in a nonconstant proper divisor of $f$ is $1+m\binom{m+p-2}{p-1}^k$. Thus even producing one such divisor as a term table is not fixed-parameter tractable in the individual degree.

**Proof.**

Since $L^d=L\sum_i X_i^{p^{2k+1}}$ and $p+1\le d$, the input has individual degree $d$ and $s=m^2+1$ terms. Set
$$
 e=d/(p+1)=1+(p-1)\sum_{j=0}^{k-1}p^{2j+1}.
$$
The irreducible factors over an algebraic closure are the distinct polynomials $Y-\zeta L^e$ for $\zeta^{p+1}=1$. A nonconstant proper divisor is a nonzero scalar times a product of $r$ of these factors, with $1\le r\le p$. Its constant term in $Y$ is a nonzero multiple of $L^{re}$.

Put $B(b)=\binom{m+b-1}{b}$. If the base-$p$ digits of $a$ are $a_i$, the number of terms of $L^a$ is $\prod_i B(a_i)$. Indeed every multinomial coefficient at degree $a_i<p$ is nonzero modulo $p$, and the choices in $\prod_i (L^{a_i})^{p^i}$ have distinct exponent vectors by uniqueness of the digits.

For $1\le r<p$ use $r(p-1)=(p-r)+p(r-1)$. The digit $r$ at position zero and the pairs $p-r,r-1$ at positions $2j+1,2j+2$ in $re$ do not overlap. This gives the count
$$
   B(r)\bigl(B(p-r)B(r-1)\bigr)^k\ge m B(p-1)^k
$$
for $L^{re}$. Here $B(a)B(b)\ge B(a+b)$ since each degree-$(a+b)$ monomial splits into two of degrees $a,b$. At $r=p$ the count is the same as for $L^e$ by Frobenius. Including the leading term in $Y$ gives a lower bound of $1+mB(p-1)^k$, attained by $Y-L^e$ over the prime field. Since $B(p-1)\ge m$ and $\ell=O_{p,k}(m^3)$, choose $k+1>3C$ and let $m$ tend to infinity. $\blacksquare$

---

<a id="6_divisors/2_output_bounds::prop::list"></a>`prop::list` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input)

**Proposition (Listing all divisors).**
Over $\mathbb Q$ and over every fixed prime field, arbitrarily large individual degrees $d$ admit families with at least
$$
                         s^{\Omega(d/\log d)}
$$
divisors of $f/M(f)$ up to scalars. Listing all these divisors is not fixed-parameter tractable in $d$, even with circuit entries.

**Proof.**

Over $\mathbb Q$ take $f=\prod_{i=1}^m\prod_{j=1}^d(X_i-j)$. Every coefficient of the univariate product is nonzero because its absolute value is a positive elementary symmetric sum, including the leading coefficient one. The variables of the $m$ products are disjoint. Thus $s=(d+1)^m$ and the $dm$ different linear factors yield $2^{dm}=s^{d/\log_2(d+1)}$ divisors up to scalars.

Over $\mathbb F_p$ put $d=p^t-1$ and take $f=\prod_{i=1}^m(X_i^d-1)$. Then $s=2^m$. By the root argument in [length](../5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::prop::length), every root of $X_i^d-1$ is nonzero, simple and lies in the field with $p^t$ elements. Each irreducible has degree at most $t$, so the disjoint variable sets give at least $md/t$ distinct irreducibles. There are at least $2^{md/t}=s^{d/t}$ divisors up to scalars.

Both examples have nonzero constant term. For each fixed $d$ the rational coefficient lengths in the first example are $O_d(m)$, since each coefficient is a product of $m$ integers from a fixed finite set. Thus both input lengths are $O_d(ms)$. The exponents of $s$ in the lower bounds tend to infinity with $d$. Choosing a degree for which that exponent exceeds $C$ and then increasing $m$ contradicts any bound $g(d)\ell^C$. $\blacksquare$

---

<a id="6_divisors/2_output_bounds::prop::alternant"></a>`prop::alternant` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Proposition (Expanded irreducible factors over the rationals).**
For infinitely many $d$ there is an $s$-term input over $\mathbb Q$ of individual degree $d$ with $n=O(d)$ and $H=O(d\log d)$ having an irreducible factor with at least
$$
                        s^{\Omega(d^{1/3}/\log d)}
$$
terms. No algorithm can write all the irreducible factors as term tables in $s^{O(\log d)}\operatorname{poly}(n,d,H)$ bit operations.

**Proof.**

The construction of [BHS](../references.md#references::ref::BHS) has a sparse cofactor. We use it to make the large factor irreducible. Fix $r\ge3$, set $u=r^3$ and $d=u+r-1$, and put $L_i=\sum_{j=1}^{r^2} X_{ij}$ for $1\le i\le r$. Write $L=(L_1,\ldots,L_r)$ and define
$$
 V=\det(L_i^{r-j})_{i,j=1}^r,\qquad
 A=\det(L_i^{\lambda_j})_{i,j=1}^r,\qquad
 \lambda=(d,r-2,\ldots,0).
$$
For the complete homogeneous symmetric polynomial $h_u(Z)=\sum_{a_1+\cdots+a_r=u} Z_1^{a_1}\cdots Z_r^{a_r}$, the alternant identity in [BHS](../references.md#references::ref::BHS) gives $A=Vh_u(L)$. Introduce a new variable $Y$ and set
$$
                         f=A+YV=V(Y+h_u(L)).
$$
The second factor is monic and linear in $Y$, hence irreducible. Every monomial of degree $u$ in the $u$ variables $X_{ij}$ occurs with a positive coefficient in $h_u(L)$. Its degrees in the $r$ blocks specify the summand of $h_u$, and the multinomial coefficients are positive. Thus the factor has $1+\binom{2u-1}{u}\ge2^{u-1}$ terms.

Within each determinant the degrees in the blocks distinguish the permutations, and the two determinants contribute different $Y$-degrees. In particular a term of degree $d$ in $X_{11}$ survives, so the input has individual degree $d$. Put $b=r(r-1)/2$. In each permutation product the largest power of a linear form has at most $(d+1)^{r^2}$ terms. The remaining powers have total degree at most $b$, so their product has at most $(r^2)^b$ terms. Consequently
$$
                 s\le2r!(d+1)^{r^2}(r^2)^b,\qquad \log s=O(r^2\log r).
$$
The sum of the absolute coefficients is at most $2r!(r^2)^{u+b}$. Hence $H=O(d\log d)$ and $n=u+1$. Now $u/\log s=\Omega(d^{1/3}/\log(d+1))$. The logarithm of any proposed time bound $s^{O(\log(d+1))}\operatorname{poly}(n,d,H)$ is $O(r^2\log^2 r)=o(u)$, while writing the factor takes $2^{\Omega(u)}$ bits. $\blacksquare$

---

<a id="6_divisors/2_output_bounds::rem::circuits"></a>`rem::circuits` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Remark (Length of the circuit output).**
For an explicit list of the irreducibles as circuits, [length](../5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::prop::length) and [rational](#6_divisors/2_output_bounds::prop::rational) force a substantial dependence on $d$. They are consistent with a bound of the form $g(d)\ell^C$. Indeed [count](1_enumeration.md#6_divisors/1_enumeration::lem::count) bounds the number of nonmonomial entries by $d\log_2s$.

The circuits in [rational](../3_rationals/2_factorization.md#3_rationals/2_factorization::thm::rational) and [prime](../5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::thm::prime) have polynomial size in $n,s,d$. The rational scalar and constants have polynomial bit lengths by [heights](../3_rationals/1_heights.md#3_rationals/1_heights::prop::heights). Each prime field element uses $\lceil\log_2 p\rceil$ bits.

For $d\ge 1$ the input length bounds $n,s$ and, where applicable, $H$. There are at most $n$ variable factors, and every multiplicity is at most $d$. A constant input needs only its scalar. Thus the full circuit output has length $\operatorname{poly}(\ell,d)$.

For fixed $p$, the exponent of $s$ in [prime](../5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::thm::prime) matches the $\Omega(\log d)$ lower bound in [expanded](#6_divisors/2_output_bounds::prop::expanded) up to a constant factor. That lower bound concerns term tables. Over $\mathbb Q$, [alternant](#6_divisors/2_output_bounds::prop::alternant) rules out $s^{O(\log d)}\operatorname{poly}(n,d,H)$ time for expanded output. Neither argument excludes fixed-parameter time for circuit output.

---

<a id="6_divisors/2_output_bounds::conj::fpt"></a>`conj::fpt` << [def::parameter](#6_divisors/2_output_bounds::def::parameter), [1_preliminaries/1_model::def::input](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output)

**Conjecture (Fixed-parameter tractability with circuit output).**
Let $K$ be $\mathbb Q$ or a fixed prime field. There is a deterministic algorithm that, given a nonzero sparse polynomial over $K$ of individual degree $d$ and input bit length $\ell$, computes its complete irreducible factorization in $g_K(d)\ell^C$ bit operations for some computable function $g_K$ and absolute constant $C$. It returns one division-free arithmetic circuit over $K$ for each irreducible factor up to association, all multiplicities and the corresponding scalar.

The conjecture remains open even over $\mathbb F_2$.
