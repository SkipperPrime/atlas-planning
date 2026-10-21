# Atlas Milestone Planning

Atlas-only planning and governance for the Atlas implementation repository. This repository
tracks milestone intent, status, dependencies, authorization, acceptance, checkpoint pointers,
milestone architecture ADRs, roadmap entries, and deferred capabilities. The implementation
repository remains authoritative for code, implementation-level technical ADRs, audits, and
acceptance artifacts.

## Structure

```text
roadmap/Atlas_Master_Milestones.md   Canonical milestone registry and lifecycle rules
roadmap/Atlas_Forward_Roadmap.md     Prospective work after ATLAS-037
decisions/                           Planning architecture decisions and deferred capabilities
milestones/historical/Atlas_001-037_History.md  Evidence-based historical index
milestones/ATLAS-PLANNING-001.md    Governance bootstrap record
milestones/ATLAS-038.md             Movie synthesis milestone
milestones/ATLAS-039.md             Application layout milestone
milestones/ATLAS-041.md             Composable Layout Sub-Tasks and Application Plugins
decisions/README.md                 Planning ADR index and conventions
templates/milestone.md              Prospective milestone template
maintenance/2026-10-15-post-038-consolidation.md  Completed repository consolidation and archive evidence
```

Historical records in Atlas remain authoritative. The registry links to them and does not
rewrite or duplicate their detailed evidence. Lifecycle and evidence labels are separate:
implementation completion alone does not imply fresh verification, live validation, human
acceptance, or closure.

## Current baseline

- Historical coverage: ATLAS-001 through ATLAS-037; see the [historical index](milestones/historical/Atlas_001-037_History.md).
- Governance bootstrap: [ATLAS-PLANNING-001](milestones/ATLAS-PLANNING-001.md), Accepted / Closed.
- ATLAS-039 remains Closed (2026-10-16); its verified local implementation is `71153eafa7194e3fd62781552090e2ad9028a1ea`, not yet pushed or merged.
- Most recently closed product milestone: [ATLAS-043](milestones/ATLAS-043.md), Closed / Accepted with qualifications on 2026-10-21 at implementation checkpoint `44ac9d18ea86aa0acd25fa4e13a9b50d03750c69`. Human acceptance covers the Slate authoring workflow and final Movie Studio layout; mixed Slate-plus-recorded-footage acceptance remains unverified.
- Next work is not yet assigned or authorized as a numbered milestone. The roadmap reconciliation recommends a bounded real-Aria content-production validation after repository/runtime housekeeping; Audio and final Movie end-to-end acceptance remain distinct planned work.
- Forward work: [Remaining Movie work and future milestones](roadmap/Atlas_Forward_Roadmap.md).
- Canonical implementation: [Atlas](https://github.com/SkipperPrime/atlas).
- Planning architecture and deferrals: [planning ADR index](decisions/README.md).
- Implementation technical decisions: [Atlas ADR index](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/README.md).

Milestone architecture and deferred-capability ADRs are authoritative planning decisions here.
They do not authorize implementation. Implementation-level technical ADRs and acceptance evidence
remain in Atlas; link to those records rather than copying their technical authority.

ATLAS-038 was accepted, integrated, published, and closed. The [post-038 repository consolidation](maintenance/2026-10-15-post-038-consolidation.md) is complete. This README and roadmap do not themselves authorize implementation.
