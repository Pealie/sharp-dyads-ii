# Trust in the final declarations

Each of the following axiom reports contains propositional extensionality, classical choice and quotient soundness. In addition Lean lists the following numbers of compiler-trusted numerical decisions. The named reports contain every dependency. Each theorem takes RH explicitly. None of these reports invokes a global RH declaration or a placeholder proof. The last three declarations also take the two endpoint integral hypotheses specified in Verification.md. Premises of an implication are part of its type and do not appear in an axiom list.

| Declaration | Native decisions | Full report |
|---|---:|---|
| PrimePair24.simple_dyadic | 5 | direct24/evidence/MidResult.log |
| PrimePair24.simple_cumulative | 5 | direct24/evidence/MidResult.log |
| Distinct67.MidProject.simple25 | 12 | direct24/evidence/MidProjectedCounts.log |
| Distinct67.MidProject.simple65 | 12 | direct24/evidence/MidProjectedCounts.log |
| Distinct67.MidProject.simple92 | 12 | direct24/evidence/MidProjectedCounts.log |
| AddedSimplex.Branch.three | 51 | analytictransfer/extra/BranchBridge.log |
| AddedSimplex.Branch.six | 51 | analytictransfer/extra/BranchBridge.log |
| AddedSimplex.Branch.full | 51 | analytictransfer/extra/BranchBridge.log |

The original site's entry points have a different interface. Their pre-link proof uses RiemannFoundation.alpogeRH and four native decisions. See engine/evidence/Solution.log. This replay treats RH as a premise. No proof of RH is supplied or claimed.

The number of native decisions is a count of dependencies in each declaration. It gives no measure of the relative size of the computations and should not be added across rows.
