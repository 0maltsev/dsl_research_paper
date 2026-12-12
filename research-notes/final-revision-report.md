# Final revision report

Report date: 2026-08-17.

## Outcome

The manuscript is complete through experimental methodology as a formal specification and evaluation plan. It does not claim an implemented compiler, completed mechanisation, executed benchmark, or empirical result. The final revision replaces theorem-like labels for unclosed arguments with indexed Proof Obligations and retains conventional theorem statements only where the paper supplies a closed proof.

## Formal revision

The source calculus now fixes its lexical categories, declarations, call order, expression grammar, types, values, environments, immutable stores, sealed and prefix objects, roots, results, errors, first-error evaluation order, auxiliary sequence/fold/builder/call relations, rooted store equivalence, dynamic events, and layout predicates. Every source constructor has an explicit typing/size/evaluation/static-cost case or a finite normative table entry.

The count and size development now includes a finite expression language, constraints, environments, satisfaction and entailment, exact and upper refinements, capacity shapes, joins, bounded sums/recurrences, representability and no-wrap premises, calls and substitution, rejection conditions, and a deterministic finite-certificate judgment. Certificate generation may be untrusted or incomplete; module acceptance depends only on checking the finite derivation.

Four results have paper proofs:

- TH-CERT: checked finite size/count certificates are semantically sound;
- TH-TERM: closed well-formed source entries terminate on ABI-valid bounded inputs;
- TH-DET: source evaluation is deterministic modulo rooted fresh-object isomorphism;
- TH-FIN: capacity substitution makes every accepted resource expression a finite natural.

Type and runtime-size preservation, rooted-store/liveness adequacy, scalar resource-bound soundness, and all translation results remain Proof Obligations. The manuscript gives their statements, dependencies, proof structure, and the exact missing lemmas; it does not relabel proof plans as theorems.

## Numeric and observation convention

Source binary64 primitives are functional: every NaN-producing result is canonicalised to quiet-NaN word `0x7ff8000000000000`, while non-NaN scalar bits retain the specified Wasm scalar result. Source determinism therefore does not quotient NaNs. Target observation does quotient all NaN encodings, and both Wasm decoding and the C++ comparison oracle must implement the same boundary. Relaxed SIMD, reassociation, reciprocal approximation, contraction, and unstated excess precision are outside the declared equivalence.

## BIR, lowering, faults, and memory

Appendix B now defines BIR types, operands, instructions, terminators, blocks, functions, modules, capabilities, frames, stacks, memory, initial/final/fault states, and every transition category. It also defines validation judgments, loop/builder certificates, pointwise liveness and reachability, slot assignment conditions, a certificate-checking judgment, injection updates, and an injective no-reuse fallback.

Source-to-BIR is stated through graph-fragment constructors with success and declared-error continuations. BIR-to-Wasm fixes scalar instruction, structured-control, state, status, memory, import, and export constructors without executable implementation text. The source/BIR and BIR/Wasm simulations, numeric correspondence, address safety, and control correspondence remain open obligations.

The preservation chain now distinguishes declared source errors, ABI validation failure, Wasm traps, target resource exhaustion, host failure, backend miscompilation, and hardware/OS faults. PO-NOFAULT is an explicit dependency of end-to-end observable preservation. The memory formula separates aligned ABI input, caller-owned ABI output, active frame extents and gaps, runtime reserve, and the engine stack; aggregate output is not charged a second time to local scratch.

## Experimental freeze

The primary performance estimand is the equal-session aggregate of paired process-condition median ratios. Its estimator is obtained from run medians, condition-specific medians within each process, paired log ratios, an equal-session mean, and exponentiation. Pooled invocation medians and invocation-level medians of ratios are not substitutes.

Primary simultaneous uncertainty uses a max-standardised hierarchical bootstrap over the declared session/process/run hierarchy. Holm adjustment is reserved for separately declared secondary null tests. The manuscript specifies invalid-bootstrap handling and an unresolved outcome rather than silently changing inference.

Sample planning begins with a claims-excluded pilot of five sessions, four paired processes per session, 4,096 invocations at minimum/middle/maximum sizes, residual and block-length estimation, and a preregistered grid over sessions and process pairs. Ten thousand simulations assess whether the 90% simultaneous maximum half-width is at most `log(1.05)`; the tie-break and failure outcome are fixed, with no fabricated pilot variance.

K1 is a bounded Black--Scholes vector calculation with audited scalar event/memory equations and fixed two-lane cross-contract SIMD batching. Packing, unpacking, scalar remainder, batch latency, amortised per-contract latency, throughput, and scalar single-contract latency are separate boundaries. K2 fixes portfolio records, exact dyadic domains, deterministic SHA-256-ranked independent/concordant/discordant strata, reduction order, and scalar/two-lane equality. K3 fixes record fields, predicate order, fold state, rejection sites, updates, rates, errors, outputs, admission/ordering strata, and evaluation/true/false/skipped counts for each static branch. SIMD remains a separate ablation from the main scalar AOT-Wasm/native comparison.

## Publication and hand-off edits

The Results, Discussion, Threats to Validity, and Conclusion sections are concise journal-style stubs and contain no process-oriented reporting contract. The title keeps “AOT-Wasm” unbroken, PDF title/anonymous-author metadata are explicit, and the pipeline uses border/dash encodings that remain interpretable in grayscale. Dense tables and the appendix/reference boundary were visually checked.

`EXPERIMENT_IMPLEMENTATION_SPEC.md` is synchronised with the source semantics, certificates, NaN rule, BIR/ABI/fault/liveness requirements, memory decomposition, proof-to-test traceability, kernel definitions, statistical estimand, pilot procedure, and SIMD boundaries. Working notes have been updated to distinguish completed proofs, open obligations, frozen decisions, and unresolved pre-implementation choices.

## Required searches

The final search over active manuscript, figure/table, bibliography, and implementation-specification sources found no occurrence of `definition 6.1`, `definition 8.`, `specified completely`, `Target Theorem`, `Target Lemma`, `TODO`, `TBD`, `RESULT REQUIRED`, or `placeholder`. A negative-lookbehind search found no bare `cdot` defect in those sources. The intended LaTeX tokens `\cdot` and `\cdots` remain where mathematically required.

The same search over all research notes finds only provenance: the pre-edit audit quotes the requested defect terms, and the earlier revision plan/report preserve the superseded status of the manuscript before this pass. The broader claim-word audit was reviewed occurrence by occurrence; remaining uses concern cited prior work, one of the four completed proofs, finite exhaustive tables, or explicitly open Proof Obligations.

## Build and visual evidence

- Established build command: `latexmk -pdf -interaction=nonstopmode -halt-on-error -silent main.tex`.
- Result: exit status 0.
- Log audit: no LaTeX error, undefined citation/reference, multiply defined label, package warning, or overfull box.
- Page count: 47.
- PDF SHA-256: `d6fce90196a8a4e10799dec1ee20962936855b8f47226782da22f387293e08a4`.
- Visual audit: all 47 rasterised pages inspected through eight contact sheets; dense formal pages 37--39 and the appendix/reference tail were additionally inspected at full-page scale. A fresh 110-dpi raster of the forced release build was pixel-identical on all 47 pages to the inspected raster.

## Remaining boundaries

The authoritative open-obligation list is `proof-obligations.md`. In addition to those mathematical obligations, the exact AOT runtime, native compiler, Wasm validator, versions/flags, host-control feasibility, and practical-equivalence band require preregistration before implementation. The venue/template is also unresolved. These are recorded decisions rather than silently selected assumptions.

No implementation source, executable IR, compiler invocation, performance experiment, benchmark measurement, or empirical conclusion was produced during this revision.
