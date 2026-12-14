# CIR-02 historical registry count reconciliation

**Record:** CIR-02-REGISTRY-109-85-RECONCILIATION-001  
**Status:** source-record reconciliation; original run not reproduced  
**Topic claim:** CIR-02-C001 remains proposed

## Question

The historical account reports 109 grammar findings in five registry files. The itemized categories in the primary issue sum to 85. This note records what the versioned source material supports and leaves the remaining difference unresolved.

## Pinned primary records

- [Issue #143](https://github.com/CentralInfraCore/cic-schema-registry/issues/143), first real grammar-run report. It states 109 total findings in five files and itemizes:
  - `required_on_create`: 47
  - `shape_type: object`: 27
  - lists without a declared key (C8): 10
  - short `role: reference`: 1
- The itemized subtotal is **85**. The issue refers to a local `check_grammar.py <5 files>` output in `thead09`, but that raw output is not retained in the issue or the pinned repository artifact set examined here.
- [PR #144](https://github.com/CentralInfraCore/cic-schema-registry/pull/144), merged as `68c6b650ee3b5f2ba7d3cc03ff6354407a6280f4`, preserves the same summary and category counts; it does not supply the missing raw checker output.
- [PR #146](https://github.com/CentralInfraCore/cic-schema-registry/pull/146), merged as `609db3e2d4b706e1d53d8736f1d1e091a9205f27), says it fixes all 109 and records a later post-fix checker run with zero findings on the five corrected files. It also describes an additional `control_plane_count` contract-type issue that was not separately counted in the original four categories. This later correction record does not establish how the original total partitions into findings.
- The CI runs attached to these later PRs validate their stated post-change checks; they do not reproduce the missing pre-fix output.

## Reconciliation

| Quantity | Value | Evidence status |
|---|---:|---|
| Reported pre-fix total | 109 | Stated in issue #143; raw output unavailable |
| Explicit category subtotal | 85 | Recomputed from the four itemized counts |
| Unreconciled difference | 24 | Arithmetic difference; category membership UNKNOWN |
| Post-fix checker outcome | 0 on the five files | Reported by PR #146's test plan; not a replay in this study |

The 24 are **not assigned** to the later-mentioned `control_plane_count` issue or any other category. Doing so would be speculative. The issue also says these five files were selected because they used `key_fields`, and the rest of the corpus had not been checked; the result is not corpus-wide coverage.

## Interpretation and limits

The manuscript may report the 109 as a historical participant/source-reported total and the 85 as the auditable itemized subtotal, with the 24-item discrepancy explicit. Neither number is a count of independent semantic contrasts or semantic failures. The evidence characterizes one grammar-validation episode on five files and the subsequent correction history. It does not measure semantic preservation, representativeness, or a frozen corpus denominator.

This is a documentary reconciliation of existing records. No grammar run, new experiment, or claim promotion was performed. The original raw checker output remains unavailable.
