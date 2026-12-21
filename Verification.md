# Proof status and review priorities

**The target is 71.51430361276% under RH.** The rational certificate clears this threshold. The distinction that remains is between evaluation of finite formulas and proof that those formulas give the correct integrals of the analytic kernels. The paper sets out the derivation of these formulas in Section 5. The reader can assess that argument independently of the status of its Lean translation.

## Ranked verification of the 24-detector construction

On 21 December 2026, riemannzeta.fun verified two submissions by **N Thomson** (Pealie). The [ledger at the second verification](https://github.com/josusanmartin/riemann/blob/f4bdfdcb6bd2fb28f9eb5614c77e404e0bc086b2/data/records.json) places both first. Times below are the attestation timestamps in GMT, December 2026. Each name links to a submission and each timestamp to its archived verification receipt.

| Track | Previous holder | Verified | New record | Verified | Increase in percentage points |
| --- | --- | --- | --- | --- | ---: |
| Simple | [Yi Liu](https://www.riemannzeta.fun/submissions/yi-liu-r87c-k24-s33-f200-simple) | [16 Dec 05:11:12.193](https://github.com/josusanmartin/riemann/blob/ee13965ff7128de42f345431bfc3cdc59a624141/submissions/yi-liu-r87c-k24-s33-f200-simple/verification/attestation.json) | [71.51235688052%](https://www.riemannzeta.fun/submissions/sharp-dyads-ii-d24-simple) | [21 Dec 01:23:23.661](https://github.com/josusanmartin/riemann/blob/61a2941de2131abe414107c98bf5b02b2fda7990/submissions/sharp-dyads-ii-d24-simple/verification/attestation.json) | 0.000006711083561 |
| Distinct on the line | [贝奕](https://www.riemannzeta.fun/submissions/beiyi-k24-terminal-t067) | [21 Dec 18:28:28.356](https://github.com/josusanmartin/riemann/blob/c081db9218574989660c739350a8ab75c82540e3/submissions/beiyi-k24-terminal-t067/verification/attestation.json) | [85.75617844026%](https://www.riemannzeta.fun/submissions/sharp-dyads-ii-d24-distinct-v2) | [21 Dec 21:25:44.584](https://github.com/josusanmartin/riemann/blob/2f0d44dfa86b524c1c7b30878b376ffe21f9c0a2/submissions/sharp-dyads-ii-d24-distinct-v2/verification/attestation.json) | 0.000001457727014 |

The increases use the exact rational bounds, rounded after subtraction. [Sofia de la Cerda](https://www.riemannzeta.fun/submissions/distinct-shared-gram-k24-r146-v2) held the distinct-zero record at the time of submission. The verifier had confirmed her result at [20 Dec 10:02:01.409](https://github.com/josusanmartin/riemann/blob/894a360737011dfd2da0af62607e9d673dc302b7/submissions/distinct-shared-gram-k24-r146-v2/verification/attestation.json). The intermediate improvement by 贝奕 changed the comparison before the corrected proof completed.

The two submissions share the same 24-detector estimate, `PrimePair24.bound`. If $N$ counts zeros with multiplicity, $D$ counts distinct locations on the line and $S$ counts simple zeros, then $S \geq 2D - N$. The earlier simple-zero proof already contains the distinct-zero estimate. Both proofs cover $(T,2T]$ and $(0,T]$ with an arbitrarily small positive loss for sufficiently large $T$.

The [site verifier](https://www.riemannzeta.fun/methodology) used Lean and nanoda with its pinned compact proof of RH. The companion note states RH as a premise. Specialist review remains open. The 92-detector simple-zero submission reached the verifier’s time limit and the 92-detector distinct candidate was held back. The two ranked results leave the revised-weight hypotheses below unchanged.

[Companion paper](companion/Sharp_Dyads_II_Distinct.pdf) · [Public evidence package](https://github.com/Pealie/sharp-dyads-ii/releases/download/companion-v1.0/Sharp_Dyads_II_D24_Evidence.zip) · [Release checksums](https://github.com/Pealie/sharp-dyads-ii/releases/download/companion-v1.0/SHA256SUMS)

Extract the evidence ZIP into an empty directory. Run `python3 evidence_check.py` to check the recorded source identities, timestamps, scores and predecessor links. Run `python3 arithmetic/exact.py` to recompute the four projections. Both scripts work offline with Python 3.11 or later. A fresh formal replay requires the verifier toolchain.

## Unchanged prime weights in the 20 December preprint

The replay of the original construction used a single worker on a 9.7 GiB machine without swap. A proof of equality to a linear traversal allowed the two large arithmetic decisions to complete on this machine. No higher-memory worker was available. The engine checked 21 analytic modules, counting 144,402 lines in the staged sources, through the original dyadic and cumulative simple bounds. The pinned Lean version is 4.35.0. The public interface uses a site RH declaration. The new results below take RH **as an explicit argument**, with neither that global declaration nor any unproved moment premise in their axiom reports.

| Detectors | Simple-zero threshold | Final declarations |
|---:|---:|---|
| 24 | 71.51235688052% | PrimePair24.simple_dyadic and PrimePair24.simple_cumulative |
| 25 | 71.51235971204% | Distinct67.MidProject.simple25 |
| 65 | 71.51238578847% | Distinct67.MidProject.simple65 |
| 92 | 71.51239163226% | Distinct67.MidProject.simple92 |

These proofs retain the original prime weights. The first changes the shared charge alone. The other three also change the detector space. The 24-detector statement uses the original projection. The remaining statements use the proved mixed entries on all original words, the coordinate transformation and the enlarged marked Gram matrices. The actual declarations are in direct24/MidResult.lean and direct24/MidProjectedCounts.lean. See Axioms.md for native decision dependencies. The 20 December package records local Lean checks. The later external checks apply to the two dedicated 24-detector submissions described above.

## The revised prime weights

Look first at the final portion of **analytictransfer/extra/BranchBridge.lean** and its log. The declaration AddedSimplex.Branch.full is an actual Lean implication to the sharp and cumulative counts. The three hypotheses are the classical Riemann hypothesis and two families of identities. Each identity is an equality of real numbers at the endpoint. Neither family asserts a bound for a zero count, an asymptotic or a positivity estimate. No hypothesis remains about a choice of smoothing, convergence of the moments, the Gram matrix or a feasible local multiplier. In the following table the counts are for this particular implication.

| Analytic comparison | Accepted in Lean | Further identities needed |
|---|---:|---:|
| Detector Gram, ordered | 8,464 | 0 |
| Auxiliary, listed | 841 | 0 |
| Pure, lower triangle including diagonal | 144,847 | 61,556 |
| Mixed, ordered | 27,508 | 31,556 |

The 144,847 pure positions comprise 18,336 inherited entries and 126,511 added entries forced to vanish by the difference in slot counts. The outstanding 61,556 comprise 18,797 with one inherited word and 42,759 with two new words. See GramLink7/OldPureBridge.lean, in particular AddedSimplex.AddedPure. Its ordering is 191 ≤ i < 642, j ≤ i, with compatible degrees. The intermediate AddedMixed in analytictransfer/KnownMixed.lean quantifies over columns 191 to 641, for all 92 rows. AddedSimplex.Branch.Others removes a further 108 columns using the exact analytic expressions for eight of the new letters. The remaining 343 columns account for 31,556 mixed integrals. The label list and formula are in analytictransfer/extra/Branch.md. These are entry counts, not independent proof tasks. A general integration formula could cover many or all of them. The inherited mixed entries include the added detector rows applied to the original 191 words.

The finite checks cover every one of the 412,164 ordered pure and 59,064 mixed entries, including all entries still requiring integral identification. These checks and the independent rational calculations are valuable safeguards against sign, scale and indexing errors. They do not settle whether a finite expression equals a source integral.

The resulting 93,112 comparisons are the remaining analytic premises in the latest Lean reduction. The final log lists the three standard axioms and 51 compiler-backed numerical decisions. The three quoted decimals in this reduction use the same analytic predicates. Each refers to an eventual inequality with an arbitrarily small positive loss.

| Lean declaration | Simple-zero threshold | Prime weights |
|---|---:|---|
| AddedSimplex.Branch.three | 71.51413834181% | Three slots plus H |
| AddedSimplex.Branch.six | 71.51430096466% | Six slots without H |
| AddedSimplex.Branch.full | 71.51430361276% | Six slots plus H |

## Independent review

1. **Pure integrals.** Check the labelled product rule, the cancellation of the factorial, the minus sign for the unmatched slot, the separate simplex cuts and the interval kernels. The finite evaluation is in newpure. A proof of the matching and cell identities for arbitrary active slot counts would address the largest missing family.
2. **Mixed integrals.** Check the power of the endpoint length for each marked row, the terms from the free primes, empty selections and the Dirichlet integrals on intersecting simplices. Compare the analytic DeltaSpec with the rescaled entries in newmixed. Rolling back a detector normalisation in only one matrix changes the answer.
3. **Counting implication.** Independently replay the source and the formal specialisation in a clean extraction. Audit the final type, the multiplicity denominator and both interval endpoints. In particular, distinguish the three usual axioms and the listed native computations from any use of a global RH declaration, an unproved lemma or an implicit extra analytic hypothesis. A conventional mathematical proof can cite existing results if all of their hypotheses and the required integral identities have been established.

## Supporting declarations

The target is the lower bound \(7151430361276/10^{13}\), with an arbitrary positive loss eventually on both intervals and total multiplicity in the denominator. The notation simpleRecord is defined in srcproof/CountLift.lean. A strict comparison in a rational calculation and a non-strict lower bound for a limiting proportion serve different purposes.

| Location | What it supplies | What it requires |
|---|---|---|
| classlink/PhysicalCounts.lean | Five eventual dyadic and cumulative bounds using the real Zeta23 counts | RH and the corresponding system inputs |
| classlink/Physical.lean | A common model of the letters, detectors and ordinary, local and penalty terms | Pointwise identities, admissible smoothing, whole-population mean estimates and vanishing at multiple zeros |
| analytictransfer/Endpoint.lean | The common tolerance needed by the preceding step | Fixed-parameter mean limits, local lower estimates, mass and endpoint convergence for a realisation |
| classlink/DetectorGain.lean, RawMean.lean | Completion of the 77 squares and the conversion of raw covariance matrices to the fitted ones | Entrywise bounds at the raw level, with one common weight |
| classidentity and engine/rowbridge | Identification of signed residual rows with the original block outputs and their values on complex factor assignments | Supplied by classidentity/factor, classlink/cross and the WindowValues specialisation |
| newpure, newmixed, gramlean and mixedlean | Arithmetic of the pure, mixed, auxiliary and detector tables | GramLink7 and analytictransfer identify the inherited terms and Gram entries. The added integrals are discussed above. |
| refittrace, traces and errorlean | Substitution, linear algebra, rounding, shared charges and final rational recombination | Exact data with stated order, scale and meaning |

The three class indices are 0, 1 and 2, for multiplicities one, two and at least three. The objective on a measure already counting multiplicity is \(1,1/2,0\). Source names can include “uncond” even when the declaration explicitly takes RH. The theorem type is decisive.

The optimisation certificates and the separate 620-row experiment are unnecessary for the lower bound. They measure the room for improvement in precisely identified families of certificates. The active score is a lower-bound construction. An upper bound on that score cannot give an upper bound on the proportion of simple zeros.
