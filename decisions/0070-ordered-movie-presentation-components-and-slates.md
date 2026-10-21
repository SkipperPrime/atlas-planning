# ADR-0070 — Ordered Movie Presentation Components & Slates

**Status:** Accepted planning decision for ATLAS-043 scope  
**Date:** 2026-10-20  
**Scope:** Editable still-image and solid-color Slate composition in Movies

## Context

ATLAS-042 adds an optional opening Bumper to Movie presentation and preserves a separate
executable Movie assembly. Authors need configurable duration-bearing Slates that can appear
before, between, and after recorded Movie footage and Bumpers. Slate composition must use existing
library custody, Movie preview, transition, persistence, and rendering boundaries.

## Decisions

### One Slate component

Atlas supports one Slate component type, configured by background source and optional overlays.
Image + Text, Solid Color + Text, and Image Only are configurations of that same component.
Solid Color Only is also valid. Every Slate instance owns its image/color selection, image fit,
editable text overlays, duration, and transition-related properties. Text is never baked into a
reusable source image.

### Execution and presentation separation

Movie Tasks, Scenarios, captures, and execution evidence remain independent from presentation
composition. An ordered presentation sequence references recorded Movie segments, Slate instances,
and the existing optional Bumper. It must not rewrite executable units, captured evidence, or
Movie-local overlay timing. Each recorded segment appears once. Slates may be ordered at any
position, including before, between, and after recorded footage and Bumpers.

ATLAS-043 preserves the existing one-Bumper limit and accepted Bumper resource behavior. The
presentation architecture must not encode “Bumper is always first” as a permanent ordering rule.
Legacy Movies without an explicit sequence resolve through their current behavior, including an
attached Bumper at the beginning; no manual migration is required. Future decisions may revisit
Bumper placement or multiplicity.

### Reusable image resources

Movie Slates reference managed reusable image resources. Extend existing authored-media custody
and validation to provide Atlas user-scope and Project-scope image resources; do not create a
Slate-only library. Project images remain Project-owned; Atlas images remain in the trusted Atlas
user scope. A Slate stores a stable reference, `contain` or `cover` fit, and its own overlays. The
same image may be reused without copying or mutating its bytes.

### Shared ordering, timing, and transitions

The ordered presentation sequence is separate from executable Movie assembly and is resolved by
one Movie presentation timeline. Each adjacent boundary supports Cut or Dissolve. Dissolve duration
is a validated overlap not exceeding either adjacent component's source duration. Total duration is
the sum of source component durations minus each boundary overlap, with each offset applied once.
A 10-second Slate followed by a 1-second dissolve contributes nine seconds before the next
component starts.

Movie Studio preview and final rendering consume the same resolved order, timing, background fit,
text composition, and transition intervals. No Slate-specific preview or render engine is added.
Existing Bumper behavior and legacy Movies remain compatible when no explicit presentation
sequence is saved.

### Authoring and persistence

Movie Studio provides `+ Add Component → Slate`, selection and in-place editing through the existing
component list/canvas/inspector, and save/reopen support. A background-mode switch preserves Slate
identity, overlays, duration, transition, and sequence position. Composition-only edits do not
rerun application Tasks, Scenarios, or Movie execution.

The authoring surface is one Movie Studio workspace: available execution and presentation
components at upper left, one ordered Movie Assembly at upper center, a persistent full-height
Properties Inspector at right, and the full-Movie Preview with its interactive presentation and
overlay Timeline below the authoring panes. Assembly, Timeline, Preview canvas, and Inspector share
one stable-identity selection. Selecting an item updates its other authoring views without seeking
or restarting playback; explicit timeline seeking remains a separate interaction. The assembly is a
visual projection of execution and presentation ownership and does not create another sequencing
authority. Slate text overlays occupy their Slate interval on independent selectable timeline lanes.
Movie-local annotation anchors remain source-time data, while their timeline intervals are placed at
the corresponding recorded-footage spans in composed presentation time. Legacy segment selection
identities derive from stable segment IDs rather than sequence positions. Seeking the presentation
ruler preserves the requested composed time, including Slate/Bumper-only intervals and dissolve
overlaps. Editing an annotation still writes its source-local anchor, while moving the preview
playhead to that annotation resolves through the owning segment's composed start.

## Acceptance

ATLAS-043 defines eight acceptance scenarios in its milestone record: Shape Network image+text;
solid-color+text; image-only; background switching; shared-image independence; timeline position
and transitions; persistence/re-editing; and visual Preview/Export parity. Automated tests alone do
not establish visual acceptance; representative exports and frames must be inspected.

## Explicit deferrals

Animated text, keyframes, vector tools, template marketplaces, LLM-generated layouts, audio
synchronization or authoring, independent Slate publication, multiple Bumpers, and general timeline
redesign remain deferred. Slate, Audio, and final Movie end-to-end acceptance remain separate
roadmap work; ATLAS-040 retains Performance & Optimization.

## Consequences

Movie data gains an additive presentation ordering and a single Slate component schema while
executable assembly and captured evidence remain unchanged. Existing Movies resolve through a
legacy default sequence. Preview and export use a common timing/transition interpretation.
Implementation details must extend the existing Movie media and renderer boundaries and preserve
ATLAS-042's accepted Bumper semantics.

## Amendment — 2026-10-21: accepted Movie Studio workspace layout

Human review accepted the final Movie Studio layout at implementation checkpoint
`44ac9d18ea86aa0acd25fa4e13a9b50d03750c69`. The Available Components/Resources palette occupies
the full-height left pane; Ordered Movie Assembly sits above the Movie Preview and interactive
Timeline in the center pane; and the Properties Inspector occupies the full-height right pane. The
preview is sized from its available width and authored aspect ratio, may grow the page vertically,
and is not height-constrained to fit the browser. Resource Type, Library, and Search controls are
stacked at full width within the collapsible Resources section. This amendment records the accepted
Studio presentation and does not change component ownership, Movie data, sequence, or timing
semantics. Mixed Slate-plus-recorded-footage human acceptance remains unverified; see the
[ATLAS-043 closeout](../milestones/ATLAS-043.md#qualified-milestone-closeout--2026-10-21).
