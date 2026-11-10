# ATLAS-046 — Native Media Containers

**Status:** In Progress
**Authorization:** Implementation explicitly authorized by the user's 2026-11-10 ATLAS-046 request; no production article generation, live Maya/media execution, acceptance, or publication
**Owner/reviewer:** Codex implementation; user-led editorial and live acceptance
**Intended implementation branch:** Existing authorized checkout, per implementation request
**Implementation branch:** `atlas/main`, existing working tree
**Implementation checkpoint:** Partial scoped commit `12dc0d66c36cb57f90386cbd8750b011ff6020d8` on `main`; complete verified production integration still includes preserved uncommitted foundation/generation work (see Git preservation below)
**Planning baseline:** `main` at `445eb68ba5c3aff2f1656cda37fffc1ab3beccda`, clean before this update
**Planning checkpoint:** This authorized preservation commit; no merge or push
**Dependencies:** [ADR-0077](../decisions/0077-native-media-containers-and-object-centric-visual-production.md); existing shared content, Knowledge editorial lifecycle, Library authoring, Movie/Tutorial outputs, and destination projection
**Blockers:** No structural blocker to planned-media article generation. Full milestone acceptance still requires browser/live proof and derived dependency discovery; additional output families are explicitly unsupported.

## Objective

Author complete Knowledge/Tutorial prose with stable passive Media Containers, configure canonical
production later, review exact outputs, and publish approved media without regenerating prose or
silently replacing published output. Reuse Atlas's native content, candidate, execution, and
publication owners. This is the bounded structural milestone preceding further parallel Aria
Knowledge production, not authorization to produce the remaining catalog.

## Scope and boundaries

The five stages below implement the accepted planning architecture in ADR-0077. They add no global
container store, parallel versioning system, asset-first attachment workflow, duplicate dependency
graph, generalized media application, or execution engine. Preserve the source-indexed single-pass
composition contract; no graph compilation, extra provider stages, or automatic reference discovery.

Implementation must preserve the four existing Aria articles, all their candidates and editorial
revisions, the 29 production specifications, immutable generation receipts, pinned harvest/source
evidence, media plans, and experimental archives. No automatic candidate migration or historical
receipt rewriting is included. Existing specification-local demonstrations remain requirements
unless separately configured through canonical supported authoring APIs.

Use disposable Projects/candidates and a stub provider for mutation tests. No production Aria
generation, acceptance, publication, or application execution is authorized by this plan. A future
explicitly authorized live acceptance run uses disposable content and a disposable destination;
it does not authorize publishing to the ExoTools production website.

## Inspection basis and implementation map

The 2026-11-10 read-only inspection and the user's acceptance of its direction are the design basis.
The inspected implementation was local `atlas` on `main`, base
`c2b0cb39bce02d40a87fa8d44e275972dbbfa009`, with substantial existing modified/untracked work.
Do not mistake that SHA for an implementation checkpoint of the production workflow. Reinspect
current contracts and preserve unrelated work before implementation; exact schema/API details remain
owned by Atlas. No accepted implementation or live Media Container demonstration is claimed.

Observed Aria state: Project `project.477e764a-962a-4166-9420-0e47561300c2`, 29 specifications,
five active candidates across `article.aria-001`, `article.aria-003`, `article.aria-012`, and
`article.aria-028`; Article 001 has two candidates. Article 003 has four stable sections and an
editorial overlay. The production resources are `production/aria/README.md`,
`production/aria/articles/003.json`, and the native Project's Knowledge lifecycle/receipt records.
The production README contains historical inventory statements; fresh native records control counts.

All paths below are implementation-repository paths, not new planning-side authorities.

| Owner / extension point | Implementation locations and symbols |
|---|---|
| Shared content and editing | `src/core/instructional-content.ts` (`AuthoredContentBlock`); `src/ui/studio/authored-rich-adapter.ts`; `AuthoredSectionEditor.tsx`; shared authored-content render/text adapters |
| Knowledge and Tutorial content | `src/knowledge/knowledge-content.ts`; `src/core/tutorial-forward.ts`; `src/ui/studio/KnowledgeArticleContent.tsx`; `TutorialsWorkspace.tsx` |
| Save, branch, accepted revision | `src/project/knowledge-product-lifecycle-store.ts`: `saveKnowledgeProductCandidateEdit`, `branchKnowledgeProductCandidate`, `applyKnowledgeProductGeneratedRevision`, `saveKnowledgeProductHumanRevision` |
| Generation and receipts | `src/host/production-regeneration.ts` (`productionResponseSchema`, `regenerateProduction`); `src/knowledge/knowledge-production.ts` (`prepareProductionContent`); `src/project/knowledge-production-store.ts` |
| Canonical producers | `src/host/component-authoring.ts` (`writeProjectComponent`); Library discovery/reference consumers; `src/core/task.ts`, `scenario-forward.ts`, `movie.ts`; `src/host/movies.ts` |
| Output custody and lineage | `src/host/movie-media.ts`, `movie-executions.ts`; `src/core/tutorial-evidence.ts`; `src/project/tutorial-executions.ts`; `src/core/tutorial-render.ts`; `src/host/tutorial-render-artifacts.ts` |
| Existing production UI | `src/ui/studio/ComponentsWorkspace.tsx`, `ScenarioAssembly.tsx`, `MoviesWorkspace.tsx`, `MoviePreview.tsx`, `ProductMovies.tsx` |
| Projection and dependencies | `src/core/knowledge-materialization.ts`; `src/project/destination-projection.ts`, `destination-projection-assets.ts`, `tutorial-scenario-references.ts`; `src/core/tutorial-collection-materialization.ts`; `publicKnowledgeProjection` in `knowledge-production.ts` |

## Implementation stages

Each stage is a bounded review unit. Add failing contract/UI tests, implement the smallest native
extension, run the focused tests and TypeScript checks, then record evidence before proceeding.
The original planning sequence is retained below; the implementation checkpoint records actual coverage. Stage 1 supplies the shared
block; stage 2 supplies verified bindings; stage 3 consumes both in generation; stage 4 exposes them;
stage 5 completes publication and dependency inspection.

### 1. Shared passive content block and editor/renderer integration

- [x] Extend `AuthoredContentBlock` with a stable content-local `media-container`, bounded caption,
  accessibility/presentation values, and structured unresolved visual requirements. Placement is
  canonical content order, not a separately mutable index. Reuse owner-qualified identity rules.
- [x] Update strict validation, deterministic serialization, rich-editor conversion and passive
  rendering across Knowledge and Tutorial prose/steps. Preserve legacy image/content readers.
  Audit other shared-content consumers for explicit support/rejection; do not widen procedural units.
- [x] Use existing editorial overlays, Save, branch, and Tutorial representations. Read old
  specification plans compatibly; do not bulk insert blocks into production candidates.

**Acceptance:** Requirement-only content saves/reloads with no Maya scene, network, session, or
producer. Editor round-trip preserves all fields and IDs. Duplicate local IDs fail clearly.
Save keeps candidate count and generation receipt unchanged; branch retains local IDs/references
with independent captions. Tutorial ordering and TaskUse/ScenarioUse behavior remain unchanged.

**Test homes:** `tests/authored-content.test.ts`, `authored-rich-adapter.test.ts`,
`authored-rich-editor.test.tsx`, `tutorial-forward.test.ts`, `knowledge-authoring-lifecycle.test.ts`.

### 2. Canonical producer references, exact output binding, and approval

- [x] Resolve a discriminated Task/Scenario/Movie producer via native APIs; distinguish unresolved
  requirements, missing objects, ambiguous Library resolution, and actual execution readiness.
  Keep Scenario membership at its canonical owner. No new public execution route is included.
- [ ] Add a bounded output-reference adapter for existing retained execution artifacts, Tutorial
  procedure images/receipts, Movie captures and Movie renders. Verify identity, producer lineage,
  project/library custody, bytes/digest, and the supported source revision/execution basis.
- [x] Where needed, minimally extend the existing Movie artifact record to retain source revision
  and sufficient render lineage; never retrofit unverifiable historical provenance.
- [x] Store distinct selected and approved output bindings with placement-specific approval
  provenance through existing content persistence. Reject stale approval/apply requests.

**Acceptance:** Task, Scenario and Movie references resolve independently; arbitrary paths and URLs
cannot substitute for a producer. Missing, ambiguous, wrong-producer, cross-project-invalid,
missing-byte and corrupt-digest outputs fail explicitly. Selecting B preserves approved A until
explicit approval. A later producer run leaves A pinned. No operation fabricates an execution receipt.

**Test homes:** `tests/movie-media.test.ts`, `movie-execution-source-snapshot.test.ts`,
`tutorial-execution-evidence-persistence.test.ts`, `tutorial-render-artifacts.test.ts`, plus focused
new Media Container binding tests in the existing test suite.

### 3. Single-pass generation output and regeneration preservation

- [x] Extend the existing structured provider response with ordered prose and visual requirements;
  host-assign new local IDs and validate any explicitly supplied canonical references. Use compact
  source evidence and the existing one-call request, exact prompt, receipt and proposal mechanisms.
- [x] Reconcile existing containers by stable anchors. Preserve canonical bindings/output approvals
  unless explicitly edited. Missing, duplicated, ambiguous or unapproved anchor relocation fails
  visibly rather than falling back to paragraph indexes or silent removal.
- [x] Keep section-only edits scoped, current manual edits as the baseline, and native Preview →
  Save / Save as New Candidate / Discard semantics. Receipt history is immutable.

**Acceptance:** A stub-provider call returns prose plus a planned block without resolving application
resources. Generation alone creates no candidate; Save preserves identity, branch creates one
independent candidate, discard preserves the baseline. Section regeneration preserves other sections
byte-for-byte and retains target-section bindings. One-time instructions remain request-local.
Bad anchors fail before commit; stale baselines and duplicate apply requests retain existing guards.

**Test homes:** `tests/production-regeneration.test.ts`, `knowledge-production.test.ts`,
`knowledge-product-lifecycle-content.test.ts`, `knowledge-production-review.test.tsx`.

### 4. Studio inspector, production navigation, and passive output preview

- [x] Add a selectable inline placeholder/media view and inspector for purpose, desired state,
  resource requirements, producer, output selection/approval, caption and accessibility settings.
- [x] Reuse Components/Scenario/Movie authoring navigation. Show unsupported execution contexts
  explicitly; do not create hidden wrappers. Passive inspection never invokes Tutorial preparation.
- [ ] Derive an article/Tutorial Media Production overview from its content. Keep pending state
  scoped and preserve unsaved-edit, candidate selection, and concurrent-write protections.

**Acceptance:** Actual Studio browser tests on temporary records prove reading, selecting, passive
previewing and editing make zero provider/execution calls. Existing authoring views open the correct
canonical objects. Selected vs approved outputs are distinguishable. Caption and binding edits
survive reload; unresolved requirements remain inspectable without resources. Navigation guards work.

**Test homes:** existing authored-editor, Knowledge review, `studio-tutorial-render.test.ts`, and
Movie UI tests; disposable browser interaction evidence, including no-execution assertions.

### 5. Knowledge publication, approved output projection, and dependency discovery

- [x] Extend native Knowledge materialization and destination asset transfer/receipt validation for
  approved embedded outputs; integrate Tutorial passive presentation under its existing projection
  path. Retain accepted-source and destination custody rules. Define explicit unresolved-media
  eligibility feedback without choosing unapproved/latest outputs.
- [x] Resolve exact approved pins on every projection. Public markup/payloads contain only media,
  caption, accessibility and reader presentation; private projection receipts retain native lineage.
- [ ] Extend derived usage discovery across Knowledge and Tutorials, including distinct candidates
  and accepted revisions. Traverse canonical Scenario/Movie relationships for transitive Task uses;
  identify exact retained-output consumers without a duplicate persisted dependency graph.

**Acceptance:** Two independent placements reuse one output with different captions. Rerendering,
reopening and reprojecting cannot advance an approved pin; explicit output revision uses native
history. Missing/corrupt pinned output fails without recapture/substitution. Public payloads exclude
internal identities, instructions and paths. Task changes reveal direct and Scenario/Movie-mediated
placements. Existing Tutorial playback/callout timing and projection conflict/rollback checks pass.

**Test homes:** `tests/destination-projection-assets.test.ts`, `destination-projection.test.ts`,
`tutorial-destination-projection.test.ts`, `movie-destination-projection.test.ts`, plus focused
container materialization and usage-inventory coverage.

## First end-to-end acceptance case

This is a future acceptance protocol, not permission to execute it now. Use a disposable Project,
article and destination. Run deterministic/stub-provider coverage first; separately authorize any
real provider, application capture, candidate acceptance and destination write needed for live proof.

1. Generate one article with complete prose and a planned Media Container through the single-pass
   production route. Review and explicitly save it. Retain the exact request/receipt and candidate ID.
2. With no Maya scene or Aria network configured, save/reload and inspect the same unresolved block.
3. Later configure a supported canonical Movie using existing Library-authored Task/Scenario uses
   and supported application resources, through existing authoring APIs. Bind that Movie explicitly.
   A Movie is the chosen supported test producer, not an implicit wrapper for another producer type.
4. Under separately granted execution authority, produce and retain output A through the existing
   Movie execution/render workflow. Record exact output identity, digest and source lineage.
5. Preview A passively, approve it for the container and Save. Confirm the Knowledge candidate ID,
   original generated prose/receipt, stable section/container IDs and unrelated content are preserved;
   only the intended editorial binding changes. No further LLM call occurs.
6. Under explicit disposable-test acceptance/publication authority, select the accepted content and
   project A into the disposable destination. Verify visible media and private canonical lineage,
   with no private configuration in the public payload.
7. Rerun the same producer to output B. Reopen and reproject the published article: A remains pinned.
   Show B as available for review without changing approval. Verify explicit replacement follows
   existing editorial revision/publication controls and historical A remains inspectable.
8. Reuse A in a Tutorial and another article with different captions. Confirm passive rendering,
   independent presentation, native Tutorial sequencing, and dependency discovery for all placements.

Record provider/execution counts, before/after candidate and receipt fingerprints, selected/approved
output IDs/digests, publication receipts, browser evidence and environmental limits. Stub tests prove
contracts; they do not establish real capture quality or live acceptance. A missing admitted runtime
is an explicit live-acceptance blocker, never an invitation to add an execution engine.

## Dependencies, risks, and deferred work

Shared-content validation is strict; every relevant renderer/editor/serializer needs a lossless
compatibility audit. Local block IDs must not become global container identities. Candidate identity
differs from catalog article identity, and Movie relationship endpoints must retain their native
meaning. Current image preservation by value/index is insufficient for regeneration anchors.
Movie artifact fingerprints alone may lack reconstructible lineage. Retention/custody of approved
outputs must survive subsequent runs and shared-output projection updates.

Direct standalone Task capture has no verified public retained-output root; direct schema-4 Scenario
execution is unsupported. Movie and constrained Tutorial preparation paths are not interchangeable
with a universal executor. Tutorial Preview may execute. Keep all these limits visible.

No conflict with existing content/production ownership is intended: ADR-0026, ADR-0060, ADR-0062,
ADR-0063 and ADR-0064 remain authoritative. ADR-0076/ATLAS-045 graph research is not a prerequisite;
its historical scope/status remains intact. The planning registry had no separate numbered
Knowledge Production milestone; this allocation does not renumber or claim completion of ATLAS-044.

Stages 1–3 are the structural authoring foundation for subsequent separately authorized article
production. Output binding/approval and stage 5 must be complete before media-bearing publication;
ATLAS-046 closes only after all five stages and its stated acceptance evidence are addressed.
Deferred: new standalone execution APIs, bulk capture scheduling, automatic media replacement,
generalized media search/management, GIF production, and broader Movie/hosting work.

## Canonical decisions and evidence

- Governing [ADR-0077](../decisions/0077-native-media-containers-and-object-centric-visual-production.md), including links to implementation ADR-0021/0026/0060/0062/0063/0064.
- [ATLAS-044 production reconciliation](ATLAS-044.md#knowledge-production-reconciliation--2026-11-10); [ATLAS-045](ATLAS-045.md) remains a separate proposed research successor.
- Read-only inspection and current user approval are planning evidence, not an implementation audit or published checkpoint. Prior experiment artifacts remain historical evidence, not native media acceptance.

## Implementation checkpoint — 2026-11-10

The subsequent implementation request authorized source changes in the existing checkout and
prioritized the authoring checkpoint ahead of output-family breadth. The original planning evidence
below remains historical; its authorization status is superseded by this checkpoint.

- **First checkpoint implemented:** shared passive `media-container`, strict bounded validation,
  content-local host-assigned IDs, lossless rich-editor serialization, read representation and an
  inline inspector. Knowledge and Tutorial authored content round-trip without execution.
- **Generation and revisions:** the native single-composition response accepts ordered prose and
  planned media. Exact protected anchors retain production bindings; missing, duplicated, reordered,
  or moved anchors fail visibly. Placement moves are conservatively rejected by block position.
  Native proposals, explicit Save/branch/discard, overlays and historical receipts are reused.
- **Canonical configuration:** Task/Scenario Library resolution and Movie resolution, deferred
  requirements, existing authoring navigation, independent caption/alt/presentation editing.
  No Scene, network, application session or capture is required to save planned media.
- **Supported output slice:** retained Movie rendered artifacts with exact artifact/revision/digest
  and reconstructible render basis. Future Movie renders retain this basis. Selected and approved
  bindings remain distinct; lineage and bytes are checked before approval inspection and projection.
  Unchanged bindings survive routine prose/caption saves even when media is unavailable.
- **Publication:** existing Knowledge single/collection and Tutorial collection materializers and
  destination transfer/receipt mechanisms publish only approved pins. Temporary destination tests
  verify later Movie artifacts do not change the approved output. No live destination was written.
- **Verification:** 19 focused files / 403 tests passed before final boundary refinements; the final
  affected-file rerun passed 8 files / 227 tests. `npm run build` passed TypeScript and Vite
  (439 modules; existing bundle-size warning). `git diff --check` passed in both repositories.
  A read-only planning check verified 86 local file links and registry/metadata agreement.
  UI evidence is jsdom/editor interaction, not actual-browser or live capture acceptance.
- **Preservation:** no production Aria records, catalog, harvest, original receipts or media were
  written. All mutation tests use disposable records. No implementation/planning commit or push.

Key implementation homes: `src/core/media-container.ts`, `src/knowledge/production-media.ts`,
`src/host/media-container.ts`, `src/ui/studio/MediaContainerView.tsx`, existing authored-content
adapters, `production-regeneration.ts`, production/lifecycle stores and destination materializers.
Focused tests: `media-container*.test.*`, `production-regeneration.test.ts`, rich-editor/adapters,
Knowledge lifecycle, Tutorial compatibility, Movie media and destination projection suites.

**Remaining acceptance and unsupported cases:** standalone Task outputs, Scenario execution
artifacts, Tutorial procedure images, raw Movie captures and legacy renders without retained source
basis are not bindable output families. No wrapper producers or execution routes were introduced.
Derived cross-content dependency discovery and optional media-overview UI are not implemented.
Actual-browser acceptance and a separately authorized live end-to-end capture remain outstanding.
Native container clipboard copy/cut is explicitly blocked to prevent identity loss; native candidate
branching retains placements. Existing legacy Tutorial editors preserve blocks passively; the rich
editor owns the new inspector. No milestone closure or human acceptance is claimed.

## Git preservation — 2026-11-10

The user separately authorized committing only ATLAS-046 work, excluding unrelated changes and
preserving files where ownership could not be safely separated. Implementation commit `12dc0d66c36cb57f90386cbd8750b011ff6020d8`
(`feat(knowledge): integrate native media containers`) records 28 files: shared native content,
editor adapters and inspector, canonical producer/output resolution, exact Movie lineage, existing
save validation, destination materialization/projection, the media response adapter, and focused tests.
Four tracked files were selectively staged to exclude earlier editor/lifecycle/host work.

This is a **partial Git checkpoint**, not the complete standalone production integration. These mixed
untracked files remain unchanged and uncommitted because they contain substantial earlier production
workflow implementation together with ATLAS-046 integration:

- `src/host/production-regeneration.ts`
- `src/knowledge/knowledge-production.ts`
- `src/project/knowledge-production-store.ts`
- `tests/production-regeneration.test.ts`

Earlier manual branching/proposal lifecycle and host-route changes also remain unstaged, including
the media-binding check in the uncommitted branch operation and production runtime reference wiring.
The previously reported tests/build apply to the complete working tree, not to the isolated commit.
No feature changes, tests/build reruns, production data writes, merges or pushes occurred in this
preservation task. Staged scope and `git diff --cached --check` were verified. SHA-256 comparison
confirmed all 275 previously modified/untracked implementation working files remained byte-identical.
The milestone remains **In Progress** with its existing implementation and acceptance limits.

## Original planning verification and disposition

- Implementation completed: No; all stage checkboxes are future work.
- Tests documented: Future focused commands are `npm test -- <test files named by stage>` and
  `npm run check` in the Atlas repository, using its supported Node environment. Run affected shared
  content/consumer suites and actual Studio browser tests; record failures and scope, not only counts.
- Freshly verified: Planning validation only; no source tests, generation or application execution run.
- Live validated: No Media Container implementation or live capture/publication acceptance claimed.
- Human disposition: Architectural direction accepted; implementation authorization outstanding.
- Planning validation: Check identifier uniqueness across planning/implementation ADR registries,
  local links/anchors, required milestone fields, five-stage/acceptance coverage, registry agreement,
  changed-file scope, and `git diff --check`. Record the actual results in the planning handoff.

**Planning verification — 2026-11-10:** `git diff --check` passed. An inline read-only Python check
verified all 97 local links/anchors in the seven changed documents, 12 implementation ADR link
targets against the local checkout, unique ADR identifiers through 0077, available milestone 046,
required milestone metadata, five unstarted stages, registry cross-links, and new-file whitespace.
Manual coverage review confirmed all six rejected alternatives, the execution limitations, and the
end-to-end approved-output/rerun case. No dedicated planning validator is present in this repository.
ATLAS-045 and existing ADRs are unchanged. These checks establish documentation consistency only;
implementation tests and live acceptance remain unrun. Changes are uncommitted on the recorded
planning baseline; no implementation files or production data were written.

## Closeout

On later authorized completion, record the implementation branch/full checkpoint, focused and shared
regression results, browser/live evidence and its limits, explicit human disposition, deferred scope,
planning checkpoint, and registry updates. Review worktrees safely; preserve unrelated or unique work.
This planning operation does not close the milestone or commit/push either repository.
