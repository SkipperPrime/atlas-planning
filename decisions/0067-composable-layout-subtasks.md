# ADR-0067: Composable Layout Sub-Tasks

- Status: Accepted direction under the explicit Composable Layout Sub-Tasks kickoff
- Recorded: 2026-10-16
- Milestone: [ATLAS-041](../milestones/ATLAS-041.md)
- Extends: [ADR-0065](0065-application-layout-providers-and-project-layout-presets.md)
- Narrows selected deferrals in [ADR-0066](0066-application-layout-deferred-authoring-providers-and-automation.md)

## Context and decision

ATLAS-039 proved supported window geometry capture, reusable Project presets, and explicit Movie
application. Capture cannot reconstruct arbitrary application workspaces. Developers now need small,
inspectable application operations which can be authored and independently tested using actual APIs.
ATLAS-039 remains closed; this is a separately authorized extension of its existing system.

A Project Layout Preset may hold an ordered sequence of Layout Sub-Tasks. They are contained values,
not canonical Tasks/Scenarios and not a standalone resource library. Each has stable local identity,
operation identifier, readable name, enabled state, typed properties, provider or custom implementation,
and provider or custom verification. Array order is execution order. Fingerprints bind the exact
implementation, verification and effective properties used for tests and runtime receipts.

The common catalog describes 18 operations, not universal provider support: Open/Close/Move/Resize
Window, Set Window State, Dock/Undock Window, Activate Tab, Open View, Split View, Set View Arrangement,
Load Workspace, Set View Camera, Set View Mode, Show/Hide UI Element, Focus UI Element, Wait for UI
Ready, and Custom Code. Descriptors carry stable IDs, descriptions, target categories, typed property
schemas, implementation mechanisms and verification capabilities. Every operation permits a custom
code implementation; unsupported provider operations reject explicitly. Initial custom language is
application Python in the existing owned Maya session, not host shell or an unrestricted script service.

Existing geometry presets remain readable and executable with their original identity and semantics.
A composable preset uses the same Project resource directory and compatibility association, with an
ordered sub-task body instead of a geometry body. No bulk migration or canonical data rewrite occurs.
Capture remains optional and advertises only reproducible provider capabilities. A developer can
create a composable preset without capture. Converting a captured resource must be explicit, retain
its supported geometry semantics or leave the original resource intact; no arbitrary workspace inference.

## Authoring, testing and Movie consumption

Launchers & Layouts owns reusable preset composition: add/select/reorder/enable/duplicate/remove,
properties, Python implementation/verification, Save, Test Sub-Task, and Test Layout Preset. Tests
resolve the selected approved, running owned session. They never launch implicitly. Success requires
verification; process completion alone is not evidence of a successful layout. Editing code or properties
invalidates displayed test success. Verification code is executable code and requires the same approval.

Apply Layout uses the existing provider/session boundary. Resolve and validate effective definitions,
execute enabled sub-tasks in array order, verify each, and stop on failure. Receipts retain completed
steps, failed step, exact effective definitions/fingerprints and relevant bounded diagnostics. Partial
application is reported; rollback remains deferred. Only explicitly authored operations may open windows.

Movie Apply Layout Preset occurrences keep the Project preset reference and sparse overrides keyed by
stable sub-task ID. Properties, implementation code and verification code can be overridden/reset independently; the saved
preset never mutates. No occurrence-level insertion/reordering. Preflight detects missing/incompatible
presets, stale overrides and code authority requirements; dispatch rechecks the exact current basis.
Execution remains at the authored Movie cursor with existing recording boundaries.

The Movie Available Library becomes Resource Type → Library → Search → one scrollable result list.
Tasks is the default; Scenarios, Launcher Profiles and Layout Presets remain distinct resource types.
Only existing libraries are offered. A Launcher Profile Add action creates/configures an explicit
existing Launch Application use with approved profile/installation fields; selection never executes it.
Movie Media Elements remain reachable through their existing controls.

## Authorization and provenance

Reuse the existing host-only code authority's integrity, expiry, one-run/reuse, replay and owned-session
checks. Extend its source description to distinguish a layout sub-task from a canonical Task; do not
create a Task to obtain authorization. The source, verification code, effective parameters, provider,
Project and Launch Profile fingerprint must all participate in authority and evidence.

The existing host has no browser code-approval service. A saved preset, a Test click, a profile's launch
approval or a Movie override cannot grant Python authority. Production code execution remains denied
unless the trusted host supplies explicit exact-snapshot approval through the existing authority. A
bounded host configuration adapter may select exact, expiring approvals; it must never accept approval
flags or policy paths from Project/browser content, wildcard code, or silently approve changes. No new
approval/registration service is in scope. Acceptance must show an approved snippet succeeds and a changed
snapshot is denied until separately approved. Python has application privileges; approval is not a sandbox.

## Initial proof and deferrals

Maya Tutorial Layout: maximize Maya; configure an Outliner/Perspective arrangement; select an explicit
camera; open/identify Aria; place it at the right with relative width initially 27%. Research actual
Maya Python/MEL/Qt and Aria mechanisms before implementation. Native docking must be identified and
verified as native; floating positioning must be labeled honestly if docking cannot be made reliable.
At least one operation uses saved developer code, independent test, edit/retest, full apply and Movie
consumption. Use a disposable Project and preserve source scenes and host profiles.

Other providers, full catalog implementations, visual workspace design, universal docking, automatic
LLM generation/learning, advanced portability/rollback and broad host approval infrastructure remain
under ADR-0066. Bumper, Slate, Audio and final Movie acceptance remain next priorities after this bounded
extension. ATLAS-040 remains the Performance & Optimization candidate; no new delivery dates are promised.

## Amendment — 2026-10-17, authoritative Project authoring and Movie eligibility

The ATLAS-041 authoring refinement establishes **Studio → Launchers & Layouts** as
its authoritative Project resource-authoring surface. A selected Launcher provides
Properties and Layout Presets tabs; there is no Atlas-versus-Project library selector
in this workspace. Project Launcher configurations and Layout Presets are Project
resources. **Studio → Movies** consumes approved launcher references and saved
presets with occurrence-local overrides; it does not modify their source definitions.

A host profile may seed an editable proposed Project Launcher configuration in the
same inspector. Save persists that proposal in the existing non-executable Project
draft store, associated with the originating host/profile revision where known.
The provenance reference does not grant authority. Existing approved host execution
revisions remain immutable to this workflow; saved changes require separate host
review/registration before execution. Existing Movies never silently move to a pending
configuration. Supported public fields are editable; sensitive or host-only settings
remain explicitly identified as host-managed. No new approval service is authorized.

Selecting a saved Layout Preset directly opens its editor. Selecting, editing,
saving, tab switching and Movie insertion never execute a launcher, layout or code.
Unsaved edits and Project identity must survive background discovery and be protected
when navigating away. Read-only enumeration may validate Project identity/resource
ownership without reconstructing unrelated accepted knowledge; write and execution
validation remain authoritative.

Movie authoring eligibility is evaluated at the proposed insertion position or an
existing layout occurrence: an enabled compatible approved Launch Application must
precede it in the declared assembly. A Movie profile association alone is insufficient.
Scenario launches count only when resolvable through the existing execution planner.
Disabled, later, unresolved or incompatible launch context produces actionable feedback,
not automatic launch insertion/reordering. Runtime remains responsible for owned-session,
provider, actual-window, code-authorization and verification checks.

Cross-Project shared Launcher/Preset libraries remain deferred under
[ADR-0066](0066-application-layout-deferred-authoring-providers-and-automation.md).
This amendment preserves the earlier accepted trust boundaries and ATLAS-039 closeout;
it neither changes the execution engine nor establishes full ATLAS-041 live acceptance.

## Amendment — 2026-10-17, Application Plugins and registered definitions

[ADR-0068](0068-application-plugins-and-portable-registered-layout-operations.md) explicitly extends the original contained-only model with Project-owned registered definitions, pinned immutable revisions and export/import. Inline sub-tasks and geometry presets remain valid. Application integration uses the public plugin contract; code saving/import never grants execution authority. Earlier accepted scope and ATLAS-039 closeout remain historical authority.
