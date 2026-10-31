# ADR-0076 — Recursive Semantic Graph Architecture and Level-Invariant Synthesis Contract

**Status:** Accepted architectural direction; recursive aggregation remains experimental
**Date:** 2026-10-31
**Scope:** Application-agnostic semantic graphs, contextual compilation, and Knowledge, Tutorial, and Movie synthesis

## Context and rationale

[ATLAS-044](../milestones/ATLAS-044.md) compared deterministic domain compilation (A), enriched
semantic harvesting (B), and typed LLM-assisted consolidation (initial C). A preserved evidence
conservatively but provided insufficient domain connectivity. B supplied substantially richer
structural and operational evidence. C added useful, qualified semantic organization and retrieval,
but did not establish recursively composed graphs of subgraphs. With source evidence equalized,
semantic annotations did not consistently improve article writing quality.

Atlas needs reusable application understanding that can be inspected, decomposed, and compiled for
different products. A flat collection of atomic observations or a fixed higher-order domain layer
cannot by itself establish that capability. The architectural choice is a common graph model that
can express supported semantic organization at any resolution, independently of generated prose.

## Decision

1. Atlas uses one universal, application-agnostic, typed semantic graph contract. Nodes have stable
   identities and semantic properties; edges have identities, typed endpoints, qualifications, and
   supporting references. The same **graph schema** applies at every level. Semantic node and edge
   types may differ according to the knowledge represented; schema invariance does not require a
   single vocabulary or identical semantic types at all resolutions.
2. A graph node may encapsulate a complete lower-order subgraph, including its internal typed nodes
   and edges. That subgraph remains addressable and inspectable rather than being replaced by a
   prose summary. Higher-order graphs use the same structure and may themselves be encapsulated.
   Aggregation is recursive, with no predetermined maximum level.
3. Higher-order relationships are discovered from supported lower-level graph relationships and
   authenticated evidence. Application-specific concepts, expected relationships, fixed domain
   categories, directories, or proximity alone do not establish semantic authority. Unsupported
   associations remain unresolved or explicitly qualified interpretations.
4. Graphs may overlap and contain cross-level relationships. Membership need not be exclusive, and
   the representation must not impose a strict tree, fixed graph depth, or arbitrary composition
   limits. Cross-level endpoints resolve to stable identities at their represented resolution.
5. Every aggregation preserves identities, provenance, source authority, qualification, and
   navigable support back through the underlying graph structures to original evidence. Interpretive
   relationships remain distinguishable from verified source-grounded relationships. Static
   implementation evidence, authored intent, and observed runtime behavior retain their distinctions.
   Aggregation never promotes an interpretation into independent source evidence.
6. Persistent higher-order graphs are reusable knowledge artifacts for Knowledge, Tutorials, Movies,
   visualization, and semantic exploration. Their versions and source dependencies must remain
   traceable across reuse and source changes.
7. The request-specific Atlas compiler selects and assembles relevant graph structures and semantic
   resolutions using Subject, Objective, Article Type, Audience, and Depth. These properties shape
   compilation; they do not supply application facts. Focus does not impose an artificial boundary
   excluding supported surrounding knowledge.
8. The LLM synthesis ingestion schema is invariant across every abstraction level and shared across
   Knowledge, Tutorial, and Movie production. Product intent may change presentation and output
   contracts, not the graph ingestion model or factual authority. LLM synthesis interprets compiled
   knowledge; it does not perform foundational relationship discovery or reconstruct structured
   graphs from intermediate prose. Any LLM-assisted discovery belongs to a separate graph
   consolidation experiment, produces typed proposals, and remains subject to Atlas validation and
   qualification before reuse.
9. Redundant atomic representations may eventually be compacted or discarded only after preservation
   or regeneration of the required information has been demonstrated. Lossless reconstruction,
   regeneration from preserved sources, and semantic decomposition are distinct claims. A semantic
   summary is not proof of reversibility. This decision authorizes no evidence deletion.

The lifecycle is authorized source evidence → semantic harvest → recursive graph consolidation →
persistent graphs → request-specific compilation → LLM interpretation → human-reviewed content.
Real provider and environmental constraints must be handled explicitly without redefining semantic
completeness through arbitrary graph-composition limits.

## Alternatives considered

- **Atomic evidence discovery during every article request:** repeats foundational interpretation
  and fails to establish reusable, navigable application knowledge.
- **Deterministic compilation alone as demonstrated by A:** retains valuable grounding, but its
  observed connectivity is insufficient evidence of general application understanding.
- **B alone or initial C's fixed semantic overlay:** B is a useful factual foundation and C offers
  useful qualified grouping; neither experiment demonstrates the required recursive contract.
- **File/class hierarchies, fixed neighborhoods, or prescribed domain taxonomies:** impose boundaries
  that do not demonstrate supported semantic responsibilities and cross-domain relationships.
- **Prose summaries as higher-order knowledge:** require later reinterpretation to reconstruct
  graph structure and obscure exact relationship identity, qualification, and decomposition.

## Consequences

One graph model supports navigation and synthesis across semantic resolutions. It also requires
explicit identity, membership, support, and version semantics across overlapping graphs. Recursive
structure alone does not prove meaningful abstraction, reliable discovery, better content, or lower
storage cost; those outcomes require observable experiments.

This ADR accepts the architectural direction, **not Candidate C's implementation**. It does not
claim recursive aggregation has succeeded or supersede current implementation contracts in place.
[ATLAS-044](../milestones/ATLAS-044.md) remains active for an isolated recursive graph experiment.
[ATLAS-045 — Recursive Semantic Graph Engine](../milestones/ATLAS-045.md) is the proposed successor;
full implementation follows successful experimentation and explicit user acceptance. Production
Projects, existing candidates, source evidence, and prior experiments remain preserved.

## Questions deferred to experimentation

- What general discovery and validation mechanisms establish meaningful higher-order relationships,
  and where, if useful, should typed LLM proposals assist deterministic evidence interpretation?
- How should complete subgraphs be referenced or embedded, with stable identity, overlap, cycles,
  cross-level links, and source-change invalidation, without duplicating authority?
- How can recursive aggregation progress without merely repeating labels or grouping by structural
  proximity, and how can users recognize useful semantic resolution?
- How should request compilation choose resolutions while retaining significant relationships,
  prerequisites, uncertainty, and exact evidence under actual provider constraints?
- Which representation redundancies are demonstrably reversible or regenerable, and what detail
  must remain durable for source accountability and incremental updates?
- Does the graph improve discovery, navigation, and resulting products on unfamiliar subjects and a
  second application when evidence, objectives, and generation conditions are controlled?
