# SIDE-rcurve

**The route by level curves.** Along a smooth arc of a curve on which Re ξ vanishes, Im ξ is strictly monotone, so the arc carries at most one zero of ξ. This kernel compiles the abstract step and the algebraic steps the paper's proofs use.

## What this kernel proves, and how to check it

Each statement is a theorem at tag `v0.1.1`. Build at the tag, open the file at the line, and run `#print axioms` on the name.

| Statement | Declaration | File and line | Standing |
|---|---|---|---|
| A strictly monotone function has at most one zero. | `monotone_unique_zero` | `SIDERCurve/Criterion.lean` :26 | derived for an abstract function; its use on the arcs is proved on the page |
| α²/β + β = (α² + β²)/β for β ≠ 0. | `monotonicity_formula` | same file :32 | derived |
| The real part of (α + iβ)/(iV) is β/V. | `beta_V_re` | same file :37 | derived |

**The paper.** *The Level Curves of the Real Part of ξ* proves the statement on the arcs, with no premise, and the theorems around it; *Paths to the Critical Line* sets the route beside the others. Deposited at Zenodo; the monograph's record for all versions is 10.5281/zenodo.19675355.

## Build and history


SIDE-rcurve compiles, over Mathlib, statements about real functions and real and complex algebra. A strictly monotone V : ℝ → ℝ vanishes at most once (monotone_unique_zero, second_zero_breaks_monotone); α²/β + β = (α² + β²)/β for β ≠ 0 (monotonicity_formula); Re((α + βi)/(Vi)) = β/V for V ≠ 0 (beta_V_re); n/β > 0 for n, β > 0 (singular_repulsion); and a function defined as 1 or 2 by a Boolean (zero_codim). Its headline statement, at v0.1.0 = d5f33b4:

    theorem monotone_unique_zero {V : ℝ → ℝ} (hV : StrictMono V) {a b : ℝ} (ha : V a = 0) (hb : V b = 0) : a = b

The R-curve criterion (RH iff V strictly monotone on every R-curve in σ > 1/2), its equivalence and the positivity that drives it are the documents' (R_CURVE_CRITERION_v0_1 and the deposited argument under the named premise); the kernel compiles none of them. It checks the one-zero lemma and the algebraic identities the criterion uses.

J. York Seale — https://orcid.org/0009-0008-7993-0310

## What it proves

- `beta_V_re` — the Beta-V identity Re(xi'/xi) = beta/V on the curve (xi = iV).

## Closure status

The positivity clause h2 is open; this kernel compiles a one-zero lemma on strictly monotone real functions and the criterion's algebraic identities.

## What it does NOT do

It does not re-verify the analytic Hadamard-anatomy positivity in Lean (that is the mechanism enumeration of the deposited argument under the named premise).

## Federation context

Checkpoint 1.2-D in the alternative-proof-paths census (`PATHS_TO_THE_CRITICAL_LINE`), filed within the Phase 1.5 wave. Independent federated kernel: own toolchain pin, own Mathlib pin, own deposit. Mathlib-dependent (pinned v4.29.1, reusing the federation cache).

## Build

lake exe cache get
lake build
lake env lean AxiomCheck.lean

Toolchain leanprover/lean4:v4.29.1; Mathlib pinned v4.29.1.

## License

MIT.

## AI disclosure

*Computational workflow assisted by various LLM instances. Mathematical content, strategies of argument, and editorial decisions are the author's.*