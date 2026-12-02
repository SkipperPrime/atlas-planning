# Atlas Master Milestones

This is the canonical planning index for Atlas milestones. Historical facts link to the
implementation repository; prospective scope and governance live here.

## Status snapshot

| Range | Registry disposition |
|---|---|
| ATLAS-001–014 | Historical foundations and implementation sequences; see qualifications and evidence gaps in the [historical index](../milestones/historical/Atlas_001-037_History.md). |
| ATLAS-015–026 | Semantic and Knowledge research/product milestones; outcomes range from completed architecture/product proof to explicitly failed or qualified experiments. |
| ATLAS-027–034 | Knowledge/Tutorial integration, production, and Projection work; several records retain human-review, deferred, or partial status. |
| ATLAS-035–037 | Closed/accepted product milestones; ATLAS-036 and ATLAS-037 checkpoints are verified below. |
| ATLAS-PLANNING-001 | Accepted / Closed; original planning checkpoint `419dae60ceb24137d0535a01926c2266c2355680`. |
| ATLAS-038 | Accepted / Closed 2026-10-15; implementation published and verified on Atlas `origin/main` at `64f436f705caae5c65800865e7abd1bb0081ab3c`. |
| ATLAS-039 | Closed 2026-10-16 under explicit conditional closeout authority; live layout, ordered Movie recording and retained preview passed. Implementation `71153eafa7194e3fd62781552090e2ad9028a1ea` is in published Atlas main. See [acceptance and qualified recorder evidence](../milestones/ATLAS-039.md) and [deferred capabilities](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md). |
| ATLAS-040 | Provisional; Performance & Optimization remains the established candidate assignment. |
| ATLAS-041 | Closed / Accepted 2026-10-19 for its bounded Application Plugin, registered Layout Sub-Task, developer workflow, and normal Studio Movie integration scope. Implementation `fe6b42822127c42d78fe5ac648bdf4afc2f45128` is in published Atlas main. Maya workspace repeatability, exact shared dock sizing, camera framing, shutdown, and full Movie recording/playback remain qualified follow-ups; see [closeout evidence](../milestones/ATLAS-041.md#final-milestone-closeout--2026-10-19). |
| ATLAS-042 | Closed / Accepted 2026-10-20 — reusable Atlas and Project Bumper assets and Movie presentation composition; real ExoTools Bumper playback was visually accepted. Slate, Audio, and final Movie end-to-end acceptance remain deferred; see [ATLAS-042 closeout](../milestones/ATLAS-042.md#final-milestone-closeout--2026-10-20) and [ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md). |
| ATLAS-043 | Closed / Accepted (qualified scope) 2026-10-21 — human-accepted Movie Studio Slate authoring/layout; mixed Slate-plus-recorded-footage human acceptance and trusted Task/Scenario discovery remain unverified. See [closeout](../milestones/ATLAS-043.md#qualified-milestone-closeout--2026-10-21) and [ADR-0070](../decisions/0070-ordered-movie-presentation-components-and-slates.md). |
| ATLAS-044 | In Progress — product validation and architectural discovery; no new closeout. The [2026-11-10 reconciliation](../milestones/ATLAS-044.md#knowledge-production-reconciliation--2026-11-10) records the current editorially directed, source-indexed Knowledge production path and preserves earlier experiments. Candidate C is not accepted as the recursive architecture. |
| ATLAS-045 | Proposed — [Recursive Semantic Graph Engine](../milestones/ATLAS-045.md), governed by [ADR-0076](../decisions/0076-recursive-semantic-graph-architecture-and-level-invariant-synthesis-contract.md). Full implementation follows successful ATLAS-044 experimentation and explicit user acceptance; planning allocation only. |
| ATLAS-046 | In Progress — [Native Media Containers](../milestones/ATLAS-046.md), governed by accepted planning [ADR-0077](../decisions/0077-native-media-containers-and-object-centric-visual-production.md). Five stages reuse shared content, canonical production, exact output approval, generation preservation, Studio and projection. Implementation separately authorized; authoring checkpoint implemented and tested with a bounded Movie output/projection slice. Browser/live acceptance and dependency discovery remain outstanding; no ATLAS-045 dependency. |
| ATLAS-047 | Closed / Accepted (2026-11-17) — [Atlas Link v0](../milestones/ATLAS-047.md). Final implementation `5da83e3d0ff4ce553a6b55d592a7ec9c3feb97a9`; ADR-0078 amended for extensible explicit/extracted properties. 456 focused tests/build passed; authoritative Aria harvest 4 resolved 21/21 properties and TUT-000 browser acceptance passed. TUT-001/TUT-008 production acceptance and bounded follow-ups remain nonblocking. |
| [API-001](../milestones/API-001.md) | Closed / Accepted (2026-11-27). Independent Resource Libraries and native programmatic authoring. Published implementation `c10def2ba14c86cf3309c653cc2b44221a012c2b`. |
| [Task & Scenario Property and Widget Authoring Suite](../milestones/task-scenario-property-widget-authoring.md) | Closed / Accepted (2026-11-30). Studio definition editing, consumer preview and production Aria Tasks. |
| [API-002](../milestones/API-002.md) | Closed / Accepted (2026-12-01). Studio Session authoring, scoped execution review and independent TUT-000 captures on a shared prepared environment passed in attended and unattended modes. |
| [API-003](../milestones/API-003.md) | Slices 1–5 accepted. Both corrected Slice 6 production placements pass preflight. The dedicated Maya worker is waiting on Autodesk sign-in startup before the queue can demonstrate capture and reuse. |
| [API-004](../milestones/API-004.md) | Deferred. Resource Versioning, Distribution & Update Propagation. |

The [Atlas Hosted Platform](../initiatives/Atlas_Hosted_Platform.md) is a deferred strategic program governed by ADR-0071–0075. It has no numbered implementation milestones, dates, hosting selection, or authorization. It is not a prerequisite for ATLAS-044.

## Verified recent implementation checkpoints

| Milestone | Checkpoint | Evidence |
|---|---|---|
| ATLAS-036 | `6096d0a786029fcfd7af85d725e8544c3ce4a7bf` | [Movie closeout](https://github.com/SkipperPrime/atlas/blob/main/docs/audits/ATLAS-036-CLOSEOUT.md) |
| ATLAS-037 | `da47e71f3bac50a61f8c597dfb4358793ed27103` | [Projection closeout](https://github.com/SkipperPrime/atlas/blob/main/docs/audits/ATLAS-037-CLOSEOUT.md) |
| ATLAS-039 | `71153eafa7194e3fd62781552090e2ad9028a1ea` (published in Atlas main) | [Final UX and acceptance](https://github.com/SkipperPrime/atlas/blob/71153eafa7194e3fd62781552090e2ad9028a1ea/docs/audits/ATLAS-039D-ACCEPTANCE.md) |
| ATLAS-041 | `fe6b42822127c42d78fe5ac648bdf4afc2f45128` (published in Atlas main) | [Final bounded platform and normal Studio Movie acceptance](../milestones/ATLAS-041.md#final-milestone-closeout--2026-10-19); closed with application-specific and full Movie production qualifications. |
| ATLAS-043 | `44ac9d18ea86aa0acd25fa4e13a9b50d03750c69` (published in Atlas main) | [Qualified human-accepted Slate authoring/layout closeout](../milestones/ATLAS-043.md#qualified-milestone-closeout--2026-10-21); mixed recorded-footage browser acceptance remains unverified. |

The later maintenance checkpoint `d15cce1f7ac7b166f320c8db2bd44d5ea00c946c` consolidates the
accepted history on implementation `main`; it is not the ATLAS-037 acceptance checkpoint.

## Lifecycle

Prospective lifecycle:

**Proposed → Authorized → In Progress → Verification → Accepted → Closed**

Explicit alternate states are **Blocked**, **Deferred**, **Superseded**, and **Cancelled**. A
milestone has one lifecycle state at a time. Dependencies and blockers are recorded separately;
they explain readiness and do not silently substitute for a lifecycle state.

Track evidence independently from lifecycle:

- **Implementation completed** — authorized implementation scope is present.
- **Tests documented** — commands and results are recorded, with their scope and failures.
- **Freshly verified** — required checks were run against the identified checkpoint.
- **Live validated** — required behavior was demonstrated in the named real or acceptance environment.
- **Human accepted** — explicit acceptance or another recorded disposition exists.
- **Closed and checkpointed** — closure requirements below are met and a checkpoint is traceable.

Do not infer one evidence state from another. In particular, passing tests do not establish live
validation or human acceptance.

## Required milestone record

Each prospective milestone document states:

1. Objective, scope, exclusions, and authorization boundary.
2. Lifecycle state, evidence state, dependencies, and blockers as separate fields.
3. Acceptance criteria and the evidence required to satisfy each one.
4. Canonical technical ADR links and source milestone/audit links.
5. Intended implementation branch; actual branch and checkpoint at closeout.
6. Verification commands/results, live environment when relevant, human disposition, and deferred work.

Historical records preserve only facts supported by surviving Atlas evidence. Unknown titles,
dates, branch names, checkpoint SHAs, and acceptance outcomes remain explicitly unknown.

## Authorization and closeout

Planning a milestone does not authorize implementation. The milestone record must identify the
authorized scope and any restricted data, external-system, or publication boundary before work
starts. Changes outside that boundary require a separate authorization.

A milestone closes when:

1. Authorized scope is complete, or its outcome is explicitly qualified.
2. Verification evidence and its limits are recorded.
3. Human acceptance or another explicit disposition is recorded.
4. The authoritative implementation checkpoint is identified where available.
5. The planning registry and milestone record agree on status.
6. Development worktrees are reviewed and obsolete ones are removed after safe integration.

Worktree cleanup is review, not automatic deletion: preserve unmerged commits, unique branches,
stashes, valuable data, and dirty or active work until safely reconciled. Never rewrite accepted
history as part of routine closeout.

## Traceability and technical decisions

Implementation branch names and full commit SHAs are recorded only when verified in Git or an
authoritative audit. A branch name is not itself evidence of acceptance. Checkpoint SHA from an
implementation repository is distinct from a planning bootstrap commit.

Technical ADRs live only in Atlas at [`docs/adr/`](https://github.com/SkipperPrime/atlas/tree/main/docs/adr/).
Planning records link to the governing ADRs and retain amendments and supersession history; they
do not copy or supersede technical decisions. Planning-specific conventions are indexed in
[`decisions/README.md`](../decisions/README.md).

The [historical registry](../milestones/historical/Atlas_001-037_History.md) is an index, not a
replacement for implementation audits. The [forward roadmap](Atlas_Forward_Roadmap.md) begins at
ATLAS-038 and remains subordinate to explicit milestone authorization.

### ATLAS-041 Application Plugin extension

[ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md) and
the [A–F plan](../milestones/ATLAS-041-APPLICATION-PLUGIN-PLAN.md) governed the bounded plugin,
registered-operation, and portability work. Its final acceptance and qualified follow-ups are
recorded in the [ATLAS-041 closeout](../milestones/ATLAS-041.md#final-milestone-closeout--2026-10-19).
