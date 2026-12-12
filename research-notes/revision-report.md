# Major scientific revision report

Revision completed: 2026-08-16.

## 1. Files revised

- Manuscript entry and metadata: `main.tex`.
- Publication sections: `sections/00-abstract.tex` through `sections/11-formal-appendix.tex`.
- Conceptual compiler figure: `figures/pipeline.tex`.
- Bibliography: `references.bib`.
- Later implementation hand-off: `EXPERIMENT_IMPLEMENTATION_SPEC.md`.
- Working records: `research-notes/literature-matrix.md`, `style-guide.md`, `claims-and-evidence.md`, `notation.md`, `proof-obligations.md`, `open-decisions.md`, `revision-plan.md`, this report, and `completion-audit.md`.

The 30 supplied PDFs and their index in `DSL_Static_Cost_AOT_Research_Papers/` were not modified.

## 2. Scientific inconsistencies corrected

- Separated contract invocation semantics from the ordinary numerical/decision kernels used inside that boundary.
- Replaced unsupported completion language with an explicit specification-level contribution and four claim levels.
- Made the language expressive for every selected kernel without introducing mutable source arrays.
- Distinguished runtime-length exactness, symbolic upper bounds, capacities, count names, and nested element shapes.
- Distinguished cumulative reservation from live scratch, frame size, ABI regions, and total linear memory.
- Reconciled immutable source stores with target slot reuse through rooted reachability, object death, certified reuse, and a changing memory injection.
- Confined BIR writes to fresh initialisation, private unrelated scratch, or caller output regions.
- Removed SIMD from scalar source cost and placed it in a separate target transformation and ablation.

## 3. DSL and cost-model changes

The core now contains capacity-indexed numeric `fold` and immutable `build` constructs with typing, exact/upper count refinements, size shapes, strict failure, dynamic/static events, footprint recurrences, BIR certificates, Wasm obligations, rejection cases, and test traceability. Array shapes have the form `array(lambda,u,N;element_shape)`. The source event vector is `<o,a,h,p,r_b,w_b,q,d>`; static summaries separate cumulative events `E`, successful returned footprint `L`, and transient peak `P`.

K1 is expressed by a terminal builder and an outer fold whose body builds the next row. The manuscript records row lengths, safe-index inequalities, `n+1` reservations, cumulative `(n+1)R_D`, one/two-row peak storage, closed write/read/test/decision bounds, a conservative primitive bound, and an abstract-operation upper bound.

## 4. Formal-result status

Termination, determinism, type/size preservation, scalar resource soundness, lowering simulations, aggregate representation, bounded control, and observable preservation are labelled as target theorems or target lemmas. Incomplete arguments are titled proof strategies or structured proof plans. No result is described as mechanised or established by testing. The authoritative open list is `proof-obligations.md`.

## 5. Experimental-design changes

- G1/G2 are counterexample-finding correctness gates, reported independently of formal status.
- Matched scalar (MS), production-optimised (PO), and explicit SIMD are three non-pooled matrices.
- RQ3 uses per-family simultaneous ratio decisions; RQ4 is within-kernel; RQ5 uses two speedups and their interaction with disassembly/numerical checks.
- K3 crosses outcome proportion with randomised, maximum-transition, and clustered order while preserving record multisets and marginals.
- The hierarchy now names session, paired process, block, run, batch, iteration/invocation, and sample; at least ten sessions and 40 process pairs are planned.
- p99.9 requires one million invocations, 1,000 nominal upper-tail observations, 200 tail-containing dependence blocks, ten sessions, and interval stability.
- D0--D5 separates harness, boundary, ABI, body, result, and amortised in-module diagnostics without replacing primary per-contract latency.

## 6. Related-work and presentation changes

Five inspected external sources were added for SCUR, Asparagus, embedded Wasm benchmarking, a verified CBPV cost model, and Lumos. The literature matrix records why each closed a corpus gap. Novelty is framed as an integrative technical specification rather than an unprecedented conjunction. Prior published evidence and BoundFin's current status are in separate explicit-status tables. Bibliographic proper names and acronyms are protected. The pipeline was redrawn, floats were constrained, visible result placeholders were disabled, and the title now states specification-level scope.

## 7. Remaining proof obligations

The open obligations are PO-NORM, PO-DET, PO-TERM, PO-TYPE, PO-SIZE, PO-SIZE-SUBST, PO-LIVE, PO-COST-PRIM, PO-COST-ERR, PO-COST-FOLD, PO-COST-BUILD, PO-COST-CALL, PO-COST-SOUND, PO-IR-WF, PO-ADDR, PO-SI-EXPR, PO-MEM, PO-IW-CFG, PO-IW-NUM, PO-SEM-PRES, deferred PO-COST-TRANS, and separate deferred PO-SIMD. Artifact tests are mapped to all of them but cannot discharge them as proofs.

## 8. Unresolved decisions

Before implementation/preregistration, the author must freeze the exact AOT runtime/backend and native compiler versions, host timing source and CPU policy, the practical-equivalence band, and the target venue/template. These choices are recorded with alternatives and scientific effects in `open-decisions.md`; none changes the present formal question.

## 9. Build and audit evidence

The established command

`latexmk -pdf -interaction=nonstopmode -halt-on-error -silent main.tex`

completed with exit status 0. The clean PDF has 38 pages and SHA-256 `f66ad2e509d2d5f6f76a993f473454f4998f4596d95223a7e4284c4aa29d9bde`. The final log has no LaTeX error, undefined citation/reference, multiply defined label, or overfull box. Remaining underfull boxes are confined to deliberately narrow table cells. Raster inspection covered both status tables, the compiler figure, the evidence-decision table, and the complete formal tables.

## 10. Scope confirmation

No compiler, runtime, benchmark, financial-kernel implementation, executable pseudocode, toolchain source, measurement, generated disassembly, performance number, or empirical conclusion was created. Only LaTeX, BibTeX, Markdown, the conceptual TikZ figure, and existing LaTeX build artefacts were modified or generated.
