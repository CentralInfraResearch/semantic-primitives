# CIR-02 — Compositional Semantic Primitives

**Working manuscript v0.6 · 2026-12-13**

**Claim:** CIR-02-C001, proposed. **Mapping/corpus results:** not available; one exploratory single-coder source audit is recorded below. **Not peer reviewed.**

## Abstract

This proposal asks whether a fixed compositional primitive model can represent heterogeneous managed objects without changing the core model. It frames representation coverage, mapping loss, unsupported cases, and counterexamples as measurable outcomes. The repository now contains a review-draft corpus protocol and an exploratory, mapping-independent source audit. Neither the source frame nor the semantic denominator is frozen, and no CIC mapping or corpus measurement has been performed. Accordingly, this manuscript reports a research design and source-audit candidates, not a demonstration of expressiveness.

## Research question

Can a fixed compositional primitive model represent heterogeneous managed objects without changing the core model?

The falsifiable scope is whether diverse objects can be mapped to a fixed primitive vocabulary while preserving the distinctions needed by their source semantics. Unsupported, ambiguous, lossy, and not-yet-implemented mappings must be counted separately.

## Proposed method

The current research record proposes comparing expressiveness, mapping loss, and counterexamples across providers. Candidate source domains and standards are listed as prior-art search seeds (YANG 1.1, NACM, CUE, Kubernetes, and Terraform Plugin Framework); this is not a verified bibliography or a selected benchmark corpus. A separate review-draft protocol defines a pre-mapping source inventory, candidate-frame procedure, outcome codes, and freeze gate. Its existence does not mean those gates have passed.

Before measurement, a protocol should specify:
- inclusion criteria and a version-pinned corpus of source objects;
- independent mapping procedure and adjudication rules;
- representation of unsupported, ambiguous, lossy, and unimplemented cases;
- measures for coverage and semantic information loss;
- negative controls and counterexamples;
- treatment of provider-specific extensions and version drift.

## Evidence available

The repository records CIR-02-C001 as proposed with empty evidence and review references. The repository's validation gate checks local record structure and integrity; it is not evidence that the research claim is true. The source-audit records identify seven initial and five additional source-grounded candidate contrasts across selected YANG, CUE, Kubernetes, and Terraform source slices. A post-hoc overlap check flags a possible nesting between the YANG default-use candidate and its false-condition subcase. These counts describe candidate rows, not distinct adjudicated denominator items. The second pass is single-coder and non-blind: the first inventory had already been read. It is not independent replication or inter-coder agreement.

The provisional denominator rule is to count adjudicated, source-grounded **distinct semantic contrasts** attached to eligible objects in a fully enumerated and frozen source frame. Source files, candidate rows, paired examples, and successful mappings are not denominator units by themselves. Overlapping or nested contrasts require an explicit hierarchy decision before freeze. No numeric denominator is currently justified.

## Limitations and next work

The source frame is limited to cited sections and files, not exhaustive coverage of the named systems. The current candidate list cannot support a numeric denominator, sample-size claim, coverage rate, or prevalence estimate. The next gate is a genuinely independent source inventory, source-frame boundary review, and adjudication of distinct semantic contrasts before the candidate roster, sampling rule, denominator, or corpus is frozen. Only after that freeze may CIC mapping begin. The listed standards and systems remain search seeds, not proof of novelty or prior-art coverage.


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


## v0.4 — Mechanism-level evidence and comparative frame

### A concrete compositional reading

At the pinned CIC Primitives revision, the source model names eight atoms—Shape, Role, Behavior, Contract, Address, Identity, Event, and Access—and five aggregate primitives. The point of the proposed composition is that a domain object is described by reusing declared semantic roles and constrained aggregate slots, rather than introducing a new top-level vocabulary for every provider. The release/index/compiler path validates declarations and packages them into a versioned bundle; the release verifier checks byte integrity and trust-chain inputs. These are inspectable implementation mechanisms, not a result about external-domain coverage.

Consider a Kubernetes workload as a mapping exercise. The target has a structural shape, identities and addresses, desired configuration, observed state, operations, and access constraints. A mapping protocol would have to say which source fields map to which primitive slots, how list identity and defaulting are handled, and what happens to controller-specific semantics that do not fit. “The YAML validates” would establish only syntactic/schema acceptance. It would not establish that the mapping preserves rollout, scheduling, ownership, or authorization behavior. This is a worked analytic example; no Kubernetes corpus item has been adjudicated in the current evidence.

A useful evaluation record for each source object should retain the exact source document and version, target schema bundle digest, primitive mapping, reviewer/adjudication record, and a per-distinction outcome: preserved, transformed with a stated rule, ambiguous, unsupported, or lost. The denominator must be source distinctions identified before mapping, not only the fields that the mapper successfully represented.

### Existing evidence and its limits

| Existing artifact | Directly observable property | Open empirical question |
| --- | --- | --- |
| Atomic and aggregate schema declarations | Vocabulary and slot constraints at the pinned revision | Whether independent mappers can use the vocabulary consistently |
| Compiler and release verification path | Accepted/rejected declarations and packaged release integrity | Whether the model covers representative external objects |
| Kubernetes Pod fixture | One concrete example is expressible in the repository | Whether the example is representative or semantically complete |
| Registry bundle documentation | Release composition and stated placeholder/resolution limits | Whether those limits materially affect domain mapping |

No corpus-wide coverage rate, semantic-loss rate, or inter-mapper agreement has been measured. The model's existence and passing local validation do not establish compositional adequacy.

### Distinguishing neighboring systems

YANG 1.1 is a mature data-modeling language for configuration, state, RPCs, and notifications, with explicit schema constructs and protocol mappings ([RFC 7950](https://datatracker.ietf.org/doc/html/rfc7950)). CUE treats values as constraints in a lattice and combines them through unification; this makes constraint composition and validation central to its semantics ([CUE language specification](https://cuelang.org/docs/reference/spec/)). Kubernetes Server-Side Apply is an API update mechanism that tracks field managers and detects ownership conflicts; it answers an operational collaboration question, not a general cross-domain primitive-coverage question ([Kubernetes documentation](https://kubernetes.io/docs/reference/using-api/server-side-apply/)).

These systems overlap in schema, validation, and declarative configuration, but they are not interchangeable baselines. A fair comparison must freeze a target corpus and compare explicit capabilities: source-schema expressiveness, cross-domain reuse, preservation of operational distinctions, extension behavior, and executable validation. The current source survey does not show that CIC is more expressive or novel than these systems.

### Falsifiable outcomes

A target distinction that cannot be represented under the frozen mapping rules is a coverage failure for that object. A representation that validates but yields a different declared behavior is semantic loss. A mapping that requires a new core primitive is evidence against the “fixed vocabulary” claim for that corpus and rule set. Successful mappings of a small hand-selected set establish only those examples. CIR-02-C001 remains proposed; no corpus result or claim promotion is introduced.

**References:** [CIC Primitives pinned source](https://github.com/CentralInfraCore/cic-primitives/tree/411ce8070445b8ed16c7e62dfd216d5e2ebf13ad); [pinned registry bundle](https://github.com/CentralInfraCore/cic-schema-registry/tree/bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2/general/primitives/cic-primitives); [RFC 7950](https://datatracker.ietf.org/doc/html/rfc7950); [CUE specification](https://cuelang.org/docs/reference/spec/); [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/).


## v0.5 — Mapping-independent source audit (exploratory)

A second source-led pass inspected selected, pinned source slices from four families already named in the corpus work: YANG 1.1 (RFC 7950), CUE, Kubernetes v1.34.0, and Terraform Plugin Framework v1.19.0. It surfaced five additional candidate distinctions for later adjudication: YANG user-controlled versus system-determined list ordering; YANG configuration versus state data; YANG context-dependent `must` constraints; Kubernetes StatefulSet `MaxUnavailable` conditional on a feature gate; and Terraform `Sensitive` display redaction versus `WriteOnly` exclusion from plan/state artifacts. The exact source locations and commit/blob pins are recorded in the [CIR-02-SOURCE-INVENTORY-002 evidence record](https://github.com/CentralInfraResearch/semantic-primitives/blob/222575c8224c63c9ef8844783037c9df56eaf071/experiments/evidence/CIR-02-SOURCE-INVENTORY-002.md).

The pass also checked the original seven candidate rows against their pinned sources. The distinctions were source-supported, with an important granularity issue: the YANG “default in use” candidate and its false-condition subcase may be nested rather than two independent denominator items. The second pass is independent of CIC mapping because no CIC mapping, compiler output, or support status informed candidate identification. It is not a blind or independently coded inventory: the first seven-row list had already been read, and only one coder performed this pass. It therefore cannot be treated as independent replication or inter-coder agreement.

These are source-derived candidate findings, not measurements of CIC coverage or information loss. The four-family source frame remains bounded to selected source slices, not exhaustive. No denominator, sample size, candidate eligibility, criticality, or corpus freeze is established; no CIC mapping was started. A genuinely independent coder and source-frame completeness review remain prerequisites before a freeze. CIR-02-C001 remains proposed, and no loss rate or expressiveness conclusion is reported.

## v0.6 revision note

Clarifies the distinction between the exploratory source-audit candidates and the not-yet-started CIC mapping/corpus evaluation. The source frame and denominator remain unfrozen; no claim promotion occurred.
