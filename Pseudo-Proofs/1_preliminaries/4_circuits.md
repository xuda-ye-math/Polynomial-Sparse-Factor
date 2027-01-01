---
namespace: 1_preliminaries/4_circuits
imports:
  - 1_model.md
  - 2_fibers.md
  - 3_lifting.md
---

# Recovering the polynomial from all axes

A factor of positive degree in $X_i$ is determined by its roots in that variable only up to a multiplier independent of $X_i$. Comparing two values that differ in one coordinate cancels the multiplier. Comparisons along all the axes then recover one polynomial with a specified scalar.

---

<a id="1_preliminaries/4_circuits::prop::reconstruction"></a>`prop::reconstruction` << [1_preliminaries/1_model::def::core](1_model.md#1_preliminaries/1_model::def::core), [1_preliminaries/1_model::def::output](1_model.md#1_preliminaries/1_model::def::output), [1_preliminaries/2_fibers::def::center](2_fibers.md#1_preliminaries/2_fibers::def::center), [1_preliminaries/2_fibers::def::data](2_fibers.md#1_preliminaries/2_fibers::def::data), [1_preliminaries/3_lifting::def::points](3_lifting.md#1_preliminaries/3_lifting::def::points)

**Proposition (Circuits from the partition of the labels).**
Assume $k$ supplies the $W$ distinct elements of [points](3_lifting.md#1_preliminaries/3_lifting::def::points). Given the reconstruction data for $F$ at $\alpha$, one can construct
$$
              U_h(X)=\frac{h(X)}{h(\alpha)},\qquad
              F=F(\alpha)\prod_h U_h^{e_h}
$$
in $\operatorname{poly}(n,s,d)$ field operations. Each $U_h$ has a division-free circuit over $k$ of absolute constant depth and size and formal degree polynomial in $n,s,d$.

**Proof.**

1. **One change of coordinate.**
   Put $D=nd$, $Y_i(T)=\alpha_i+T(X_i-\alpha_i)$ and
   $$
         x^{(i)}(T)=(Y_1(T),\ldots,Y_i(T),\alpha_{i+1},\ldots,\alpha_N).
   $$
   In particular $x^{(0)}=\alpha$. For a fixed block $h$, we compute the numerator and denominator of the ratio
   $$
       \frac{h(x^{(i)}(T))}{h(x^{(i-1)}(T))}
   $$
   up to a common unit and modulo $T^{D+1}$. When the block has no label on this axis the ratio is one by [specialization](2_fibers.md#1_preliminaries/2_fibers::lem::specialization).

   Otherwise let $U(T)$ be the tuple common to the two points after omitting coordinate $i$. Write $q=q_h$ on this axis. For a root $\beta$ of a label $u$ in the block, the root $\gamma=\beta^q$ of $H_h(\alpha_{-i},Z)$ is simple. Its continuation $\eta_\gamma(T)$ is a root of $S(U(T),Z)$ since $H_h\mid S$. Uniqueness for $S$ gives this same continuation from [lift](3_lifting.md#1_preliminaries/3_lifting::lem::lift), using $B_j=X_j-\alpha_j$ at previously changed coordinates and zero elsewhere.

   Every root of $H_h(\alpha_{-i},Z)$ occurs once among these $\gamma$. The lifted roots have pairwise unit differences. Dividing by their monic linear factors and using the preserved degree gives a factorization of $H_h(U(T),Z)$ over the series ring after adjoining the initial roots. Its leading coefficient is a unit and cancels from the ratio. Consequently the ratio is
   $$
      \prod_{\gamma}
               \frac{Y_i(T)^q-\eta_\gamma(T)}
                    {\alpha_i^q-\eta_\gamma(T)}.
   $$
   The factors of the denominator have nonzero constant terms since $F(\alpha)\ne 0$. Compute the two products separately and in parallel over the labels using [product](3_lifting.md#1_preliminaries/3_lifting::lem::product) on the polynomial lifts. The bound $b=(4nd+3)d+1$ from [lift](3_lifting.md#1_preliminaries/3_lifting::lem::lift) gives $mb\le4(nd+1)d^2<\sqrt W$. All resulting circuits are over $k$.

2. **Removing the divisions.**
   Multiply the numerators across the axes to obtain $A(T)$ and similarly form $B(T)$ from the denominators. Let $b=B(0)\in k^\times$. The coordinate ratios telescope, so
   $$
          \frac{A(T)}{B(T)}\equiv
                \frac{h(\alpha+T(X-\alpha))}{h(\alpha)}
                   \pmod{T^{D+1}} .
   $$
   The right side has degree at most $D$ in $T$. The polynomial
   $$
         \frac{A(T)}{b}\sum_{a=0}^{D}\bigl(1-B(T)/b\bigr)^a
   $$
   agrees with the left side to the required precision. Truncate through order $D$ before evaluating at $T=1$. The result is $U_h$. The only required inverse in this expression is the scalar $b^{-1}$.

3. **Cost.**
   There are at most $nd$ initial roots across all labels of all axes, counted without repetition on each axis. Each lifted expression has $T$-degree at most $(2D+1)nd+d$. The last polynomial before truncation therefore has $T$-degree at most
   $$
                    (D+1)D\bigl((2D+1)D+d\bigr)\le 2D^2(D+1)^2<W .
   $$
   Use [interpolation](3_lifting.md#1_preliminaries/3_lifting::lem::interpolation) for the last operation. The substitution for each axis is known from the start. The construction of one ratio uses no earlier ratio as a circuit input. Thus the number of layers is bounded independently of the number of axes. Polynomial fan-in and constant depth give the size and formal degree bounds. Evaluation at $\alpha$ determines the scalar $F(\alpha)$. $\blacksquare$
