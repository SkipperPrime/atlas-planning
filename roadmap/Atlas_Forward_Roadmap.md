# Atlas Forward Roadmap

This roadmap starts after ATLAS-037. Statuses describe planning readiness, not implementation
authorization. ATLAS-042 Bumper work is accepted and ATLAS-043 Slate composition is closed with
qualified human acceptance; mixed Slate-plus-recorded-footage acceptance remains unverified.
ATLAS-044 remains active for product validation and architectural discovery; its current local
Knowledge production path is reconciled below. ATLAS-045 retains its proposed recursive-graph scope
and experimental prerequisites. ATLAS-046 implements Native Media Containers independently of that
research. The future [Atlas Hosted Platform](../initiatives/Atlas_Hosted_Platform.md) is deferred and
is not a prerequisite. Audio and final end-to-end Movie acceptance remain separate planned work.
ATLAS-040 retains its existing Performance & Optimization assignment.

## Resource authoring

The [Task & Scenario Property and Widget Authoring Suite](../milestones/task-scenario-property-widget-authoring.md) is Closed / Accepted. Its Studio workflow builds on [API-001](../milestones/API-001.md).

[API-002 — GUI Resource Authoring & Production Validation](../milestones/API-002.md) closed with human acceptance on 2026-12-01. Studio-authored Session Definitions, contextual occurrence configuration and scoped execution review supported independent TUT-000 captures in attended and unattended runs. [API-003 — Media Generation API & Execution Queue](../milestones/API-003.md) closed with human acceptance on 2026-12-02, including the Developer API, independent worker, still and Movie queue and production TUT-000 results. [API-004 — Resource Versioning, Distribution & Update Propagation](../milestones/API-004.md) retains its deferred scope.

[Slice 9 — Studio Performance & Responsiveness](../milestones/TUT-000-SLICE-9.md) is published, human accepted, and closed (2026-12-05). Its bounded activation and scoped workspace reads preserve operation-specific integrity admission. Relationship Graph development is deferred to a future unassigned dedicated milestone; Projection production readiness and Preview compatibility are deferred until the complete TUT-000 instructional media inventory has been generated and accepted. These deferrals retain unresolved observations rather than claim fixes; none is assigned to ATLAS-040.

## Current Knowledge production direction — 2026-11-10

The [ATLAS-044 reconciliation](../milestones/ATLAS-044.md#knowledge-production-reconciliation--2026-11-10)
records the shift from synthesis experiments to editorially directed, source-indexed article
production. Inspection found 29 Aria specifications and five active candidates across four articles,
with native editing, regeneration proposals and immutable provenance. These observations do not
establish a new implementation checkpoint or milestone closeout.

[ADR-0077](../decisions/0077-native-media-containers-and-object-centric-visual-production.md) accepts
passive content-local Media Containers referencing canonical production objects and approved exact
outputs. [ATLAS-046 — Native Media Containers](../milestones/ATLAS-046.md) is **In Progress**, separately authorized on 2026-11-10:

1. Shared passive block and editor/renderer integration.
2. Canonical producer references, exact outputs and placement approval.
3. Single-pass generation and conservative regeneration preservation.
4. Studio inspector, existing production navigation and passive preview.
5. Knowledge/Tutorial approved-output projection and dependency discovery.

Stages 1–3 establish the structural authoring foundation before further separately authorized Aria
production; media-bearing publication requires output approval and projection completion. All five
stages remain required for the milestone's stated completion. The authoring checkpoint and bounded
Movie-output projection slice are implemented; browser/live acceptance and dependency discovery
remain outstanding. Article generation, application execution and publication remain unauthorized. ATLAS-045 remains
Proposed; recursive graph compilation is not a prerequisite or extra synthesis stage for ATLAS-046.

## Historical discovery direction — ATLAS-044 → ATLAS-045

The following 2026-10-31 direction and experiment qualifications are retained as history. They do
not override the current bounded Knowledge production path above or change ATLAS-045's status.


**Recorded direction — 2026-10-31:** [ATLAS-044](../milestones/ATLAS-044.md) is In Progress and remains
the home for rapid isolated experimentation. A demonstrated conservative but insufficiently connected
domains; B provided richer deterministic semantic and operational evidence; initial C added typed
semantic proposals but did not implement recursive graphs of subgraphs. With original evidence
equalized, C's annotations did not consistently improve writing quality.

[ADR-0076](../decisions/0076-recursive-semantic-graph-architecture-and-level-invariant-synthesis-contract.md)
accepts one recursively compositional typed graph schema and a level-invariant synthesis ingestion
contract. The next ATLAS-044 experiment must automatically expose meaningful cross-domain
relationships for an arbitrary subject and allow decomposition through complete constituent graphs
to original evidence. Application-specific rules and prescribed domain categories are excluded.
The accepted direction does not accept Candidate C or declare recursive aggregation proven.

[ATLAS-045 — Recursive Semantic Graph Engine](../milestones/ATLAS-045.md) is **Proposed**. Its scope
covers persistent recursive graphs, cross-level identity and provenance, visualization, contextual
compilation, shared Knowledge/Tutorial/Movie ingestion, and evidence-safe compaction evaluation.
Full implementation begins only after successful ATLAS-044 experimentation and explicit user
acceptance. No production operation, implementation start, or delivery date is authorized here.

## ATLAS-038 — Movie Synthesis & Tutorial Companion Movies

**Status: Accepted / Closed (2026-10-15).** Slices 038A → 038B → 038C and the authorized corrective pass are accepted and integrated into published Atlas `main` / `origin/main`. Implementation checkpoint: `ac230c7c960d3e1f61ec70556c470096d2b2514d`; accepted, published closeout checkpoint: `64f436f705caae5c65800865e7abd1bb0081ab3c`. Subsequent repository consolidation is [complete](../maintenance/2026-10-15-post-038-consolidation.md).
See [ATLAS-038](../milestones/ATLAS-038.md) for scope, slices, dependencies, boundaries, and
acceptance criteria.

## ATLAS-039 — Application Layout Providers & Project Layout Presets

**Status: Closed (2026-10-16).** The Maya + Aria provider, Project-owned presets, reusable
authoring, explicit application and ordered Movie overrides are implemented. D verified all 14
Movie steps, native recording and retained playback. Implementation `71153eafa7194e3fd62781552090e2ad9028a1ea` is in published Atlas main;
closure follows the user's conditional 039D authority.
See [ATLAS-039](../milestones/ATLAS-039.md),
[ADR-0065](../decisions/0065-application-layout-providers-and-project-layout-presets.md), and the
discoverable [deferred capabilities register](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md).

ATLAS-042 **Bumper Library & Movie Integration** is Closed / Accepted (2026-10-20) for reusable
Atlas- and Project-scoped managed Bumpers, Movie attachment and transitions, and real ExoTools
playback through the main Movie presentation. The user confirmed that playback transitioned into
Movie footage and reached the end without looping or stalling. The closeout does not claim final
Movie end-to-end recording acceptance. See [ATLAS-042 closeout](../milestones/ATLAS-042.md#final-milestone-closeout--2026-10-20)
and [ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md).

ATLAS-043 delivered the bounded Slate composition scope below. Audio and final Movie end-to-end
acceptance remain separate follow-up work. Do not assign either to ATLAS-040, which remains
Performance & Optimization.

## ATLAS-043 — Movie Slate Composition

**Status: Closed / Accepted (qualified scope, 2026-10-21).** The user accepted the Movie Studio
Slate authoring workflow and final layout at implementation checkpoint
`44ac9d18ea86aa0acd25fa4e13a9b50d03750c69`. Mixed Slate-plus-recorded-footage human acceptance,
normal-browser Task/Scenario insertion, and mixed Preview/Export parity were not demonstrated
because the disposable acceptance host lacked its trusted instructional-library settings root.
The closure is qualified and does not claim those gates passed. See [ATLAS-043 closeout](../milestones/ATLAS-043.md#qualified-milestone-closeout--2026-10-21) and [ADR-0070](../decisions/0070-ordered-movie-presentation-components-and-slates.md).

The earlier [proposed recording-consistency scope](https://github.com/SkipperPrime/atlas-planning/blob/acecf77cd4cb9bbd54658117e67e0c411bdbed6c/roadmap/Atlas_Forward_Roadmap.md) is retained in history. Its broader provider/editor/restoration proposals are deferred under ADR-0066; the accepted ADR-0065 governs current scope and explicit application semantics. Aria content production is restored as bounded ATLAS-044 work; broader Aria 2.0 refinements outside that validation remain deferred.

The historical native Start Recording rejection did not recur in D; its root cause remains unknown.
Rejection-only diagnostics now preserve the actual failed matching condition without relaxing custody.
The successful capture has unresolved `display-callback-order` interaction-clock correlation. Carry
that qualified evidence into final Movie acceptance; do not treat it as a Layout Provider defect or
claim all Movie timing/presentation work passed. See the [039 closeout](../milestones/ATLAS-039.md).

## Historical roadmap reconciliation — 2026-10-21

The following snapshot preserves the initial assignments and delivery plan. ATLAS-044's Proposed
status and readiness assumptions here are historical; the current discovery/successor sequence is
recorded above. Other milestone assignments and deferred work remain unchanged.

| Work | Authoritative status | Assignment and evidence |
|---|---|---|
| ATLAS-040 — Performance & Optimization | Provisional | Existing assignment retained. Measure production workloads and prioritize observed bottlenecks; no broad redesign authorization is implied. |
| ATLAS-041 — Application Plugin & Execution | Closed / Accepted for bounded platform and normal Studio Movie-runtime integration | Public Application Plugin and registered-operation API accepted; Maya-specific workspace and full Movie production qualifications remain in its closeout. |
| ATLAS-042 — Bumpers | Closed / Accepted | Real ExoTools Bumper playback was user-confirmed; final Movie end-to-end acceptance remains separate. |
| ATLAS-043 — Slates | Closed / Accepted with qualifications | Human-accepted authoring/layout; mixed recorded-footage browser acceptance remains unverified. |
| Audio | Planned, unnumbered and unassigned | Distinct Movie capability; not implemented or accepted by ATLAS-042/043. Existing roadmap order places Audio before final Movie end-to-end acceptance. |
| Final Movie end-to-end acceptance | Planned/queued, unnumbered and unassigned | Includes recording/playback and final evidence; must preserve known ATLAS-039/041 timing and capture qualifications. |
| Public Application Plugin API | Accepted in ATLAS-041 | The developer-facing application extension contract is established. Plugin marketplace/distribution, signing/update management, and additional real application plugins remain deferred and unassigned under ADR-0066. |
| Atlas Link v0 (`@atlas`) | [ATLAS-047](../milestones/ATLAS-047.md) Closed / Accepted 2026-11-17; accepted ADR-0078 implementation amendment | Authoritative TUT-000 acceptance complete. TUT-001/TUT-008 binding acceptance follows their production; further adapter patterns, clearer resolution/review status and cold-load latency remain nonblocking follow-ups. |
| Atlas runtime LLM synthesis | Accepted strategic direction under ADR-0075; implementation deferred in Atlas Hosted Platform | Open-weight model families and inference runtimes are candidates only; exact license, hardware feasibility, model, and server remain unselected. It is not a prerequisite for ATLAS-044. |
| Aria harvest, semantic ingestion, end-to-end content production | ATLAS-044 Proposed as next local product priority | ATLAS-012 is historical semantic-ingestion work without a single accepted checkpoint; ATLAS-016 deferred a fresh Aria harvest. ATLAS-044 makes the immediate local harvest and content-production path explicit without depending on hosted collaboration or self-hosted inference. |
| Atlas Hosted Platform | Deferred strategic program; no implementation milestone allocations | Hosting portability, multi-user Projects, local agents, safe harvest promotion, and self-hosted synthesis are captured in ADR-0071–0075 and the initiative record. No hosting or model is selected. |

### Original local Aria delivery path (historical plan)

1. Use the isolated post-043 integration candidate as the starting point after focused triage of its unresolved persistence/discovery test failures and confirmation of the local runtime. Do not treat the current full-suite result as green.
2. Resolve only concrete harvest blockers, including the missing trusted instructional-library settings root, and verify source/application/plugin versions, Project identity, media custody, and pipeline inputs.
3. Run an authorized local Aria harvest into a versioned candidate through the existing Atlas application-knowledge pipeline.
4. Generate and review Knowledge and Reference, then Tasks and Scenarios, Tutorials, and Movies from the harvested source. Preserve provenance and use the current Codex-backed local synthesis workflow as a deliberate transition until the hosted open-weight service exists.
5. Review, correct, and accept generated content through existing candidate/revision workflows; project accepted content into Atlas Projection.
6. Validate preview, final rendering, and Projection with real Aria content. Repair defects discovered in production incrementally and in their owning scopes.
7. Keep Audio and final Movie end-to-end acceptance as distinct planned Movie work; do not declare them complete through ATLAS-044.
8. Schedule ATLAS-040 Performance & Optimization against measured bottlenecks from the real workload, not as a prerequisite.
9. Defer `@atlas` and Atlas-native LLM implementation unless a demonstrated dependency emerges.

ATLAS-044 is the bounded owner for this local delivery path. Its record keeps implementation
authorization separate from planning and identifies baseline/test triage and harvest readiness as
preconditions. No delivery date is assigned. The hosted platform and its workstreams remain deferred
until explicitly activated; they are deliberately not inserted into ATLAS-044 dependencies.

## ATLAS-040 — Performance & Optimization

**Status: Provisional.** Focus on project opening, harvesting, Knowledge/Tutorial/Movie loading,
synthesis context preparation, and Projection responsiveness. Use measured production workloads
to prioritize changes; this is not an authorization for a broad architecture redesign.

On 2026-11-27, the cold Aria Knowledge library took several minutes to enable editing during baseline verification. Record this workload for ATLAS-040 prioritization. The production build also repeated the existing Vite warning for minified chunks over 500 kB. Its effect on library loading is unknown. The [ATLAS-046 build checkpoint](../milestones/ATLAS-046.md) records the earlier advisory.

## ATLAS-041 — Composable Layout Sub-Tasks & Application Plugin Extensibility

**Status: Closed / Accepted (2026-10-19) for the bounded platform scope.** The public Application
Plugin API, Maya reference integration, Project-registered immutable Layout Sub-Task definitions,
typed authoring, exact-code execution authority, portability, persistent developer test workflow,
and normal Studio Movie execution with occurrence-local code/property overrides are accepted.
Implementation checkpoint `fe6b42822127c42d78fe5ac648bdf4afc2f45128` is in published Atlas main.
The final Movie run verified Launch → Open Scene → Open Aria → Apply Layout Preset → Select Object
→ Capture Screen State. It retained a 3840 × 1504 capture but did not frame the selected object;
no Movie recording/playback occurred. Maya workspace repeatability, precise shared dock sizing,
camera framing, and native shutdown qualifications remain separate application-specific follow-ups.
See the [closeout](../milestones/ATLAS-041.md#final-milestone-closeout--2026-10-19),
[ADR-0067](../decisions/0067-composable-layout-subtasks.md), and
[ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md).

Continue **ATLAS-044 architectural discovery** before activating the proposed ATLAS-045 engine.
The broader Aria content-production objective remains; Audio and final Movie end-to-end acceptance
are distinct Movie priorities. ATLAS-040 keeps its Performance & Optimization assignment;
hosted-platform implementation remains deferred.

## Deferred initiatives and future directions

- [Atlas Hosted Platform](../initiatives/Atlas_Hosted_Platform.md): centrally hosted authoring and
  shared Projects, local execution agents, versioned harvest promotion, and controlled open-weight
  runtime synthesis. Deferred; workstreams have no sequential milestone allocations yet.

- Atlas setup, design, and implementation workflow.
- Atlas-native LLM integration beyond the strategic self-hosted direction in ADR-0075.
- Atlas Link v0 follow-ups: [ATLAS-047](../milestones/ATLAS-047.md) is Closed / Accepted under amended [ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md). Remaining Tutorial production acceptance, adapter coverage and UI/performance considerations are listed in its nonblocking follow-ups.
- Broader Knowledge and publication refinements not essential to the initial Aria 2.0 launch.

These additional directions have no milestone number, dependency, or implementation authorization.

### ATLAS-041 Application Plugin extension

The bounded plugin and registered-operation work is closed as described above. Remaining application-
specific behavior is explicitly qualified in the closeout; it does not reopen the public plugin
contract or alter ATLAS-039 closure.

## ATLAS-042 — Bumper Library & Movie Integration

**Status: Closed / Accepted (2026-10-20).** Import reusable opening videos into the existing
Atlas user-scope and Project-owned media boundaries, then reference one optional Bumper from a
Movie. Add, replace, remove, cut, and dissolve are presentation operations; they do not add an
Ordered Assembly item or rerun Movie execution. Existing Movie-local timestamps remain unchanged;
the composition applies the `B - D` offset once at final presentation. The real ExoTools Bumper was
visually accepted in the main Movie playback. Final Movie end-to-end acceptance remains deferred.
See [ATLAS-042 closeout](../milestones/ATLAS-042.md#final-milestone-closeout--2026-10-20) and
[ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md).

ATLAS-043 owns Slate composition. ATLAS-044 remains active, ATLAS-045 retains its proposed research
scope, and ATLAS-046 is the separately authorized Native Media Container milestone. Audio and final
end-to-end Movie acceptance remain distinct follow-up work. ATLAS-040 remains Performance & Optimization.

## Atlas Link v0 contract reconciliation — 2026-11-13

The original local delivery path's `@atlas` deferral remains a historical planning record.
Accepted technical [ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md)
now supplies the bounded contract for deterministic `label` and `icon` reuse in existing Knowledge
and Tutorials. Its initial source scope is Aria's main window and Split Maps View/shared controls;
acceptance uses TUT-000, TUT-001 and TUT-008. TUT-008 is the existing Split Maps identity, not a new
TUT-002. No harvesting, tutorial generation, implementation branch or milestone allocation is
authorized by this documentation checkpoint. Broader semantic expressions remain excluded.

## Atlas Link v0 Phase 1 authorization — 2026-11-15

[ATLAS-047](../milestones/ATLAS-047.md) registers the user-authorized isolated preparation phase. The 2026-11-13 reconciliation above remains the historical documentation-only checkpoint. Phase 1 stops with an annotation proposal; source application, extraction, harvest and content binding require the subsequent confirmation/authorization.

## Atlas Link v0 accepted closeout — 2026-11-17

[ATLAS-047](../milestones/ATLAS-047.md) is Closed / Accepted at `5da83e3d0ff4ce553a6b55d592a7ec9c3feb97a9`.
The 2026-11-13 documentation checkpoint and 2026-11-15 Phase 1 gate above remain historical.
Subsequent explicit authorization delivered cross-language extraction, extensible explicit properties,
shared resolution and authoritative TUT-000 acceptance: harvest 4, 21/21 resolved, 456 focused tests
and production build passed. TUT-001/TUT-008 acceptance is deferred to their production, not a closure
blocker. No additional development, merge or push follows automatically from closeout.
