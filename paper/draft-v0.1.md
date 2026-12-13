# CIR-02 — Compositional Semantic Primitives

**Working manuscript v0.1 · 2026-12-13**  
**Claim:** CIR-02-C001, proposed. **Empirical results:** not yet available. **Not peer reviewed.**

## Abstract

This proposal asks whether a fixed compositional primitive model can represent heterogeneous managed objects without changing the core model. It frames representation coverage, mapping loss, unsupported cases, and counterexamples as measurable outcomes. The present repository state defines the question and comparison intent but does not yet supply a frozen corpus, mapping protocol, or empirical result set. Accordingly, this manuscript reports a research design and open decisions, not a demonstration of expressiveness.

## Research question

Can a fixed compositional primitive model represent heterogeneous managed objects without changing the core model?

The falsifiable scope is whether diverse objects can be mapped to a fixed primitive vocabulary while preserving the distinctions needed by their source semantics. Unsupported, ambiguous, lossy, and not-yet-implemented mappings must be counted separately.

## Proposed method

The current research record proposes comparing expressiveness, mapping loss, and counterexamples across providers. Candidate source domains and standards are listed only as prior-art search seeds (YANG 1.1, NACM, CUE, and Kubernetes server-side apply); this is not a verified bibliography or a selected benchmark corpus.

Before measurement, a protocol should specify:
- inclusion criteria and a version-pinned corpus of source objects;
- independent mapping procedure and adjudication rules;
- representation of unsupported, ambiguous, lossy, and unimplemented cases;
- measures for coverage and semantic information loss;
- negative controls and counterexamples;
- treatment of provider-specific extensions and version drift.

## Evidence available

The repository records CIR-02-C001 as proposed with empty evidence and review references. The repository's validation gate checks local record structure and integrity; it is not evidence that the research claim is true. No empirical comparison or independent review is reported in this draft.

## Limitations and next work

The research question is broad until the corpus, unit of analysis, and loss metric are preregistered. The listed standards are search seeds, not proof of novelty or prior-art coverage. The next step is a protocol and corpus proposal, followed by critical review before mapping results are inspected.


## Source-survey addendum (v0.2 · 2026-12-13)

### Existing CIC model and implementation evidence

The [CIC primitives source repository at commit 411ce80](https://github.com/CentralInfraCore/cic-primitives/blob/411ce8070445b8ed16c7e62dfd216d5e2ebf13ad/README.md) defines eight atomic primitives and five aggregate primitives, with a stated schema-validation and signed-release workflow. The [registry's pinned v0.2.0 bundle documentation](https://github.com/CentralInfraCore/cic-schema-registry/blob/bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2/general/primitives/cic-primitives/README.md) describes the primitive grammar as a jointly versioned release and explicitly records placeholder/concept slots and registry-resolution limitations. This is evidence that a concrete model and release artifact exist; it is not evidence that the model covers a representative external corpus or preserves all source-domain distinctions.

The local CIC object-model checkout is explicitly marked as a rejected direction in its inspected commit, so its implementation history is contextual evidence, not the current model's acceptance or a benchmark result. No corpus-wide mapping evaluation has been established by this survey.

### Initial related work (technical references; not a systematic review)

The comparison should distinguish CIC's claimed compositional vocabulary from established schema and configuration systems. [YANG 1.1 (RFC 7950)](https://datatracker.ietf.org/doc/html/rfc7950) defines configuration, state, RPC, and notification data modeling. [CUE's constraint-based configuration model](https://cuelang.org/docs/introduction/) is a relevant alternative for composing and validating constraints. [Kubernetes Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/) tracks field managers and ownership during declarative updates. These are standards/platform contracts, not interchangeable research benchmarks; their constructs need an explicit, version-pinned mapping protocol before comparison.

This is an initial source map only. Corpus selection, semantic-loss criteria, counterexamples, and systematic prior-art coverage remain open. No expressiveness or novelty conclusion is drawn from the existence of the CIC schemas.


## v0.3 — Implementation-level mechanism analysis

### Model and validation path

At pinned CIC Primitives revision `411ce8070445b8ed16c7e62dfd216d5e2ebf13ad`, the repository defines eight atomic primitives—Shape, Role, Behavior, Contract, Address, Identity, Event, and Access—and five aggregate primitives, including ManagedEntity, ConfigSurface, StateSurface, OperationSurface, and PolicySurface. Aggregate slots carry constraints such as sealed, required, and defaulted; domain examples are compositions of these declarations rather than the source vocabulary. The repository's [pinned README and status inventory](https://github.com/CentralInfraCore/cic-primitives/blob/411ce8070445b8ed16c7e62dfd216d5e2ebf13ad/README.md) identify the schema index and compiler as the validation path.

The intended data path is:

`atomic/aggregate YAML declarations → schemas/index.yaml → compiler validation → release bundle → digest/signature verification`.

A release bundle embeds the primitive specifications and records build/provenance digests; verification checks the bundle and its signature chain against a supplied trust root. This is a package-integrity mechanism for the declared model. It is not a domain-object generator: the repository explicitly marks schema/API/runtime code generation and complete semantic type checking as unimplemented. The distinction matters for the research question. A schema vocabulary can be stable and compositionally validated while a mapping into an external object's operational semantics remains incomplete.

### What can be tested from the existing engineering work

The current repository supports source-grounded questions about schema-level coverage: whether a target can be expressed using the fixed atoms and aggregate slots, which constraints are accepted by the compiler, and whether release verification detects modified bytes or an untrusted signing chain. It does not yet supply a frozen, representative external-object corpus or a validated semantic-loss metric. The Kubernetes Pod example is an implementation fixture, not evidence of broad coverage.

The v0.3 study framing therefore separates three levels:

1. **Syntactic acceptance:** the document conforms to the pinned schema and compiler rules.
2. **Compositional representation:** the external object's fields and relations map to fixed primitives and aggregate slots without changing the core vocabulary.
3. **Semantic adequacy:** the mapped model preserves the behavior, constraints, and distinctions needed for the target use.

Only the first level is directly supported by the current validation gate. The second can be investigated with an explicitly sampled mapping corpus. The third requires domain-specific ground truth and counterexamples; it cannot be inferred from schema validity or a signed release.

### Limits and falsification targets

A mapping that requires a new atom or silently drops a target distinction is a counterexample to the fixed-vocabulary claim under the predeclared mapping rules. A mapping that validates but changes behavior is a semantic-loss counterexample. Conversely, successful mappings of a small hand-selected corpus establish only those examples. Future evaluation must report unsupported cases and mapping decisions, retain raw source objects and schema revisions, and distinguish compiler acceptance from semantic equivalence. No corpus experiment or claim promotion is reported here; CIR-02-C001 remains proposed.
