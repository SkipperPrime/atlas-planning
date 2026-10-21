# Atlas Forward Roadmap

This roadmap starts after ATLAS-037. Statuses describe planning readiness, not implementation
authorization. ATLAS-042 Bumper work is accepted and ATLAS-043 Slate composition is closed with
qualified human acceptance; mixed Slate-plus-recorded-footage acceptance remains unverified.
Audio and final end-to-end Movie acceptance remain separate planned work. ATLAS-040 retains its
existing Performance & Optimization assignment.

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

The earlier [proposed recording-consistency scope](https://github.com/SkipperPrime/atlas-planning/blob/acecf77cd4cb9bbd54658117e67e0c411bdbed6c/roadmap/Atlas_Forward_Roadmap.md) is retained in history. Its broader provider/editor/restoration proposals are deferred under ADR-0066; the accepted ADR-0065 governs current scope and explicit application semantics. Broader Aria 2.0 content-production refinements remain deferred, unnumbered candidate work.

The historical native Start Recording rejection did not recur in D; its root cause remains unknown.
Rejection-only diagnostics now preserve the actual failed matching condition without relaxing custody.
The successful capture has unresolved `display-callback-order` interaction-clock correlation. Carry
that qualified evidence into final Movie acceptance; do not treat it as a Layout Provider defect or
claim all Movie timing/presentation work passed. See the [039 closeout](../milestones/ATLAS-039.md).

## Roadmap reconciliation — 2026-10-21

The following status summary preserves current assignments and distinguishes them from unallocated
future work:

| Work | Authoritative status | Assignment and evidence |
|---|---|---|
| ATLAS-040 — Performance & Optimization | Provisional | Existing assignment retained. Measure production workloads and prioritize observed bottlenecks; no broad redesign authorization is implied. |
| ATLAS-041 — Application Plugin & Execution | Closed / Accepted for bounded platform and normal Studio Movie-runtime integration | Public Application Plugin and registered-operation API accepted; Maya-specific workspace and full Movie production qualifications remain in its closeout. |
| ATLAS-042 — Bumpers | Closed / Accepted | Real ExoTools Bumper playback was user-confirmed; final Movie end-to-end acceptance remains separate. |
| ATLAS-043 — Slates | Closed / Accepted with qualifications | Human-accepted authoring/layout; mixed recorded-footage browser acceptance remains unverified. |
| Audio | Planned, unnumbered and unassigned | Distinct Movie capability; not implemented or accepted by ATLAS-042/043. Existing roadmap order places Audio before final Movie end-to-end acceptance. |
| Final Movie end-to-end acceptance | Planned/queued, unnumbered and unassigned | Includes recording/playback and final evidence; must preserve known ATLAS-039/041 timing and capture qualifications. |
| Public Application Plugin API | Accepted in ATLAS-041 | The developer-facing application extension contract is established. Plugin marketplace/distribution, signing/update management, and additional real application plugins remain deferred and unassigned under ADR-0066. |
| `@atlas` integration | No current roadmap or milestone assignment found | Unassigned; no dependency on the proposed Aria validation was found. |
| Atlas-native LLM research/integration | Unnumbered future direction, unassigned | The roadmap records provider experience as a future direction; historical LLM experiments and ATLAS-038 Movie synthesis do not establish a current integration commitment or prerequisite. |
| Aria harvest, semantic ingestion, end-to-end content production | No current owning milestone | ATLAS-012 is a historical semantic-ingestion allocation without a single accepted checkpoint in the historical index. ATLAS-016 closed Knowledge-model integration while explicitly deferring a fresh Aria harvest. ATLAS-040 owns performance, not product harvest/content acceptance. |

### Recommended next execution sequence (proposal, not implementation authorization)

1. Preserve the qualified ATLAS-043 closeout.
2. Run the bounded repository, worktree, runtime, planning, and test-baseline housekeeping inventory; make no destructive changes during the audit.
3. Resolve only the concrete environment/configuration blockers needed for a real Aria harvest, beginning with the missing trusted instructional-library settings root and validating the existing pipeline's inputs and custody.
4. Harvest Aria through the existing Atlas application-knowledge pipeline.
5. Generate and review Knowledge, Reference, Tasks, Scenarios, Tutorials, and Movies from that real harvest, preserving provenance and acceptance boundaries.
6. Validate preview, final rendering, and Projection against the real Aria content; fix observed defects incrementally within their owning scopes.
7. Keep Audio as a separate planned Movie milestone before final Movie end-to-end acceptance, consistent with the existing sequence. Neither is complete or assigned a new identifier here.
8. Schedule ATLAS-040 optimization from measured bottlenecks in the real workload rather than as a speculative prerequisite.
9. Defer `@atlas` and Atlas-native LLM work unless actual roadmap evidence establishes a prerequisite or a concrete product requirement.

The roadmap has no existing milestone that owns both a fresh Aria harvest and validation of the
end-to-end Knowledge-to-Movie production pipeline. A new, bounded Aria content-production validation
milestone is warranted after the housekeeping and pipeline preflight establish its exact scope. It
should receive the next available identifier only after a fresh registry check; no identifier,
delivery date, or implementation authorization is assigned by this reconciliation.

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
