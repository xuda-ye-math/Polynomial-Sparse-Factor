---
namespace: references
imports: []
---

# References

The only external algorithm needed for the time bounds is deterministic univariate factorization over the rationals. The expanded factorization bound also uses the factor sparsity theorem of Bhargava, Saraf and Volkovich. The other entries give the earlier problems, output conventions and the alternant construction used for a lower bound.

---

<a id="references::ref::LLL"></a>`ref::LLL`

A. K. Lenstra, H. W. Lenstra Jr. and L. Lovász, [Factoring polynomials with rational coefficients](https://doi.org/10.1007/BF01457454), *Mathematische Annalen* **261** (1982), 515–534. The polynomial bit bound for univariate factorization is [Th. 3.6, p. 532](https://www.math.ucdavis.edu/~deloera/MISC/LA-BIBLIO/trunk/Lovasz/LovaszLenstraLenstrafactor.pdf#page=18).

---

<a id="references::ref::BSV"></a>`ref::BSV`

Vishwas Bhargava, Shubhangi Saraf and Ilya Volkovich, [Deterministic Factorization of Sparse Polynomials with Bounded Individual Degree](https://arxiv.org/abs/1808.06655). See the [factor sparsity bound and deterministic factorization algorithm](https://arxiv.org/pdf/1808.06655#page=3), Ths. 1 and 2 and Remark 1.3.

---

<a id="references::ref::BHS"></a>`ref::BHS`

Vishwas Bhargava, Ivan Hu and Ahmed Shaaban, [On Sparsity Gaps in Symmetric Polynomial Factors](https://arxiv.org/abs/2612.07697v1). See [Th. 3.1 and Lem. 3.3, p. 4](https://arxiv.org/pdf/2612.07697v1#page=4) for the construction and the alternant identity, and [Lem. 3.4, p. 5](https://arxiv.org/pdf/2612.07697v1#page=5) for the support counts after substitution.

---

<a id="references::ref::CS"></a>`ref::CS`

Aminadav Chuyoon and Amir Shpilka, [On Factorization of Sparse Polynomials of Bounded Individual Degree](https://arxiv.org/abs/2603.07589). The [sparse divisor algorithm](https://arxiv.org/pdf/2603.07589#page=4) is Th. 1.9. The [complete factorization bound](https://arxiv.org/pdf/2603.07589#page=5) is Th. 1.12. The [counting argument](https://arxiv.org/pdf/2603.07589#page=38) bounds the number of nonmonomial irreducible factors with multiplicities.

---

<a id="references::ref::BKRS"></a>`ref::BKRS`

Somnath Bhattacharjee, Rishabh Kothary, Shanthanu S. Rai and Shubhangi Saraf, [Deterministic Algorithms for Low Individual Degree Factors of Sparse Polynomials](https://arxiv.org/abs/2606.27293). See [Th. 1.1 and Remarks 1.2–1.4](https://arxiv.org/pdf/2606.27293#page=5) for the circuit list, [Th. 1.7](https://arxiv.org/pdf/2606.27293#page=6) for the separate degree bounds on inputs and factors, [Th. 5.4](https://arxiv.org/pdf/2606.27293#page=45) for the divisor count and [§6, pp. 47–48](https://arxiv.org/pdf/2606.27293#page=47) for the two questions about extraneous entries and characteristic.
