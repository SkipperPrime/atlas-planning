# ADR-0077 — Native Media Containers and Object-Centric Visual Production

**Status:** Accepted planning decision; ATLAS-046 implementation separately authorized 2026-11-10
**Date:** 2026-11-10
**Scope:** Passive media placements in Knowledge and Tutorials, canonical production references, retained output approval, and publication
**Authority:** User acceptance of the read-only Media Container inspection and explicit instruction to record this decision; planning architecture only
**Implementation milestone:** [ATLAS-046 — Native Media Containers](../milestones/ATLAS-046.md)

## Context

Atlas's current Knowledge production workflow composes source-grounded prose, retains exact
generation receipts, and supports editorial overlays, candidate branching, section regeneration,
and Regenerate → Preview → Save / Save as New Candidate / Discard. Visual production is deferred.
Knowledge and Tutorials already share structured `AuthoredContent`, while canonical Tasks,
Scenarios, Movies, execution evidence, and destination projection have separate native owners.

The 2026-11-10 read-only inspection found that authored images hold paths rather than production
relationships. Knowledge specification media plans sit after sections, outside the article body.
Article 003's specification-local `editorial.demonstration` objects express visual requirements;
they are not proof of canonical executable Task registration. Native Knowledge materialization is
currently assetless. Existing output and Movie relationship records do not establish approval of
an exact output for a particular content placement.

The implementation worktree, including uncommitted production functionality, was the inspection
authority. Its observed Git base was `c2b0cb39bce02d40a87fa8d44e275972dbbfa009`; that commit alone
does not contain or certify the inspected workflow. The [milestone](../milestones/ATLAS-046.md)
records the concrete implementation entry points and evidence limits.

## Decision

### Shared passive content with local ownership

Introduce a `media-container` block within the existing shared `AuthoredContent` vocabulary.
Each block has a stable content-local identity and belongs to one Knowledge or Tutorial content
placement. Its position in the canonical content tree determines placement; a second section/index
placement store is not authoritative. External addresses qualify the local ID with the owning
product and candidate/revision. Copying through candidate branching preserves the local ID while
the resulting placements remain independently editable.

The block supports caption, accessibility description, bounded presentation settings, structured
visual requirements, a canonical producer reference, and exact output selection and approval.
It participates in existing content validation, editing, serialization, overlays, branching, and
revision mechanisms. There is no global Media Container repository, separate editor document,
parallel version history, or new media-product authority. Existing ordinary image blocks remain
readable; they do not acquire production lineage merely by being displayed.

### Canonical object-centric production references

A container supports a discriminated producer reference to a native Task, Scenario, or Movie.
Implementation must use the canonical identity schemas and supported resolution/authoring APIs,
including Library ambiguity and unavailable-reference handling. An arbitrary image path, file
attachment, or URL is insufficient to identify how the visual was constructed.

A direct Task reference is valid. When a Scenario is referenced, its canonical TaskUse/ScenarioUse
membership remains authoritative; do not copy that membership into the container. A Movie reference
retains the Movie's composition, execution, timing, playback, and callout semantics. Multiple
containers may reuse the same producer and output with independent captions and presentation.
Use canonical Scenario composition for a multi-operation production relationship, rather than
independent optional Task/Scenario/Movie fields with ambiguous ownership.

### Valid unresolved requirements

A container may contain only an intended media type, editorial purpose, desired visual/application
state, required scene/network context, and expected production behavior. Missing Maya scenes,
Aria networks, sessions, parameters, capture settings, producer configuration, or outputs do not
invalidate draft content or block prose generation.

These requirements are descriptions, not executable Task/Scenario objects or authorization to run
anything. Create native production objects only through existing supported authoring contracts,
using native draft/template support where it actually exists. Do not fabricate valid execution
inputs, register specification-local demonstrations as runnable Tasks, or implicitly create wrapper
Scenarios/Movies. Unavailable resources and execution readiness remain explicit.

### Exact retained outputs and placement approval

Output references identify exact retained, verified results through existing output, execution,
capture, artifact, receipt, revision, and digest identities as applicable. Mutable paths and
references to the latest output are not sufficient. Resolve and verify the relationship between
the container's producer and the output's supported execution/render provenance.

Reuse native output records through a bounded typed adapter, rather than creating a universal
media repository. Where an existing record lacks enough retained lineage, extend that owner
minimally. In particular, future Movie artifacts need an explicit source revision and sufficient
retained render provenance where a render fingerprint alone cannot recover historical inputs.
Do not invent missing provenance for historical outputs.

Selected output and approved output are distinct. Approval binds an exact output to this placement
and retains approval provenance through the owner's existing editorial persistence. It does not
mean Movie relationship review, candidate acceptance, or publication. A replacement can be selected
and inspected without advancing the approved pin. New production runs never silently replace an
approved or published output, including during later reprojection.

### Independent production and editorial lifecycles

Ordinary editorial changes and candidate branches preserve container identities and canonical
production bindings. Section regeneration preserves retained container anchors; missing, duplicate,
or ambiguous anchors surface as reconciliation failures rather than silent deletion, reassignment,
or relocation. Untouched sections and their media remain unchanged.

Generation may produce prose and typed visual requirements in one composition pass using the
existing compact source-indexed request and receipt mechanism. Host validation owns IDs, reference
resolution, and preservation; a model cannot fabricate a producer or approve an output. Existing
preview/save/discard, stale-state guards, and immutable generation receipts remain authoritative.

Configuring production objects, executing authorized capture, or reviewing outputs does not require
LLM regeneration or automatically create Knowledge candidates. Assigning an output or editing its
caption uses existing editorial Save/revision mechanisms. Accepted revisions retain their historical
pins through the existing accepted human-revision path. This does not add intermediate-save history.

### Tutorial and execution boundaries

Knowledge and Tutorials share this passive block, including placements inside Tutorial prose and
steps. The block is not a TaskUse, ScenarioUse, or executable Tutorial unit. Tutorial sequencing,
procedure overrides, execution, Movie playback, and callouts retain their current owners.

The inspected implementation has these explicit limits:

- No verified public standalone Task capture workflow with its own retained output root was found.
- Direct Scenario execution rejects schema-4 Scenarios.
- Existing Movie execution and Tutorial preparation support particular forward procedural operations;
  they do not establish universal execution support. The current Aria Tutorial visual adapter admits
  a constrained complete forward Scenario, not arbitrary procedural content.
- Tutorial Preview may initiate execution and must not be reused for passive output inspection.

Reuse existing authorized production workflows only where supported. These limits are not permission
to introduce another execution engine or hide missing support through implicit wrapper creation.

### Dependency discovery and public projection

Discover Knowledge/Tutorial placements depending on a Task, Scenario, Movie, or retained output by
traversing canonical content and existing native relationships. Resolve transitive Scenario/Movie
membership from its owner. Extend current usage inventories where appropriate; do not persist a
duplicate dependency graph solely for Media Containers.

Extend existing Knowledge materialization and destination asset/projection infrastructure, and the
corresponding Tutorial presentation path. Only explicitly approved outputs from the selected
publication basis become public media. Unresolved draft requirements remain valid internally;
publication eligibility and omission/blocking feedback must be explicit and never select an
unapproved fallback. Public payloads expose reader-facing media, captions, accessibility text, and
presentation. Internal producer identities, execution configuration, local resource paths, prompts,
and private provenance stay in Atlas records/private projection receipts.

## Alternatives rejected

| Alternative | Reason rejected |
|---|---|
| Asset-first CMS attachment | A file or URL loses how the visual was constructed and cannot establish executable lineage or safe replacement. |
| Globally reusable Media Container entity | Editorial placement and caption belong to content; reuse production objects and outputs without coupling independent article/Tutorial presentation. |
| Parallel media-production subsystem | Duplicates existing Library, Movie, execution, output custody, and revision authorities. |
| Executable procedural Media Container unit | Conflates reading with execution and changes Tutorial sequencing; passive content must remain renderable without resources. |
| Duplicated Task membership outside Scenarios | Creates competing composition authority and stale dependencies; traverse canonical membership instead. |
| Automatically follow latest output | Bypasses placement approval and can change published media after an unrelated run. |

## Consequences and compatibility

Complete prose and actionable visual intent can be authored before application resources exist.
Shared production remains reusable without shared editorial placement. Exact output pins support
reproducibility, independent replacement review, and stable published content.

Costs are explicit stable block identities, updates to strict shared-content adapters, verified
output-lineage resolution, and conservative regeneration reconciliation. Existing consumers of
`AuthoredContent` must either support the block passively or report unsupported content without
flattening it. Retained-output availability must be checked; missing/corrupt bytes never trigger
automatic recapture or substitution. Historical specification plans need a compatibility reading
path, not automatic migration or retrospective receipt edits.

This extends the ownership principles of implementation ADR-0026, ADR-0060, ADR-0063, and ADR-0064
and the projection boundary in ADR-0062; it does not replace their authorities. Product-specific
implementation contract amendments, if needed, belong in Atlas, not this planning repository.
ADR-0076 and ATLAS-045 remain recorded research direction; recursive graph compilation is not a
dependency or additional synthesis stage for ATLAS-046. No research milestone is closed or accepted
by this decision.

## Related records

- [ATLAS-046 implementation scope and acceptance plan](../milestones/ATLAS-046.md).
- [ATLAS-044 production reconciliation](../milestones/ATLAS-044.md#knowledge-production-reconciliation--2026-11-10).
- [ADR-0026 — Embedded authored content](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0026-embedded-atlas-authored-content-model.md).
- [ADR-0021 — Canonical Tasks and Scenarios](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0021-treat-tasks-and-scenarios-as-first-class-reusable-procedural-assets.md).
- [ADR-0060 — Library ownership and Tutorial rendering](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0060-instructional-library-ownership-and-tutorial-render-lifecycle.md).
- [ADR-0062 — Managed destination projection](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0062-managed-destination-projection-and-portable-materialization.md).
- [ADR-0063 — Knowledge generation and candidate review](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0063-human-directed-knowledge-generation-and-candidate-review.md).
- [ADR-0064 — Independent Movies and reviewed relations](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0064-independent-authored-movies-and-reviewed-product-relations.md).
