# CIR-02-SOURCE-INVENTORY-002 — Mapping-independent source audit

**Status:** exploratory evidence; non-blind second-pass audit, not a frozen corpus  
**Target PR:** [CIR-02 protocol/evidence draft #5](https://github.com/CentralInfraResearch/semantic-primitives/pull/5)  
**Related manuscript:** [CIR-02 draft #3](https://github.com/CentralInfraResearch/semantic-primitives/pull/3)  
**Research claim:** CIR-02-C001 remains `proposed`  
**Not performed:** CIC mapping, denominator/sample-size freeze, loss-rate calculation, measurement, claim promotion, merge

## 1. What “independent” means here

This pass derives candidate distinctions from pinned external standards and upstream source locations, without using CIC primitive names, CIC mappings, compiler output, or CIC support status. It is therefore **independent of CIC mapping**.

It is **not** an independently coded or blind second inventory: the first seven-candidate table in `CIR-02-SOURCE-FRAME-001` had already been read in this work session before this pass. There was no second human coder and no pre-comparison raw inventory timestamped before exposure. Calling this a blind/independent dual inventory would overstate the evidence.

Bounded substitute: this record preserves a source-led rereading of explicitly pinned source slices, a separately stated set of additional candidates, and a post-hoc overlap/adjudication table. It supports audit of the candidate list and reveals likely omissions, but it does not satisfy the protocol's two-independent-inventory gate. A genuinely independent coder or a future blinded pass remains necessary before a denominator freeze.

## 2. Source frame actually inspected

The pass re-opened only the source slices below. A pinned Git commit fixes the source tree; Git blob IDs identify exact source files (Git blob IDs here are SHA-1 object identifiers, not SHA-256 digests). RFC 7950 is an immutable published standard reference. The frame is a bounded slice, not an exhaustive scan of any source family.

| Family | Immutable source reference and inspected locations | Direct source evidence | Coverage boundary |
|---|---|---|---|
| YANG 1.1 | [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950.html), §§7.5.3, 7.6.1, 7.7.7, 7.21.1 | Normative source distinguishes context-dependent `must` constraints, conditional default use, user/system ordering, and configuration/state datastores | Selected statement sections only; not a scan of all statements, modules, deviations, or protocol behavior |
| CUE | [commit 757c35ec29317e5b38f6a78c9c497fecf45d4659, doc/ref/spec.md](https://github.com/cue-lang/cue/blob/757c35ec29317e5b38f6a78c9c497fecf45d4659/doc/ref/spec.md), blob `4cd9f65dcc2cee952d5cc4c7912af22b22669c7b` | Specification sections on unification, defaults, field constraints, and closed structs | Selected language-spec sections; no execution of CUE tests in this pass |
| Kubernetes | [commit f28b4c9efbca5c5c0af716d9f2d5702667ee8a45](https://github.com/kubernetes/kubernetes/tree/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45), `pkg/apis/apps/v1/defaults.go` blob `2179d0238443b57d226c0f09510c749918e4e29e`; `staging/src/k8s.io/api/apps/v1/types.go` blob `4cf54cc99b6097657fa23ad1d3846b7f58608a05` | Deployment and StatefulSet defaulting; source comments for feature-gated `MaxUnavailable` | Two API source files only; no API-server or feature-gate integration tests run |
| Terraform Plugin Framework | [commit c7ac25e86333d194946fb5e3fd1114e7d101fc23](https://github.com/hashicorp/terraform-plugin-framework/tree/c7ac25e86333d194946fb5e3fd1114e7d101fc23), `resource/schema/string_attribute.go` blob `749b5d65bdedd2afe77bed92f158ee7f8708a2ca`; `use_state_for_unknown.go` blob `0de0069bce47d1ef8bb165375bcff0695c8e0166` | Required/Optional/Computed roles, Sensitive versus WriteOnly documentation, null/unknown plan-modifier guards | Two source files only; no framework test suite run in this pass |

### Exact source anchors

- YANG ordering: RFC 7950 §7.7.7 says `ordered-by` is either `system` or `user`; system order is implementation-determined, while user order is controlled by the user. For list/leaf-list wire encoding, user order is required. See [§7.7.7 and §7.7.8](https://www.rfc-editor.org/rfc/rfc7950.html#section-7.7.7).
- YANG configuration/state: §7.21.1 defines `config true` as configuration data in configuration datastores and `config false` as state data outside those datastores; omitted values inherit from the parent, with a top-level default of true. See [§7.21.1](https://www.rfc-editor.org/rfc/rfc7950.html#section-7.21.1).
- YANG `must`: §7.5.3 defines an XPath constraint evaluated against an accessible tree; validity requires it to evaluate true. Context depends on whether it is attached to notification, input/output, or an ordinary data node. See [§7.5.3](https://www.rfc-editor.org/rfc/rfc7950.html#section-7.5.3).
- Kubernetes feature-gated field: at the pinned commit, the API type comment says StatefulSet `MaxUnavailable` is alpha and honored only by servers enabling `MaxUnavailableStatefulSet`; the pinned defaulting code assigns 1 only when that feature gate is enabled and the field is nil. This is source-level behavior, not an end-to-end server result. See [types.go](https://github.com/kubernetes/kubernetes/blob/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45/staging/src/k8s.io/api/apps/v1/types.go) and [defaults.go](https://github.com/kubernetes/kubernetes/blob/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45/pkg/apis/apps/v1/defaults.go).
- Terraform `Sensitive` / `WriteOnly`: the pinned schema source states Sensitive obscures CLI output but does not change storage, while WriteOnly is not stored in plan/state artifacts. The first is a display treatment; the second changes artifact persistence. See [string_attribute.go](https://github.com/hashicorp/terraform-plugin-framework/blob/c7ac25e86333d194946fb5e3fd1114e7d101fc23/resource/schema/string_attribute.go).
- Terraform null/unknown: the pinned modifier returns when prior state is absent, planned value is known, or config is unknown, and otherwise copies prior state; its comments explicitly say null is a known value. See [use_state_for_unknown.go](https://github.com/hashicorp/terraform-plugin-framework/blob/c7ac25e86333d194946fb5e3fd1114e7d101fc23/resource/schema/stringplanmodifier/use_state_for_unknown.go).

## 3. Second-pass candidate inventory

These are source-grounded **candidate distinctions**, not yet accepted corpus items. Paired cases are proposed only to make the source contrast inspectable; no corpus selection or mapping is implied.

| Audit ID | Source family / pin | Candidate distinction from source | Minimal source-level contrast | Relation to first inventory |
|---|---|---|---|---|
| INV2-YANG-01 | YANG / RFC 7950 §7.7.7 | User-controlled list order versus system-determined order | Same list entries in two orders: under user order, order is meaningful/controlled; under system order, implementation may choose | New to the seven; not a default/presence case |
| INV2-YANG-02 | YANG / RFC 7950 §7.21.1 | Configuration data versus state data | Same conceptual node with config true versus false: writable configuration datastore member versus state data excluded from configuration datastores | New to the seven; source semantics cross-cut storage/control status |
| INV2-YANG-03 | YANG / RFC 7950 §7.5.3 | Contextual relational constraint versus unconstrained data | Same node values with a referenced sibling/context satisfying versus violating `must`; validity changes based on the accessible tree and context node | New explicit candidate; source frame previously listed must as a source fact but did not make it a candidate row |
| INV2-K8S-01 | Kubernetes / pinned v1.34.0 commit | Feature-gated field default/effect versus field ignored by a server without the feature enabled | StatefulSet RollingUpdate with `maxUnavailable` absent/present, under gate enabled versus disabled | New to the seven; related to defaults but the gate changes whether the field is honored |
| INV2-TF-01 | Terraform Plugin Framework / pinned v1.19.0 commit | Sensitive display redaction versus WriteOnly artifact omission | Same secret attribute under Sensitive versus WriteOnly: value hidden in CLI but persisted versus excluded from plan/state artifacts | New to the seven; distinct persistence consequence, not a null/unknown plan distinction |

The five new candidates arise from source facts in the pinned locations above. Their operational behavior is not claimed beyond the normative text/source comments and implementation code. In particular, Kubernetes feature-gate behavior has not been exercised against an API server, and Terraform storage behavior has not been tested end-to-end.

## 4. Post-hoc overlap check against the first seven

| First inventory ID | Second-pass source check | Adjudication |
|---|---|---|
| SFD-01 — YANG absent leaf / default “in use” | RFC 7950 §7.6.1 covers contextual default use | Direct overlap; keep one distinction unless the unit rule later justifies a split |
| SFD-02 — YANG default / false when or if-feature | Same default-use rules include conditional context | Nested subcase of the SFD-01 default-use family; preserve as a raw subcase, but do not count as an independent item without a predeclared hierarchy rule |
| SFD-03 — CUE default disjunct / supplied value | Pinned CUE specification supports the distinction | Direct overlap |
| SFD-04 — CUE optional / required | Pinned field-constraint material supports the distinction | Direct overlap |
| SFD-05 — CUE open / closed struct | Pinned closed-struct material supports the distinction | Direct overlap |
| SFD-06 — Kubernetes Deployment replicas omitted / explicit | Pinned Deployment defaulting code supports nil-to-one behavior | Direct overlap at source level; no API-server execution added |
| SFD-07 — Terraform null / unknown with UseStateForUnknown | Pinned implementation confirms guards and copy behavior | Direct overlap; unchanged candidate, no framework tests added |

This is a source-consistency check, not a blinded agreement statistic. SFD-01/SFD-02 illustrate why counting “candidate rows” directly could double-count one semantic family. The five additional candidates are not automatically eligible or critical; their inclusion and grouping need independent adjudication.

## 5. Provisional source-frame and denominator recommendation

The inspected frame currently consists of four source families and the specific immutable slices listed above. It is neither an exhaustive inventory of those families nor a representative sample of infrastructure semantics. The five new candidate rows and seven previous candidate rows therefore must **not** be reported as a denominator, prevalence estimate, loss rate, or corpus size.

Proposed denominator rule for later review: count adjudicated, source-backed **distinct semantic contrasts** over a fully enumerated and frozen source frame; count paired examples and conditional subcases under an explicit hierarchy rule; never count source files, candidate rows, or successful mappings as the denominator by themselves. Before any numeric denominator can be proposed, the source-family boundary, exhaustive locator method, inclusion/exclusion log, unit granularity, and independent second coder must be agreed.

No numeric denominator or sample size is proposed here. CIC mapping remains blocked until source-frame review, independent inventory, and adjudication are complete.

## 6. Reproduction and limitations

This pass inspected the pinned source files and RFC sections listed above through their source URLs and file/blob references. It did not clone or execute CUE, Kubernetes, or Terraform tests; no API server, provider, or CIC toolchain was run. Git blob IDs above are exact content identifiers; no raw-file SHA-256 was computed in this pass. The evidence establishes source-level candidate distinctions and their cited source locations only.

The inventory is mapping-independent, but non-blind and single-coder. The first inventory’s seven rows had been read before this pass; agreement with those rows cannot be treated as independent replication. The new five candidates require a genuinely independent coder and adjudication before any freeze.

No CIC mapping, denominator/sample-size freeze, loss-rate calculation, claim promotion, or merge is authorized by this evidence.