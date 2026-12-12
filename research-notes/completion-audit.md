# Completion audit

Audit date: 2026-08-17.

## Release evidence

| Criterion | Fresh evidence | Status |
|---|---|---|
| Manuscript builds without LaTeX errors | `latexmk -pdf -interaction=nonstopmode -halt-on-error -silent main.tex` exited 0. A scan of `main.log` found no LaTeX error, undefined citation/reference, multiply defined label, package warning, or overfull box. | pass |
| Final PDF is fixed and identifiable | The forced release build has 47 pages and SHA-256 `d6fce90196a8a4e10799dec1ee20962936855b8f47226782da22f387293e08a4`. | pass |
| Every page was visually inspected | All 47 pages were rasterised into 47 page images and eight contact sheets. The contact sheets and targeted full pages containing dense methodology, source rules, builder/fold rules, BIR rules, appendix tables, the appendix/reference boundary, and the bibliography were inspected. After the forced release build, all 47 pages were rasterised again at the inspection resolution and were pixel-identical to the inspected images. No clipping, overlap, broken rule, or unreadable float was found. | pass |
| Pipeline survives grayscale | Normal nodes, double-border checking nodes, and dashed SIMD nodes remain distinguishable without colour; the caption identifies line styles rather than colours. | pass |
| Title and metadata are review-safe | “AOT-Wasm” is kept unbroken in the title; explicit plain-text PDF title and `Anonymous Author(s)` metadata are set; anonymous review mode remains enabled. | pass |
| Citations and corpus evidence remain traceable | The 30 supplied PDFs remain inventoried in `literature-matrix.md`; external additions retain recorded gap-closure reasons. All cited keys resolve in the clean build. | pass |

## Formal and scientific audit

| Criterion | Fresh evidence | Status |
|---|---|---|
| Claim status is accurate | Only certificate soundness, source termination, source determinism modulo rooted fresh-object isomorphism, and finite capacity instantiation are stated as results proved in the paper. Type/size, resource soundness, simulations, address safety, fault exclusion, end-to-end preservation, target envelopes, and SIMD equivalence are indexed Proof Obligations. | pass |
| Source calculus is self-contained | The core and Appendix A define lexical categories, declarations, syntax, types, values, environments, stores, rooted equivalence, results/errors, primitive behavior, typing, size/count certificates, evaluation auxiliaries, event rows, static equations, and layout admissibility. | pass |
| Count acceptance has a checkable trust boundary | A finite count/constraint language, exact/upper meanings, no-wrap requirements, deterministic certificate judgment, and conservative rejection are stated. Certificate generation may be untrusted; acceptance depends on checking the finite derivation. | pass |
| Floating behavior is functional at source level | Every NaN-producing source `f64` primitive returns canonical word `0x7ff8000000000000`; non-NaN scalar bits are preserved. Target observation quotients NaN encodings, and the Wasm/C++ oracle obligations use the same convention. | pass |
| Dynamic and static resource models are not confused with latency | The source event vector and peak-live model are defined independently of instructions, caches, cycles, or time. Calibration and target-envelope claims remain empirical or open formal work. | pass |
| BIR and lowering objects are explicit | Appendix B defines BIR syntax, capabilities, machine states, transitions, validation, liveness/slot-colouring certificates, a no-reuse fallback, source-to-BIR graph constructors, and BIR-to-Wasm constructors. The corresponding correctness arguments remain Proof Obligations. | pass |
| Failure and memory boundaries are explicit | Declared source errors, ABI invalidity, Wasm traps, target exhaustion, host failure, backend miscompilation, and hardware/OS faults are distinguished. ABI input/output, aligned frames, caller-owned result storage, runtime reserve, and engine stack are not double counted. | pass |
| End-to-end preservation is not overstated | The observation relation uses the NaN quotient and the composed preservation statement is conditional on source/BIR, BIR/Wasm, memory, address, control, numeric, and no-fault obligations. | pass |

## Experimental and hand-off audit

| Criterion | Fresh evidence | Status |
|---|---|---|
| Primary estimand is exact | The manuscript fixes run medians, condition-specific process medians of run medians, paired log ratios, equal-session aggregation, and the geometric mean of paired process-median ratios; it expressly excludes a pooled-median ratio and an invocation-level median of ratios. | pass |
| Uncertainty and sample planning are reproducible | A max-standardised hierarchical bootstrap, separate Holm treatment for secondary null tests, invalid-bootstrap fallback, claims-excluded pilot, simulation grid, precision threshold, tie-break, seeds, and unresolved outcome are specified without pilot estimates. | pass |
| Kernels are frozen at specification level | K1, K2, and K3 have mathematical inputs, finite domains/strata, size families, evaluation order, equality rule, edge cases, cost or branch instrumentation, and fixed cross-implementation semantics. | pass |
| SIMD is a separate ablation | K1 uses fixed two-lane cross-contract batching with packing/unpacking and remainder accounting; batch, amortised per-contract, throughput, and scalar single-contract boundaries are distinct. K2 fixes lane/reduction behavior; SIMD is excluded from the main scalar comparison. | pass |
| Implementation hand-off matches the paper | `EXPERIMENT_IMPLEMENTATION_SPEC.md` carries the count certificates, NaN convention, BIR/ABI/failure/liveness obligations, memory categories, exact estimand and pilot plan, kernels, SIMD boundary, traceability, and unresolved decision table. It contains no production code. | pass |
| Results-dependent prose is restrained | Results, Discussion, Threats to Validity, and Conclusion are concise journal-style stubs. No measurement, speedup, latency distribution, confidence interval, or empirical conclusion is invented. | pass |

## Residual-search and scope audit

The required residual-term search over active publication and hand-off sources found no occurrence of `definition 6.1`, `definition 8.`, `specified completely`, `Target Theorem`, `Target Lemma`, `TODO`, `TBD`, `RESULT REQUIRED`, or `placeholder`. The bare-`cdot` search found no manuscript/specification defect; the only remaining occurrences are descriptions of the repaired defect in audit notes. Broader claim-word hits were inspected: they refer to cited prior work, the four completed paper proofs, a finite exhaustive table, or explicitly open Proof Obligations.

Historical `revision-plan.md` and `revision-report.md` retain superseded wording as provenance, and `final-formal-audit.md` quotes the requested defect terms in its pre-edit ledger. Neither is publication text or the authoritative current status; this audit, `proof-obligations.md`, and `final-revision-report.md` are authoritative.

Repository content remains within the writing-only boundary: supplied literature, LaTeX/BibTeX/TikZ/Markdown sources, and LaTeX build artefacts. No compiler, runtime, benchmark, financial-kernel implementation, executable pseudocode, experiment, or empirical result was created.

## Intentionally open work

The open items are the indexed obligations in `proof-obligations.md`: source normalisation; type, size, substitution, and liveness; primitive/error/fold/builder/call/resource bounds; BIR validation, addresses, source-to-BIR and BIR-to-Wasm simulations, memory/control/numeric correspondence, target fault exclusion, end-to-end semantics preservation, target-event envelopes, and SIMD equivalence. Exact runtime/compiler/validator versions, host controls, the practical-equivalence band, and venue/template remain pre-implementation or author freeze decisions. These boundaries are explicit and do not count as completed proofs or empirical findings.
