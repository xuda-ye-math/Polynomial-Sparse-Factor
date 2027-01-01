---
namespace: 2_sections/3_propagation
imports:
  - ../1_preliminaries/2_fibers.md
  - 1_selection.md
  - 2_recombination.md
---

# Extending the identities from a section

The point chosen in [center](1_selection.md#2_sections/1_selection::lem::center) separates the two axes of each selected section. It has not yet been shown to separate the factors of $F$. The Jacobian used to select the section lets us extend two identities before making any claim about the global factors.

---

<a id="2_sections/3_propagation::def::graph"></a>`def::graph` << [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local), [1_preliminaries/2_fibers::def::center](../1_preliminaries/2_fibers.md#1_preliminaries/2_fibers::def::center), [2_sections/2_recombination::def::branches](2_recombination.md#2_sections/2_recombination::def::branches)

**Definition (Graph on the labels).**
Use the labels of all $F_i$ as vertices. In each section $Q_{ij}$, join distinct labels on the two indicated axes if [recombination](2_recombination.md#2_sections/2_recombination::prop::recombination) puts them in the same class. The two labels may be on the same axis. All labels of a connected component $C$ have the same weight $m_C$ by [roots](2_recombination.md#2_sections/2_recombination::lem::roots).

Let $C_i$ be the set of geometric roots of the labels of $C$ on axis $i$, without repetitions. Put $a_{C,i}=|C_i|$. For each $\beta\in C_i$ define the full series $\rho_{i,\beta}$ by the equation
$$
           (D_i^{[m_C-1]}F)|_{X_i=\rho_{i,\beta}}=0,
           \qquad \rho_{i,\beta}(0)=\beta
$$
in the increments $z_b=X_b-\alpha_b$ with $b\ne i$. The initial derivative is nonzero by the same calculation as in [roots](2_recombination.md#2_sections/2_recombination::lem::roots). Uniqueness implies that restriction to any selected section containing $i$ as a named axis gives the corresponding local series. We only use the displayed equation to define the full series.

---

<a id="2_sections/3_propagation::def::ratios"></a>`def::ratios` << [def::graph](#2_sections/3_propagation::def::graph), [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections)

**Definition (Coordinate ratios).**
Work first in $\overline{k}[[z_1,\ldots,z_N]]$. Write $X^{[i]}$ for $X$ with $X_i$ set to $\alpha_i$, and define
$$
 R_{C,i}=\prod_{\beta\in C_i}
        \frac{X_i-\rho_{i,\beta}}{\alpha_i-\rho_{i,\beta}},
 \qquad
 \omega_{C,i}=\frac{\partial_i R_{C,i}}{R_{C,i}}
             =\sum_{\beta\in C_i}\frac{1}{X_i-\rho_{i,\beta}} .
$$
Every denominator is a unit since $F(\alpha)\ne 0$. The two expressions for an empty set are one and zero respectively. Whole labels are used, so each expression is invariant under conjugation of the initial roots. Equivalently one may take norms and traces in the finite separable label fields. The coefficients therefore belong to $k$.

Let $\mathcal R$ denote the full series ring over $k$ in characteristic zero and
$$
                 k[[z_1,\ldots,z_N]]/(z_1^p,\ldots,z_N^p)
$$
in characteristic $p>d$. Ordinary partial derivatives descend to this quotient because $\partial_i z_j^p=0$. Each class then has a unique representative of degree less than $p$ in every increment.

---

<a id="2_sections/3_propagation::lem::propagation"></a>`lem::propagation` << [def::ratios](#2_sections/3_propagation::def::ratios), [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local)

**Lemma (Propagation along the omitted coordinates).**
For $c\in J_{ij}$ there is a derivation
$$
                  \mathcal D_c=\partial_c-
                         \sum_{b\in I_{ij}}\lambda_{cb}\partial_b
$$
whose coefficients are rational functions regular at $\alpha$ and which annihilates every entry of $\mathcal L_{ij}$. If a full formal series $U$ is killed by these derivations and vanishes on setting $z_c=0$ for all $c\in J_{ij}$, its image in $\mathcal R$ is zero. The same assertion holds after extending the constant field.

**Proof.**

The columns of the selected minor form a basis of the column space of the Jacobian. Express column $c$ in this basis, solving on the pivot rows. The resulting coefficients have denominator $\Delta_{ij}$, a unit at $\alpha$. The column relation on every row gives the annihilation.

Put $J=J_{ij}$ and expand $U$ and $\lambda_{cb}$ in the omitted increments $z_J$ with coefficients in the series ring of the retained increments. The constant coefficient of $U$ in this expansion is zero. For a multi-index $\gamma$ on $J$ with $\gamma_c>0$, the derivation equation reads
$$
  \gamma_c[z_J^\gamma]U
     =\sum_{b\in I_{ij}}\ \sum_{\eta+\nu=\gamma-e_c}
           \bigl([z_J^\eta]\lambda_{cb}\bigr)
           \partial_b\bigl([z_J^\nu]U\bigr),
$$
where $e_c$ is the coordinate vector. Only lower total orders in the omitted increments occur on the right. Induction gives zero for every coefficient in characteristic zero. In characteristic $p$ the same induction works for all $\gamma$ with entries below $p$, as $\gamma_c$ is then invertible. This puts $U$ in the ideal generated by $z_c^p$ for $c\in J$. If $J$ is empty the initial vanishing is already the conclusion. $\blacksquare$

---

<a id="2_sections/3_propagation::prop::identities"></a>`prop::identities` << [def::graph](#2_sections/3_propagation::def::graph), [def::ratios](#2_sections/3_propagation::def::ratios), [2_sections/1_selection::def::sections](1_selection.md#2_sections/1_selection::def::sections), [2_sections/1_selection::def::local](1_selection.md#2_sections/1_selection::def::local)

**Proposition (Compatibility of the coordinate ratios).**
In $\mathcal R$, for every component $C$ and all $i\ne j$,
$$
     \partial_j\omega_{C,i}=\partial_i\omega_{C,j},
     \qquad
     \prod_{C'} R_{C',i}^{m_{C'}}=\frac{F(X)}{F(X^{[i]})}.
$$
The product ranges over all connected components.

**Proof.**

1. **Restriction to the section.**
   Work initially with the full series. In $Q_{ij}$, the indicator of $C$ is constant on each class returned by [recombination](2_recombination.md#2_sections/2_recombination::prop::recombination). Its two logarithmic sums satisfy the mixed derivative identity by that proposition and [degree](2_recombination.md#2_sections/2_recombination::lem::degree). These sums are precisely the restrictions of $\omega_{C,i}$ and $\omega_{C,j}$. Furthermore, [roots](2_recombination.md#2_sections/2_recombination::lem::roots) accounts for every root of $Q_{ij}$ in $X_i$ with its multiplicity. Dividing that product by its value at $X_i=\alpha_i$ gives the second identity on the section.

2. **Derivatives in the omitted directions.**
   Fix $c\in J_{ij}$. The derivation in [propagation](#2_sections/3_propagation::lem::propagation) fixes $X_i,X_j$ and kills the coefficients of $F$ as a polynomial in either variable. For an initial root on axis $i$, write $V(Y)$ for its defining Hasse equation with a placeholder $Y$ in place of $X_i$. Since $\mathcal D_c$ kills the coefficients of $V$ and $(\partial_YV)(\rho_{i,\beta})$ is a unit, differentiation of the equation gives $\mathcal D_c\rho_{i,\beta}=0$.

   The list also includes the derivatives in $X_j$ of the coefficients on axis $i$. Thus $\mathcal D_c$ kills the coefficients of $\partial_jV$, with $Y$ held fixed. The identity
   $$
        \partial_j\rho_{i,\beta}=
         -\frac{(\partial_j V)(\rho_{i,\beta})}
                 {(\partial_Y V)(\rho_{i,\beta})}
   $$
   gives $\mathcal D_c(\partial_j\rho_{i,\beta})=0$. This argument needs no commutation of the derivations. Exchanging $i$ and $j$ proves the other mixed assertion.

   Consequently $\mathcal D_c$ kills both differences in the proposition. For the second difference, $F(X^{[i]})$ is obtained from the same coefficient list by evaluating the placeholder at a constant, and its value at the center is nonzero. Both differences satisfy [propagation](#2_sections/3_propagation::lem::propagation), which proves the asserted identities. $\blacksquare$
