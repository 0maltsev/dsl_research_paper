# Pre-implementation final report

Report date: 2026-08-17.

## Outcome

The manuscript and implementation hand-off are ready to move to a separate implementation repository as a specification-level contract. This readiness does not mean that static resource soundness, compiler correctness, or target-fault exclusion has been proved. A later implementation must continue to call analyzer outputs finite candidate bounds while Proof Obligation 6.1 is open, preserve the formal-status fields in every test report, and freeze the remaining toolchain/machine/practical-band decisions before confirmatory data.

## Files changed

- `main.tex`;
- `figures/pipeline.tex`;
- every active manuscript section from `sections/00-abstract.tex` through `sections/12-bir-lowering-appendix.tex`;
- `EXPERIMENT_IMPLEMENTATION_SPEC.md`;
- `research-notes/preimplementation-final-audit.md`;
- `research-notes/proof-obligations.md`;
- `research-notes/notation.md`;
- `research-notes/open-decisions.md`;
- `research-notes/claims-and-evidence.md`;
- `research-notes/style-guide.md`; and
- this report.

`references.bib`, the supplied paper corpus, and prior historical audit/revision reports were not changed. No implementation source file was created or modified.

## Semantic inconsistencies corrected

1. Array literals now have a separate finite literal-prefix relation and C-Lit equations. A literal reserves once, evaluates its distinct element expressions once each from left to right, retains its prefix and suffix roots, writes once after each success, propagates the first error without a write or seal, removes an unreachable failed prefix, and seals once after all elements succeed. It has no loop-test event. The builder remains a different auxiliary that repeats one indexed body.
2. Seq0, SeqS, SeqErr1, and SeqErrS now carry the function environment, continuation roots, source environment, store, result, and cost consistently. Recursive premises retain previous operands and free-variable roots needed by the remaining suffix.
3. Normative rule schemas now cover variables/constants, primitive success/error and strict argument errors, let, all conditional outcomes, products/projections, literals, length, index success/failure, fold, builder, and direct-call success/error/argument failure. The expression table is an index rather than a substitute for the rules.
4. Entry activation has depth one and no internal call/return event. Only explicit DSL calls add the event and lift active depth. The K1 closed form remains unchanged under this convention.
5. The invalid unrestricted future-root-extension claim was replaced by a conditional declared-root discipline. Every future-used old root must already be in the declared root set before restriction.
6. Proof-oriented normalization is now administrative only. It forbids source-action folding, elimination, duplication, merging, sharing, reassociation, hoisting, and sinking; target optimization remains outside PO-NORM and source-event accounting.
7. BIR now has a total precedence-aware premise-to-fault map for `badControl`, `badType`, `badCap`, `uninit`, `oob`, and `stackExhaust`. Declared arithmetic errors remain source error edges. Defining this map does not discharge PO-NOFAULT.
8. Figure 1 distinguishes checked artifacts, open obligations, and representation/trusted stages with double, dashed, and single grayscale-safe borders. Dense table columns are ragged-right, and the identifier regular expression renders as `[A-Za-z_][A-Za-z0-9_]*`.

## Proof work completed in this pass

- The source termination proof now includes induction on a literal suffix distinct from the builder residual-count induction.
- Theorem 5.1's determinism proof now covers parameter-complete sequences, distinct literal occurrences, first-error prefixes, fresh literal objects, and literal event/peak traces.
- The alias-overcount lemma was proved by induction on nonrecursive type depth: duplicate roots or descendants can only make the structural capacity-footprint sum larger than the reachable-object union.
- The declared-root closure lemma was proved from least reachability and store restriction.
- The algebraic part of simultaneous size substitution was completed for scalar/product/nested-array shapes, exact-to-upper loss, `star`, maxima/joins, capacity fallback, certified inequalities, nonnegative scaling, and finite resource expressions.
- The resource proof attempt now treats `o`, `a`, `h`, `r_b`, `w_b`, and `q` componentwise by finite prefix addition; treats `d` by the entry/explicit-call convention; and isolates literal, builder, and fold prefix inductions.

No open Proof Obligation was renamed to a theorem.

## Proof obligations still open

- PO-SIZE-SUBST remains open at the semantic earlier-declaration summary case. It is mutual with result-shape/resource conformance for calls.
- PO-LIVE remains open for the complete continuation argument involving nested aggregate aliases across calls, accumulator/result handoff, and failed partial constructions.
- Proof Obligation 5.2 remains open exactly at the earlier-call substitution and nested aggregate alias/root cases.
- Proof Obligation 6.1 remains open because the exact call/result-footprint lemma needed for rooted peak `p` has not been completed. The corrected rules have no known counterexample; this is recorded as missing proof exposition rather than a proved-sound analysis.
- PO-NORM and all source-to-BIR, memory-injection, structured-control, BIR-to-WebAssembly, target-fault, end-to-end preservation, target-cost-envelope, and K1/K2 SIMD obligations remain open as listed in `proof-obligations.md`.

Dynamic G1/G2 testing may find counterexamples but cannot discharge any of these obligations.

## Counterexamples discovered

Two counterexamples invalidate claims in the pre-revision presentation:

1. Encoding a literal as a repeated single builder body cannot represent even `[0,1]_2`: the two syntactically distinct element computations and their event/error behavior are lost when one body is repeated. The new literal relation removes this inconsistency.
2. Unrestricted future-root extension does not commute with store restriction. If a store contains only object `alpha`, restriction to the empty root set removes it; later adding `alpha` as a root cannot recover its object. The new lemma therefore requires all future-used old roots to be declared before restriction.

No counterexample was found to the corrected conditional root lemma, alias-overcount lemma, literal rules, K1 cost audit, or remaining candidate-bound equations. Absence of a counterexample is not a proof.

## Methodology corrections

### K1

- The frozen tuple is `(u,d,q,beta)=(9/8,7/8,1/2,1)` and satisfies `q=(beta^-1-d)/(u-d)=1/2` exactly.
- `beta` remains an ordinary dataset input and its multiplication remains in the source expression and operation count even though its timed value is one.
- RQ5 uses the full two-contract SIMD batch time divided by two. The full timed batch includes packing, the actual call boundary, both computations, unpacking, both statuses, and symmetric result consumption. The derived quantity is named amortized per-contract batch time, never single-contract latency. Full-batch time and throughput are secondary.

### K2

- K2 remains in RQ5 with two lane accumulators indexed by `i mod 2` and the fixed lane-0-plus-lane-1 horizontal reduction. Wasm/native same-variant equality and scalar-versus-SIMD numerical differences remain separate checks.

### K3

- K3 is explicitly excluded from the explicit-SIMD matrix and remains in MS and PO only. It studies fixed nested control and controlled branch outcome/sequence patterns. Masked or predicated K3 is an additional design factor outside the paper; incidental PO vectorization is only an observed compiler outcome.

### Pilot fallback

- The initial valid run length is `L0=4096`. Candidate `b` ranges from 1 through `floor(L/64)-9` and must start ten consecutive lags with absolute sample autocorrelation below 0.1; the minimum eligible `b` is selected.
- If none exists, the affected run is extended deterministically to a total `L1=16384` valid observations and the same rule is rerun from scratch.
- The base, half, and double block lengths must each permit at least 64 nonoverlapping blocks. Continued failure makes the family unresolved and redesign-required before confirmatory unblinding; there is no arbitrary block or bootstrap fallback.

## Build, render, and search verification

The final established build command was:

```text
latexmk -g -pdf -interaction=nonstopmode -halt-on-error -silent main.tex
```

It completed successfully. The final log contains no LaTeX errors, undefined references, missing citations, duplicate labels, underfull boxes, or overfull boxes. The PDF has 55 pages and is 660611 bytes. Its SHA-256 digest is `ac59cd8695488d71fa2e69dc17bcc1b9f3f6c561f08a902970ddd783df994dcd`.

All 55 pages were rasterized and inspected, first in complete 2-by-2 contact sheets and then at full-page scale for Figure 1 and the dense formal/methodology tables. No clipping, overlap, illegible figure style, or material table defect remained. PDF metadata still records the corrected BoundFin title and `Anonymous Author(s)`.

The requested active-source searches found no `TODO`, `TBD`, `RESULT REQUIRED`, `placeholder`, erroneous numeric-definition wording, `Target Theorem`, `Target Lemma`, `specified completely`, `complete semantics`, `[A - Z`, old `255/256` K1 tuple, or literal-as-builder-case wording. Every `cdot` search hit is an intended escaped LaTeX `\cdot` or `\cdots`, not a bare-token defect. The built references resolve to Theorem 5.1, Proof Obligation 6.1, and Proof Obligations 8.6 and 8.7 with their actual environments.

The final PDF is `/Users/olegmalcev/hft/dsl_research_paper/main.pdf`.

## Handoff readiness

Yes: the repository is ready to hand the scientific specification to a separate implementation phase. The implementation phase must not interpret this as release readiness or completed verification. Performance collection remains blocked until the exact runtime/backend, native compiler, machine/ISA, timer and CPU policy, practical-equivalence band, session schedule, and immutable manifests are frozen, and affected performance configurations remain gated on the prescribed correctness evidence.
