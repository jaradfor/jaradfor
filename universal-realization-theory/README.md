# Universal Realization Theory

Jarad Forristal · [Six questions in the programme](https://converge.fast/research/universal-realization-theory/#map) · [Research index](../README.md)

The inverse problem asks which lists of measurements can come from an object. The compatibility problem asks when separately realizable measurements can come from the same object.

## Universal Realization Theory · Volumes 0–XI

[All twelve preprints](https://github.com/jaradfor/universal-realization-theory/tree/main/volumes) · [Read the companion book](https://zenodo.org/records/25815526/files/01-URT-0-XI-Reader.pdf) · [Zenodo · v1.0](https://doi.org/10.5281/zenodo.25815526)

When can separate comparisons share a witness? The series begins with a finite puzzle, then moves through Brauer indices, projective homotopy types, arithmetic dependence, integral Hodge defects and finite categories. [The reading guide](https://github.com/jaradfor/universal-realization-theory) identifies conditional results and the period-four discrepancy that needs independent review.

## Standalone preprint · Sharp Topological Period–Index Bounds in Every Dimension

[Statement](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=1) · [Cone proof](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=4) · [Universal bound](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=7) · [Source ZIP](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index-Source.zip) · [Zenodo](https://doi.org/10.5281/zenodo.25815517)

Let m, n ≥ 1. Among connected finite CW complexes of real dimension 2m + 1 or 2m + 2, the greatest index under divisibility of a period-n class is Rₘ(n). Here Rₘ(n) is nᵐ times the part of m! supported on primes dividing n.

- [Theorem 1.2](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=2) and [proof](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=9) give the rank differentials in twisted K-theory.
- [Theorem 1.3](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=3) and [proof](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=16) concern the minimum number of cells when n > 2.
- [Sections 5–6](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index.pdf#page=10) address the discrepancy at period four.

### One reproducible calculation

From this directory run the following with Python 3.10 or newer.

```sh
python3 -B period_index.py 4 8
```

The rows give 4, 32 and 128. The first calculation uses repeated gcds to keep the relevant part of each factorial. The second forms successive rational binomial coefficients of exponent 1/n and clears all their denominators. The agreement checks numerical instances of the formula. It does not verify the K-theoretic comparison, construct bundles or prove sharpness.

Jarad Forristal directed this research. OpenAI ChatGPT and Codex contributed extensively to conjectures, proofs, code, writing and internal checks across the programme. The results are proposed proofs awaiting independent human verification.
