# Formalized Conditional Critical-Line and Simple-Zero Bounds (R87C-K24-S33-F200)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25364284.svg)](https://doi.org/10.5281/zenodo.25364284)

This repository archives the Lean 4.35.0 and `nanoda 0.4.32` dual-kernel verified proofs submitted by **Yi Liu (`xbx61`)** to [riemannzeta.fun](https://www.riemannzeta.fun/) for both the `simple-zeros` and `critical-line` tracks under the platform's Riemann Hypothesis (RH) foundation (`72fead10`).

> **Scope & Assumption Boundary:** All bounds archived in this repository are **conditional on RH** (using the site's `RiemannFoundation.alpogeRH` interface) and are strictly separated from our **unconditional** beyond-the-unit-band analytic preprint archived at [DOI: 10.5281/zenodo.25219262](https://doi.org/10.5281/zenodo.25219262).

## Verified Results Summary

| Track | Submission ID | Certified Bound (first 30 digits) | Gap to Exact Certificate | Official 28 GiB Runtime | Official Main-Branch Commits (`josusanmartin/riemann`) |
| --- | --- | --- | --- | --- | --- |
| `simple-zeros` | `yi-liu-r87c-k24-s33-f200-simple` | `71.5123501694364390263081910867%` | `1.222e-400` | `2h 02m 06s` | Evidence [`ee13965f`](https://github.com/josusanmartin/riemann/tree/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple) · Record [`3e906da0`](https://github.com/josusanmartin/riemann/commit/3e906da0) |
| `critical-line` | `yi-liu-r87c-k24-s33-f200-distinct` | `85.7561750847182195131540955433%` | `1.831e-400` | `2h 20m 04s` | Evidence [`90b11f08`](https://github.com/josusanmartin/riemann/tree/90b11f08839c5f4a8c2e53b8f789f7310050ad87/submissions/yi-liu-r87c-k24-s33-f200-distinct) · Record [`ae4f2729`](https://github.com/josusanmartin/riemann/commit/ae4f2729) |

Both submissions passed end-to-end verification in Lean 4.35.0 and independent replay in `nanoda_bin 0.4.32` (`229,414` declarations checked with no errors) plus `leanchecker --from-export`. Permitted axioms are strictly limited to `[propext, Classical.choice, Quot.sound]` (together with `RiemannFoundation.alpogeRH` for the conditional bound statements).

## Key Algorithmic and Formalization Changes (Relative to `marked9m`)

This work builds directly on Kristian Muri Knausgård's Apache-2.0 `knausgard-rh-marked9m-compact-distinct` and `knausgard-rh-marked9m-simple` certificates, keeping the 181-coordinate `P = 20` hat basis and 3-class lift while introducing four technical upgrades:

1. **24-Detector Rational Gram & Moment Extension (`K = 15 → 24`)**: Adds nine already-formalized standard and one-mark Feng detectors—`(4,2), (1,7), (1,6), (2,5), (10,0), (6,3), (1,5), (6,2), (4,3)`—with exact rational LDL positive-definiteness and two-sided inverse certificates, plus an upgraded divisibility scale (`H_scale = 12!`) for the prime-11 denominators of `(6,3)`.
2. **Bilinear Contraction Folding & Fixed-Denominator Integerization**: Replaces repeated rational `Nat.gcd`-heavy tensor contractions in the mixed-moment kernel checks with a formally proved bilinear folding identity and fixed-denominator integer arithmetic (`fast_eq : fast = detGM`), alongside tailored Gram scaling (`72-bit` `S_int15`). Together with decoupling the exact 77-column nonzero width of the first Gram factor `Y1M` (`trN2_width_invariant`), full 28 GiB dual-kernel verification completes in `2h02m–2h20m` while staying below `1.92 MB` (`1.83 MiB`; site cap `2.00 MB`).
3. **`2^-33` Grid Refinement (`sF = 33`) Across All 13 Blocks**: Doubles factor precision within the existing 34-bit biased slot layout (`offF = 2^33`) and jointly refines 57,232 integer entries across all 13 blocks (including `loc2/loc3`), reducing the rounding penalty `EI` by an additional `44.81%` relative to our `2^-32` `K = 24` baseline (`6.9908e-8` normalized).
4. **200-Digit Unimodular Farey Lower-Bound Locking (`F200`)**: Uses continued-fraction semiconvergents under the platform's 200-digit denominator ceiling (`q ≤ 10^200 - 1`) to certify the unique maximal rational lower bound supported by the exact integer certificate (unimodular bracket `p_hi * q - p * q_hi = 1`, `q + q_hi > 10^200 - 1`).

## Repository Contents

- `submissions/critical-line/Solution.lean` (`1,907,273 B`) & `candidate.json`: Exact dual-kernel verified submission for `critical-line`.
- `submissions/simple-zeros/Solution.lean` (`1,910,076 B`) & `candidate.json`: Exact dual-kernel verified submission for `simple-zeros`.
- `certificates/farey_f200_certificate.json`: Exact 200-digit Farey unimodular optimal lower-bound brackets (`det = 1`, `q + q_hi > 10^200 - 1`) for both tracks.
- `logs/yi_liu_r87c_f200_simple_VERIFIED.log` & `yi_liu_r87c_f200_distinct_VERIFIED.log`: Full official 28 GiB dual-kernel (`Lean 4.35.0` + `nanoda_bin 0.4.32`) verification logs.
- `receipts/`: Token-redacted public submission receipts (`[REDACTED_PRIVATE_TOKEN]`).
- `announcement/`: Final Chinese and English research announcement PDFs (6 pages each) with their Markdown sources and vector figures.
- `receipts/*.jpg`: Public leaderboard screenshots captured on 2026-12-18 (leaderboard overview, distinct-zero record, simple-zero record).
- `SHA256SUMS.txt`: Complete SHA-256 integrity manifest for all archived files.

## Dual-Track Research Index

| Track | Scope & Assumption | Verification Status | Archive / Reference |
| --- | --- | --- | --- |
| **Wave 1 (Analytic Preprint)** | Unconditional simple-zero proportion beyond the `[-1, 1]` unit band (`67.388236%`) | Analytic preprint + independent Python verification (under review; not Lean-formalized) | [DOI: 10.5281/zenodo.25219262](https://doi.org/10.5281/zenodo.25219262) |
| **Wave 2 (This Archive)** | RH-conditional `simple-zeros` (`71.512350%`) and `critical-line` (`85.756175%`) bounds | Dual-kernel verified (`Lean 4.35.0` + `nanoda 0.4.32`) | Zenodo DOI: [DOI: 10.5281/zenodo.25364284](https://doi.org/10.5281/zenodo.25364284) |

## Public Leaderboard Evidence (captured 2026-12-18)

![Leaderboard overview](receipts/leaderboard_20261218.jpg)

See also [`distinct_record_20261218.jpg`](receipts/distinct_record_20261218.jpg), [`simple_record_20261218.jpg`](receipts/simple_record_20261218.jpg) and the announcement PDFs under [`announcement/`](announcement/).

## Attribution & License

Adapted from Kristian Muri Knausgård's `marked9m` certificates (Apache-2.0), building on `Zeta23`, `grh-lean`, and the `riemannzeta.fun` verification harness maintained by Josu San Martin. See [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE) for full provenance.
