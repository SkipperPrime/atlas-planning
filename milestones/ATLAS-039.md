# ATLAS-039 — Application Layout Providers & Project Layout Presets

**Status:** Closed (2026-10-16)
**Authorization:** Explicit user kickoffs authorized 039A, 039B, 039C, its authoring refinement,
and bounded 039D acceptance/conditional closeout; the original planning-only authorization is
retained below as history.
**Disposition:** Agent-verified acceptance under the user's 039D instruction to close when the
bounded acceptance passes; no separate human viewing session is claimed.
**Implementation branch:** `feature/atlas-039c-movie-layout`
**Implementation checkpoint:** `71153eafa7194e3fd62781552090e2ad9028a1ea` (local, not pushed or merged to main)
**Planning baseline:** `6bc9198` reconciled the accepted planning checkpoint `4e7f18b` with `acecf77`.
**Dependencies:** Accepted Movie runtime and Project Application Launch Profiles; Maya + Aria
application operation provider; existing application window inspection and capture geometry.
**Blockers:** None for the bounded layout feature. Historical intermittent recorder admission
rejection was not reproduced in D; interaction-clock correlation remains qualified for later
final Movie acceptance, as recorded below.

## Objective

Enable authors to capture, save, inspect, select, and explicitly reapply a named Project Layout
Preset for Maya + Aria, including at a chosen point in Movie execution, while keeping application
startup, provider behavior, desired layout state, canonical Tasks/Scenarios, and Movie composition
separate.

## Scope and boundaries

Governed by [ADR-0065](../decisions/0065-application-layout-providers-and-project-layout-presets.md).
Broader capabilities are discoverable in
[ADR-0066](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md).

- An Application Launch Profile defines executable, approved configuration, and associated
  provider. It may display compatible presets. Launch never applies a preset automatically.
- A minimal Atlas-owned provider contract covers inspection, capture, application, and verification;
  the concrete provider is Maya + Aria only.
- A Layout Preset is a named Project resource describing desired layout state, not a Task,
  Scenario, or Launch Profile. Capture creates it from an existing supported arrangement.
- Apply Layout Preset is an explicit meta-operation, available manually/on demand and as a typed
  Movie-owned execution directive at an explicit place in ordered Movie composition. It is not a
  canonical Task or Scenario. Reuse the existing host/runtime execution path.
- Prioritize reliable placement and sizing for supported Maya and Aria windows. Include panel
  arrangement or docking only where existing application mechanisms make it straightforward and
  reliable.
- Do not change scene contents, application documents, or unrelated session state. Report
  unsupported, ambiguous, unavailable, or failed application with actionable diagnostics.
- Exclude other application providers, a generic provider framework, visual layout authoring,
  accessibility/fallback automation, complex application panel control, and advanced portability,
  reconciliation, or restoration. See ADR-0066.
- Implementation authority comes from the explicit phase kickoffs recorded above, not this plan
  alone. ATLAS-039 does not absorb Bumper, Slate, Audio, or broader final Movie acceptance.

## 039A — Provider and Preset Foundation

Define only the provider contract needed by the vertical slice. Add Project-owned preset
persistence and integrate the Maya + Aria provider with existing application operation/session
authority. Preserve the Launch Profile boundary and compatible preset association.

**Acceptance:** A Maya + Aria preset can be represented and persisted as a validated named Project
resource; the provider exposes inspect, capture, apply, and verify through existing host/runtime
boundaries; launching a compatible profile does not apply the preset.

## 039B — Capture and Authoring

Capture an existing supported Maya + Aria window arrangement. Allow the author to name, save,
select, inspect, and manage presets, and display compatible presets with associated Launch Profiles.

**Acceptance:** A captured arrangement survives Project close/reopen; a compatible profile shows
the preset; unsupported or incompatible state is reported and cannot be represented as a successful
capture.

## 039C — Independent Layout Execution

Add explicit Apply Layout Preset invocation on demand and at a selected point in Movie execution.
Use the existing execution infrastructure and basic state verification; report failures with a
clear cause and affected window where known.

**Acceptance:** Manual apply works independently of application launch. An ordered Movie can launch
Maya, open a scene, open Aria/windows, explicitly apply the preset, and continue later Tasks,
Scenarios, or recording. The meta-operation is absent from canonical Task/Scenario catalogs.

## 039D — End-to-End Acceptance

Demonstrate the complete round trip on the established Maya + Aria project:

1. Launch Maya and open an existing scene.
2. Open Aria and required windows; arrange supported windows.
3. Capture and save a named Layout Preset.
4. Deliberately change the arrangement.
5. Apply the preset independently of launch and verify restored supported layout state.
6. Demonstrate the same preset invoked at the intended point during Movie execution.

**Acceptance:** The saved supported geometry is restored and verified, application documents and
scene contents remain intact, and the independent Movie invocation is evidenced. Any unsupported
panel/docking behavior is explicitly reported and excluded from the accepted preset.

## Acceptance criteria

| Criterion | Required evidence | Status |
|---|---|---|
| Provider and preset foundation respects ownership boundaries | Project persistence readback; Maya + Aria provider operations; launch-without-apply evidence | Passed; see phase evidence below |
| Capture and authoring persist reusable named presets | Capture/save/reopen/select/manage evidence from an existing arrangement | Passed; see phase evidence below |
| Explicit application works independently and inside Movie order | Manual apply receipt and Movie execution evidence showing operation at authored position | Passed; see phase evidence below |
| End-to-end round trip restores supported window layout | Arrange → Capture → Save → Change → Apply → Verify, plus scene/document preservation | Passed; see phase evidence below |

## Canonical decisions and evidence

- Planning ADRs: [ADR-0065](../decisions/0065-application-layout-providers-and-project-layout-presets.md),
  [ADR-0066](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md).
- Governing implementation ADRs: Atlas ADR-0029 (built-in Task operation and runtime resolution),
  ADR-0059 (Project-authored application operations and target confirmation), ADR-0064 (Movie
  ownership and execution/presentation boundaries).
- Prior milestone: [ATLAS-038](ATLAS-038.md), Accepted / Closed.
- Verified implementation discovery: summarized in ADR-0065; full repository inspection was against
  Atlas `main` at `64f436f705caae5c65800865e7abd1bb0081ab3c`.
- Implementation branch/checkpoint: `feature/atlas-039c-movie-layout` at `71153eafa7194e3fd62781552090e2ad9028a1ea`.

## Implementation checkpoints and acceptance evidence

The immutable links below identify local implementation commits; they become remotely accessible
only after separately authorized publication. The files are available now in the retained
`atlas-039c` worktree. Earlier phase audits remain historical evidence and are not rewritten.

| Phase | Checkpoint | Evidence |
|---|---|---|
| 039A | `3b3db13` | [Foundation and live capture/save/change/apply proof](https://github.com/SkipperPrime/atlas/blob/71153eafa7194e3fd62781552090e2ad9028a1ea/docs/audits/ATLAS-039A-LAYOUT-FOUNDATION.md) |
| 039B | `eaff36b` | [Capture and authoring proof](https://github.com/SkipperPrime/atlas/blob/71153eafa7194e3fd62781552090e2ad9028a1ea/docs/audits/ATLAS-039B-LAYOUT-AUTHORING.md) |
| 039C | `ab5a2d2` | [Ordered Movie integration](https://github.com/SkipperPrime/atlas/blob/71153eafa7194e3fd62781552090e2ad9028a1ea/docs/audits/ATLAS-039C-MOVIE-LAYOUT-INTEGRATION.md) |
| 039C refinement | `eb6edc5` | [Launchers & Layouts, occurrence overrides and native comparison](https://github.com/SkipperPrime/atlas/blob/71153eafa7194e3fd62781552090e2ad9028a1ea/docs/audits/ATLAS-039C-LAUNCHERS-LAYOUTS-REFINEMENT.md) |
| 039D | `71153eafa7194e3fd62781552090e2ad9028a1ea` | [Final UX, recording and preview acceptance](https://github.com/SkipperPrime/atlas/blob/71153eafa7194e3fd62781552090e2ad9028a1ea/docs/audits/ATLAS-039D-ACCEPTANCE.md) |

## Verification and disposition

- **Implementation completed:** Yes. Project-owned presets, Maya + Aria provider, explicit capture,
  authoring and apply; approved-host-profile / nonexecutable-draft authoring boundary; Movie-owned
  ordered directives with sparse occurrence overrides; final selected-launcher, default assembly
  and Library hierarchy corrections. Launch and selection never implicitly apply a layout.
- **Tests documented:** Focused combined regression reported 434 passes and one existing 200 ms
  adapter fixture timeout under concurrent load. Dedicated adapter rerun passed 95/95. Final affected
  UI verification passed 66/66 across six suites. Native diagnostic/collection tests compiled the
  production Swift helper and passed. TypeScript and production build passed. No full-suite claim.
- **Freshly verified:** D browser acceptance, API/editor readback, 14 verified live execution receipts,
  retained video decoding/playback, local references and repository/data integrity checks.
- **Live validated:** Real Maya 2025 + Aria, disposable copy of the existing ATLAS-038 companion.
  Run `movie-execution.953b0ed0-699d-45fd-9262-69d9fd69b1e1` completed: Launch → Open File → Open Aria
  → Apply Layout → Select → Wait → Start Recording → interactions → Stop Recording → final Scenario.
  The layout verified before recording; native admission observed Aria X=310 from the Movie override.
  The reusable Project preset remained byte-identical. The retained 3840×1600 H.264 capture (144 frames,
  9.768333 s) played to completion through Studio's retained-capture link with no media error.
- **Canonical integrity:** All 4,012 non-cache canonical Project files, original scene and approved
  Launch Profile file matched pre-work hashes. Canonical Studio/API displayed all 11 Movies. The
  apparent missing collection was the disposable Project selection, not deleted Movies.
- **Human accepted / other disposition:** The user's explicit conditional 039D closeout instruction
  governs this agent-verified closure. No separate human acceptance of this final playback is inferred.
- **Closed and checkpointed:** Bounded layout acceptance passed; implementation SHA above, separate
  planning closeout commit. Atlas main remains at its accepted 038 checkpoint. No implementation push.

## Recorder findings and remaining Movie work

D adds rejection-only diagnostics from the exact native admission snapshot, restricted and bounded
to the owned PID. Owner, title, visibility, geometry, ambiguity and collection identity failures are
now distinguishable. Custody, authorization, matching predicates and geometry tolerance are unchanged.

The previous Start Recording rejection did not recur in the one controlled D run. No narrow matcher
repair was justified, and no second comparison launch was needed. Its historical root cause is still
unknown; success is not proof that an intermittent failure is eliminated. If it recurs, retain the new
failure-point evidence rather than weakening safeguards or reopening layout architecture.

The successful capture retains a separate `unresolved / display-callback-order` interaction-clock
correlation result. Recording and raw preview passed; precise interaction-to-frame correlation and
broader Movie presentation acceptance are not claimed. Carry this qualified evidence into final Movie
acceptance without a recorder/clock redesign in ATLAS-039.

Bumper, Slate, Audio and final end-to-end Movie acceptance are the remaining priorities in the
[forward roadmap](../roadmap/Atlas_Forward_Roadmap.md). Their milestone identifiers remain unassigned;
ATLAS-040 retains Performance & Optimization. All broader layout capabilities remain deferred in
[ADR-0066](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md).

## Worktree review and closeout

Main, 039A and 039B worktrees retain their accepted checkpoints. The current 039C lineage contains
the bounded D checkpoint; implementation worktrees and ignored disposable capture evidence remain
valuable and unmerged, so none are removed. No reset, rewrite, main merge, implementation push or
canonical Project mutation is part of this closeout. ADR-0065 and ADR-0066 are unchanged.

### Historical planning kickoff

The original `4e7f18b` kickoff was documentation only: Proposed, architecture accepted, implementation
not yet authorized. Planning reconciliation `6bc9198` preserved both accepted histories. Subsequent
explicit A/B/C/refinement/D user instructions supplied implementation and acceptance authority; this
closeout updates the stale planning-only status without rewriting those historical facts.
