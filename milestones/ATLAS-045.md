# ATLAS-045 — Recursive Semantic Graph Engine

**Status:** Proposed
**Authorization:** Planning only; full implementation requires successful ATLAS-044 experimentation and explicit user acceptance
**Owner/reviewer:** User-led acceptance; implementation owner not assigned
**Implementation branch:** Not started
**Implementation checkpoint:** Not established
**Planning checkpoint:** Local commit introducing this record
**Dependencies:** [ADR-0076](../decisions/0076-recursive-semantic-graph-architecture-and-level-invariant-synthesis-contract.md); accepted recursive graph experiment in [ATLAS-044](ATLAS-044.md)
**Blockers:** Meaningful recursive aggregation and cross-level decomposition have not yet been demonstrated and accepted

## Objective

Let a user explore an arbitrary subject within its application, discover meaningful cross-domain
relationships, move between semantic resolutions, and generate grounded content from the same
persistent graph knowledge. Higher-order structures must be automatically constructed from evidence,
not manually assembled around anticipated application concepts.

## Scope and boundaries

1. General recursive graph composition and abstraction-independent data structures using the same
   graph schema at every level, with semantic node and edge types appropriate to each representation.
2. Source-grounded construction of higher-order nodes encapsulating complete lower-order subgraphs.
3. Discovery and validation of meaningful higher-order relationships, retaining qualifications and
   explicitly proposed or unresolved associations.
4. Persistent graph artifacts, cross-level identities, overlapping membership, versioning, and
   source-dependency tracking.
5. Recursive decomposition and inspection of constituent relationships and original provenance.
6. Graph visualization and navigation across semantic resolutions and cross-domain links.
7. Request-specific compilation using Subject, Objective, Article Type, Audience, and Depth to select
   relevant structures and resolutions without changing factual authority.
8. One invariant synthesis ingestion contract for Knowledge, Tutorials, and Movies; product-specific
   outputs retain their existing review and acceptance responsibilities.
9. Evaluation of safe semantic compaction, shared evidence representation, and source preservation,
   distinguishing lossless reconstruction, regeneration, and semantic decomposition.

No application-specific rules, including Aria or ShapeNetwork assumptions, predetermined domain
categories, exclusive membership, fixed graph depths, or arbitrary graph-composition limits are
permitted. Actual environmental constraints must be reported and handled explicitly. This milestone
does not authorize production harvests, Project mutation, evidence deletion, or automatic content or
semantic acceptance. Existing evidence and experiments remain intact. It does not select a provider
or absorb hosting, unrelated Studio work, or ATLAS-040 Performance & Optimization.

## Product acceptance criteria

| Observable outcome | Required evidence | Status |
|---|---|---|
| An arbitrary, previously unexamined subject reveals meaningful cross-domain relationships | Automatic higher-order graph construction under a neutral objective, inspectable support for membership and relationships, and user judgment of semantic usefulness; file/class grouping alone fails | Not demonstrated |
| The same mechanism generalizes beyond the initial application | A second application and renamed/reordered fixtures work without application-specific rules or supplied expected relationships | Not demonstrated |
| Users can expand and reaggregate semantic structures recursively | A higher-order graph encapsulates a graph that itself encapsulates lower-order structure; all levels validate against the same schema, with no predetermined maximum level | Not demonstrated |
| Every significant relationship can be inspected and decomposed | Navigation to complete constituent typed nodes/edges and original evidence; overlap and cross-level endpoints remain identifiable; interpretation and runtime/static/documentary qualifications stay visible | Not demonstrated |
| Application knowledge persists and is reusable | Reload and independent inspection without repeating model discovery; stable identity and dependency behavior demonstrated for a controlled source change | Not demonstrated |
| Normal authoring properties produce useful contextual projections | Distinct request-specific packages select appropriate structures/resolutions while preserving factual consistency, prerequisites, limitations, and provenance | Not demonstrated |
| Knowledge, Tutorial, and Movie consumers ingest one graph contract | Representative compiled inputs across products and levels validate with the same ingestion schema; existing product outputs and human review remain separate | Not demonstrated |
| Compiled graphs support useful content rather than graph reconstruction by the LLM | Human-reviewed generation comparisons with unchanged objectives, controlled source evidence and model conditions; no intermediate-prose reconstruction or article-time foundational discovery | Not demonstrated |
| Compaction claims are inspectable and safe | Disposable-artifact measurements show exactly what is preserved, reconstructible, regenerable, or irreducibly lost; unique accepted evidence is retained | Not demonstrated |

## Canonical decisions and evidence

- Governing direction: [ADR-0076](../decisions/0076-recursive-semantic-graph-architecture-and-level-invariant-synthesis-contract.md).
- Discovery evidence and next experiment: [ATLAS-044](ATLAS-044.md#architectural-discovery--2026-10-31).
- Source custody and synthesis responsibilities remain consistent with [ADR-0074](../decisions/0074-versioned-harvest-candidates-and-safe-promotion.md)
  and [ADR-0075](../decisions/0075-provider-neutral-self-hosted-synthesis.md).

## Verification and disposition

Implementation, product verification, and human acceptance have not started for ATLAS-045.
The next action belongs to ATLAS-044: prove the recursive abstraction in an isolated experiment.
Only successful experimentation and explicit user acceptance enable full successor implementation.
Candidate C is evidence informing this milestone, not its accepted implementation. Exact discovery
algorithms, identity/storage mechanics, validation policy, resolution selection, and safe compaction
remain experimental questions identified by ADR-0076. No delivery date or production-readiness claim
is established.
