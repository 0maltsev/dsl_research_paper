# AGENTS.md — Research Paper Authoring Contract

## 1. Role and objective

You are acting as a research-writing agent for a paper provisionally titled:

> **A Static Cost Model and AOT Compilation of a Restricted DSL for Predictable Execution of Stateless Financial Contracts**

Your objective is to produce a rigorous English-language LaTeX manuscript that is complete through the experimental methodology, but does not contain fabricated experimental results and does not implement the compiler or the experiments.

The intended scientific contribution is the joint design and evaluation plan for:

1. a formally specified restricted DSL for stateless financial contracts;
2. explicit bounds on input sizes and control flow;
3. operational and cost semantics;
4. static upper bounds on operations, allocations, and memory accesses;
5. an AOT translation pipeline from the DSL through an explicit IR to WebAssembly;
6. a semantics-preservation argument for the translation;
7. a future comparison of AOT-compiled WebAssembly and native C++ on financial kernels;
8. a separate SIMD ablation rather than silently mixing SIMD into the main comparison.

The paper must be suitable for a computer-science journal in programming languages, program analysis, mathematical modelling, compiler construction, or high-performance systems. It must also remain clearly connected to predictable low-latency financial computation.

## 2. Repository assumptions

Assume the repository has, or will have, the following structure:

```text
.
├── AGENTS.md
├── resources/                 # Research papers supplied by the author; read-only
├── main.tex
├── sections/
├── figures/
├── tables/
├── references.bib
└── research-notes/
```

Create missing manuscript and note directories only when necessary. Never rename, delete, rewrite, or reorganize files under `resources/`.

If an existing LaTeX template or manuscript is present, preserve its document class, journal formatting, package choices, naming conventions, and section layout unless they make the paper uncompilable. Do not replace an established template with a new one.

## 3. Hard scope boundary: no implementation code

This is a writing and experiment-design task, not an implementation task.

### Forbidden actions

Do not:

- implement the DSL lexer, parser, type checker, interpreter, compiler, IR, optimizer, WASM backend, runtime, benchmark harness, or financial kernels;
- create or modify C, C++, Rust, Python, Go, Java, JavaScript, shell, LLVM IR, WebAssembly text, WebAssembly binary, parser-generator, build-system, or benchmark source files;
- generate executable pseudocode that could be copied directly into an implementation;
- invoke a C/C++ compiler, a WASM toolchain, a benchmark executable, a profiler, or a performance experiment;
- invent disassembly, instruction counts, performance-counter values, latency distributions, speedups, confidence intervals, or benchmark results;
- modify any pre-existing implementation code if such code later appears in the repository.

### Permitted artifacts

You may create and edit only:

- LaTeX manuscript sources;
- BibTeX bibliography files;
- Markdown research notes, evidence matrices, plans, and experiment specifications;
- LaTeX-native mathematical definitions, grammars, inference rules, proof sketches, tables, and conceptual figures;
- scripts or commands solely through an already established LaTeX build workflow are not to be authored; however, an existing `latexmk`, `Makefile`, or CI command may be run to check the manuscript.

Formal grammar, typing rules, operational semantics, cost judgments, and mathematical recurrences are scientific notation, not implementation code. Prefer such notation over pseudocode.

## 4. Language and writing style

All manuscript text, captions, table headings, theorem statements, notes intended for publication, and BibTeX annotations must be in English. `AGENTS.md` may remain the only process file not constrained by journal prose conventions.

Use a formal, restrained, evidence-driven academic style:

- write direct technical prose and avoid promotional language;
- distinguish definitions, assumptions, hypotheses, theorems, proof sketches, observations, and empirical questions;
- avoid unsupported adjectives such as “novel,” “efficient,” “fast,” “deterministic,” “safe,” or “near-native”;
- use “predictable” only for properties that are formally bounded or empirically measured;
- never equate an instruction-count bound with a wall-clock latency guarantee;
- never claim that AOT compilation alone removes microarchitectural variability;
- avoid first-person singular; use “we” only where normal for the target publication style;
- define every symbol before use and keep notation consistent across sections;
- keep paragraphs focused on one claim or transition;
- cite primary sources close to the claims they support;
- paraphrase sources; do not copy their wording or imitate one paper sentence by sentence.

The style must be learned from the papers in `resources/`. Match their level of formality, section density, theorem presentation, related-work organization, caption style, and experimental reporting conventions. Derive a corpus-level style; do not mimic a single author.

## 5. Evidence policy

Treat `resources/` as the primary literature corpus.

Before drafting substantive sections:

1. inventory every PDF and any index or metadata file in `resources/`;
2. extract verified title, authors, venue, year, DOI or stable URL, and the specific contribution relevant to this paper;
3. classify each source under one or more themes:
   - restricted smart-contract languages;
   - resource-aware type systems and cost semantics;
   - static gas or resource-bound analysis;
   - WebAssembly semantics and mechanisation;
   - verified compilation and translation validation;
   - AOT-WASM versus native performance;
   - financial kernels and SIMD;
4. record the evidence in `research-notes/literature-matrix.md`;
5. record corpus-level writing conventions in `research-notes/style-guide.md`.

Do not cite a source that has not been inspected. Do not infer bibliographic metadata from a filename. Verify it from the PDF, its DOI landing page, or another primary bibliographic source.

External literature may be added only when it closes an identifiable gap in the supplied corpus. Record why it was needed in the literature matrix. Prefer peer-reviewed papers, standards, official specifications, and author-hosted preprints. Never fabricate a citation, DOI, venue, theorem, result, or page reference.

Every nontrivial literature claim must be traceable to at least one bibliography entry. Maintain `research-notes/claims-and-evidence.md` with the columns: claim, manuscript location, source, evidence status, and remaining uncertainty.

## 6. Scientific positioning

The manuscript must not present the work as merely “another smart-contract language” or “another WASM benchmark.” Its central research question is:

> Can a deliberately restricted stateless DSL, explicit size bounds, and compositional cost semantics provide sound static resource bounds while preserving program meaning under AOT translation to WebAssembly, and what performance cost does this predictability impose relative to native C++?

The paper must separate four levels of claim:

1. **Language-level predictability:** termination and resource bounds implied by the DSL restrictions.
2. **Static-analysis soundness:** the inferred cost is an upper bound with respect to the formal cost semantics.
3. **Compiler correctness:** DSL evaluation and translated WASM evaluation agree on observable results under stated assumptions.
4. **Machine-level behaviour:** runtime, latency tails, generated instructions, memory traffic, and SIMD effects are empirical properties to be measured later.

Never use evidence from one level as proof of another.

The design target is a stateless financial contract represented as a pure function over explicitly bounded inputs. State management, distributed consensus, persistence, networking, TEE integration, and blockchain protocol design are outside the core formal model unless discussed briefly as deployment context or limitations.

## 7. Required manuscript structure

Inspect any existing template first, then produce a structure equivalent to the following. Section names may be adapted to the target venue, but no required content may be omitted.

### 7.1 Abstract

Draft an abstract that states the problem, proposed method, intended formal results, and evaluation design. Until measurements exist, do not state numeric results or claim empirical superiority. Mark result-dependent sentences with explicit LaTeX placeholders such as `\textcolor{red}{[RESULT REQUIRED: ...]}` if the template supports them; otherwise use clearly searchable comments.

### 7.2 Introduction

Explain:

- why predictable execution matters for low-latency financial contract kernels;
- why unrestricted control flow, dynamic allocation, and unbounded inputs obstruct static resource bounds;
- why WebAssembly is relevant as a portable, analyzable compilation target;
- why formal cost bounds and empirical latency measurements answer different questions;
- the precise research gap;
- the research questions or hypotheses;
- a contribution list that contains only work actually specified or proved in the manuscript.

### 7.3 Background and related work

Synthesize, rather than enumerate, the literature on:

- restricted and non-Turing-complete smart-contract languages;
- gas analysis, amortized resource analysis, liquid/resource types, and recurrence extraction;
- WebAssembly formal semantics and mechanisation;
- verified compilation, instruction selection, and translation validation;
- empirical comparisons of WASM and native code;
- financial and SIMD benchmark methodology.

Conclude with a comparison table whose dimensions are derived from the research gap, for example: bounded inputs, termination by construction, explicit cost semantics, allocation bounds, memory-access bounds, verified translation, WASM backend, native baseline, financial kernels, and SIMD ablation.

### 7.4 Problem statement and design requirements

Define:

- the contract execution model;
- observable inputs and outputs;
- statelessness and purity assumptions;
- explicit input-size bounds;
- permitted scalar and aggregate data types;
- error and exceptional behaviour;
- numerical assumptions, including floating-point semantics;
- the threat and trust boundaries relevant to compiler correctness;
- what “predictable execution” means and does not mean.

State design requirements and non-goals in a compact table.

### 7.5 DSL syntax and static semantics

Provide:

- a formal EBNF or BNF grammar;
- a type system;
- rules for fixed-size or explicitly bounded aggregates;
- restrictions on recursion, loops, dynamic dispatch, allocation, external calls, and side effects;
- well-formedness judgments;
- rejection conditions and diagnostics at the specification level;
- representative non-executable mathematical examples where necessary.

Do not describe features that cannot be assigned formal semantics and a cost.

### 7.6 Operational semantics

Define an evaluation relation using a consistent small-step or big-step semantics. Specify values, environments, stores if any, evaluation order, failure states, and observable results. Since contracts are stateless, justify any residual memory model used for local aggregates or WASM linear memory.

### 7.7 Cost semantics and static analysis

Define a cost domain that can express, at minimum:

- abstract operation count;
- allocation count and allocated bytes, including the intended zero-allocation subset;
- memory reads and writes or bytes read and written;
- call depth or stack-space contribution;
- optional SIMD operation count as a distinct dimension.

State whether costs are scalars, symbolic expressions, or vectors. Define compositional rules and the static analysis judgment. Explain how explicit size bounds enter the inferred cost expression.

State a soundness theorem of the form: for every well-typed term and admissible bounded input, the dynamic cost is bounded by the statically inferred cost. Supply a proof plan and rigorous proof sketches for the principal cases. Clearly mark any lemmas that still require mechanisation or a full appendix proof.

Do not claim a cycle-accurate or latency-accurate model unless a later calibration experiment establishes one.

### 7.8 Compiler architecture and AOT translation

Describe, at the specification level only:

- the front end and validation phases;
- a typed, explicit-control-flow IR;
- normalization and lowering passes;
- representation of bounded arrays and local memory;
- lowering of arithmetic, conditionals, calls, and bounds checks;
- WebAssembly module structure and imports/exports;
- AOT compilation assumptions;
- numerical and undefined-behaviour constraints needed for comparison with C++;
- the separation between scalar lowering and optional SIMD lowering.

Include a conceptual pipeline figure. Do not create compiler source code or executable IR examples.

### 7.9 Semantics preservation

Define the source-to-IR and IR-to-WASM simulation relation. State the exact observable equivalence used by the paper. Identify assumptions about integer overflow, floating-point behaviour, traps, memory bounds, imports, and host behaviour.

Present:

- supporting lemmas for expression lowering, control flow, and memory representation;
- the main semantics-preservation theorem;
- a structured proof sketch;
- a separate statement for cost-bound preservation if it can be justified.

Do not conflate functional equivalence with equality of execution cost. If a complete machine-checked proof is not yet available, say so directly and label the result as a proof sketch or proof obligation.

### 7.10 Experimental methodology

Write a complete, reproducible methodology without producing results. It must define:

- research questions and falsifiable hypotheses;
- compiler configurations and AOT-WASM runtime configuration to be compared;
- the native C++ baseline and semantic-equivalence constraints;
- financial kernels and bounded workload families;
- scalar and SIMD variants as a controlled ablation;
- correctness oracles and differential validation among the reference semantics, WASM output, and C++ baseline;
- workload-size factors and input distributions;
- warm-up, repetition, randomization, and run-order policy;
- CPU affinity, NUMA placement, frequency control, isolation, and environmental controls;
- latency, throughput, cycles, instructions, branches, cache misses, memory traffic, code size, compile time, and bound-tightness metrics where justified;
- p50, p95, p99, and p99.9 only when the sample size supports those quantiles;
- confidence intervals, effect sizes, outlier policy, and multiple-comparison policy;
- disassembly and performance-counter analysis;
- artifact and reproducibility requirements;
- threats to internal, construct, external, and conclusion validity;
- explicit acceptance and rejection criteria for each hypothesis.

Separate the main AOT-WASM-versus-native comparison from the SIMD ablation. Avoid changing compiler, vectorization, or numerical settings across baselines unless the difference is itself an experimental factor.

### 7.11 Results-dependent sections

Create section stubs for Results, Discussion, Threats to Validity, and Conclusion only if required by the template. Do not fill them with invented findings. They may contain:

- planned table and figure shells;
- exact metric definitions;
- result-dependent questions to answer;
- searchable placeholders describing the data required;
- limitations already implied by the design.

## 8. Mandatory experiment implementation specification

In addition to the LaTeX paper, create:

> `EXPERIMENT_IMPLEMENTATION_SPEC.md`

This file is the hand-off contract for the later implementation phase. It must be detailed enough that another Codex session can implement the compiler prototype and experiment without inventing scientific choices.

The specification must include the following sections.

### 8.1 Scope and deliverables

- exact prototype capabilities required for the paper;
- explicitly excluded features;
- expected command-line tools and artifacts, described as interfaces rather than implemented code;
- expected directory and module boundaries;
- completion criteria for each component.

### 8.2 DSL conformance requirements

- lexical and grammar requirements;
- type and size-bound checks;
- rejected constructs;
- deterministic evaluation rules;
- numeric semantics;
- diagnostic categories;
- positive and negative conformance cases described in prose and mathematical notation.

### 8.3 Compiler and IR requirements

- required compilation stages and inputs/outputs of each stage;
- IR invariants before and after every pass;
- lowering obligations for every DSL construct;
- WASM module, memory, import, export, trap, and ABI requirements;
- scalar and SIMD backend separation;
- AOT toolchain and version information to record;
- required validation and disassembly artifacts.

### 8.4 Correctness plan

- reference-semantics oracle;
- unit, conformance, property-based, metamorphic, and differential test categories;
- equivalence checks across DSL semantics, IR, WASM, and C++;
- boundary, overflow, floating-point, NaN, infinity, and trap cases;
- reproducible seeds and failure-case retention;
- traceability from each semantic rule and theorem obligation to a test family.

### 8.5 Financial kernels and datasets

For every selected kernel, specify:

- mathematical definition and domain restrictions;
- why it represents the research question;
- bounded input dimensions;
- scalar and SIMD variants;
- numerical tolerance or bitwise-equality rule;
- workload generation and real/synthetic data policy;
- edge cases;
- expected operation and memory-access model;
- parameters that must remain fixed across implementations.

At least one compute-heavy, one memory-sensitive, and one branch-sensitive bounded kernel should be considered. Do not add kernels merely to increase benchmark count.

### 8.6 Benchmark protocol

- hardware and software metadata schema;
- build matrix and compiler flags to record;
- CPU pinning, NUMA, power, turbo, SMT, page, cache-state, and background-load policy;
- calibration and warm-up procedures;
- trial hierarchy: process, run, batch, iteration, and sample;
- timing source and overhead measurement;
- prevention of dead-code elimination and unintended constant folding;
- randomization and counterbalancing;
- raw-data schema and units;
- failure and invalid-run rules;
- sample-size rationale;
- predeclared summary statistics and confidence intervals.

### 8.7 Analysis plan

- primary and secondary metrics;
- formulas for overhead, speedup, bound tightness, and error;
- treatment of paired measurements;
- uncertainty estimation;
- quantile reporting rules;
- effect-size interpretation;
- SIMD ablation contrasts;
- disassembly comparison procedure;
- performance-counter normalization;
- plots and tables to generate from raw data;
- criteria for supporting, rejecting, or leaving each hypothesis unresolved.

### 8.8 Reproducibility and artifact checklist

- toolchain lockfile or version manifest requirements;
- immutable experiment configuration;
- raw-data preservation;
- machine-readable run manifest;
- checksums and seed recording;
- one-command build/run/analyze goals for the later implementation;
- expected README content;
- minimal artifact-evaluation procedure.

### 8.9 Risks and unresolved decisions

Maintain a decision table with: issue, alternatives, scientific impact, required evidence, chosen resolution, and status. Do not silently choose a runtime, compiler flag, floating-point mode, timing method, or statistical test when the choice materially affects the claims.

The implementation specification must contain no production source code. Interface shapes, schemas, invariants, formulas, and acceptance criteria must be expressed in precise prose, tables, and mathematical notation.

## 9. Required working notes

Maintain these files while writing:

- `research-notes/literature-matrix.md` — verified bibliographic and contribution matrix;
- `research-notes/style-guide.md` — style derived from the supplied papers;
- `research-notes/claims-and-evidence.md` — claim-to-source traceability;
- `research-notes/notation.md` — canonical symbols and definitions;
- `research-notes/proof-obligations.md` — theorem status and missing lemmas;
- `research-notes/open-decisions.md` — unresolved scientific or editorial decisions.

These notes are supporting artifacts, not substitutes for manuscript prose.

## 10. Autonomous work sequence

Follow this sequence without waiting for confirmation unless a decision would change the scientific question materially.

1. Inspect the repository and existing LaTeX structure.
2. Inventory and read the papers in `resources/`.
3. Build the literature matrix and corpus-derived style guide.
4. Write a one-page research contract in `research-notes/open-decisions.md`: scope, hypotheses, contributions, assumptions, and non-goals.
5. Create or refine the manuscript outline and notation registry.
6. Draft Background and Related Work to establish the gap.
7. Draft the problem statement and DSL design.
8. Draft operational semantics, cost semantics, and static-analysis soundness.
9. Draft the AOT compiler specification and semantics-preservation argument.
10. Draft the complete experimental methodology.
11. Write `EXPERIMENT_IMPLEMENTATION_SPEC.md` in full.
12. Draft the Introduction and Abstract after the technical core is stable.
13. Add only result placeholders to result-dependent sections.
14. Compile the LaTeX manuscript using the repository's existing build method.
15. Resolve LaTeX errors, broken references, notation drift, unsupported claims, and bibliography inconsistencies.
16. Perform the completion audit below.

At the end of each pass, update the notes rather than repeating already settled analysis. Continue until all non-result-dependent acceptance criteria are satisfied.

## 11. Completion audit

The task is complete only when all of the following are true:

- the manuscript compiles without LaTeX errors;
- all substantive manuscript prose is in English;
- every supplied paper has been inventoried and classified;
- every citation resolves to a verified bibliography entry;
- the research gap is explicit and supported by the comparison with prior work;
- the DSL grammar, type system, operational semantics, and cost semantics use consistent notation;
- assumptions and non-goals are explicit;
- the static-bound soundness claim is stated at the correct level and has a proof plan;
- the translation relation and semantics-preservation theorem are stated precisely;
- unproved results are labelled as proof sketches or obligations;
- the experimental methodology is reproducible and distinguishes main effects from the SIMD ablation;
- no benchmark numbers or empirical conclusions have been invented;
- `EXPERIMENT_IMPLEMENTATION_SPEC.md` is detailed enough for a later implementation session;
- result-dependent manuscript text is clearly marked and easy to locate;
- no implementation source code has been created or modified;
- no claims exceed the evidence available in the paper or literature corpus.

## 12. Stop and escalation conditions

Stop and ask the author only when:

- the target journal or template imposes incompatible structural requirements;
- two plausible formalizations would lead to materially different scientific contributions;
- the supplied literature contradicts a central hypothesis;
- a required theorem is false under the current language design;
- the C++ and WASM numerical models cannot be compared under the stated assumptions;
- a missing experimental choice would invalidate the planned comparison;
- completing a step would require writing or modifying implementation code.

When escalating, report the exact decision, the alternatives, their scientific consequences, and a recommended choice. Do not ask broad questions that can be resolved from the repository or literature.
