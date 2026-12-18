# Research Announcement: New Advances in the Distribution of Riemann Zeta Zeros

**An Unconditional Beyond-the-Unit-Band Framework and Improved Bounds for Simple Critical-Line Zeros**  
*With Two First-Ranked Formal-Verification Records on riemannzeta.fun*

**Author:** Yi Liu  
**ORCID:** [0009-0009-7249-8489](https://orcid.org/0009-0009-7249-8489) | **GitHub:** [@xbx61](https://github.com/xbx61) | **Email:** [shanghaiafei61@gmail.com](mailto:shanghaiafei61@gmail.com)  
**Date:** 18 December 2026

---

## Summary of Results

| Research line | Nature and scope | Main results | Verification and archival status |
| :--- | :--- | :--- | :--- |
| **Primary analytic work: Beyond-the-unit-band framework (Release 82.1)** | A new construction in analytic number theory, without assuming or invoking RH, GUE, or prime-pair conjectures | **Theorem A: >67.302037%** ($\theta=0.499$); **Theorem B: >67.388236%** ($\theta=0.570$) | Public 17-page preprint and exact-rational verifier; analytic proof open to independent peer review |
| **Public formal-verification benchmark: riemannzeta.fun (R87C)** | Algorithmic and formalization work using the platform-provided, kernel-replayed RH proof foundation | **Distinct critical-line zeros: 85.7561750847% (#1); simple zeros: 71.5123501694% (#1)** | Accepted by Lean 4.35.0 and nanoda 0.4.32 and entered in the official records; no independent expert review recorded |

This announcement reports two lines of work with distinct mathematical hypotheses and verification procedures. **The unconditional analytic construction is the primary mathematical contribution.** It addresses the frequency-support and operator-estimation mechanisms underlying unconditional bounds for simple zeros on the critical line.

As of the date of this announcement, riemannzeta.fun has opened a challenge for distinct critical-line zeros without its supplied RH proof library; the first record remains open. The platform does not yet have an established leaderboard specifically for unconditional simple critical-line zeros. The analytic preprint and exact-rational verification suite are therefore available through a separate manuscript and code archive. In parallel, the two R87C first-ranked records and their dual-kernel replay provide publicly auditable algorithmic and formalization results. Machine-kernel verification and independent review of an analytic proof are different procedures and do not replace one another. This announcement does not claim an independent proof of the Riemann hypothesis (RH) by the author.

---

## 1. Primary Mathematical Results: Unconditional Bounds for Simple Critical-Line Zeros

Let $N(T)$ count the nontrivial zeros $\rho=\beta+i\gamma$ of the Riemann zeta function with $0<\gamma\le T$, with multiplicity. Let $N_s(T)$ count simple zeros on $\Re(s)=1/2$ in the same height range. We consider the unconditional lower proportion

$$
\kappa_s=\liminf_{T\to\infty}\frac{N_s(T)}{N(T)}.
$$

Montgomery introduced the classical pair-correlation framework in 1973. The unit-band optimization with Taylor and the resulting conditional bound of approximately 67.25% were reported at the 1974 International Congress of Mathematicians, in proceedings published in 1975 [6–7]. In 2026, the work of Alpöge and Furman and the independent simplified argument of Lamzouri established the corresponding bound unconditionally [2–3]. Knausgård subsequently obtained the comparable unconditional bound $1669159/2478195=0.67353820018\ldots$ in Theorem 1.3 of his 2026 preprint [4].

In my public preprint, *Simple zeros on the critical line beyond the unit band* (Release 82.1) [1], I introduce a beyond-the-unit-band spectral counting construction, without assuming or invoking RH, GUE, or prime-pair conjectures. It yields two theorems with different mollifier inputs:

- **Theorem A (short mollifier, $\theta=0.499$):** No long-mollifier dispersion theorem is invoked. Extending the full frequency-difference range to $[-1.0053,1.0053]$ ($\ell=0.0053$) gives $\kappa_s>67.302037\%$.
- **Theorem B (long mollifier, $\theta=0.570$):** Incorporating the twisted second-moment estimates of Pratt and Robles [5, Theorem 1.2, last case, and Remark 1.3], and extending the full frequency-difference range to $[-1.0098,1.0098]$ ($\ell=0.0098$), gives $\kappa_s>67.388236\%$.

The exact rational endpoint in Theorem B exceeds the comparable bound in Knausgård's 2026 Theorem 1.3 by more than **0.0344167 percentage points**.

### Comparison of Unconditional Simple Critical-Line Zero Bounds

| Work | Unconditional lower bound | Remarks |
| :--- | :---: | :--- |
| Alpöge–Furman / Lamzouri (2026) [2–3] | Approximately 67.25% | Unconditional realization of the Montgomery–Taylor unit-band window |
| **Yi Liu, Theorem A (2026) [1]** | **>67.302037%** | Short mollifier, $\theta=0.499$ |
| Knausgård, Theorem 1.3 (2026) [4] | Approximately 67.353820% | Comparable bound, exact endpoint $1669159/2478195$ |
| **Yi Liu, Theorem B (2026) [1]** | **>67.388236%** | Long mollifier, $\theta=0.570$ |

The comparison uses the same numerator, denominator, and unconditional hypothesis convention. Theorems A and B are results presented in the public analytic preprint; independent review of their complete analytic proofs remains open.

### Exact Rational Certificates for Theorems A and B

Let $J=(T,2T]$, $N=N(2T)-N(T)$, and $s_J=N_s(2T)-N_s(T)$. The asymptotic dyadic zero-count normalization is

$$
N_*=\frac{T\log T}{2\pi},\qquad N\sim N_*.
$$

Set $I=[-a,a]$, where $a=(1+\ell)/2$ and $m=(1-\ell)/2$. Partition $I$ into the two end intervals $I_L,I_R$, each of length $\ell$, and the middle interval $I_M=[-m,m]$. Let $g$ be the even, nonnegative, mass-one weight used in Section 2 of the preprint. After the two full opposite corner squares have been removed, the retained domain is

$$
S_0=I^2\setminus\big((I_R\times I_L)\cup(I_L\times I_R)\big).
$$

Its limiting main-block energy is

$$
D_{\mathrm{out}}=\int_I g(u)^2\,du+
\iint_{S_0}|u-v|g(u)g(v)\,du\,dv.
$$

The following table preserves the one-sided bounds in Section 6 and the public [exact.log](https://github.com/xbx61/simple-zeros-beyond-unit-band/blob/main/release/exact.log).

| Certificate quantity | Theorem A | Theorem B |
| :--- | :---: | :---: |
| Mollifier exponent $\theta$ | 0.499 | 0.570 |
| Extension parameter $\ell$ | 0.0053 | 0.0098 |
| Full frequency-difference range | $[-1.0053,1.0053]$ | $[-1.0098,1.0098]$ |
| Upper bound for $D_{\mathrm{out}}$ | 1.325031082354 | 1.322571183177 |
| Upper bound for normalized corner cost | 0.001948544794 | 0.003546449066 |
| Rational lower endpoint (downward-truncated display) | 0.673020372852 | 0.673882367758 |
| **Safe strict percentage lower bound** | **>67.302037285%** | **>67.388236775%** |

The underlying exact rational endpoints are

$$
r_A=\frac{336510186426398389403664213710102591}{5\times10^{35}},
$$

$$
r_B=\frac{84235295969786888843313015946892319}{125\times10^{33}}.
$$

Subject to the analytic arguments of the preprint, the two theorems respectively give $\kappa_s\ge r_A$ and $\kappa_s\ge r_B$. The displayed decimals preserve the stated one-sided rounding conventions. The last two rows are obtained from the unrounded rational calculations rather than by subtracting the displayed entries.

---

## 2. Mathematical Architecture: Bounded-Inertia Counting and Beyond-the-Unit-Band Corner Control

The construction does not merely optimize test functions inside $[-1,1]$. It changes how arithmetic information from beyond the unit band enters the spectral count, through four structural components.

### 1. Bounded-inertia spectral counting

A self-adjoint operator $A$ is formed from all nontrivial complex zeros. The inertia of pairs reflected across the critical line is used to obtain a spectral counting inequality without requiring RH positivity. The clipped spectral counting function is

$$
k(t)=\max\{0,\min(4t,2t+1,4)\}.
$$

### 2. Beyond-the-unit-band corner clipping

Write $X=A_{RL}$ and let $H_0$ be obtained from $A$ by zeroing both full corner blocks $X$ and $X^*$. The full frequency-difference range is $[-1-\ell,1+\ell]$, while the maximum frequency difference in the retained domain $S_0$ is 1. For the singular values $\sigma_j(X)$, define the clipped cost

$$
\mathcal C(X)=\sum_j\min\{4,\,2\sigma_j(X)^2-2(\sigma_j(X)-1)_+^2\}
=\sum_j c(\sigma_j(X)),
$$

where $x_+=\max(x,0)$ and

$$
c(\sigma)=
\begin{cases}
2\sigma^2,&0\le\sigma\le1,\\
4\sigma-2,&1<\sigma<3/2,\\
4,&\sigma\ge3/2.
\end{cases}
$$

Every individual singular-value contribution is capped at 4 for $\sigma\ge3/2$, eliminating the unbounded quadratic cost of an individual large singular value. Control of the total corner cost still requires the subsequent arithmetic estimates.

![Figure 1: Operator-domain partition beyond the unit band](assets/figure1_operator_EN.svg)

*Figure 1. The two full opposite corner squares in $I^2$ enter $\mathcal C(X)$; the retained domain corresponds to $H_0$. Schematic, not to scale.*

![Figure 2: Quadratic and clipped singular-value costs](assets/figure2_clipping_EN.svg)

*Figure 2. Comparison of $2\sigma^2$ and $c(\sigma)$: the clipped cost becomes linear after $\sigma=1$ and is capped after $\sigma=3/2$.*

### 3. Weighted gauge co-contraction

A weighted factorization and a shared contraction operator process several arithmetic products together. Using their common structure reduces the loss from bounding each product separately.

### 4. Four-variable divisor measure

After removal of the actual diagonal, equal-ratio grouping in the short divisor factor, Euler-product inversion, two common-divisor constraints, and the atomic contribution at the inner join lead to explicit four-variable divisor integrals controlling the normalized corner cost.

The construction leads to the dyadic counting inequality in equation (5) of Section 2:

$$
\liminf_{T\to\infty}\frac{s_J}{N}
\ge 2-D_{\mathrm{out}}-\limsup_{T\to\infty}\frac{\mathcal C(X)}{N_*}.
$$

Once the finite upper bound on the corner cost is supplied in Section 6, summation over successive dyadic intervals transfers the estimate to the cumulative zero count:

$$
\boxed{\kappa_s\ge 2-D_{\mathrm{out}}-\limsup_{T\to\infty}\frac{\mathcal C(X)}{N_*}.}
$$

**Additional mathematical results.** The appendix of the preprint gives two signed-pairing results for arithmetic structures beyond the unit band. Neither is used in Theorem A or Theorem B; they are presented separately as tools for further investigation.

### Independent Exact-Rational Verification in Approximately One Second

The public repository provides the 17-page analytic preprint and LaTeX source, a Python standard-library verifier reproducing 38 table entries and both rational endpoints, and SHA-256 integrity checks for nine archived files. An optional independent numerical-quadrature diagnostic is supplied outside the proof chain.

With Python 3.9 or later and assertions enabled (do not use `python -O`), follow the repository's reproduction instructions:

```bash
git clone https://github.com/xbx61/simple-zeros-beyond-unit-band.git
cd simple-zeros-beyond-unit-band
git checkout v1.0.0
cd release
python3 verify.py
```

The repository reports an approximate one-second runtime for finite-certificate reproduction, excluding download time and subject to hardware differences.

**Verification scope.** The verifier checks the finite integer and rational inequalities and table values of Section 6. It does not replace independent examination of the analytic arguments in Sections 2–5. The complete analytic proof has not yet been formalized in Lean or independently peer-reviewed.

- [Public manuscript and reproduction repository (Release v1.0.0)](https://github.com/xbx61/simple-zeros-beyond-unit-band)
- [17-page analytic preprint](https://github.com/xbx61/simple-zeros-beyond-unit-band/blob/main/release/simple_zeros_beyond_unit_band.pdf)
- Preprint DOI listed in the repository: [10.5281/zenodo.25219262](https://doi.org/10.5281/zenodo.25219262)

---

## 3. Public Formal-Verification Records: First Place on Two riemannzeta.fun Tracks

In parallel with the unconditional analytic work, I implemented algorithmic and formalization developments on riemannzeta.fun. Both R87C submissions use the platform-provided RH proof foundation (commit `72fead102f663d5c7a407964a13dc0cf9d977207`).

Under the [platform's verification methodology](https://www.riemannzeta.fun/methodology), the verifier connects the RH interface to its compact RH proof before replay. The final theorems and dependencies are checked against the standard axiom list: `propext`, `Classical.choice`, and `Quot.sound`. The sealed proofs are replayed by Lean 4.35.0 and by nanoda 0.4.32, an independent Rust kernel.

The two results share the underlying certificate construction. If $N_d(T)$ counts distinct critical-line zeros, each location counted once, multiplicity counting gives

$$
N_s(T)\ge 2N_d(T)-N(T).
$$

The submissions were accepted as separate entries, each with dyadic $(T,2T]$ and cumulative $(0,T]$ bounds and a strict improvement over its preceding record.

| Official verification item | Distinct critical-line zeros (critical-line) | Simple zeros (simple-zeros) |
| :--- | :--- | :--- |
| **Displayed bound and rank** | **85.7561750847% (#1)** | **71.5123501694% (#1)** |
| Verification time (UTC) | 2026-12-16 07:32:22 | 2026-12-16 05:11:12 |
| Result | Kernel-verified | Kernel-verified |
| Kernels | Lean 4.35.0 / nanoda 0.4.32 | Lean 4.35.0 / nanoda 0.4.32 |
| Contract checks | Strict improvement, both interval bounds, permitted axioms | Strict improvement, both interval bounds, permitted axioms |
| Official submission | [Distinct-zero record](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-distinct) | [Simple-zero record](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-simple) |
| Official attestation | [attestation.json](https://github.com/josusanmartin/riemann/blob/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct/verification/attestation.json) | [attestation.json](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/verification/attestation.json) |

![Figure 3: Public leaderboard screenshot captured on 18 December 2026](assets/leaderboard_20261218.jpg)

*Figure 3. Public leaderboard screenshot captured on 18 December 2026. Rankings are as of the announcement date; the full exact rational numbers are in the official submissions and attestations.*

[Distinct-zero detail screenshot](assets/distinct_record_20261218.jpg) | [Simple-zero detail screenshot](assets/simple_record_20261218.jpg) | [Live challenges and leaderboards](https://www.riemannzeta.fun/challenges)

**Timeline and review status.** Both submissions completed machine verification on 16 December (UTC). A platform boundary fix and redeployment were completed on 17 December, and refreshed leaderboard screenshots were captured on 18 December 2026. No independent expert review is yet recorded on either submission page.

**Open-source platform contribution.** During submission of the 200-digit rational certificates, I identified a boundary problem in the test code: it generated 201-digit fields and blocked deployment. I proposed incrementing the numerator while leaving the denominator unchanged. The maintainer applied the correction in three locations and added a boundary regression test. All 199 tests passed, deployment succeeded, and the official API returned the complete exact fraction without requiring resubmission. See [GitHub Issue #51](https://github.com/josusanmartin/riemann/issues/51).

---

## 4. Acknowledgements, References and Authorship

### Acknowledgements

I sincerely thank **Josu San Martin** and **riemannzeta.fun** for building and maintaining an open, transparent platform with independent dual-kernel replay, and for adopting the boundary fix described above.

I am grateful to **Kristian Muri Knausgård**, a preceding record holder, for releasing the `marked9m` certificates and mixed-moment infrastructure under Apache-2.0, which provided a foundation for the R87C formalization work. The relevant background and comparisons for the unconditional research are cited in the references.

I also thank **Rafał Wiktorowicz (NovaraX)**, the earlier leaderboard contributors, and the authors and maintainers of **Zeta23**, **grh-lean**, **Lean 4 / Mathlib**, and **nanoda**.

### References

1. Yi Liu (2026). *Simple zeros on the critical line beyond the unit band: A bounded inertia count, a common contraction and a four-variable divisor calculation*. Preprint, Release 82.1 (GitHub v1.0.0). Zenodo, [DOI: 10.5281/zenodo.25219262](https://doi.org/10.5281/zenodo.25219262). [Manuscript and reproducibility archive](https://github.com/xbx61/simple-zeros-beyond-unit-band).

2. Levent Alpöge and Ralph Furman (2026). *More than two thirds of the zeta zeros are simple and on the critical line*. [arXiv:2608.13637v2](https://arxiv.org/abs/2608.13637v2), 19 August 2026. [DOI: 10.48550/arXiv.2608.13637](https://doi.org/10.48550/arXiv.2608.13637).

3. Youness Lamzouri (2026). *A new proof that more than 2/3 of the zeros of the Riemann zeta function are simple and on the critical line*. [arXiv:2609.02882v2](https://arxiv.org/abs/2609.02882v2), 8 September 2026. [DOI: 10.48550/arXiv.2609.02882](https://doi.org/10.48550/arXiv.2609.02882).

4. Kristian Muri Knausgård (2026). *More than 83.9% of the zeros of the Riemann zeta function are distinct and more than 67.35% are simple and on the critical line*. [arXiv:2610.08965v1](https://arxiv.org/abs/2610.08965v1), 6 October 2026, Theorem 1.3. [DOI: 10.48550/arXiv.2610.08965](https://doi.org/10.48550/arXiv.2610.08965).

5. Kyle Pratt and Nicolas Robles (2018). *Perturbed moments and a longer mollifier for critical zeros of $\zeta$*. Research in Number Theory **4**, Article 9. [DOI: 10.1007/s40993-018-0103-4](https://doi.org/10.1007/s40993-018-0103-4); [arXiv:1706.04593v3](https://arxiv.org/abs/1706.04593v3), 1 June 2018, equation (1.6), Theorem 1.2 (last case), and Remark 1.3.

6. Hugh L. Montgomery (1973). *The pair correlation of zeros of the zeta function*. Analytic Number Theory (St. Louis, 1972), Proceedings of Symposia in Pure Mathematics **24**, American Mathematical Society, pp. 181–193. [DOI: 10.1090/pspum/024/9944](https://doi.org/10.1090/pspum/024/9944).

7. Hugh L. Montgomery (1975). *Distribution of the zeros of the Riemann zeta function*. Proceedings of the International Congress of Mathematicians (Vancouver, 1974), Vol. I, Canadian Mathematical Congress, Montreal, pp. 379–381. The Montgomery–Taylor computation is discussed on p. 381. [Author's bibliography](https://public.websites.umich.edu/hlm/zeta.html).

### Authorship and Tool Disclosure

Both lines of work reported here, the R82.1 unconditional analytic preprint and the R87C formalizations, are authored by independent researcher **Yi Liu**. I directed the research questions, mathematical formulation, structural choices, and final review, and assume scholarly responsibility for the work. AI models including Google Gemini, OpenAI ChatGPT, DeepSeek, and Doubao, together with the Antigravity toolchain, were used to assist mathematical exploration, computation, formalization, and verification orchestration.

Independent scrutiny, technical criticism, and discussion by researchers in analytic number theory, operator theory, and formal mathematics are welcome. Contact: [shanghaiafei61@gmail.com](mailto:shanghaiafei61@gmail.com).

---

## Technical Appendix: Wave 2 (R87C) Formalization and Public Verification Index

### Official Archival Records and Runtime Information

| Item | Distinct critical-line zeros | Simple zeros |
| :--- | :--- | :--- |
| Attestation decimal converted to percent (approximate display) | 85.7561750847182195131540955433% | 71.5123501694364390263081910867% |
| Official memory retry | 28 GiB | 28 GiB |
| Time from original archive admission to verified timestamp (approx.) | 2 h 20 min | 2 h 02 min |
| nanoda log | 229,414 declarations, no errors | 229,414 declarations, no errors |
| Archived `Solution.lean` size (GitHub display) | 1.82 MB | 1.82 MB |
| Evidence commit | [90b11f08](https://github.com/josusanmartin/riemann/commit/90b11f08) | [ee13965f](https://github.com/josusanmartin/riemann/commit/ee13965f) |
| Record commit | [ae4f2729](https://github.com/josusanmartin/riemann/commit/ae4f2729) | [3e906da0](https://github.com/josusanmartin/riemann/commit/3e906da0) |
| Pinned Lean proof | [Solution.lean](https://github.com/josusanmartin/riemann/blob/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct/proof/Solution.lean) | [Solution.lean](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/proof/Solution.lean) |
| Pinned verification log | [verifier.log](https://github.com/josusanmartin/riemann/blob/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct/verification/verifier.log) | [verifier.log](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/verification/verifier.log) |

The time difference is computed from the original archive admission in the public logs and the verification timestamps in the attestations. It is not a measurement of compilation time or of either kernel alone. The displayed percentages are conversions of the attestation decimals; the formal records certify the full exact rational numbers.

### Algorithmic and Formalization Developments

Building on the Apache-2.0 `marked9m` analytic and formalization infrastructure, the principal R87C engineering developments include:

1. **Detector basis extension and exact Gram certification:** Extension to $K=24$ detectors, with exact rational matrix constraints supporting the combined certificate.
2. **Bilinear contraction folding and fixed-denominator integerization:** Reorganization of repeated mixed-moment rational contractions into integer computations, reducing redundant simplification.
3. **Lossless rectangular factor compression:** Use of the effective 77-column `Y1M` representation to reduce redundant operations associated with zero padding.
4. **All-13-block $2^{-33}$ grid refinement, separated BP/EI verification, and 200-digit Farey rational certification:** Joint integer-factor refinement and generation of an exact rational lower-bound certificate within the platform's field-size limit.

The official archives contain the source, verification attestations, and full exact fractions. These engineering developments are separate from the R82.1 unconditional analytic proof.

### Public Archives

- [riemannzeta.fun challenges and leaderboards](https://www.riemannzeta.fun/challenges)
- [Official verification methodology](https://www.riemannzeta.fun/methodology)
- [josusanmartin/riemann source and proof archive](https://github.com/josusanmartin/riemann)
- [R87C distinct-critical-line-zero record](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-distinct) | [R87C simple-zero record](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-simple)
- [R82.1 unconditional preprint and reproduction suite](https://github.com/xbx61/simple-zeros-beyond-unit-band) | [Preprint DOI](https://doi.org/10.5281/zenodo.25219262)
