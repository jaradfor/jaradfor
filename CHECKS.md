# Reproduce the examples

Download each ZIP from the corresponding row in the [index](README.md) and extract it into a separate directory. Inspect the source and follow its README. From the root of each extracted archive, verify the manifest with `sha256sum -c SHA256SUMS` on Linux. Keep Python assertions enabled.

## [Topological period–index bounds](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/)

Extract the [deposited sources](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/Sharp-Topological-Period-Index-Source.zip), inspect README.txt and the build script, then run `sh build.sh` with TeX Live, pdfLaTeX and BibTeX. The [calculator](https://converge.fast/research/universal-realization-theory/topological-period-index-problem/#calculator) evaluates the proposed formula. Neither compilation nor numerical evaluation verifies the proof.

## [Theta summands](https://converge.fast/research/algebraic-geometry/theta-summand-conjecture/)

```sh
python3 -B cubic_incidence.py
python3 -B exterior_checks.py
```

The exterior identities and 27-line incidence checks assume the indicated linear models. They do not establish the global geometric passage. The unrestricted minimal-class conjecture is outside this claim.

## [Addition degrees](https://converge.fast/research/algebraic-geometry/addition-degree-spectrum/)

```sh
python3 -B check_profiles.py
```

For a surface plus a threefold, compare the [interactive spectrum](https://converge.fast/research/algebraic-geometry/addition-degree-spectrum/) with 1, 2, 3, 4, 6, 10. The supplied enumeration checks finite profiles through total dimension 24 and numerical bounds. The integration of the tangent subspaces is a mathematical argument, independent of the finite enumeration.

## [Fourth jets](https://converge.fast/research/algebraic-geometry/schottky-problem-fourth-theta-jet/)

With Python 3.11 or newer, run the standard-library examples first. The optional `check_jets.py` requires the pinned SymPy dependency described in the README.

```sh
python3 -B check_example.py
python3 -B jet_determinants.py
```

Exact determinant, frame and example checks accompany the paper. They do not prove that the test works generically on every fixed input. Recovering the abstract curve and computing its periods are separate tasks.

## [Quartic twists](https://converge.fast/research/arithmetic/plane-quartic-twists/)

Use Python 3.10 or newer. Compare the combined output with the archive’s results.txt.

```sh
cd checks
python3 -B verify_twists.py
python3 -B verify_family.py
python3 -B verify_density.py
```

The Python programs check arithmetic certificates, local examples and finite group calculations. Reciprocity, the Galois group identification and the density argument require the written proof.

## Absolute Shtukas

See the [volume-by-volume verification guide](https://github.com/jaradfor/absolute-shtukas/blob/main/CHECKS.md) for assumptions and replay paths.
