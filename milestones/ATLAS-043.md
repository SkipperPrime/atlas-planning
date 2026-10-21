# ATLAS-043 — Movie Slate Composition

**Status:** Closed / Accepted (qualified scope; 2026-10-21)
**Authorization:** Explicit user ATLAS-043 implementation kickoff, 2026-10-20.  
**Owner/reviewer:** User and Codex  
**Implementation branch:** `feature/atlas-043-movie-slates`  
**Final implementation checkpoint:** `44ac9d18ea86aa0acd25fa4e13a9b50d03750c69`
**Dependency baseline:** Atlas `feature/atlas-042-bumpers` at `3b5db6feab1b107d036d7972cc01689e955380db`; ATLAS-042 planning closeout `6d654557cecb3f77a2d47b530ea13a051c441826`.  
**Architecture:** [ADR-0070](../decisions/0070-ordered-movie-presentation-components-and-slates.md), extending [ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md).  
**Dependencies:** Accepted Movie execution/recording and presentation model; ATLAS-042 Bumper media custody, transition, preview, persistence, and render paths.  
**Closeout qualification:** Human visual acceptance covers the Movie Studio authoring workflow and final layout. Mixed Slate-plus-recorded-footage end-to-end human acceptance remains unverified because the acceptance host has no trusted instructional-library settings root; Task/Scenario discovery and insertion were not demonstrated there.

## Objective

Add one configurable Slate presentation component to Movie Studio. A Slate uses one reusable
library image or a solid-color background, optional editable text overlays, duration, and shared
Cut/Dissolve boundaries. Slates may be positioned before, between, and after recorded Movie
segments and Bumpers. Preview and export must resolve the same sequence and timing.

## Scope and boundaries

Included: ordered Movie presentation components; a single Slate schema with image/color background
configuration; reusable managed Atlas/Project image references; optional multi-text overlays;
authoring in the existing Movie component list/canvas/inspector; duration and shared transitions;
legacy Movie compatibility; save/reopen; and Preview/Export parity.

The presentation sequence is independent of executable Tasks, Scenarios, and captured evidence.
Existing Movie segment data and local layer timestamps remain authoritative and unchanged.
ATLAS-043 retains the existing limit of one Bumper per Movie while allowing the sequence model to
place that Bumper without a permanent first-item rule. Legacy Bumper Movies retain their current
opening behavior until an explicit sequence is authored.

Excluded: animated text, keyframes, vector design tools, Slate templates/marketplaces, generated
layouts, audio authoring/synchronization, independent Slate publication, multiple Bumpers, and
general Movie timeline redesign. Slate, Audio, and final Movie end-to-end acceptance are separate
roadmap work. ATLAS-040 remains Performance & Optimization.

## Architecture

Governing decision: [ADR-0070](../decisions/0070-ordered-movie-presentation-components-and-slates.md).
The Movie presentation resolver orders references to recorded segments, the optional Bumper, and
Slate instances without changing executable assembly. It preserves legacy behavior when a saved
Movie has no explicit presentation sequence. A single transition/timing implementation drives both
Studio preview and the existing renderer.

Slate instances own background selection and fit, normalized text overlay records, source duration,
and adjacent transitions. Reusable image bytes stay in managed library storage and are never
modified by a Slate. Existing authored-media custody is extended for reusable Atlas and Project
image resources instead of adding a Slate-only library.

## Implementation sequence

**043A — Planning and architecture:** Establish ADR-0070, this milestone, design specification, and
implementation plan; inventory Movie data, preview, media, transition, and renderer contracts.

**043B — Model, ordering, and media:** Add validated Slate data and explicit presentation order;
derive legacy order without migration; support reusable Atlas/Project image resources and stable
references.

**043C — Studio authoring:** Add Slate through `+ Add Component`; implement shared Image/Solid Color
background controls, image import/selection/fit, multiple text overlay editing and normalized
canvas positioning, duration/transition properties, reorder, and save/reopen behavior.

**043D — Timeline, preview, and rendering:** Resolve one ordered frame timeline for footage,
Slates, and the optional Bumper; render image/color/text layers and adjacent transitions through
existing preview/export paths; validate duration and no-black-frame behavior.

**043E — Acceptance and closeout:** Verify AC01–AC08, focused tests, TypeScript and production
build; save/reopen all Slate configurations; inspect rendered frames and Preview/Export parity;
record human acceptance and limitations.

## Acceptance criteria

| ID | Scenario | Required evidence | Status |
|---|---|---|---|
| AC01 | Reusable Image Slate with Text — Shape Network, 10 s, 1 s outgoing dissolve | Import/reuse image; edit title/subtitle independently; preview, save/reopen, export; inspect output frames | Qualified: image, independent text, duration, transition, save/reopen, and export were verified; full human acceptance with recorded footage remains unverified. |
| AC02 | Solid Color + Text | No image dependency; color and independent overlays persist and render | Automated fixture/render coverage recorded; not separately human-reviewed end to end in Studio. |
| AC03 | Image Only | Full image respects fit, duration, transitions, preview and export | Automated fixture/render coverage recorded; not separately human-reviewed end to end in Studio. |
| AC04 | Background mode switching | Image→color→image preserves identity, overlays, timing, transition, and position | Automated mode-switch and persistence coverage recorded; not separately human-reviewed end to end in Studio. |
| AC05 | Shared asset independence | Multiple Slate instances reuse bytes; edits stay instance-local | Automated asset-reuse and render coverage recorded; not separately human-reviewed end to end in Studio. |
| AC06 | Timeline integration | Start/middle/end; Slate↔footage, Slate↔Bumper, Slate↔Slate; duration and transitions | Automated sequence/render coverage recorded; live Task/Scenario discovery and mixed Slate/footage browser acceptance remain unverified. |
| AC07 | Persistence and re-editing | Saved/reopened Movie retains all authoring data for all configurations | Shape Network image+text Movie save/reopen was browser-verified; all three configurations were not each human-reviewed after reload. |
| AC08 | Preview/Export parity | Visual comparison at intended output resolution and transition boundaries | Presentation-only export and frame were inspected; mixed recorded-footage preview/export parity remains unverified. |

## Verification requirements

Automated coverage must include schema validation, image custody/identity, background modes,
optional/multiple overlays, position and style round-trip, ordering, legacy defaults, duration and
transition arithmetic, shared asset immutability, persistence, and preview/render timing parity.
Render representative deterministic media and inspect frames at Slate beginnings/ends and dissolve
boundaries. Browser acceptance must cover authoring and save/reopen. No application Tasks,
Scenarios, or Movie execution should rerun for presentation-only edits.

## Movie Studio workspace and selection integration

**Final human-accepted layout, 2026-10-21:** Movie Studio uses three full-height columns. Available
Components and Resources occupy the full-height left pane; Ordered Movie Assembly is above the
Movie Preview and interactive Timeline in the center pane; the Properties Inspector remains
full-height at right. The full Movie frame is width-driven, keeps its authored aspect ratio, and may
grow the page vertically. Resource Type, Library, and Search are stacked at full width inside the
collapsible Resources section. There is no separate top-level presentation editor.

The Assembly, Timeline, canvas, and Inspector use one canonical selection keyed by stable component
and overlay IDs. Selection is bidirectional and independent of playback and seeking. The visual
Assembly projects executable segments/uses and presentation components together while preserving
their separate owners. Slate text overlays have independently selectable timeline lanes across the
parent Slate interval. Selecting from a surface must update the others, reveal nested overlays when
needed, and safely clear stale identities after removal.

Implementation acceptance: browser-tested in the disposable **ATLAS-043 UI Acceptance 2** Project
(`project=atlas043.ui2`) at `http://127.0.0.1:5203/?project=atlas043.ui2#/studio/movies`. The saved
Shape Network Movie `movie.21848414-8b46-469f-87ca-973b7c6d65d7` reloaded with its Slate, two text
overlays, duration, and transition. Assembly, canvas, and timeline text-overlay selection
synchronized without changing the playhead. Presentation-only Preview remained available. Human
visual acceptance remains pending. The Task/Scenario library in this host reported that its
trusted-host settings root was not configured, so Task/Scenario insertion and a Slate-plus-recorded-
footage browser demonstration remain unverified in this environment.

The browser evidence shows the Slate selected in the Assembly and Preview with both overlay lanes in
the Timeline; a second capture shows **Shape Network** selected simultaneously in the
Assembly, Timeline, and canvas, with its editable text/style/normalized-position fields in the
Inspector. A disposable Slate was added, selected, and removed without leaving the Movie dirty.
The viewport was also checked at 1280×900 and 1818×1095. Evidence is retained in
`ATLAS-043-UI-Acceptance/evidence/atlas043-unified-movie-studio-layout.png`,
`atlas043-assembly-timeline-selection.png`, and `atlas043-responsive-1280x900.png`.

The saved Movie was rendered through Studio after reload. The retained artifact
`movie-artifact.1cc4e746-4654-4cd2-8934-f6ec9c705212` is H.264, 1920×1080, 30 fps, and 10 seconds;
its 0.5-second frame shows the reusable image and both authored overlays. The Movie revision and
Slate identities remained unchanged. Frame evidence is
`ATLAS-043-UI-Acceptance/evidence/atlas043-shape-network-render-frame-0.5s.png`. This proves
presentation-only export, but the available Movie has no recorded footage, so mixed Slate/footage
Studio selection and preview/export comparison remain blocked by the missing trusted-host
Task/Scenario settings root above.

## Deferred work

Animated entrances/exits, keyframed typography, vector tools, Slate marketplaces/templates,
LLM-generated layouts, audio authoring/synchronization, and independent Slate publication remain
deferred. Preserve ATLAS-042 Bumper behavior and its one-Bumper limit. Audio and final Movie
end-to-end acceptance remain later priorities.

## Verification and disposition

### Current implementation checkpoint — 2026-10-20

- Implementation remains on isolated `feature/atlas-043-movie-slates`, based on the accepted
  ATLAS-042 implementation checkpoint `3b5db6feab1b107d036d7972cc01689e955380db`; Atlas `main`
  and the canonical Aria Human Review Project were not modified.
- Planning baseline: `e7d98cc41b7056e96cc58a958302984c54c8aed5`.
- Implementation checkpoints: model/order/media `43e3637` and `57aa80d`; Studio authoring
  `08b86dc`; import/overlay usability correction `c55059c`; shared preview/render integration
  `d190cfd`.
- Focused verification: 234 tests passed across 15 Movie, media, renderer, persistence, and Studio
  test files; TypeScript checking and production build passed. Vite reports the existing large
  application chunk advisory.
- Browser authoring used disposable Project `project.atlas043.ui2` at
  `/Users/tim/Dev/Atlas/ATLAS-043-UI-Acceptance`. A generated 1920×1080 image was imported through
  the Slate UI, managed by the Project media store, and remained selectable after browser reload.
  A disposable Movie was saved/reopened with the Shape Network title, subtitle, 10-second duration,
  1-second dissolve, and the same managed image reference. The Studio canvas screenshot showed the
  image with independently positioned text; it is retained at
  `ATLAS-043-UI-Acceptance/evidence/shape-network-studio-slate.png`. No canonical Project resource
  or Movie was edited.
- Unified Movie Studio workspace and canonical stable-ID selection were exercised in the same
  disposable Project on 2026-10-21. See the workspace and selection captures listed above. Studio
  rendered the reloaded presentation-only Shape Network Movie as the retained 10-second 1920×1080
  artifact and an exported frame was inspected. The available host had no trusted-host instructional
  library settings root, preventing a browser demonstration with recorded footage; no Task/Scenario
  resources were changed.
- Render acceptance used generated, disposable video/image fixtures through the existing saved
  Movie publication path. A 10-second Slate dissolving over the first second of 2-second footage
  resolves to an 11-second presentation; the end-to-end saved Movie fixture adds a later 1-second
  reuse Slate and measures 12 seconds total. Inspected frames cover the Slate, dissolve, footage,
  Movie-local overlay timing, and later Slate. A second Slate reuses the same image with independent
  fit/text properties and does not alter image bytes. Solid-color+text, image-only, Slate-to-Slate
  dissolve, and flexible Slate/footage/Bumper order have focused render coverage.

Earlier state: **In Progress** as of the 2026-10-21 unified-workspace integration correction. The
qualified closeout below supersedes that status without rewriting the historical account.

### Unified-workspace integration correction — 2026-10-21

Review and live Studio checks found and corrected three integration edge cases before visual
acceptance: executable segment add/remove/duplicate now updates explicit presentation references
atomically; Movie-local annotation lanes use the recorded segment's resolved presentation offset
without changing their source-local anchors; and selecting a Slate text overlay opens its inspector
editor. Legacy source-segment selection now uses stable segment identity. Presentation ruler seeks
preserve composed time across Slates and dissolve overlaps, while annotation edit gestures move the
preview to the owning segment's composed position without changing source-local anchors. The empty-selection
inspector remains visible, and Assembly labels executable duration as source time rather than total
presentation duration.

The corrected disposable Studio view was checked at 1818×1095 and 1024×900. The second screenshot
shows Shape Network selected in the Assembly, presentation Timeline, and canvas, with its editable
text, font, alignment, color, and position controls visible in the Inspector. A temporary Slate
could be added and removed without saving or leaving the Movie dirty. Current captures are retained
at `ATLAS-043-UI-Acceptance/evidence/atlas043-unified-movie-studio-layout.png`,
`atlas043-assembly-timeline-selection.png`, and `atlas043-responsive-1024x900.png`.

Final focused verification for this correction passed 111 tests across the Movie assembly,
presentation sequence, editor, preview, timeline, and ordered-presentation suites. TypeScript
checking and the production Vite build passed. Implementation checkpoint: `b502c8c`.

The Task/Scenario resource request still reports that the running development host lacks an
explicit trusted-host instructional-library settings root. Therefore the browser acceptance Movie
remains presentation-only; executable Task/Scenario insertion and a mixed Slate-plus-recorded-footage
Studio review have not been demonstrated in that host. This environment limitation remains a visual
acceptance blocker and was not bypassed by copying resources into the disposable Project.

- Implementation completed: Partial; shared ordered preview/render and authoring paths implemented.
- Tests/build: 234 focused tests pass; TypeScript and production build pass.
- Live/browser validation: Disposable Studio import, authoring, save/reload, and visual canvas checked;
  automated saved-Movie render and frame inspection passed.
- Build advisory: Vite emitted the >500 kB application-chunk advisory; build completed successfully.
- Human acceptance: Pending complete preview/export parity review.
- Closeout checkpoint: Pending.

### Qualified milestone closeout — 2026-10-21

**Lifecycle:** Closed / Accepted for the human-reviewed Movie Studio authoring and Slate-composition
scope, with the AC01–AC08 qualifications above. The planning lifecycle permits closure when the
authorized outcome is explicitly qualified; this is not a claim that every acceptance scenario or
mixed-footage workflow passed.

**Human visual acceptance:** The user accepted the final Movie Studio workflow and layout at
implementation checkpoint `44ac9d18ea86aa0acd25fa4e13a9b50d03750c69` on
`feature/atlas-043-movie-slates`. Accepted surfaces and behavior were: one Slate component with
Image + Text, Solid Color + Text, and Image Only configurations; reusable image resources and
editable overlays; duration and Cut/Dissolve; the unified Movie Studio workspace; Available
Components and Resources; Ordered Movie Assembly; full-height Properties Inspector; large,
aspect-ratio-correct Movie Preview; interactive Timeline and synchronized selection; and vertically
stacked Resource Type, Library, and Search controls.

**Implementation and verification:** The branch was clean at the final checkpoint and remains
local and unmerged. Earlier milestone evidence records 234 focused tests across 15 Movie/media/
renderer/persistence/Studio test files, TypeScript checking, production builds, fixture rendering,
save/reopen, and inspected output frames. The 2026-10-21 workspace correction records 111 passing
tests plus TypeScript and production build. At final checkpoint `44ac9d1`, a fresh run passed 69
tests across four focused Movie Studio suites; `npm run build` passed TypeScript checking and the
Vite production build, with the existing large-chunk advisory. The full implementation suite was
not rerun for this planning closeout. Earlier six `studio-movies.test.tsx` failures were reproduced
against baseline `9ebdfd5`; no full-suite pass is claimed. Final layout screenshots are retained in
the implementation branch at `evidence/atlas043-resource-selectors-wide.png` and
`evidence/atlas043-resource-selectors-narrow.png`; earlier workspace and selection captures are
listed above.

**Acceptance qualifications:** The disposable UI Acceptance 2 Project is
`project.atlas043.ui2`; its Shape Network Movie is
`movie.21848414-8b46-469f-87ca-973b7c6d65d7`. Its saved image+text Slate and presentation-only
render were verified. The trusted-host instructional-library settings root was missing from the
acceptance host, so Task/Scenario discovery, inserting recorded footage through the normal browser
workflow, and human review of a combined Slate-plus-recorded-footage Movie were not demonstrated.
The retained export therefore proves presentation-only rendering, not complete mixed Movie
acceptance. This limitation is explicit and was not bypassed. No canonical Aria Human Review
Project, Movie, or reusable resource was modified.

**Worktree disposition:** The implementation feature branch is unmerged and contains the accepted
ATLAS-043 work, so it is not obsolete and remains preserved. The ATLAS-039, ATLAS-041, and ATLAS-042
feature worktrees are also local, unmerged checkpoints; a detached ATLAS-043 comparison worktree
remains at `9ebdfd5`. Worktrees and running development hosts were reviewed, but none were removed,
stopped, merged, or pushed during this documentation closeout. Their integration and cleanup remain
separate authorized housekeeping.

**Deferred work:** Mixed Slate-plus-recorded-footage browser and human acceptance; resolving the
missing trusted instructional-library settings root; remaining Audio work; and final Movie
end-to-end acceptance stay open. They are not represented as completed by this closure.
