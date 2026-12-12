# Corpus-derived style guide

## Structural conventions

- Open with a concrete problem, delimit the technical obstacle, and state contributions near the end of the introduction. The programming-languages papers commonly use dense technical sections followed by evaluation, related work, limitations, and conclusion.
- Introduce syntax and judgments before formal statements. Give prose intuition immediately after important rules. Use an ordinary theorem/lemma heading only with a closed paper proof; otherwise use an explicitly indexed `Proof Obligation` heading.
- Several corpus papers identify unverified passes, incomplete mechanisations, or future formalisation. Follow that status discipline directly rather than creating theorem-like labels for intended future results.
- Synthesize related work by technique and guarantee rather than presenting a paper-by-paper catalogue. Comparison dimensions should arise from the research gap.
- In empirical sections, define system configurations, workloads, measurement boundaries, and causal analyses before reporting results. Keep generated-code evidence separate from timing summaries.

## Prose and claims

- Use compact, formal paragraphs with one principal claim each. Prefer “establishes an upper bound under …” to broad adjectives such as “predictable” or “fast.”
- State assumptions locally: evaluation order, overflow, memory representation, host calls, and undefined behaviour are not background details.
- Treat abstract cost, gas, calibrated time, and observed latency as distinct quantities. The resource-analysis corpus repeatedly separates symbolic bounds from hardware effects; the experimental papers show that runtime and code generation materially affect observations.
- Report the trust boundary for any verification claim. Verified compilation papers enumerate parsers, assemblers, linkers, extraction, and backend components that remain trusted.
- Avoid transferring historical WebAssembly performance numbers to a new AOT setting. Prior numbers motivate measurement, not an expected result.

## Formal presentation

- Use a compact metavariable table, a grammar figure/table, and aligned inference rules. Define ordering and algebra for cost vectors before using them.
- State formal quantifiers and admissibility conditions explicitly. An open obligation names the source judgment, rooted dynamic evaluation relation, size environment, target relation, dependencies, and missing cases.
- Use structured proof strategies by induction case. Index missing cases in `proof-obligations.md`; do not use a conventional theorem heading for an unproved result.
- For translation, define state/memory relations before simulation lemmas. Functional equivalence and cost preservation require separate statements.

## Tables, figures, and captions

- Captions should explain the scientific point, not merely name the object. Tables use restrained rules (`booktabs`) and define symbols/abbreviations in notes.
- A conceptual compiler figure should show validation and proof/certificate boundaries, not implementation modules that do not yet exist.
- In grayscale conceptual figures, use double solid borders only for checked artefacts, dashed borders for open proof obligations, and single borders for representations or trusted stages; explain the mapping in the caption.
- Dense `tabularx` prose columns should be ragged-right so spacing does not imply broken words or hide overflow.
- Until data exist, result-dependent sections remain concise journal-style stubs without illustrative numbers, process instructions, or visible editorial markers.

## Experimental reporting

- Predeclare research questions, hypotheses, comparison units, randomisation, invalid-run policy, uncertainty intervals, and multiplicity handling.
- Separate steady-state invocation latency, throughput, instantiation/startup, and compilation time.
- Treat process/run as the replication unit when invocation samples within a process are dependent. Tail quantiles require adequate sample count and a dependence-aware interval method.
- Keep SIMD disabled in the scalar main comparison and introduce it only as a controlled ablation with its own build matrix and contrasts.
