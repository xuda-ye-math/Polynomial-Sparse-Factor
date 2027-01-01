# Deterministic Factorization of Sparse Polynomials

**Xuda Ye** · Purdue University, Mathematics

[Paper (PDF)](Paper/main.pdf)

## English

For every fixed individual degree, sparse polynomials over **the rationals and each fixed prime field** admit deterministic polynomial-time factorization with arithmetic circuits for the irreducible factors.

Let $f$ be a nonzero polynomial in $n$ variables given by its $s$ nonzero terms, and let $d=\max_i\deg_{X_i} f$. Both algorithms return one division-free arithmetic circuit over the input field for each irreducible factor up to association, together with all multiplicities and the corresponding scalar. No bound on the number of terms of a factor is assumed.

[**Theorem 1 · Rational coefficients**](Paper/main.pdf#page=3). Over $\mathbb Q$, let $H$ be the maximum bit length of a numerator or denominator of an input coefficient in lowest terms. The algorithm uses

$$
s^{O(d)}\mathrm{poly}(n,d,H)
$$

bit operations and returns constant-depth circuits. [Proof of Theorem 1](Paper/main.pdf#page=19)

[**Theorem 2 · Prime field coefficients**](Paper/main.pdf#page=3). For each fixed prime $p$, the algorithm over $\mathbb F_p$ uses

$$
s^{O_p(\log d)}\mathrm{poly}(n,d)
$$

bit operations and returns circuits of depth $O(\log(2+nsd))$. It recovers each irreducible factor even when $p$ divides its multiplicity. [Proof of Theorem 2](Paper/main.pdf#page=28)

Both bounds use the numerical value of $d$. In asymptotic running times, $\log d$ abbreviates $\log(d+1)$. The circuits have unbounded fan-in, polynomially many wires and formal degree polynomial in $n,s,d$. When $p$ is part of the input, [Corollary 4.17](Paper/main.pdf#page=29) gives a uniform bound of $s^{O(d)}\mathrm{poly}(n,d,p)$ bit operations.

### Expanded factors and circuit output

**[Corollary 1](Paper/main.pdf#page=4).** For $n\ge 2$, [deterministic sparse interpolation](Paper/main.pdf#page=34) recovers all nonzero terms of each irreducible factor, together with the multiplicities and scalar. The total bit cost is $s^{O(d^2\log n)}\mathrm{poly}(n,d,H)$ over $\mathbb Q$ and $s^{O(d^2\log n)}\mathrm{poly}(n,d)$ over each fixed $\mathbb F_p$. Counting field operations and excluding univariate factorization, the exponent of $s$ has the same order as in [Chuyoon and Shpilka, Theorem 1.12](https://arxiv.org/abs/2603.07589).

Over both $\mathbb Q$ and every fixed prime field, [one irreducible factor can have $(s/2)^{\log_2 d}+1$ terms](Paper/main.pdf#page=31) for $s=2^{m+1}$, $m\ge 1$, and $d\ge 2$. This gives a lower bound on the time needed to list the terms of the factors. The term count gives no lower bound on the time needed to compute the circuits in Theorems 1 and 2.

Over $\mathbb Q$, [Proposition 5.8](Paper/main.pdf#page=33) gives examples with $n=O(d)$ and $H=O(d\log d)$ in which one irreducible factor has at least $s^{\Omega(d^{1/3}/\log d)}$ terms. This rules out $s^{O(\log d)}\mathrm{poly}(n,d,H)$ time for expanded factorization.

**[Conjecture](Paper/main.pdf#page=33).** There exist a computable function $g$, an absolute constant $C$ and a deterministic algorithm with the following property. Over any field $K$, given a nonzero $f\in K[X_1,\ldots,X_n]$ by its $s$ nonzero terms, let $d=\max_i\deg_{X_i} f$. The algorithm returns one division-free arithmetic circuit over $K$ for each irreducible factor of $f$ up to association, its multiplicity and the corresponding scalar. It uses at most $g(d)(ns)^C$ field operations, counting each call to a univariate factorization oracle over $K$ at the degree of its input.

### Reading the proof

The [proof outline](Pseudo-Proofs/README.md#reading-order) is organized into six chapters. Both algorithms [reconstruct factor circuits](Pseudo-Proofs/1_preliminaries/4_circuits.md) from univariate factorizations on coordinate lines. The main difference is how they identify which univariate factors belong to the same irreducible factor of $f$. Over the rationals this uses [coordinate sections](Pseudo-Proofs/2_sections/4_components.md). In positive characteristic it uses [residues and Hasse derivatives](Pseudo-Proofs/4_positive_characteristic/3_separation.md).

The [LaTeX source](Paper/main.tex) and [offline proof reader](Pseudo-Proofs/dependencies.html) are included. Download the HTML file and open it in a browser to search the proofs and explore their dependencies.

## 中文

对于任意固定的单变量次数上界，**有理数域和任一固定素域**上的稀疏多项式均可在确定性多项式时间内分解，并用算术电路表示每个不可约因子。

设 $f$ 是由 $s$ 个非零项给出的 $n$ 元非零多项式，记 $d=\max_i\deg_{X_i} f$。两个算法对每个不可约因子的相伴类输出一个代表元，用输入域上的无除法算术电路表示，同时给出全部重数和相应的标量。算法无需假设因子的项数有界。

[**定理 1 · 有理数域**](Paper/main.pdf#page=3)　设 $H$ 为输入系数写成既约分数后，所有分子和分母的最大比特长度。在 $\mathbb Q$ 上，算法所需的比特操作次数为

$$
s^{O(d)}\mathrm{poly}(n,d,H).
$$

输出电路的深度为常数。[定理 1 的证明](Paper/main.pdf#page=19)

[**定理 2 · 素域**](Paper/main.pdf#page=3)　对任意固定素数 $p$，在 $\mathbb F_p$ 上，算法所需的比特操作次数为

$$
s^{O_p(\log d)}\mathrm{poly}(n,d).
$$

输出电路的深度为 $O(\log(2+nsd))$。即使 $p$ 整除某个不可约因子的重数，算法仍能恢复该因子本身。[定理 2 的证明](Paper/main.pdf#page=28)

两个时间界都使用 $d$ 的数值。渐近时间界中的 $\log d$ 是 $\log(d+1)$ 的简写。电路允许无界扇入，连线数和形式次数均为 $n,s,d$ 的多项式量级。当素数 $p$ 也是输入的一部分时，[推论 4.17](Paper/main.pdf#page=29) 给出统一的比特复杂度上界 $s^{O(d)}\mathrm{poly}(n,d,p)$。

### 展开输出与电路输出

**[推论 1](Paper/main.pdf#page=4)**　当 $n\ge 2$ 时，通过[确定性稀疏插值](Paper/main.pdf#page=34)可以逐项输出全部不可约因子，并给出重数和相应的标量。总比特复杂度在 $\mathbb Q$ 上为 $s^{O(d^2\log n)}\mathrm{poly}(n,d,H)$，在任一固定素域 $\mathbb F_p$ 上为 $s^{O(d^2\log n)}\mathrm{poly}(n,d)$。按域运算次数计且不计一元分解开销时，$s$ 的指数与 [Chuyoon 和 Shpilka 的定理 1.12](https://arxiv.org/abs/2603.07589) 同阶。

在有理数域和任一固定素域上，当 $s=2^{m+1}$、$m\ge 1$ 且 $d\ge 2$ 时，[一个不可约因子就可能含有 $(s/2)^{\log_2 d}+1$ 项](Paper/main.pdf#page=31)。这一项数给出了逐项输出所需的时间下界。展开项数不能用作定理 1 和定理 2 中计算因子电路的时间下界。

在 $\mathbb Q$ 上，[命题 5.8](Paper/main.pdf#page=33) 给出了一族例子。即使 $n=O(d)$ 且 $H=O(d\log d)$，单个不可约因子仍可含有至少 $s^{\Omega(d^{1/3}/\log d)}$ 项。因此，完全展开的不可约分解不可能在 $s^{O(\log d)}\mathrm{poly}(n,d,H)$ 时间内完成。

**[猜想](Paper/main.pdf#page=33)**　存在可计算函数 $g$、绝对常数 $C$ 和一个确定性算法，使得对任意域 $K$ 及由 $s$ 个非零项给出的非零多项式 $f\in K[X_1,\ldots,X_n]$，令 $d=\max_i\deg_{X_i} f$，该算法在至多 $g(d)(ns)^C$ 次域运算内给出 $f$ 在 $K$ 上的完整不可约分解。对每个不可约因子的相伴类，算法用 $K$ 上的无除法算术电路表示一个代表元，并给出其重数和分解所需的标量。每次调用 $K$ 上的一元多项式分解预言机，按该次输入多项式的次数计费。

### 阅读证明

[证明提纲](Pseudo-Proofs/README.md#reading-order)分为六章。两个算法都从坐标直线上的一元分解出发，[重建不可约因子的电路](Pseudo-Proofs/1_preliminaries/4_circuits.md)。关键区别在于如何判断哪些一元因子来自 $f$ 的同一个不可约因子。有理数域上的算法使用[坐标截面](Pseudo-Proofs/2_sections/4_components.md)，正特征下的算法使用[留数和 Hasse 导数](Pseudo-Proofs/4_positive_characteristic/3_separation.md)。

仓库包含 [LaTeX 源码](Paper/main.tex)和[离线证明阅读器](Pseudo-Proofs/dependencies.html)。下载 HTML 文件后用浏览器打开，即可检索证明并查看各结论之间的依赖关系。
