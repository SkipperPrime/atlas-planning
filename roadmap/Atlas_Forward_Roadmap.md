# Atlas Forward Roadmap

This roadmap starts after ATLAS-037. Statuses describe planning readiness, not implementation
authorization. ATLAS-042 Bumper work is accepted and ATLAS-043 Slate composition is underway;
remaining Movie production priorities after Slate are Audio, then final end-to-end Movie acceptance.
ATLAS-040 retains its existing Performance & Optimization assignment.

## ATLAS-038 — Movie Synthesis & Tutorial Companion Movies

**Status: Accepted / Closed (2026-10-15).** Slices 038A → 038B → 038C and the authorized corrective pass are accepted and integrated into published Atlas `main` / `origin/main`. Implementation checkpoint: `ac230c7c960d3e1f61ec70556c470096d2b2514d`; accepted, published closeout checkpoint: `64f436f705caae5c65800865e7abd1bb0081ab3c`. Subsequent repository consolidation is [complete](../maintenance/2026-10-15-post-038-consolidation.md).
See [ATLAS-038](../milestones/ATLAS-038.md) for scope, slices, dependencies, boundaries, and
acceptance criteria.

## ATLAS-039 — Application Layout Providers & Project Layout Presets

**Status: Closed (2026-10-16).** The Maya + Aria provider, Project-owned presets, reusable
authoring, explicit application and ordered Movie overrides are implemented. D verified all 14
Movie steps, native recording and retained playback. Implementation `71153eafa7194e3fd62781552090e2ad9028a1ea` is local/unpublished;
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

ATLAS-043 delivers the bounded Slate composition scope below. Audio and final Movie end-to-end
acceptance remain separate follow-up work. Do not assign either to ATLAS-040, which remains
Performance & Optimization.

## ATLAS-043 — Movie Slate Composition

**Status: Authorized / In Progress.** Add one configurable Slate presentation component with a
reusable image or solid-color background, optional editable text, duration, and shared transitions.
Order Slates before, between, and after recorded Movie segments and Bumpers without changing
executable assembly or captured evidence. Preserve the legacy Movie default, existing one-Bumper
limit, and shared Preview/Export timing. See [ATLAS-043](../milestones/ATLAS-043.md) and
[ADR-0070](../decisions/0070-ordered-movie-presentation-components-and-slates.md).

The earlier [proposed recording-consistency scope](https://github.com/SkipperPrime/atlas-planning/blob/acecf77cd4cb9bbd54658117e67e0c411bdbed6c/roadmap/Atlas_Forward_Roadmap.md) is retained in history. Its broader provider/editor/restoration proposals are deferred under ADR-0066; the accepted ADR-0065 governs current scope and explicit application semantics. Broader Aria 2.0 content-production refinements remain deferred, unnumbered candidate work.

The historical native Start Recording rejection did not recur in D; its root cause remains unknown.
Rejection-only diagnostics now preserve the actual failed matching condition without relaxing custody.
The successful capture has unresolved `display-callback-order` interaction-clock correlation. Carry
that qualified evidence into final Movie acceptance; do not treat it as a Layout Provider defect or
claim all Movie timing/presentation work passed. See the [039 closeout](../milestones/ATLAS-039.md).

## ATLAS-040 — Performance & Optimization

**Status: Provisional.** Focus on project opening, harvesting, Knowledge/Tutorial/Movie loading,
synthesis context preparation, and Projection responsiveness. Use measured production workloads
to prioritize changes; this is not an authorization for a broad architecture redesign.

## ATLAS-041 — Composable Layout Sub-Tasks & Application Plugin Extensibility

**Status: Closed / Accepted (2026-10-19) for the bounded platform scope.** The public Application
Plugin API, Maya reference integration, Project-registered immutable Layout Sub-Task definitions,
typed authoring, exact-code execution authority, portability, persistent developer test workflow,
and normal Studio Movie execution with occurrence-local code/property overrides are accepted.
Implementation checkpoint `fe6b42822127c42d78fe5ac648bdf4afc2f45128` remains local/unmerged.
The final Movie run verified Launch → Open Scene → Open Aria → Apply Layout Preset → Select Object
→ Capture Screen State. It retained a 3840 × 1504 capture but did not frame the selected object;
no Movie recording/playback occurred. Maya workspace repeatability, precise shared dock sizing,
camera framing, and native shutdown qualifications remain separate application-specific follow-ups.
See the [closeout](../milestones/ATLAS-041.md#final-milestone-closeout--2026-10-19),
[ADR-0067](../decisions/0067-composable-layout-subtasks.md), and
[ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md).

Proceed with **Movie Slate Composition (ATLAS-043), then Audio, then final Movie end-to-end
acceptance**. Do not allocate new milestone identifiers or delivery dates in ATLAS-043 planning.
ATLAS-040 keeps its Performance & Optimization assignment.

## Future directions — unnumbered

- Atlas setup, design, and implementation workflow.
- Atlas-native LLM integration and provider experience.
- Broader Knowledge and publication refinements not essential to the initial Aria 2.0 launch.

These directions have no milestone number, dependency, or implementation authorization yet.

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

ATLAS-043 owns Slate composition. Audio and final end-to-end Movie acceptance follow in the
existing roadmap order. ATLAS-040 remains Performance & Optimization.
