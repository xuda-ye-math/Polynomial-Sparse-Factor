# Deterministic Factorization of Sparse Polynomials

**Xuda Ye**

Given a nonzero polynomial in $n$ variables by its $s$ terms, we compute its complete irreducible factorization deterministically. For each irreducible factor up to association, we return a division-free arithmetic circuit over the input field. The output includes all multiplicities and the scalar corresponding to the chosen representatives. No bound on the number of terms of a factor is assumed.

Write $d=\max_i\deg_{X_i} f$ for the individual degree. The two bit bounds are as follows.

| Result | Field | Bit operations |
| :--- | :--- | :--- |
| [Theorem 1](3_rationals/2_factorization.md#3_rationals/2_factorization::thm::rational) | $\mathbb Q$ | $s^{O(d)}\mathrm{poly}(n,d,H)$ |
| [Theorem 2](5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::thm::prime) | $\mathbb F_p$, $p$ fixed | $s^{O_p(\log d)}\mathrm{poly}(n,d)$ |

We write $\log d$ in asymptotic running time statements and use $\log(d+1)$ in the proofs, including for $d=0,1$.

Here $H$ is the maximum bit length of a numerator or denominator of a rational coefficient in lowest terms. Over the rationals, if each variable has at most $t$ distinct exponents, the [refined bound](3_rationals/2_factorization.md#3_rationals/2_factorization::cor::exponents) is $(2+sd)^{O(t)}\mathrm{poly}(n,H)$. Over a fixed prime field the running time is quasipolynomial in $n,s,d$ even when $d$ grows. The [uniform bound](5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::cor::uniform) treats $p$ as part of the input and isolates the cost of at most $n$ univariate factorizations over the prime field.

## Output Representation and Degree Dependence

The circuits have size and formal degree polynomial in $n,s,d$. Their depth is constant over $\mathbb Q$ and $O(\log(2+nsd))$ over $\mathbb F_p$. Size counts wires with multiplicity, and sums and products may have unbounded fan-in.

The [sparse input](1_preliminaries/1_model.md#1_preliminaries/1_model::def::input) uses only $\lceil\log_2(d+1)\rceil$ bits per exponent. The bounds above use the numerical degree $d$. Over a fixed prime field, the two-term input $Y^{p^m}-Y$ has at least $p^m/m$ distinct irreducible factors. Thus [listing the factors](5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::prop::length) can require exponential time in the binary input length.

The [earlier bounds](1_preliminaries/1_model.md#1_preliminaries/1_model::rem::scope) distinguish finding sparse divisors, covering all divisors by a list of candidate circuits, and computing a complete factorization. Here each returned entry is an irreducible factor with its exact multiplicity.

After factorization and removal of the largest monomial divisor, the [enumeration algorithm](6_divisors/1_enumeration.md#6_divisors/1_enumeration::cor::enumeration) lists each divisor once up to scalars. The additional cost per entry is $\mathrm{poly}(n,s,d,H)$ over $\mathbb Q$ and $\mathrm{poly}(n,s,d,\log p)$ over $\mathbb F_p$. There are at most $s^d$ entries, with [equality](6_divisors/1_enumeration.md#6_divisors/1_enumeration::rem::sharp) possible over $\mathbb F_p$ for $d=p-1$. Over $\mathbb Q$ and over each fixed prime field, [examples at arbitrarily large degrees](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::list) require at least $s^{\Omega(d/\log d)}$ entries.

The two proofs recover the same information from the coordinate lines. Over the rationals, small coordinate sections and linear equations determine which local roots belong together. In positive characteristic, powers of Frobenius bound the supports needed to identify the individual factors by their poles. Once the groups are known, [one circuit construction](1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction) recovers the factors without expanding them.

## Expanded Factors

**[Corollary 1](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::cor::expanded).** For $n\ge 2$, deterministic sparse interpolation in [Appendix A](../Paper/main.pdf#page=34) recovers all nonzero terms of each irreducible factor, together with the multiplicities and scalar. The total bit cost is $s^{O(d^2\log n)}\mathrm{poly}(n,d,H)$ over $\mathbb Q$ and $s^{O(d^2\log n)}\mathrm{poly}(n,d)$ over each fixed $\mathbb F_p$. Counting field operations and excluding univariate factorization, the exponent of $s$ has the same order as in [Chuyoon and Shpilka, Theorem 1.12](references.md#references::ref::CS).

Over both $\mathbb Q$ and every fixed prime field, [a single factor](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::expanded) can have $(s/2)^{\log_2 d}+1$ terms when $s=2^{m+1}$, $m\ge 1$ and $d\ge 2$. This is a lower bound for writing the terms of the factors.

Over $\mathbb Q$, [one irreducible factor](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::alternant) can have $s^{\Omega(d^{1/3}/\log d)}$ terms even when $n=O(d)$ and $H=O(d\log d)$. This rules out $s^{O(\log d)}\mathrm{poly}(n,d,H)$ bit operations for writing the full factorization in expanded form.

**[Conjecture](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::conj::fpt).** There exist a computable function $g$, an absolute constant $C$ and a deterministic algorithm with the following property. Over any field $K$, given a nonzero $f\in K[X_1,\ldots,X_n]$ by its $s$ nonzero terms, let $d=\max_i\deg_{X_i} f$. The algorithm returns one division-free arithmetic circuit over $K$ for each irreducible factor of $f$ up to association, its multiplicity and the corresponding scalar. It uses at most $g(d)(ns)^C$ field operations, counting each call to a univariate factorization oracle over $K$ at the degree of its input.

## Reading Order

The [paper](../Paper/main.pdf) presents both algorithms in six sections. The [offline reader](dependencies.html) and its [dependency graph](dependencies.html?graph=1) cover the complete proofs in the Markdown files below.

1. Read 1·1–1·4 for both results.
2. For **Theorem 1**, continue with 2·1–2·4 and 3·1–3·2.
3. For **Theorem 2**, proceed directly from Chapter 1 to 4·1–4·5 and 5·1–5·3. Only the corollary for a variable prime also uses Chapter 2.
4. Read 6·1 for enumeration and 6·2 for [output lower bounds](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::def::parameter), [expanded factorization](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::cor::expanded) and the [FPT conjecture](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::conj::fpt). The references give the precise source locations.

## File Overview

| ID | File | Role | Key statements |
| :--- | :--- | :--- | :--- |
| 1·1 | [Input and output](1_preliminaries/1_model.md) | Distinguish exact factorization from sparse divisors and candidate lists. | [`def::input`](1_preliminaries/1_model.md#1_preliminaries/1_model::def::input), [`def::output`](1_preliminaries/1_model.md#1_preliminaries/1_model::def::output), [`rem::scope`](1_preliminaries/1_model.md#1_preliminaries/1_model::rem::scope) |
| 1·2 | [Coordinate fibers](1_preliminaries/2_fibers.md) | Count geometric roots with multiplicities and specify the data for each factor. | [`lem::specialization`](1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::specialization), [`def::data`](1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data) |
| 1·3 | [Simple roots](1_preliminaries/3_lifting.md) | Lift roots and multiply over conjugates without dividing by integers. | [`lem::residue`](1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::residue), [`lem::product`](1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::lem::product) |
| 1·4 | [Circuits](1_preliminaries/4_circuits.md) | Cancel the unknown leading coefficients along a path through the coordinates. | [`prop::reconstruction`](1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction) |
| 2·1 | [Choice of sections](2_sections/1_selection.md) | Bound the dimension by a Jacobian rank and find one center. | [`lem::pivots`](2_sections/1_selection.md#2_sections/1_selection::lem::pivots), [`lem::center`](2_sections/1_selection.md#2_sections/1_selection::lem::center) |
| 2·2 | [Recombination](2_sections/2_recombination.md) | Use a resultant and mixed derivatives to group labels on two axes. | [`lem::degree`](2_sections/2_recombination.md#2_sections/2_recombination::lem::degree), [`prop::recombination`](2_sections/2_recombination.md#2_sections/2_recombination::prop::recombination) |
| 2·3 | [Propagation](2_sections/3_propagation.md) | Extend the two identities in the omitted coordinates. | [`lem::propagation`](2_sections/3_propagation.md#2_sections/3_propagation::lem::propagation), [`prop::identities`](2_sections/3_propagation.md#2_sections/3_propagation::prop::identities) |
| 2·4 | [Components](2_sections/4_components.md) | Turn each connected component into exactly one irreducible factor. | [`prop::irreducible`](2_sections/4_components.md#2_sections/4_components::prop::irreducible), [`prop::sections`](2_sections/4_components.md#2_sections/4_components::prop::sections) |
| 3·1 | [Rational bit lengths](3_rationals/1_heights.md) | Bound intermediate bit lengths and the constants in the output circuits. | [`prop::heights`](3_rationals/1_heights.md#3_rationals/1_heights::prop::heights) |
| 3·2 | [Rational coefficients](3_rationals/2_factorization.md) | Prove Theorem 1 and the bound for few distinct exponents. | [`thm::rational`](3_rationals/2_factorization.md#3_rationals/2_factorization::thm::rational), [`cor::exponents`](3_rationals/2_factorization.md#3_rationals/2_factorization::cor::exponents) |
| 4·1 | [Simple poles](4_positive_characteristic/1_poles.md) | Bound numerator supports using base-$p$ digits and test divisibility. | [`lem::poles`](4_positive_characteristic/1_poles.md#4_positive_characteristic/1_poles::lem::poles), [`lem::division`](4_positive_characteristic/1_poles.md#4_positive_characteristic/1_poles::lem::division) |
| 4·2 | [Residue spaces](4_positive_characteristic/2_residues.md) | Represent the unknown factors by independent prime field coordinates. | [`prop::coordinates`](4_positive_characteristic/2_residues.md#4_positive_characteristic/2_residues::prop::coordinates), [`lem::basis`](4_positive_characteristic/2_residues.md#4_positive_characteristic/2_residues::lem::basis) |
| 4·3 | [Separating coordinates](4_positive_characteristic/3_separation.md) | Recover the unit vectors and match them across powers and variables. | [`prop::units`](4_positive_characteristic/3_separation.md#4_positive_characteristic/3_separation::prop::units), [`prop::matching`](4_positive_characteristic/3_separation.md#4_positive_characteristic/3_separation::prop::matching) |
| 4·4 | [Specialization](4_positive_characteristic/4_specialization.md) | Detect collisions without expanding a symbolic discriminant. | [`lem::collision`](4_positive_characteristic/4_specialization.md#4_positive_characteristic/4_specialization::lem::collision), [`prop::center`](4_positive_characteristic/4_specialization.md#4_positive_characteristic/4_specialization::prop::center) |
| 4·5 | [Equations for roots](4_positive_characteristic/5_branches.md) | Choose one sparse equation per label, including inseparable projections. | [`lem::sparse`](4_positive_characteristic/5_branches.md#4_positive_characteristic/5_branches::lem::sparse), [`prop::positive`](4_positive_characteristic/5_branches.md#4_positive_characteristic/5_branches::prop::positive), [`rem::example`](4_positive_characteristic/5_branches.md#4_positive_characteristic/5_branches::rem::example) |
| 5·1 | [Finite arithmetic](5_prime_fields/1_arithmetic.md) | Construct the auxiliary field when needed and account for univariate work. | [`lem::field`](5_prime_fields/1_arithmetic.md#5_prime_fields/1_arithmetic::lem::field), [`lem::univariate`](5_prime_fields/1_arithmetic.md#5_prime_fields/1_arithmetic::lem::univariate) |
| 5·2 | [Descent](5_prime_fields/2_descent.md) | Recover the prime field factors and remove auxiliary constants. | [`lem::orbits`](5_prime_fields/2_descent.md#5_prime_fields/2_descent::lem::orbits), [`lem::constants`](5_prime_fields/2_descent.md#5_prime_fields/2_descent::lem::constants) |
| 5·3 | [Prime fields](5_prime_fields/3_factorization.md) | Prove Theorem 2 and the bounds for a variable prime and binary exponents. | [`thm::prime`](5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::thm::prime), [`cor::uniform`](5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::cor::uniform), [`prop::length`](5_prime_fields/3_factorization.md#5_prime_fields/3_factorization::prop::length) |
| 6·1 | [Divisors](6_divisors/1_enumeration.md) | Count and list all divisors up to scalars after removing the variable factors. | [`lem::count`](6_divisors/1_enumeration.md#6_divisors/1_enumeration::lem::count), [`cor::enumeration`](6_divisors/1_enumeration.md#6_divisors/1_enumeration::cor::enumeration) |
| 6·2 | [Output size](6_divisors/2_output_bounds.md) | Distinguish term counts, divisor counts and circuit size. | [`prop::rational`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::rational), [`prop::expanded`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::expanded), [`prop::one`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::one), [`prop::list`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::list), [`prop::alternant`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::prop::alternant), [`rem::circuits`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::rem::circuits), [`cor::expanded`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::cor::expanded), [`conj::fpt`](6_divisors/2_output_bounds.md#6_divisors/2_output_bounds::conj::fpt) |
| R | [References](references.md) | Locate the univariate algorithm and the sparse factorization and alternant results. | [`ref::LLL`](references.md#references::ref::LLL), [`ref::BSV`](references.md#references::ref::BSV), [`ref::BHS`](references.md#references::ref::BHS), [`ref::CS`](references.md#references::ref::CS), [`ref::BKRS`](references.md#references::ref::BKRS) |

## Dependency Graph

Arrows point from prerequisites to results. The diagram omits transitive edges. Each file lists its direct imports.

```mermaid
flowchart BT
    M["1·1 Input and output"]
    F["1·2 Coordinate fibers"]
    L["1·3 Simple roots"]
    C["1·4 Circuits"]
    S["2·1 Choice of sections"]
    J["2·2 Recombination"]
    G["2·3 Propagation"]
    A["2·4 Components"]
    B["3·1 Rational bit lengths"]
    Q["3·2 Rational coefficients"]
    P["4·1 Simple poles"]
    V["4·2 Residue spaces"]
    T["4·3 Separating coordinates"]
    U["4·4 Specialization"]
    W["4·5 Equations for roots"]
    E["5·1 Finite arithmetic"]
    D["5·2 Descent"]
    Z["5·3 Prime fields"]
    X["6·1 Divisors"]
    Y["6·2 Output size"]
    R["References"]
    R --> M
    M --> F
    F --> L
    L --> C
    L --> S
    S --> J
    J --> G
    G --> A
    A --> B
    C --> B
    B --> Q
    F --> P
    P --> V
    V --> T
    T --> U
    L --> U
    U --> W
    C --> W
    L --> E
    C --> D
    E --> Z
    W --> Z
    D --> Z
    A --> Z
    Q --> X
    Z --> X
    X --> Y
```
