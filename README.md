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
hq/                                   Atlas HQ planning and governance charter
initiatives/Atlas_Hosted_Platform.md   Deferred hosting, collaboration, local execution, and synthesis program
milestones/historical/Atlas_001-037_History.md  Evidence-based historical index
milestones/ATLAS-PLANNING-001.md    Governance bootstrap record
milestones/ATLAS-038.md             Movie synthesis milestone
milestones/ATLAS-039.md             Application layout milestone
milestones/ATLAS-041.md             Composable Layout Sub-Tasks and Application Plugins
milestones/ATLAS-044.md             Active product validation and architectural discovery
milestones/ATLAS-045.md             Recursive Semantic Graph Engine (proposed research successor)
milestones/ATLAS-046.md             Native Media Containers (In Progress; authoring checkpoint implemented)
milestones/ATLAS-047.md             Atlas Link v0 (Closed / Accepted, 2026-11-17)
decisions/README.md                 Planning ADR index and conventions
templates/milestone.md              Prospective milestone template
maintenance/2026-10-15-post-038-consolidation.md  Completed repository consolidation and archive evidence
```

Historical records in Atlas remain authoritative. The registry links to them and does not
rewrite or duplicate their detailed evidence. Lifecycle and evidence labels are separate:
implementation completion alone does not imply fresh verification, live validation, human
acceptance, or closure.

## Current baseline

The [2026-11-27 reconciliation](maintenance/2026-11-27-baseline-reconciliation.md) identifies the published Atlas baseline and recovery records for historical Knowledge work.

- [API-001](milestones/API-001.md) is Closed / Accepted. The independent Resource Authoring API and Project-hosted consumer Library are verified on published Atlas main.
- The [Task & Scenario Property and Widget Authoring Suite](milestones/task-scenario-property-widget-authoring.md) is Closed / Accepted. [API-002](milestones/API-002.md) is Closed / Accepted. Studio authoring and independent prepared-session captures passed in attended and unattended execution. [API-003](milestones/API-003.md) is Closed / Accepted, including ordered media generation, worker recovery and verified production Session reuse. [API-004](milestones/API-004.md) retains the deferred resource versioning, distribution and update work.
- [TUT-000 GUI Task production](initiatives/TUT-000_GUI_Task_Production.md) records the accepted and published Slice 2–5 production scope, including Slice 5's two node-selection/view-interaction placements. Slice 5 does not claim generic List/Table/Tree/Option selection completion. The separately tracked [Resource Authoring write-path performance follow-up](initiatives/ATLAS-RESOURCE-AUTHORING-PERFORMANCE-FOLLOWUP.md) records observations only; no performance implementation is authorized. [Slice 8](milestones/TUT-000-SLICE-8.md) records published, technically accepted 8C.1, authorized 8C.2 authoring/lifecycle performance and the renumbered 8C.3 visual design.

- Most recently closed ATLAS-numbered product milestone: [ATLAS-047](milestones/ATLAS-047.md), Closed / Accepted 2026-11-17. Final implementation `5da83e3d0ff4ce553a6b55d592a7ec9c3feb97a9`; 456 focused tests/build passed, authoritative harvest 4 resolved 21/21 properties, and TUT-000 browser acceptance passed. ADR-0078 remains a technical ADR in Atlas with a dated implementation amendment. Tutorial production acceptance and UI/performance follow-ups remain nonblocking.

- Historical coverage: ATLAS-001 through ATLAS-037; see the [historical index](milestones/historical/Atlas_001-037_History.md).
- Governance bootstrap: [ATLAS-PLANNING-001](milestones/ATLAS-PLANNING-001.md), Accepted / Closed.
- ATLAS-039 remains Closed (2026-10-16); its verified checkpoint `71153eafa7194e3fd62781552090e2ad9028a1ea` is in published Atlas main.
- Earlier closed product milestone: [ATLAS-043](milestones/ATLAS-043.md), Closed / Accepted with qualifications on 2026-10-21 at implementation checkpoint `44ac9d18ea86aa0acd25fa4e13a9b50d03750c69`. Human acceptance covers the Slate authoring workflow and final Movie Studio layout; mixed Slate-plus-recorded-footage acceptance remains unverified.
- [ATLAS-044](milestones/ATLAS-044.md#knowledge-production-reconciliation--2026-11-10) remains In Progress, without a new closeout claim. The current local Knowledge path is editorially directed, source-indexed production: 29 specifications and four generated article identities were observed during the Media Container inspection. The October graph experiments remain historical evidence; Candidate C is not accepted as a recursive architecture.
- [ATLAS-045 — Recursive Semantic Graph Engine](milestones/ATLAS-045.md) remains Proposed with its existing experimental dependencies; it is not a prerequisite for the source-indexed Media Container milestone. Audio and final Movie end-to-end acceptance remain distinct planned work.
- [ADR-0077](decisions/0077-native-media-containers-and-object-centric-visual-production.md) records accepted Native Media Container architecture. [ATLAS-046](milestones/ATLAS-046.md#implementation-checkpoint--2026-11-10) is In Progress under separate implementation authorization. The authoring checkpoint and retained Movie output/projection slice are implemented and tested; browser/live acceptance and dependency discovery remain outstanding.
- The future [Atlas Hosted Platform](initiatives/Atlas_Hosted_Platform.md) is Deferred. Its architectural direction is recorded, but no deployment, model, hosting purchase, or implementation is selected or authorized.
- [Atlas HQ](hq/Atlas_HQ_Charter.md) defines the strategic planning workspace and its relationship to this repository, implementation work, and milestone conversations.
- Forward work: [Remaining Movie work and future milestones](roadmap/Atlas_Forward_Roadmap.md).
- Canonical implementation: [Atlas](https://github.com/SkipperPrime/atlas).
- Planning architecture and deferrals: [planning ADR index](decisions/README.md).
- Implementation technical decisions: [Atlas ADR index](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/README.md).

Milestone architecture and deferred-capability ADRs are authoritative planning decisions here.
They do not authorize implementation. Implementation-level technical ADRs and acceptance evidence
remain in Atlas; link to those records rather than copying their technical authority.

ATLAS-038 was accepted, integrated, published, and closed. The [post-038 repository consolidation](maintenance/2026-10-15-post-038-consolidation.md) is complete. This README and roadmap do not themselves authorize implementation.
