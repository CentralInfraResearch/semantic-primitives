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
