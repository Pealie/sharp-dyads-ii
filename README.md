# Prime-product weights and simple zeros of the Riemann zeta-function on sharp dyadic intervals

**Neil Thomson** · Prime-Pair Research Programme · Sharp Dyads II · 20 December 2026

**Preprint v1.0 for independent specialist review**

[Publication page](https://pealie.github.io/sharp-dyads-ii/) · [Paper (PDF, 13 pages)](https://pealie.github.io/sharp-dyads-ii/Sharp_Dyads_II.pdf) · [Review package (ZIP, 42.1 MiB)](https://github.com/Pealie/sharp-dyads-ii/releases/download/v1.0/Sharp_Dyads_II.zip) · [SHA-256 checksums](SHA256SUMS)

## Results and assumptions

Assuming the Riemann hypothesis (RH), what proportion of the non-trivial zeros of the Riemann zeta-function can be shown to be simple? The paper studies the lower limiting proportion on sharp dyadic intervals $T < \gamma \le 2T$ and on cumulative intervals $0 < \gamma \le T$. The denominator counts zeros with multiplicity. No effective starting height is asserted.

| Construction | Lower bound | Status in Lean 4 |
| --- | ---: | --- |
| Liu’s 24 detectors with a shared residual estimate | 71.51235688052% | Checked under RH |
| Original prime weights, 25 detectors | 71.51235971204% | Checked under RH |
| Original prime weights, 65 detectors | 71.51238578847% | Checked under RH |
| Original prime weights, 92 detectors | **71.51239163226%** | **Checked under RH** |
| Revised prime weights, 92 detectors | **71.51430361276%** | **Proposed. Lean assumes RH and two additional families of integral identities.** |

The starting point is Yi Liu’s 24-detector construction, building on Kristian Muri Knausgård’s work. The first change applies Cauchy–Schwarz once across disjoint multiplicity classes. The second enlarges the space of detectors that vanish at multiple zeros. The third changes four short Dirichlet polynomials by allowing products of up to six primes in each.

The original-weight result is recorded in `Distinct67.MidProject.simple92`. For the revised weights, the rational calculation clears the stated threshold. The declaration `AddedSimplex.Branch.full` takes two further hypotheses identifying analytic integrals with finite expressions. They cover 61,556 pure and 31,556 mixed entries. A general identity could settle many entries at once.

## Review and reproduction

1. Check the pure and mixed integral formulas in Sections 5 and 8 against the definitions in the [verification guide](Verification.md).
2. Check the transfer to both counting intervals in Section 6, including the role of multiplicity in the denominator.
3. Compare the theorem statements and the [axiom reports](Axioms.md), then replay the calculations in a clean extraction. The Lean 4.35.0 checks use compiler-assisted arithmetic. The recorded runs cover individual components. Independent reproduction of the full sequence remains open.

The [release](https://github.com/Pealie/sharp-dyads-ii/releases/tag/v1.0) contains the PDF, ZIP and checksum file. To verify the downloads, put the three files in one directory and run `sha256sum -c SHA256SUMS`. Extract the ZIP into a separate empty directory, verify its own manifest with the same command there, and follow its `README.md` for the build. Paths in the verification guide and axiom reports refer to the extracted package. The automatic GitHub source archives contain the publication files only. The full Lean and numerical material is in **Sharp_Dyads_II.zip**.

The paper credits earlier work and describes AI assistance and acknowledgements on page 13. Source notices and applicable licences accompany the archived code. The public ZIP uses a relative path in one historical log. No proof, calculation or coefficient changed in preparing the release.

## Citation

N. Thomson, *Prime-product weights and simple zeros of the Riemann zeta-function on sharp dyadic intervals*, Prime-Pair Research Programme, preprint v1.0 (2026). https://pealie.github.io/sharp-dyads-ii/

[BibTeX](citation.bib) · [Citation File Format](CITATION.cff) · [LaTeX source](Sharp_Dyads_II.tex) · [Earlier Sharp Dyads preprint](https://pealie.github.io/sharp-dyads/)
