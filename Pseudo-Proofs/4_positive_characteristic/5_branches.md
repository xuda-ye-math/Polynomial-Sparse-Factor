---
namespace: 4_positive_characteristic/5_branches
imports:
  - ../1_preliminaries/1_model.md
  - ../1_preliminaries/2_fibers.md
  - ../1_preliminaries/3_lifting.md
  - ../1_preliminaries/4_circuits.md
  - 1_poles.md
  - 2_residues.md
  - 3_separation.md
  - 4_specialization.md
---

# Sparse equations for the individual roots

The numerators that identify the factors can have as many as $m s^L$ terms. We use them to assign the univariate labels at a separating center. To construct the circuits, we then obtain a simple equation for each label from a subset of the original terms.

---

<a id="4_positive_characteristic/5_branches::lem::assignment"></a>`lem::assignment` << [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Lemma (Assigning the univariate factors).**
Let $\alpha$ be a separating center. For a group found by [matching](3_separation.md#4_positive_characteristic/3_separation::prop::matching) on axis $i$, its labels are exactly the monic irreducible factors $u$ of $F_i$ for which
$$
                   \operatorname{ord}_u (N_{i,h}|_i)
                                     <\operatorname{ord}_u F_i .
$$
Here $|_i$ specializes the other variables at $\alpha$, and the order of zero is infinite.

**Proof.**

Put $q=q_{i,h}$. The relation $N_{i,h}/F=D_i^{[q]}h/h$ specializes because the denominator retains degree. At the center, $H_h(\alpha_{-i},Z)$ has simple roots by [specialization](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::lem::specialization). Its derivative evaluated at $Y^q$ is nonzero at every root of the specialized $h$. The quotient therefore has a pole of order $q$ there and is regular elsewhere. This proves the test. $\blacksquare$

---

<a id="4_positive_characteristic/5_branches::lem::sparse"></a>`lem::sparse` << [1_preliminaries/2_fibers::def::data](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data), [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits)

**Lemma (A simple equation with at most the input sparsity).**
For a label $(i,u)$ assigned to $h$, the power $q=q_{i,h}$ and multiplicity $e=e_h$ suffice to construct the required equation $S(U,Z)$ from $F,u,\alpha$. The calculation has polynomial bit cost in $n,s,d,a,\log p$.

**Proof.**

1. **Grouping the exponents.**
   Write $e=rw$, where $r$ is the largest power of $p$ dividing $e$, so $p\nmid w$. Set $Q=qr$. For residues $\mathbf b$ modulo $r$ in the other coordinates and $c$ modulo $Q$ in $Y$, write
   $$
       F(U,Y)=\sum_{\mathbf b,c} U^{\mathbf b}Y^c
                              B_{\mathbf b,c}(U,Y^q)^r .
   $$
   A term $\lambda U^{r\mathbf j+\mathbf b}Y^{Q\ell+c}$ contributes $\lambda^{1/r}U^{\mathbf j}Z^\ell$ to $B_{\mathbf b,c}$. The inverse power is unique since $k$ is finite. The grouping is unique by the exponent residues and injectivity of Frobenius. Build only the at most $s$ nonempty groups.

   Since $h^e=(H_h(U,Y^q)^w)^r$, applying the same decomposition to $F/h^e$ shows that $H_h^w$ divides every $B_{\mathbf b,c}$ in $k[U,Z]$.

2. **Finding an exact order.**
   Let $\beta$ be a root of $u$ and put $\gamma=\beta^q$. Every $B_{\mathbf b,c}(\alpha_{-i},Z)$ vanishes at $\gamma$ to order at least $w$. If they all had order at least $w+1$, every summand of $F_i$ would be divisible by
   $$
                  (Y^q-\gamma)^{r(w+1)}
                         =(Y-\beta)^{qe+Q}.
   $$
   This contradicts the weight $qe$ of $\beta$ in $F_i$. Therefore some group has order exactly $w$. Its order can be tested in $k[V]/(u)$ by taking $\beta$ to be the class of $V$ and expanding about $\gamma$. Conjugacy makes the same group valid for every root of $u$.

3. **Differentiation.**
   For a selected group $B_{\mathbf b,c}$ use
   $$
                        S=D_Z^{[w-1]}B_{\mathbf b,c}.
   $$
   Every term of the product rule leaves at least one of the $w$ copies of $H_h$ undifferentiated. Hence $H_h\mid S$. At the specialized root, the coefficient of degree $w$ in the group gives a nonzero linear coefficient in $S$, because it is multiplied by $w$ in $k$. Higher orders contribute no linear term. Thus the root is simple.

   Each input term contributes at most one term to $S$, with no increase in any individual degree. Coefficient roots are computed by iterating the inverse of $x\mapsto x^p$ on $k$. All powers to be removed are at most $d$, and each univariate computation has degree polynomial in $d$. This gives the bit bound. $\blacksquare$

---

<a id="4_positive_characteristic/5_branches::prop::positive"></a>`prop::positive` << [1_preliminaries/1_model::def::core](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::core), [1_preliminaries/1_model::def::output](../1_preliminaries/1_model.md#1_preliminaries/1_model::def::output), [1_preliminaries/2_fibers::def::data](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data), [4_positive_characteristic/1_poles::def::digits](1_poles.md#4_positive_characteristic/1_poles::def::digits), [1_preliminaries/3_lifting::def::points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points)

**Proposition (Factorization over the finite field used for interpolation).**
Let $k$ have the representation of [digits](1_poles.md#4_positive_characteristic/1_poles::def::digits) and the points of [points](../1_preliminaries/3_lifting.md#1_preliminaries/3_lifting::def::points). The complete factorization of $F$ over $k$, in the normalization $h/h(\alpha)$, can be computed deterministically with at most $N$ univariate factorizations of degrees at most $d$ over $k$ and
$$
                   \operatorname{poly}(n,d,a,\log p,s^L)
$$
additional bit operations. The factor circuits over $k$ have constant depth, size and formal degree polynomial in $n,s,d$.

**Proof.**

Compute the groups on the original input by [matching](3_separation.md#4_positive_characteristic/3_separation::prop::matching) and the center by [center](4_specialization.md#4_positive_characteristic/4_specialization::prop::center). Factor each $F_i$ once. Use [assignment](#4_positive_characteristic/5_branches::lem::assignment) to distribute the labels by univariate division. Each numerator being specialized has at most $d s^L$ terms. The powers and multiplicities from the grouping give the equations by [sparse](#4_positive_characteristic/5_branches::lem::sparse), so all requirements of [data](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::data) hold.

Apply [reconstruction](../1_preliminaries/4_circuits.md#1_preliminaries/4_circuits::prop::reconstruction). The number of operations for this last construction is polynomial in $n,s,d$ and each operation in $k$ costs polynomial time in $a,\log p$. The scalar is $F(\alpha)$. The grouping and center computations supply only the label data, the point and the equations to the circuits. This proves the asserted bounds. $\blacksquare$


---

<a id="4_positive_characteristic/5_branches::rem::example"></a>`rem::example` << [1_preliminaries/2_fibers::def::weights](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::weights), [1_preliminaries/2_fibers::def::derivatives](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::derivatives), [4_positive_characteristic/2_residues::def::space](2_residues.md#4_positive_characteristic/2_residues::def::space)

**Remark (An inseparable projection in characteristic two).**
Consider the polynomial
$$
 F(U,Y)=Y^{12}+U^2Y^8+U^4Y^4+U^6=(Y^2+U)^6
$$
over $\mathbb F_2$. Its only irreducible factor $h=Y^2+U$ is monic linear in $U$. On the $Y$-axis we have $q_h=2$ and $M_h=12$. The powers giving a coordinate in [common](2_residues.md#4_positive_characteristic/2_residues::lem::common) are $2,4,8$. In particular $8$ is allowed even though it does not divide $12$. The smallest power recovers the multiplicity $12/2=6$ by [matching](3_separation.md#4_positive_characteristic/3_separation::prop::matching).

At the center $(U,Y)=(0,1)$ the $Y$-fiber is $Y^{12}$ and the $U$-fiber is $(1+U)^6$. In [sparse](#4_positive_characteristic/5_branches::lem::sparse) the $Y$-axis gives $r=2$, $w=3$ and $Q=4$. All terms lie in one group, with $B(U,Z)=(Z+U)^3$. The equation
$$
                        S=D_Z^{[2]}B=Z+U
$$
has a simple root at $U=Z=0$. Its lift is $Z=U$. Substituting $Z=Y^2$ recovers the factor despite the vanishing of $\partial_Y F$.
