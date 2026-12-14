# Compositional Semantic Primitives for Heterogeneous Infrastructure Models

**Working manuscript v0.13 · 2026-12-14**  
**Research claim:** CIR-02-C001, proposed  
**Confirmatory result:** none  
**Review status:** draft; not peer reviewed

## Abstract

This study asks whether a fixed compositional vocabulary of semantic primitives can represent heterogeneous infrastructure objects while preserving distinctions that matter in their source domains. The proposed evaluation separates three outcomes that are often conflated: whether the model can represent a distinction, whether the pinned implementation can process it, and whether a mapping preserves its source-defined consequences. Existing CIC artifacts establish that a concrete primitive model, schema-validation path, and signed release workflow exist. They do not establish coverage of a representative external corpus or semantic adequacy.

An exploratory source audit identified twelve candidate rows across selected YANG, CUE, Kubernetes, and Terraform Plugin Framework source slices. The audit was mapping-independent, but single-coder and non-blind: the first seven candidates had already been read before the second pass. Several candidates overlap, including a YANG default-use case and its conditional subcase. The rows are therefore not a denominator. The source frame and corpus remain unfrozen; no CIC mapping, corpus measurement, semantic-loss estimate, or confirmatory result exists. CIR-02-C001 remains proposed.

## 1. Introduction and research question

Infrastructure systems describe objects, constraints, state, operations, identity, and access through different schemas and operational contracts. A compositional primitive model attempts to describe such objects by reusing a fixed vocabulary and combining its elements, rather than adding a new core primitive for each provider or domain.

The research question is:

> Can a fixed compositional primitive model represent heterogeneous infrastructure objects without changing its core vocabulary, while preserving source-defined semantic distinctions?

The question is falsifiable only if representation and preservation are judged against source semantics established independently of the CIC mapping. A distinction that requires a new primitive, is omitted, or is mapped to a different consequence may count against the claim under a frozen mapping rule. Conversely, a valid schema or successful mapping of a hand-selected example is not evidence of broad coverage.

The current claim record, CIR-02-C001, remains proposed and references CIR-02-E001 as contextual historical evidence; it has no review reference. The repository integrity validator checks record structure and consistency; it does not establish the truth of the research claim.

## 2. Related work

This manuscript is an initial technical comparison, not a systematic literature review or a novelty claim. YANG 1.1 (RFC 7950) defines configuration and state data, RPCs, notifications, ordering, defaults, and constraints. CUE provides a constraint-based language in which values are combined through unification, with defined behavior for defaults, field constraints, and closed structs. Kubernetes Server-Side Apply manages declarative field ownership and conflicts during API updates. Terraform Plugin Framework schemas distinguish attribute roles and plan behavior, including Sensitive, WriteOnly, null, and unknown values.

These systems overlap with the research topic in schema, validation, constraints, and declarative configuration, but they are not interchangeable benchmarks. YANG is a data-modeling standard; CUE defines constraint composition; Server-Side Apply addresses update ownership; and Terraform's framework specifies provider-facing schema and planning behavior. A comparison requires an explicit, version-pinned corpus and source-grounded mapping rules. The present source survey does not show that CIC is more expressive or novel than any of these systems. NACM remains a prior-art search seed; it is not part of the four-family source audit reported here.

### Existing cross-domain and formal configuration models

The proposed novelty is not a general infrastructure model, a model-to-IaC translation, or the first formal analysis of configuration workflows. DOML explicitly provides a technology-independent, layered DevOps modeling language and mappings toward existing IaC technologies (Chiari et al., *Information Systems* 125, 2024, [DOI 10.1016/j.is.2024.102422](https://doi.org/10.1016/j.is.2024.102422); [publisher full-text record](https://repositum.tuwien.at/bitstream/20.500.12708/203669/1/Chiari-2024-Information%20Systems-vor.pdf)). Shambaugh, Weiss, and Guha’s *Rehearsal* gives Puppet a formal semantics and uses determinacy analysis and SMT-based checks to find configuration problems; it is a direct counterexample to any broad claim that declarative infrastructure configurations have not been formally analyzed (PLDI 2016, [paper](https://arxiv.org/abs/1509.05100)).

Khebbeb, Merle, and Salaün transform TOSCA workflows to BPMN and automatically analyze functional, architectural, and execution-time properties on realistic applications (2026, [DOI 10.1002/spe.70065](https://doi.org/10.1002/spe.70065)). The publisher page exposed the abstract, bibliographic record, data-availability statement, and references; the complete article body was not independently retrieved for this review. Their result nevertheless rules out a broad “first automated formal verification of infrastructure workflows” claim. The article reports data available on request, which limits immediate replication from the public record.

These systems differ in language, target semantics, and evaluation object. The candidate CIC question is narrower: on a corpus whose semantic distinctions are defined independently of CIC, can a fixed compositional vocabulary represent them, can the existing toolchain realize them, and does the representation preserve their source-defined consequences at what structural cost? This remains unmeasured. An opaque, unrestricted behavior field could make representability vacuous; the relevant comparison must therefore include compositional constraints and semantic checks, not just successful parsing or declaration counts.


### Gap-closure finding: automated workflow verification is established prior art

The targeted comparison confirms that TOSCA workflow analysis is a close counterexample to broad novelty language. Khebbeb, Merle, and Salaün translate TOSCA workflows to BPMN and automatically analyze functional, architectural, and execution-time properties on realistic applications (2026; comparison based on the publisher abstract and bibliographic record; full text not retrieved, [DOI 10.1002/spe.70065](https://doi.org/10.1002/spe.70065)). The Wiley record exposed the abstract, citation, references, and a data-availability statement; the complete article body and its data were not retrieved here. The work therefore rules out “first automated formal verification of infrastructure workflows,” but it does not answer whether a fixed compositional primitive set preserves a source-defined semantic distinction across independently sampled domains. That remaining question still depends on the independent corpus and explicit mapping rules; no mapping result is reported in this manuscript. Until those exist, the candidate contribution is a proposed measurement framework, not demonstrated representational superiority. The TOSCA study's data-on-request status also means its reported evaluation cannot be independently reconstructed from the public record alone.

## 3. Method and study design

The intended study has three independent outcome dimensions for each source-grounded semantic distinction:

1. **Model representability:** REPRESENTABLE, NOT_REPRESENTABLE, or UNVERIFIABLE.
2. **Implementation realization:** IMPLEMENTED, NOT_IMPLEMENTED, or NOT_ASSESSED. This dimension concerns the pinned compiler, validator, or runtime and must not redefine model-level representability.
3. **Semantic preservation:** PRESERVED, LOSS, UNVERIFIABLE, or NOT_ASSESSABLE, based on whether a mapping retains the source-defined distinction and consequence.

A distinction can be representable by the model yet not implemented by the pinned toolchain. A syntactically valid mapping can still lose semantics. The three outcomes must therefore be reported separately, with an end-to-end operational measure only as a supplement.

For this study, a “fixed primitive set” must be operationally bounded before mapping: the admissible primitive types, slot grammar and constraints, composition operators, extension rules, and the operations by which a mapped model can be validated or interpreted must all be pinned. Merely storing an arbitrary opaque payload in a broadly typed `Contract` or `Behavior` slot is not sufficient evidence of semantic representation. Such a payload may preserve source bytes, but it does not count as an operationally represented distinction unless the frozen model and evaluator can inspect or enforce the relevant source-defined condition without a case-specific external interpreter. The source audit has not established that the current CIC fields are unrestricted in this way; this is a protocol safeguard, not an implementation finding.

Representability will also be reported with descriptive complexity measures: primitive instances and declarations, composition links, maximum nesting depth, opaque or externally interpreted payload, and case-specific manual steps or code. These are secondary complexity outcomes, not additional denominator units. No complexity threshold is set after seeing mappings; any threshold must be fixed before mapping.

The proposed semantic unit is a distinct, source-backed contrast attached to an eligible, version-pinned object: two states or operations whose source-defined consequences differ. Each record should identify its source location, context, minimal paired cases, expected consequence, dependencies, and mapping-independent criticality rationale. Candidate rows, source files, paired examples, and successful mappings are not denominator units by themselves.

The provisional denominator rule is to count adjudicated distinct semantic contrasts in an exhaustively enumerated and frozen source frame. Proposed conditional measures are: representable items over the full frozen set; implemented items over representable items, with the conditional denominator and all unassessed items also reported; and preserved mappings over assessable mappings, with losses and unverifiable cases reported separately. End-to-end operational coverage is the share of the full set that is representable, implemented, and preserved. A zero denominator is reported as N/A, not zero. No numeric denominator or sample size is currently justified.

Before mapping begins, the study requires a complete source-frame boundary, inclusion and exclusion log, independent source inventories, adjudication of overlaps and granularity, a frozen distinction list, mapping rules, controls, and pinned model and toolchain revisions. The current review-draft protocol describes these gates, but its existence does not mean they have passed. Mapping difficulty or lack of current implementation support must not be used to remove a source-grounded distinction.

## 4. Implementation and source basis

At CIC Primitives commit [411ce8070445b8ed16c7e62dfd216d5e2ebf13ad](https://github.com/CentralInfraCore/cic-primitives/tree/411ce8070445b8ed16c7e62dfd216d5e2ebf13ad), the source repository defines eight atomic primitives—Shape, Role, Behavior, Contract, Address, Identity, Event, and Access—and five aggregate primitives: ManagedEntity, ConfigSurface, StateSurface, OperationSurface, and PolicySurface. Aggregate slots have constraints such as sealed, required, and defaulted. Domain examples compose these declarations.

The documented processing path is:

**atomic/aggregate YAML declarations → schemas/index.yaml → compiler validation → release bundle → digest and signature verification**

The release bundle packages primitive specifications and build/provenance digests; verification checks bundle integrity and the signing chain against a supplied trust root. The [pinned registry bundle documentation at commit bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2](https://github.com/CentralInfraResearch/cic-schema-registry/tree/bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2/general/primitives/cic-primitives) describes the jointly versioned grammar and notes placeholder/concept slots and registry-resolution limits. These mechanisms establish inspectable model and release artifacts. They are not a domain-object generator, and schema/API/runtime code generation and complete semantic type checking are marked unimplemented.

The engineering path can test schema acceptance, declared slot constraints, and release integrity. It cannot by itself establish compositional adequacy. The Kubernetes Pod example is an implementation fixture, not evidence that the object is representative or semantically complete. A local CIC object-model checkout was marked as a rejected direction in the inspected material; that history is context, not evidence that the current model was accepted or benchmarked.

## 5. Results and available evidence

### 5.1 Source-audit candidates

The source frame currently covers selected slices from four families, not exhaustive inventories. The first inventory listed seven candidates; a second source-led pass added five and checked the original list against the pinned sources. The resulting twelve rows are candidate records, not twelve accepted or distinct denominator items.

| Candidate rows | Source-grounded contrast |
|---|---|
| SFD-01 | YANG: an absent leaf versus a default being “in use” under ancestor/case context |
| SFD-02 | YANG: a default under a false when or if-feature condition; potentially nested within SFD-01 |
| SFD-03 | CUE: a default disjunct versus a compatible concrete value supplied through unification |
| SFD-04 | CUE: optional versus required field constraints |
| SFD-05 | CUE: open versus closed structs when an undeclared field is added |
| SFD-06 | Kubernetes: omitted Deployment replicas versus explicit replicas; pinned defaulting code assigns one when the field is nil |
| SFD-07 | Terraform: null versus unknown plan values with UseStateForUnknown; the pinned implementation and table-driven test distinguish prior state, plan, and configuration cases |
| INV2-YANG-01 | YANG: user-controlled list ordering versus system-determined ordering |
| INV2-YANG-02 | YANG: configuration data versus state data |
| INV2-YANG-03 | YANG: context-dependent must constraints over the accessible data tree |
| INV2-K8S-01 | Kubernetes: StatefulSet MaxUnavailable behavior conditional on the feature gate |
| INV2-TF-01 | Terraform: Sensitive CLI redaction versus WriteOnly exclusion from plan/state artifacts |

The second-pass overlap check found direct overlap between the first and second inventories for the listed candidate families, with SFD-02 specifically treated as a possible nested subcase of SFD-01. The inventory preserves the subcase but does not count it independently absent a predeclared hierarchy rule. This is a source-consistency check, not blind agreement or independent replication.

The underlying records are the [pinned source frame and first inventory](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-FRAME-001.md) and the [second source inventory](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-INVENTORY-002.md). They record exact source locations and pins. For example, the audit uses RFC 7950 §§7.5.3, 7.6.1, 7.7.7, and 7.21.1; CUE specification commit 757c35ec29317e5b38f6a78c9c497fecf45d4659, blob 4cd9f65dcc2cee952d5cc4c7912af22b22669c7b; Kubernetes v1.34.0 commit f28b4c9efbca5c5c0af716d9f2d5702667ee8a45, including defaults.go blob 2179d0238443b57d226c0f09510c749918e4e29e and types.go blob 4cf54cc99b6097657fa23ad1d3846b7f58608a05; and Terraform Plugin Framework v1.19.0 commit c7ac25e86333d194946fb5e3fd1114e7d101fc23, including the attribute, plan-modifier, and test blobs cited in the source inventory.

These observations establish source-level candidate contrasts within the cited slices. They do not establish how CIC represents or implements them. Kubernetes feature-gate behavior has not been exercised against an API server; Terraform behavior has not been tested end-to-end. The CUE and Kubernetes tests were not run in this audit, nor was the Terraform framework test suite. Git blob identifiers are Git object IDs (SHA-1), not raw-file SHA-256 digests; the audit did not compute raw-file SHA-256 values.

### 5.2 Existing engineering evidence

The repository includes primitive declarations, an index/compiler validation path, release packaging and signature verification, and a Kubernetes Pod fixture. These support analysis of declared vocabulary, schema constraints, and bundle integrity. They do not supply a frozen external-object corpus, independently adjudicated semantic denominator, semantic-loss oracle, or inter-mapper agreement result.

The initial source frame and second audit therefore provide study inputs rather than confirmatory findings. No CIC mapping has been performed, and no model-representability, implementation-realization, or semantic-preservation rate has been measured.

## Historical evidence integration

Historical domain branches and registry changes document successive modeling choices, rejected provider-specific abstractions, version/path corrections and validator blind spots. Issue #143 reports 109 grammar findings in five files, but its four itemized categories sum to 85 (47 + 27 + 10 + 1). The cited raw pre-fix checker output is not retained in the examined records, so the remaining 24 findings cannot be reconciled. PR #146 later reports fixing all 109 and a post-fix zero-finding run; that does not recover the original category breakdown. We therefore treat 109 as a reported total and 85 as the auditable itemized subtotal, not as interchangeable counts. A separate mapping-applier suite detected 14 seeded defects in selected fixtures. These results characterize a bounded grammar-validation episode and selected mapping controls; they do not establish semantic preservation or a corpus-wide denominator. The count reconciliation and its pinned sources are recorded in [the evidence note](../experiments/evidence/CIR-02-REGISTRY-109-85-RECONCILIATION-001.md).

The item-level provenance, scope, relation, source revision, deduplication family and limitations are recorded in [the historical evidence dossier](../artifacts/CIR-02-E001-dossier.json). The dossier is an evidence index, not a substitute for the pinned upstream records. Raw upstream SHA-256 values not available in this pass remain marked UNKNOWN.

## 6. Discussion

The principal methodological risk is circularity: deriving the semantic denominator from whatever the current CIC vocabulary happens to express would make the model define its own test. The source audit avoids that specific dependence by identifying candidate contrasts from external source material before mapping. However, the second inventory is non-blind and single-coder; the first seven-row inventory had already been read. It cannot satisfy the protocol’s two-independent-inventory gate.

The source frame also remains bounded to selected files and specification sections. It is not exhaustive for YANG, CUE, Kubernetes, or Terraform Plugin Framework, and the four families are not a representative sample of all infrastructure semantics. The twelve candidate rows cannot support a numeric denominator, prevalence estimate, coverage rate, or semantic-loss rate. A genuinely independent inventory, source-frame boundary review, and explicit overlap adjudication remain necessary. The second inventory was mapping-independent but not blind or independently coded; agreement after exposure to the first list cannot substitute for a second coder. Mapping remains blocked until that gate is met. The study also has not yet frozen a complexity metric or shown whether apparently broad slots can be operationally interpreted without opaque, case-specific semantics. The current provisional denominator proposal is a design choice for review, not a frozen rule.

The existing CIC implementation should be evaluated at distinct levels. Schema acceptance demonstrates conformance to the pinned schema and compiler rules. Compositional representation asks whether source fields and relationships can be expressed with the fixed atoms and aggregate slots. Semantic adequacy asks whether the mapping preserves behavior, constraints, defaults, ordering, state/configuration distinctions, and other source consequences. A signed release verifies the integrity and provenance of a model artifact; it does not establish semantic adequacy.

A Kubernetes workload illustrates the difference. Its structural shape, identity and address, desired configuration, observed state, operations, and access constraints may be assignable to primitive slots. A valid YAML document would show only syntactic acceptance. A defensible mapping must also account for list identity, defaulting, rollout, scheduling, ownership, authorization, and controller-specific behavior. No Kubernetes corpus item has been adjudicated in this study.

## 7. Limitations

This is an exploratory source audit and implementation analysis, not a completed empirical evaluation or systematic prior-art review. The source frame is incomplete and unfrozen; the candidate list is single-coder and non-blind; overlaps and granularity are not fully adjudicated; and no CIC mappings or corpus measurements exist. No coverage, expressiveness, semantic-loss, prevalence, or superiority claim is supported.

The external source review did not execute the CUE, Kubernetes, or Terraform test suites, and did not run a Kubernetes API server or Terraform provider end-to-end. Source comments, normative text, and pinned code support candidate identification only within their stated scope. The local rejected object-model direction is contextual evidence, not a pinned comparative result. The current repository integrity checks validate records and artifacts, not the research claim. Independent source coding, corpus freeze, ground-truth rules, and mapping adjudication are all still required.

## 8. Conclusion

CIC Primitives provides a concrete compositional vocabulary and an inspectable schema-validation and signed-release path. The exploratory audit identifies source-grounded semantic contrasts that a future evaluation could test, while also showing why candidate rows cannot be treated as a denominator. The present evidence does not establish that the model covers heterogeneous infrastructure objects or preserves their source semantics. CIR-02-C001 remains proposed, with no confirmatory result. The next valid empirical step is to complete and independently review the source frame and semantic inventory before freezing a corpus or beginning CIC mapping.

## Reproducibility

The historical model and validation observations are tied to the source revisions listed in the CIR-02 evidence dossier. The current pinned primitive model contains eight atoms and five aggregate forms. The historical grammar issue reports 109 findings in five registry files, while its four itemized categories total 85; the raw pre-fix checker output is unavailable and the 24-item difference remains unresolved. PR #146 reports a later zero-finding run after fixes, which does not reconcile the original total. Neither count is a set of independent semantic contrasts. The 14 seeded mapping defects belong to nine fixture cases and are test controls, not an independently sampled ground-truth corpus. Domain-repository copies are version history, not independent replications.

The second source inventory was exploratory, single-coder, non-blind, and not frozen before mapping. Raw upstream byte digests are unavailable for some records and remain UNKNOWN. The dossier's source links and record identifiers enable inspection, but do not by themselves reproduce the historical development decisions or establish external semantic coverage. No corpus mapping or confirmatory measurement is reported.

The machine-readable reconciliation is included at [CIR-02-109-85-reconciliation.json](supplementary/CIR-02-109-85-reconciliation.json). It records 109 as the issue-reported total, 85 as the auditable itemized subtotal, and 24 as unresolved because the original checker output is unavailable. The later reported zero-finding check does not replace that missing output.

## Supplementary Artifacts

The supplementary package should be read with the machine-readable `CIR-02-E001` evidence dossier and the pinned upstream records it identifies. It includes the source-frame candidate list, rejected provider-specific direction, registry/schema history, validator blind spots and corrections, and seeded fixture controls. Each item must retain its source revision, relation to the narrow historical case-study claim, and deduplication family. Raw upstream SHA-256 values not present in the pinned source remain UNKNOWN; this package must not be interpreted as a frozen corpus or a coverage dataset.

## References

1. CentralInfraCore, [CIC Primitives source at commit 411ce8070445b8ed16c7e62dfd216d5e2ebf13ad](https://github.com/CentralInfraCore/cic-primitives/tree/411ce8070445b8ed16c7e62dfd216d5e2ebf13ad).
2. CentralInfraCore, [CIC Primitives registry bundle documentation at commit bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2](https://github.com/CentralInfraResearch/cic-schema-registry/tree/bc8759637ca89f15dd69f60ce1a236ea6ea9bfe2/general/primitives/cic-primitives).
3. IETF, [YANG 1.1, RFC 7950](https://www.rfc-editor.org/rfc/rfc7950.html), especially §§7.5.3, 7.6.1, 7.7.7, and 7.21.1.
4. CUE, [language specification at commit 757c35ec29317e5b38f6a78c9c497fecf45d4659](https://github.com/cue-lang/cue/blob/757c35ec29317e5b38f6a78c9c497fecf45d4659/doc/ref/spec.md); [CUE introduction](https://cuelang.org/docs/introduction/).
5. Kubernetes, [v1.34.0 source at commit f28b4c9efbca5c5c0af716d9f2d5702667ee8a45](https://github.com/kubernetes/kubernetes/tree/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45), including pkg/apis/apps/v1/defaults.go and staging/src/k8s.io/api/apps/v1/types.go; [Server-Side Apply documentation](https://kubernetes.io/docs/reference/using-api/server-side-apply/).
6. HashiCorp, [Terraform Plugin Framework v1.19.0 at commit c7ac25e86333d194946fb5e3fd1114e7d101fc23](https://github.com/hashicorp/terraform-plugin-framework/tree/c7ac25e86333d194946fb5e3fd1114e7d101fc23): resource/schema/string_attribute.go blob 749b5d65bdedd2afe77bed92f158ee7f8708a2ca; resource/schema/stringplanmodifier/use_state_for_unknown.go blob 0de0069bce47d1ef8bb165375bcff0695c8e0166; and resource/schema/stringplanmodifier/use_state_for_unknown_test.go blob e756e6f1e41a9e24728f0202f27da3a3d74b693a.
7. CentralInfraResearch, [CIR-02-SOURCE-FRAME-001](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-FRAME-001.md) and [CIR-02-SOURCE-INVENTORY-002](https://github.com/CentralInfraResearch/semantic-primitives/blob/170ee976c77122a89fd972ac63f03b43bddd4bac/experiments/evidence/CIR-02-SOURCE-INVENTORY-002.md), pinned evidence records.

### Additional literature reviewed

- Chiari, M., et al. (2024). DOML: A new modeling approach to Infrastructure-as-Code. *Information Systems*, 125, 102422. https://doi.org/10.1016/j.is.2024.102422.
- Shambaugh, R., Weiss, A., & Guha, A. (2016). Rehearsal: A Configuration Verification Tool for Puppet. *Proceedings of PLDI 2016*, 416–430. https://arxiv.org/abs/1509.05100.
- Khebbeb, O., Merle, P., & Salaün, G. (2026). Visualisation and Automated Formal Verification of TOSCA Workflows. *Software: Practice and Experience*, 56(7), 908–927. https://doi.org/10.1002/spe.70065.
