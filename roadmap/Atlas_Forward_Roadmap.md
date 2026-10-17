# Atlas Forward Roadmap

This roadmap starts after ATLAS-037. Statuses describe planning readiness, not implementation
authorization. ATLAS-039 is narrowly scoped to the Maya + Aria layout round trip. It must not delay
or absorb the remaining Movie priorities: Bumper, Slate, Audio, and final end-to-end Movie
acceptance. ATLAS-040 retains its existing Performance & Optimization candidate assignment.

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

Continue with **Bumper, Slate, Audio, then final end-to-end Movie acceptance**. Their milestone identifiers remain
unassigned until a later planning decision; do not assign them ATLAS-040, which remains Performance
& Optimization.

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

## ATLAS-041 — Composable Layout Sub-Tasks

**Status: In Progress.** Explicitly authorized bounded extension: ordered developer-authored layout
operations, exact-code authorization/test evidence, Maya + Aria proof, Movie overrides and unified
resource selection. Local repair checkpoint `0387d8b` verifies Project restart persistence
and 27% visible native docking. Repeated pane arrangement is intermittent; exact-code live approval/proof
and successful recording/preview remain outstanding. A demonstrated Maya native-title reporting defect
has a narrow fix with focused regressions; its live recording confirmation remains blocked. See [milestone](../milestones/ATLAS-041.md) and [ADR-0067](../decisions/0067-composable-layout-subtasks.md).
ATLAS-039 stays closed; ATLAS-040 keeps its assignment. Bumper, Slate, Audio and final Movie acceptance
remain next after this bounded extension; no committed dates or new provider work.

## Future directions — unnumbered

- Atlas setup, design, and implementation workflow.
- Atlas-native LLM integration and provider experience.
- Broader Knowledge and publication refinements not essential to the initial Aria 2.0 launch.

These directions have no milestone number, dependency, or implementation authorization yet.

### ATLAS-041 authorized Application Plugin extension

[ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md) and [A–F plan](../milestones/ATLAS-041-APPLICATION-PLUGIN-PLAN.md) govern the new bounded plugin/registered-operation/portability work. Local implementation checkpoint is `00a2942`; plugin registration, registered revisions, authoring and portability are implemented and controlled/browser verified (459 tests, TypeScript/build, disposable host restart). Exact-code approval and live Maya viewport/tab/developer-code/Movie proof remain pending; see the [checkpoint evidence](../milestones/ATLAS-041.md#application-plugin-implementation-checkpoint--2026-10-17). Lifecycle remains In Progress. ATLAS-039 stays closed; ATLAS-040 remains Performance & Optimization. Bumper, Slate, Audio and final Movie acceptance stay queued and unnumbered.
