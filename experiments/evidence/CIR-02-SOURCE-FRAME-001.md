# CIR-02-SOURCE-FRAME-001 — External source frame and semantic candidates

**Status:** exploratory evidence draft; no corpus freeze, CIC mapping, measurement, or claim promotion  
**Protocol basis:** CIR-02-CORPUS-001 review draft at the current PR branch  
**Purpose:** assemble source-referenced candidate distinctions before any mapping to CIC

## Scope and independence

The records below were derived from versioned external standards or upstream implementations. The inventory uses source-language concepts and source locations; it does not use CIC primitive names, compiler output, or current CIC support to decide whether a distinction exists. The distinctions are candidates for dual inventory and adjudication, not a selected sample or an accepted semantic denominator.

## Pinned source frame

| Source | Immutable reference | Source facts inspected | Frame status |
|---|---|---|---|
| YANG 1.1 | [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950.html), §§7.5.3 and 7.6.1 | must constraints; contextual use of leaf defaults; operational behavior when a default is in use | Candidate source family; standard is immutable |
| CUE language | [cue commit 757c35ec29317e5b38f6a78c9c497fecf45d4659, doc/ref/spec.md](https://github.com/cue-lang/cue/blob/757c35ec29317e5b38f6a78c9c497fecf45d4659/doc/ref/spec.md), blob 4cd9f65dcc2cee952d5cc4c7912af22b22669c7b | Defaults in disjunctions and unification; optional/required field constraints; open versus closed structs | Candidate source family; exact commit and blob pinned |
| Kubernetes | [v1.34.0, commit f28b4c9efbca5c5c0af716d9f2d5702667ee8a45](https://github.com/kubernetes/kubernetes/tree/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45) | Deployment defaulting implementation and versioned API type declarations | Candidate source family; exact release commit pinned |
| Terraform Plugin Framework | [v1.19.0, commit c7ac25e86333d194946fb5e3fd1114e7d101fc23](https://github.com/hashicorp/terraform-plugin-framework/tree/c7ac25e86333d194946fb5e3fd1114e7d101fc23) | String attribute Required/Optional/Computed constraints; `UseStateForUnknown` plan semantics; null versus unknown plan values | One source slice pinned and inspected; broader framework/source frame is not complete |

For Kubernetes, the pinned pkg/apis/apps/v1/defaults.go blob is 2179d0238443b57d226c0f09510c749918e4e29e; SetDefaults_Deployment assigns replicas=1 when the field is nil. The versioned API type source is staging/src/k8s.io/api/apps/v1/types.go, blob 4cf54cc99b6097657fa23ad1d3846b7f58608a05. This records code behavior at the pinned commit, not a claim about every API server or admission configuration.

For Terraform Plugin Framework v1.19.0, `resource/schema/string_attribute.go` is blob `749b5d65bdedd2afe77bed92f158ee7f8708a2ca`, `resource/schema/stringplanmodifier/use_state_for_unknown.go` is blob `0de0069bce47d1ef8bb165375bcff0695c8e0166`, and its table-driven control `resource/schema/stringplanmodifier/use_state_for_unknown_test.go` is blob `e756e6f1e41a9e24728f0202f27da3a3d74b693a`. The test distinguishes null state, known state with unknown plan, and unknown configuration. This source slice does not yet enumerate the full framework surface.

## Source-derived candidate distinctions

| Candidate ID | Source-level distinction | Minimal paired cases to adjudicate | Source oracle | Status |
|---|---|---|---|---|
| SFD-01 | YANG leaf absent from a data tree versus a default being “in use” | Same leaf omitted with and without the relevant ancestor/case context | RFC 7950 §7.6.1: ancestor/case context determines default use; when in use, server behavior is as if the leaf were present with that value | Candidate; independent second inventory pending |
| SFD-02 | YANG default versus a when/if-feature condition that is false | Same defaulted leaf under true versus false condition | RFC 7950 §7.6.1: false when/if-feature means the default is not in use | Candidate; independent second inventory pending |
| SFD-03 | CUE default disjunct versus a concrete value supplied through unification | Omitted input, input selecting the default, and input selecting another allowed disjunct | Pinned CUE spec, “Default values” and “Unification”: defaults participate in disjunction/unification resolution and can be displaced by a compatible supplied value | Candidate; independent second inventory pending |
| SFD-04 | CUE optional versus required field constraint | Field absent, then field present with a satisfying and a conflicting value | Pinned CUE spec, “Field constraints”: optional constraints need not be defined; required constraints impose a presence requirement | Candidate; independent second inventory pending |
| SFD-05 | CUE open versus closed struct | Add an undeclared field to the same base struct | Pinned CUE spec, “Closed structs”: open structs permit additional fields; closed structs reject labels not allowed by fields or patterns | Candidate; independent second inventory pending |
| SFD-06 | Kubernetes omitted Deployment replicas versus explicitly supplied replicas | Omit spec.replicas; compare with explicit 1 and explicit 2 under the pinned defaulting implementation | Pinned Kubernetes defaulting code sets nil replicas to 1; the source type and defaulting code are both cited above | Candidate; source code inspected, API-server end-to-end behavior not run |
| SFD-07 | Terraform plan value `null` versus `unknown` when `UseStateForUnknown` is applied | Compare null prior state, known prior value with unknown plan, and unknown configuration with the same prior state | At pinned v1.19.0, `UseStateForUnknown` copies prior state only when state exists, plan is unknown, and config is not unknown; null is treated as known and copied, while unknown config remains unknown. The implementation and table-driven test are pinned below | Candidate; pinned implementation and unit test inspected, no framework tests executed in this pass |

These rows do not assert that unlike systems have equivalent semantics. They identify source-bounded contrasts that can be represented as minimal paired cases. The YANG and CUE default mechanisms are deliberately separate candidates because their source-defined conditions differ.

## Denominator and next evidence gates

- No source×layer frame is declared complete. Terraform Plugin Framework has one inspected, pinned source slice (SFD-07), not an exhaustive inventory; the listed candidates are not complete source-family coverage.
- No sample size, candidate selection, criticality label, or corpus denominator is frozen.
- A second independent inventory, disagreement log, source text retention/digests, and source-grounded inclusion/exclusion decisions are still required.
- Before mapping, the team must adjudicate each candidate’s exact source location, context, paired states, and expected consequence. Only then can it enter a denominator.
- A CIC mapping, compiler run, or support check must not change the source-derived candidate list or eligibility decision.
- No empirical measurement or claim promotion is authorized by this source-frame draft.

## References

- YANG 1.1, [RFC 7950](https://www.rfc-editor.org/rfc/rfc7950.html), §§7.5.3, 7.6.1.
- CUE, [language specification at pinned commit](https://github.com/cue-lang/cue/blob/757c35ec29317e5b38f6a78c9c497fecf45d4659/doc/ref/spec.md).
- Kubernetes, [pkg/apis/apps/v1/defaults.go at pinned release commit](https://github.com/kubernetes/kubernetes/blob/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45/pkg/apis/apps/v1/defaults.go) and [staging/src/k8s.io/api/apps/v1/types.go](https://github.com/kubernetes/kubernetes/blob/f28b4c9efbca5c5c0af716d9f2d5702667ee8a45/staging/src/k8s.io/api/apps/v1/types.go).
- Terraform Plugin Framework [v1.19.0 commit](https://github.com/hashicorp/terraform-plugin-framework/tree/c7ac25e86333d194946fb5e3fd1114e7d101fc23): [StringAttribute](https://github.com/hashicorp/terraform-plugin-framework/blob/c7ac25e86333d194946fb5e3fd1114e7d101fc23/resource/schema/string_attribute.go), [UseStateForUnknown implementation](https://github.com/hashicorp/terraform-plugin-framework/blob/c7ac25e86333d194946fb5e3fd1114e7d101fc23/resource/schema/stringplanmodifier/use_state_for_unknown.go), and [table-driven test](https://github.com/hashicorp/terraform-plugin-framework/blob/c7ac25e86333d194946fb5e3fd1114e7d101fc23/resource/schema/stringplanmodifier/use_state_for_unknown_test.go).
