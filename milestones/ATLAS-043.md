# ATLAS-043 — Movie Slate Composition

**Status:** Authorized / In Progress  
**Authorization:** Explicit user ATLAS-043 implementation kickoff, 2026-10-20.  
**Owner/reviewer:** User and Codex  
**Implementation branch:** `feature/atlas-043-movie-slates`  
**Dependency baseline:** Atlas `feature/atlas-042-bumpers` at `3b5db6feab1b107d036d7972cc01689e955380db`; ATLAS-042 planning closeout `6d654557cecb3f77a2d47b530ea13a051c441826`.  
**Architecture:** [ADR-0070](../decisions/0070-ordered-movie-presentation-components-and-slates.md), extending [ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md).  
**Dependencies:** Accepted Movie execution/recording and presentation model; ATLAS-042 Bumper media custody, transition, preview, persistence, and render paths.  
**Blockers:** None identified at kickoff. Human visual Preview/Export acceptance remains required for closure.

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
| AC01 | Reusable Image Slate with Text — Shape Network, 10 s, 1 s outgoing dissolve | Import/reuse image; edit title/subtitle independently; preview, save/reopen, export; inspect output frames | Pending |
| AC02 | Solid Color + Text | No image dependency; color and independent overlays persist and render | Pending |
| AC03 | Image Only | Full image respects fit, duration, transitions, preview and export | Pending |
| AC04 | Background mode switching | Image→color→image preserves identity, overlays, timing, transition, and position | Pending |
| AC05 | Shared asset independence | Multiple Slate instances reuse bytes; edits stay instance-local | Pending |
| AC06 | Timeline integration | Start/middle/end; Slate↔footage, Slate↔Bumper, Slate↔Slate; duration and transitions | Pending |
| AC07 | Persistence and re-editing | Saved/reopened Movie retains all authoring data for all configurations | Pending |
| AC08 | Preview/Export parity | Visual comparison at intended output resolution and transition boundaries | Pending |

## Verification requirements

Automated coverage must include schema validation, image custody/identity, background modes,
optional/multiple overlays, position and style round-trip, ordering, legacy defaults, duration and
transition arithmetic, shared asset immutability, persistence, and preview/render timing parity.
Render representative deterministic media and inspect frames at Slate beginnings/ends and dissolve
boundaries. Browser acceptance must cover authoring and save/reopen. No application Tasks,
Scenarios, or Movie execution should rerun for presentation-only edits.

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
- Render acceptance used generated, disposable video/image fixtures through the existing saved
  Movie publication path. A 10-second Slate dissolving over the first second of 2-second footage
  resolves to an 11-second presentation; the end-to-end saved Movie fixture adds a later 1-second
  reuse Slate and measures 12 seconds total. Inspected frames cover the Slate, dissolve, footage,
  Movie-local overlay timing, and later Slate. A second Slate reuses the same image with independent
  fit/text properties and does not alter image bytes. Solid-color+text, image-only, Slate-to-Slate
  dissolve, and flexible Slate/footage/Bumper order have focused render coverage.

The milestone remains **In Progress**. Human acceptance of an existing Movie's combined Studio
preview against its final export, plus the complete AC01–AC08 matrix in the normal Movie workflow,
has not been claimed. No planning closeout is recorded.

- Implementation completed: Partial; shared ordered preview/render and authoring paths implemented.
- Tests/build: 234 focused tests pass; TypeScript and production build pass.
- Live/browser validation: Disposable Studio import, authoring, save/reload, and visual canvas checked;
  automated saved-Movie render and frame inspection passed.
- Build advisory: Vite emitted the >500 kB application-chunk advisory; build completed successfully.
- Human acceptance: Pending complete preview/export parity review.
- Closeout checkpoint: Pending.
