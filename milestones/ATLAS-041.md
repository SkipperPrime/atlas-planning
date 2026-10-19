# ATLAS-041 — Composable Layout Sub-Tasks & Application Plugin Extensibility

**Status:** Closed / Accepted (2026-10-19; bounded platform scope)
**Authorization:** Explicit user Composable Layout Sub-Tasks planning and implementation kickoff.
**Architecture:** [ADR-0067](../decisions/0067-composable-layout-subtasks.md), [ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md), and ADR-0065.
**Baseline:** Atlas `71153ea`; planning foundation `848e1f6`.
**Implementation branch/worktree:** `feature/atlas-041-layout-subtasks`, sibling `atlas-041`.
**Final implementation checkpoint:** Atlas `fe6b42822127c42d78fe5ac648bdf4afc2f45128` (local, unmerged/unpublished).
**Acceptance disposition:** Accepted and closed for the bounded Application Plugin, registered Layout Sub-Task, developer workflow, and normal Movie-runtime integration scope. Application-specific workspace and full Movie production qualifications remain deferred below.
**Dependencies:** Existing 039 presets, owned Maya/Aria provider, host Python authority and Movie directive.
**Boundary:** No canonical data mutation, implicit execution, new provider/Task/Scenario engine or host approval service.

## Implementation plan

> Use the existing execution workflow with focused tests before each implementation increment.

**Goal:** Developers compose/test small application layout operations; Movies reuse them with local overrides.
**Architecture:** One Project Layout Preset store and provider path. Legacy geometry remains valid;
composable bodies carry ordered values and sparse Movie overrides. Host code authority remains explicit.
**Stack:** Existing TypeScript/React, Node host, Maya Python/Qt bridge, Vitest and opt-in live harness.
**Spec:** [ADR-0067](../decisions/0067-composable-layout-subtasks.md) and the explicit kickoff.

### A — Catalog and persistence

- Add `src/core/layout-subtasks.ts`: 18 descriptors, typed property validation, stable sub-task IDs,
  exact effective fingerprints and sparse override resolution. Unsupported provider capability is explicit.
- Extend `src/core/application-layout.ts`, `src/project/layout-presets.ts` and authoring actions with
  a composable preset body, bounded code/sequence sizes and optimistic save. Legacy geometry stays valid.
- Tests: catalog IDs/schema, persistence/reload, invalid code/properties/duplicate IDs, reorder/disable,
  override resolution/reset/unknown IDs, unchanged legacy fingerprints and geometry execution.
- Verify focused catalog/store tests and TypeScript before committing this phase.

### B — Sub-Task authoring and independent testing

- Extend existing host authoring actions and `LayoutPresets.tsx`; share a focused sub-task editor for
  Project authoring and Movie inheritance. No new top-level workspace or state framework.
- Test Sub-Task accepts an explicit draft snapshot, validates compatibility/ownership, uses the same
  execution function as Test Layout Preset/Apply, and returns evidence bound to that snapshot.
- Extend the existing host code authority with distinct layout source provenance, keeping all existing
  Task authorization behavior. A trusted host exact-approval adapter defaults to deny; UI never approves.
- Tests: edit/save without apply, list operations, stale test invalidation, missing session, code changes,
  expired/mismatched approvals, verification failure and fail-stop evidence, existing Task authority.

### C — Maya + Aria proof

- Extend only existing application provider/bridge layout capabilities needed by the verified APIs.
- Implement the tutorial workspace subset; catalog support does not imply all operations are implemented.
- Use a saved Python camera operation with explicit verification for the developer-code proof.
- Test provider selection and outcomes with controlled doubles first; then one purposeful owned session
  to author/test/revise/retest/save/apply the whole layout and verify native docking or honest fallback.
- Preserve source scene, trusted profile and canonical Project hashes. No repeated launches without a hypothesis.

### D — Movie consumption and Library UX

- Extend existing Movie directive/planner/runtime to carry sparse sub-task overrides; resolve same host
  execution function and retain exact order and existing recording behavior.
- Replace `MovieAvailableLibrary.tsx` stacked groups with Resource Type/Library/Search and one flex list;
  Launcher Profile Add uses an existing canonical Launch Application TaskUse with local properties.
- Tests: reference/override persistence, reset, preset immutability, stale/missing sources, sequence and
  code authorization, selector/search/library switching without assembly changes and existing Movies.

### E — Acceptance and checkpoint

- Browser proof in a disposable Project: create, author code/properties, independent tests, save/reload,
  apply, Movie overrides/reset/save/reload and explicit ordered execution.
- Live Maya + Aria proof must verify visible and queried workspace state, exact approved code provenance,
  parameter/code change invalidation, preset immutability and source/canonical data preservation.
- Run focused phase regressions, TypeScript and production build; review changed files and exact evidence.
- Commit implementation separately from planning. No implementation push. Keep this milestone open if
  live criteria fail or authority/capability blockers remain; record limitations without reopening 039.

## Review focus

- Changing verification code or parameters must invalidate approval and prior test evidence.
- Unknown/deleted sub-task override identities must fail rather than bind by array index.
- Disabled unsupported operations must not execute; enabled unsupported operations must fail clearly.
- Code failure after partial application must retain prior receipts and stop subsequent sub-tasks.
- Launcher-library insertion must not fabricate canonical Tasks or imply profile selection launches.

## Deferred and roadmap

[ADR-0066](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md) retains
additional providers, broader docking/workspaces, visual editing, learning/generation and advanced
portability/restoration. Only the bounded developer-code composition and Maya proof are promoted here.
ATLAS-039 stays Closed. ATLAS-040 stays Performance & Optimization. Bumper, Slate, Audio and broader final
Movie acceptance stay unnumbered next priorities; this milestone adds none of those features.

## Implementation checkpoint — 2026-10-16

**Lifecycle:** In Progress; not accepted or closed.
**Implementation:** `1e17704e4cb54a9434c8bcc20a641383a38ec12b` on `feature/atlas-041-layout-subtasks`, local/unpublished.
**Planning foundation:** `63dbcfd`; accepted 039 history remains untouched.
**Audit:** Atlas `docs/audits/ATLAS-041-LAYOUT-SUBTASKS.md` at that implementation checkpoint.

A/B/D infrastructure is present: all 18 descriptors; ordered, bounded Project sub-task bodies;
provider/Python implementation and verification; independent test actions and exact-evidence
invalidation; sparse Movie property/code/verification overrides and reset; unified Resource Type /
Library / Search; explicit canonical Launch TaskUse insertion. Geometry-only resources remain valid.
Seven Maya operation types have implementations; this does not establish all target combinations or
final native docking acceptance. No default custom-code approval is issued by the stock host.

**Verification:** 417 focused tests across 19 suites passed in a sequential run; TypeScript and
production build passed. A preceding concurrent run hit the existing 10ms Task-admission test deadline
before admission; its isolated 27-test suite and the complete sequential rerun passed. The existing
Vite large-chunk warning remains. Browser acceptance on a disposable Project verified editing/code
save, Movie override/reset/save/reload, selector switching and explicit Launcher Add, without implicit
launch/apply. All 4012 canonical non-cache files remained byte-identical; no new canonical resources.

**Live evidence:** The final bounded Maya run verified maximize, visible Outliner/Perspective,
actual renderer/camera, and Open Aria. Native right docking exists, but relative sizing failed honestly:
1037px requested, 1812px observed. Earlier receipts measured an inner control and are explicitly
superseded by contradictory visual evidence. Verification now rejects occluded/wrong renderer and
inner-only dock-width matches. Cleanup receipt was unconfirmed; subsequent inspection found the owned
process gone. Source-scene and approved-profile hashes remained unchanged.

**Remaining acceptance:**

1. Establish reliable 27% visible Aria placement and reverify the complete effective workspace,
   including the Movie camera override. Do not label floating placement as docking.
2. Obtain existing-policy approval for the exact developer implementation/verification/parameters;
   demonstrate independent test, edit/approval invalidation, retest, save, full apply and Movie execution.
   The trusted host injection boundary exists, but no host approval issuer/configuration adapter was
   added. Saving or selecting code is not authorization; submitted live-snippet approval is pending.
3. Complete the end-to-end Movie/capture proof. The exploratory Movie reached both ordered layout
   occurrences but its old verification receipts are superseded; Capture Screen State rejected the
   modified native title. No custody/geometry/title safeguard was weakened and no recorder redesign
   was attempted.

These are acceptance blockers, not a claim of milestone completion. The live reports and disposable
browser screenshot are indexed in the implementation audit. No implementation or planning push was made.


## Acceptance repair checkpoint — 2026-10-16

**Lifecycle:** In Progress; not accepted or closed. This supersedes the current acceptance-gap
summary above without changing its historical evidence or ADR-0067.
**Implementation:** `0387d8bfe9278256a5594de337133f7b2c8cbb05` on `feature/atlas-041-layout-subtasks`, local/unpublished.
**Audit:** Atlas `docs/audits/ATLAS-041-ACCEPTANCE-REPAIR.md`, with compact evidence under
`docs/audits/atlas-041-repair/` at that checkpoint.

### Project persistence and visibility

The missing-resource reports combined an explicitly selected disposable Project, a stopped 5194
host (connection refused), and a real registration defect: Create/Open Existing admissions were
memory-only. Host admission now persists outside Project content, keyed by root and stable ID.
It does not grant arbitrary browser paths or replace existing resource stores. A small Project
name/ID/location disclosure makes the active context inspectable.

Canonical Aria Human Review remains `project.3e880aff-982c-456d-a1d5-a42da8ccad67` at its existing
Documents location. API and Studio verify 11 Movies, 3 Project Tasks, 4 Scenarios, 6 Tutorials,
0 saved Layout Presets and 0 Launcher drafts. The approved Maya profile remains host-owned.
All 4012 non-cache `.atlas` files are byte-identical; no canonical resources were recreated.

A disposable Movie, Launcher draft and composed preset survived browser reload, Studio navigation,
actual host restart without adding the root to environment configuration, and Project switch/return.
Resource API responses and all 15 Project files matched. Persistence is no longer an acceptance blocker.

### Native layout and recording evidence

The exact Aria tab's native horizontal splitter allocation now measures **1037/3840px (27.0052%)**,
with 1033px content plus 4px decoration and three settled samples. Outliner and actual Perspective
renderer/camera verified. Repeated borrowed-wrapper retention and bounded diagnostics have regression
coverage. Scene file/profile/preset hashes stayed unchanged; Open Aria's existing initialization
coincided with four additional in-memory nodes, so whole-sequence scene identity is not claimed.

One saved Movie run verified both complete five-step layouts, including the local `front` camera
override, then failed at Start Recording with identical native/expected geometry and an exact-title
mismatch. Maya QWindow's title digest matched ScreenCaptureKit; the older QWidget-template stripping
removed the displayed `*`. The narrow macOS Maya title observation now uses the valid owned QWindow,
with missing/invalid values rejected. Recorder/PID/geometry/custody safeguards remain unchanged.

The confirmation run then failed earlier: the second Set View Arrangement did not satisfy the
required `vertical2`/two-visible-pane condition. That intermittent reapply issue remains unresolved;
bounded observed configuration/count diagnostics were added, with no guessed retry behavior.
No capture/preview passed. The last disposable owner lock remains retained after an unconfirmed
cleanup receipt, although later process inspection found the owned PID/group absent.

### Custom code and remaining acceptance

A thin, opt-in host file adapter and explicit operator CLI now expose existing exact-code authority
for one-run approvals. It binds reviewed code, verification, properties and identities; durable
exclusive consumption prevents concurrent/restart replay. Default behavior still denies code.
No browser grant endpoint, new authorization system or unrestricted Python service was introduced.

Five exact live approval requests were prepared. Human approval remains pending; no custom-code
execution or successful live edit/test/retest claim is made. Controlled policy regressions do not
substitute for that proof.

**Remaining blockers:**

1. Diagnose and correct the intermittent repeated Outliner/Perspective arrangement using the new
   bounded state diagnostics; preserve existing custody and stop-on-verification-failure behavior.
2. Obtain explicit approval for the exact saved developer snippets and demonstrate test, revision,
   invalidation/reapproval, retest and full apply, including Movie-local code/property overrides.
3. Confirm native recording after the verified title fix, retain capture and preview it through the
   intended Movie workflow. Do not claim end-to-end acceptance from earlier partial receipts.

Verification: **655 focused tests across 26 suites passed**, TypeScript checking and production build
passed; the existing large-chunk warning remains. Full evidence is in the implementation audit. Three pre-existing Studio
switching test expectations reproduce on untouched `1e17704`; actual save/reload/restart/switch
acceptance is separately evidenced. ADR-0067 remains accepted, ATLAS-039 remains closed, and deferred
capabilities remain in ADR-0066. Bumper, Slate, Audio and final Movie acceptance retain priority.
No implementation or planning push is authorized by this checkpoint.


## Authoring refinement authorization — 2026-10-17

Lifecycle remains **In Progress**. The user's bounded refinement authorizes direct
Project Launcher configuration editing, immediate preset editing, assembly-aware Movie
eligibility, Resources presentation and measured discovery/state-retention fixes.
[ADR-0067's amendment](../decisions/0067-composable-layout-subtasks.md#amendment--2026-10-17-authoritative-project-authoring-and-movie-eligibility)
records the authoring/consumption/host-approval distinction;
[ADR-0066](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md#deferred-addition--2026-10-17-cross-project-resource-libraries)
keeps cross-Project resource libraries deferred. No new milestone or approval service.

Canonical Aria Human Review now includes the separately authorized
`layout-preset.c2d80166-2dc6-4ac7-a50f-590792273db5`, Maya + Aria Tutorial Layout,
with five sub-tasks. Earlier zero-preset inventories above describe their dated
checkpoints, not the present collection. Preserve this resource and existing Movies;
write/reload acceptance uses disposable Projects.

The live arrangement, explicit developer-code approval/retest and recording/preview
blockers above remain open; this authoring checkpoint cannot close ATLAS-041.

### Verified authoring checkpoint

Implementation: `4d3d57c` on `feature/atlas-041-layout-subtasks` (not pushed).
Evidence: `atlas-041/docs/audits/ATLAS-041-AUTHORITATIVE-AUTHORING.md`, including
normal/narrow Chrome screenshots and persistence/measurement details.

- Direct public Launcher editing saves a pending Project revision linked to its
  source approved host revision. Host configuration and existing Movie references
  stay unchanged. Host-only settings remain explicitly limited; no new approval service.
- Preset selection opens its editor immediately. Dirty editors have coordinated
  navigation guards; Properties/Layout Presets selection survives Studio navigation.
- Movie layout eligibility checks the earlier enabled compatible launch sequence,
  including deterministically resolved Scenarios. Existing directives update their
  feedback after reordering, disabling or removing launches; runtime remains final authority.
- Resource refresh controls follow results. Launcher draft enumeration improved
  from 50.305 seconds to 21.2 ms by reusing the existing Project identity reader.
  Movie preset selection measured 2.8 ms after a 3.218-second background fetch;
  subsequent switching measured 1.7 ms. Full Project startup remains a separate cost.
- **249 focused tests in 26 suites**, TypeScript checking and production build passed.
  Disposable Launcher, preset and Movie save/reload/host-restart checks passed with
  identities and content intact. Movie overrides remained separate from source presets.
- Canonical **11 Movies**, the five-step Tutorial Layout, all 4,013 non-cache Project
  files and the approved host configuration were preserved byte-for-byte. No live
  application/code execution was performed. Native confirmation dismissal could not
  be asserted from the CLI (it returned acceptance); controlled browser cancellation
  and focused navigation tests verified retained edits, as documented in the audit.

Lifecycle remains **In Progress** with the same live acceptance blockers. Bumper,
Slate, Audio and final Movie acceptance remain outside this bounded refinement.

## Authorized extension — Application Plugins and portable operations

The explicit 2026-10-17 kickoff authorizes [ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md) and the bounded [A–F implementation/reuse plan](ATLAS-041-APPLICATION-PLUGIN-PLAN.md). Baseline implementation `4d3d57c`, planning `178ba32`; existing isolated worktree. This extends scope without reopening ATLAS-039 or assigning a new milestone. ATLAS-041 remains In Progress.

Plugin and Project-definition architecture is accepted direction, not implementation or live acceptance evidence. Mandatory code test/revision/reapproval/retest, correct side-panel/viewport proof and Movie override execution must be evidenced. Existing full recording/preview blockers remain tracked separately. No canonical writes, new approval framework, other DCC plugins, marketplace or shared-library selector.

### Application Plugin implementation checkpoint — 2026-10-17

Local implementation **`00a2942`**, not pushed, implements the public Application
Plugin contract and Maya registration, the shared authorized code path, Project
registered definition revisions and pinned uses, generated authoring controls, and
portable definition/preset packages. Planning authority: `f443761` / ADR-0068.

[Implementation evidence](../../atlas-041/docs/audits/ATLAS-041-APPLICATION-PLUGINS.md)
records 459 passing focused tests in 25 suites, TypeScript/build success, browser
registration/save/export/import, and disposable reload/host-restart persistence.
The canonical 11 Movies and five-step Tutorial Layout remain intact; 4,013 Project
files and the host profile retain their hashes. The [A–F plan](ATLAS-041-APPLICATION-PLUGIN-PLAN.md)
distinguishes implementation from acceptance.

**In Progress, not closed.** Exact-code approval was requested for eight bounded
one-run snapshots and remains pending. Live test/revise/reapprove/retest, native
side-panel and viewport confirmation, full preset application and Movie property/code
override execution remain unverified. Relative width is not promised for the shared
tab group. Existing recording/preview blockers remain open. No canonical resources
were migrated or replaced, and no live or recording success is claimed.

### Live plugin approval checkpoint — 2026-10-17

The requested live acceptance pass verified baselines `00a2942` / `83527dc` and
reviewed all eight prepared exact-code requests against the committed compiler,
current approved profile and immutable registered definition pins. The existing
operator CLI requires one-run scope/IDs omitted from that descriptive packet;
a separate review-only packet supplies those fields and three independently
identified repeat uses for the repeated-preset gate. No code/context was changed
and no grant was issued.

[Review evidence](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md), local
documentation checkpoint **`8eb306b`**, records the exact first-request context and
code digests, effects, verification, intended owned session, proposed 30-minute
expiry and supported host tooling. Explicit operator authorization for request 1
has been requested and remains pending. The existing host policy supports combining
separately approved entries; no new approval infrastructure is required.

Fresh verification: **318 tests in 11 suites**, TypeScript and production build
passed. All 4,013 canonical Project files, the approved host profile and the source
scene remain preserved. No Maya launch, custom-code execution or recording occurred.
Plugin live identity/dispatch, revision rejection and reapproval/retest, viewport,
native tab docking, repeated preset and Movie override proofs all remain pending.
**ATLAS-041 stays In Progress.** Neither repository was pushed.

### Live request-1 evidence — 2026-10-17

After explicit operator authorization of **request 1 only**, local evidence checkpoint
`ab638c1` records actual embedded Maya execution through the public plugin and existing
Test Sub-Task path. The new Atlas-owned Maya process (PID 62540) verified the exact
reviewed `grid=false` result; owned native before/after captures show the grid disappear.
The one-run approval was consumed. Revision-2 code was then rejected before dispatch
without a new approval, with no authorization receipt.

See [live evidence](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#live-request-1--explicit-authorization-received).
All 4,013 canonical Project files, the approved profile, disposable preset and registered
definitions remain unchanged. The owned session is waiting for explicit request-2
reapproval; revised-code success is not yet claimed. Viewport/tab reference operations,
full/repeated preset, Movie overrides and recording remain unexecuted in this pass.
Lifecycle remains **In Progress**. No repository push.

### Request-2 live retest — separately authorized

Local evidence checkpoint `7d03c82` records explicit Request-2-only authorization
and successful retest through the same owned Maya session and embedded-Python plugin
capability. Maya read back `modelPanel4.grid = true`; exact code/property/profile
and session identity matched the authorization receipt. The new one-run approval
was consumed. This follows the recorded rejection of revised code before reapproval.

[Retest evidence](../../atlas-041/docs/audits/atlas-041-live-plugin/retest.json) also
records a post-test screenshot limitation: native inventory could not identify exactly
one owned Maya window. Programmatic state verification passed; no new visual capture,
full workspace or recording acceptance is claimed. The harness closed the owned Maya
process, and canonical files, host configuration and source definitions stayed unchanged.

Requests 3–8 and repeat requests remain unapproved/unexecuted. Stop after this result
under the operator's explicit boundary. ATLAS-041 remains **In Progress**; viewport/tab,
full/repeated preset and Movie live gates remain pending. Neither repository was pushed.

### Request-4 registered viewport acceptance — 2026-10-18

Explicit Request-4-only authorization produced one consumed grant and a successful
independent Test Sub-Task run of **Configure Maya Viewport revision 1**. Local evidence
checkpoint `23d968b` records the new Atlas-owned Maya PID 86326, public-plugin/embedded
Python dispatch, exact code/property/profile/session attribution, and verified native
viewport identity. Maya read back perspective camera, VP2/smooth shading, default
lighting, textures/shadows enabled and SSAO unchanged at false.

[Evidence and captures](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#request-4--configure-maya-viewport-2026-10-18)
show successful before/after native window capture and confirmed owned-process close.
The empty scene establishes settings and native viewport verification, not visual
texture/shadow rendering quality. No SSAO toggle or scene save was performed.
Canonical files, approved profile, source scene, saved preset and registered
definitions retained their hashes. No application implementation changed.

**Viewport settings gate passed; ATLAS-041 remains In Progress.** Request 3,
side-panel docking, repeated/complete preset and Movie requests remain unapproved
and unexecuted. Existing recording acceptance remains separate. Neither repository
was pushed.

### Request-5 native side-panel tab acceptance — 2026-10-18

After explicit authorization of Request 5 only, evidence checkpoint `0752bd3`
records one successful independent Test Sub-Task execution of registered
**Dock into Maya Side Panel revision 1** through the public Maya plugin and
embedded Python. The new owned Maya PID 91410 and exact code/properties/profile/
session are bound in the runtime receipt. The one-run approval was consumed.

[Evidence and captures](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#request-5--dock-into-maya-side-panel-2026-10-18)
verify Aria and Channel Box as distinct pages (3 and 0) of the same native tab
container, both nonfloating, with Aria active and visible. Three settled geometry
observations agreed. The screenshot shows the native right-side tab arrangement
and Outliner/Perspective still visible. Their interactive usability and Tool
Settings membership were not separately tested.

**Native tab placement passed; relative width remains unverified.** Shared group
width was 1831 px and Aria content width 1812 px in a 3840 px main window. Request 5
contains no 27% width requirement or mutation; these values are not width-target
acceptance. There was no fallback to generic edge docking. Repeated application,
complete preset and Movie execution were not performed.

The owned application closed and its PID exited. All 4,013 canonical files, source
scene, approved host profile, disposable preset and registered definitions retained
their hashes. Only evidence documents/captures changed; no application code changed
and the prior regression/build checkpoint was not repeated. Requests 3 and 6–11
remain unapproved/unexecuted. **ATLAS-041 stays In Progress** pending the remaining
live gates. Neither repository was pushed.

### Three-operation complete/repeat attempt — 2026-10-18

The operator authorized six exact one-run requests, ordered 3 → 12 → 13 then
9 → 10 → 11 in one owned session, with stop-on-failure and no automatic retries.
Local evidence checkpoint `7824f84` records **successful first application of the
saved three-operation Maya Plugin Acceptance preset** via `applyLayoutPreset`:
grid, registered viewport configuration, then native Aria/Channel Box tab placement.
All three verified with exact session/profile/plugin/code attribution and consumed
their approvals. Owned Maya PID was 31177.

[Evidence](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#three-operation-completerepeat-attempt--2026-10-18)
records a subsequent acceptance-harness error: its post-pass `app.layout.inspect()`
probe requires floating Aria and rejected the successfully docked window. No
registered operation failed. The run stopped before after-pass capture or activating
Requests 9/10/11. These three approvals were issued but remain unconsumed; they do
not authorize resuming a stopped attempt. There was no retry or additional code.

**Repeated application remains unverified.** The next attempt needs a docking-compatible
evidence path and fresh approval for consumed executions, preserving the existing
inspector and exact-code safeguards. No cross-pass state or geometry comparison is
claimed. This gate concerns the three registered operations only; the canonical
five-step tutorial, including repeated Outliner/Perspective configuration, remains
a separate acceptance gate. No Movie or recording acceptance occurred.

The owned session closed and its PID exited. All 4,013 canonical files, source
scene, approved host profile, disposable preset and registered definitions retained
their hashes. Only evidence documents/capture changed; tests/build were not rerun
for this documentation-only checkpoint. **ATLAS-041 stays In Progress.** Neither
repository was pushed.

### Corrected two-pass registered-operation acceptance — 2026-10-18

After explicit authorization of Requests 14–19 only, the repaired harness at
`1013eec` executed the saved disposable three-operation preset twice in one owned
Maya session. Evidence checkpoint `afeb2f1` records **Pass 1 (14 → 15 → 16) and
Pass 2 (17 → 18 → 19) both verified**, with pass-one dock-aware evidence/capture
completed before pass two began. All six one-run approvals were consumed once.
There was no workspace reset, retry, additional code authorization or second application launch.

[Live evidence and screenshots](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#corrected-two-pass-registered-operation-acceptance--2026-10-18)
show matching grid, viewport settings, perspective camera, native model-view identity,
native Aria/Channel Box tab container and page indices, active visibility, settled
allocation/content geometry, and owned native main-window identity across both passes.
The shared allocation was 1831 px wide and content 1812 px; no 27% sizing claim is made.

The owned Maya session (PID 51838) closed and its process exited. All 4,013 canonical
baseline files, approved profile, source scene, disposable preset and registered
definitions remained unchanged. No implementation change was required during the run;
the 126 focused tests, TypeScript and production build at `1013eec` remain the regression
checkpoint. Fresh evidence, ordering, consumption, cleanup and integrity checks passed.

**Repeatability of the three registered operations is accepted. ATLAS-041 remains
In Progress.** This does not accept the canonical five-step Maya + Aria Tutorial Layout:
repeated Outliner/Perspective arrangement and its existing workspace configuration
remain a separate live gate. Movie execution/overrides and recording acceptance are
also separate; none ran here. Existing canonical Movies/presets were untouched.
Neither repository was pushed.


### Complete tutorial approval preparation — 2026-10-18

Implementation evidence checkpoint `22f79bd` distinguishes the saved canonical
five-step tutorial from the accepted three-operation repeatability proof. The
canonical final provider operation is outer-right native docking at 27%, not native
Aria membership in the Channel Box tab group. It remains unchanged.

A disposable Project copy preserves the first four definitions (maximize,
Outliner/Perspective arrangement, camera, open Aria) and replaces only its final
operation with the previously verified registered native-tab definition, pinned at
revision 1. Shared dock allocation does not promise a 27% width. Saved/reloaded
identity, first-four definitions and compiled docking code/property equality were
verified offline through the existing store, resolver and public plugin registry.

[Approval preparation and integrity evidence](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#complete-tutorial-preparation-and-approval-boundary--2026-10-18)
records pending Requests **20 and 21**, one exact docking execution per complete-layout
pass. Requests 14–19 are consumed and the old host policy rejects the new context.
No new grants, application launch or Maya code execution occurred. The full-layout
harness must handle provider receipts plus registered dock-aware evidence; the
three-operation collector must not be misrepresented as accepting the five steps.

Launch Application and Apply Layout Preset remain separate operations. Scene opening
and explicit Aria setup precede the authored Apply Layout occurrence; layout verification
precedes Start Recording. No automatic launch-time layout execution or order change is
permitted. After complete-layout repeatability, prepare separate approvals for registered
viewport integration and Movie-local property/code overrides using the same plugin path.

| Acceptance gate | Current evidence |
| --- | --- |
| Three registered operations, two passes | Accepted at `afeb2f1` |
| Complete five-step native-tab workspace, first pass | Prepared; exact-code approval pending |
| Repeated Outliner/Perspective and complete workspace | Not run; same-session second pass gated on first-pass evidence |
| Complete workspace plus registered viewport configuration | Pending subsequent exact snapshots and live proof |
| Movie authored ordering and property/code overrides | Controlled regressions pass; new complete-layout live proof pending |
| Recording and preview | Not run in this checkpoint |

Fresh focused regressions: **157 tests / 10 suites passed**. No production or harness
implementation changed, so no new TypeScript/build claim is made. All 4,013 baseline
canonical file hashes, approved profile and source scene remained unchanged. The
canonical five-step preset and Movies were not modified. **ATLAS-041 remains In
Progress**. ADR-0067/0068 and ATLAS-039 closeout are unchanged; Bumper, Slate, Audio
and final Movie acceptance remain queued. Neither repository was pushed.

### Authorized tutorial attempt stopped before layout — 2026-10-18

Implementation checkpoint `d73ae6e` adds five-step evidence support and records one
stopped live attempt under the operator's explicit Requests 20/21 authorization.
The collector validates four provider-native receipts and the registered native-tab
receipt, retains exact session/code custody, and never assumes docked Aria is floating.
Post-pass capture/visual review gates the second pass. Prelaunch focused tests,
TypeScript and build passed before one approved-plugin Maya launch (PID 67901).

Scene opening was rejected **before application dispatch**: the new harness used
`use.open-scene`, whereas current Scenario validation requires a `task-use.*` ID.
This is a harness defect, not a Layout Provider, registered-code or recorder failure.
The attempt stopped immediately; the owned session closed and its PID exited.
Request 20 was issued but remains unconsumed (expiry `2026-10-18T16:01:35.203Z`).
Request 21 was never issued. There was no retry or additional code execution.

**Complete-layout pass 1: not started. Pass 2: not activated.** No new panel,
docking, repeatability, screenshot, Movie or recording acceptance is claimed.
The earlier accepted three-operation repeatability remains distinct and unchanged.

The ID defect was reproduced and repaired offline. The exact scene-open Task/Scenario
now validates before launch, and dispatch uses its validated occurrence identity.
The corrected runner has not been rerun live. Final checks: **115 focused tests / 5
suites**, TypeScript and production build passed (existing large-chunk warning).
[Attempt evidence and correction](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#complete-tutorial-attempt-stopped-before-scene-opening--2026-10-18)
records the exact failure, request state and cleanup. All 4,013 canonical baseline
hashes, approved profile, source scene and saved disposable layout/definitions remain
unchanged. No canonical Movies or presets were modified.

**ATLAS-041 remains In Progress.** Further live execution requires explicit continuation
and a fresh check of exact authorization validity; this stopped attempt must not resume
automatically. Launch, Open Scene and Apply Layout remain separate authored operations.
No architecture or milestone assignment changed, and neither repository was pushed.

### Offline preflight and pass-one approval boundary — 2026-10-18

Checkpoint `b475927` completes offline validation of the actual disposable Project,
Scene Task, corrected direct TaskUse/Scenario and dependency closure, saved application
association, ordered five-step preset, pinned registered definition, effective code and
properties, public plugin/profile/executable preflight, and dock-aware collector gates.
There is no ScenarioUse in this direct-Scenario harness. The runner reuses the saved
association, validates the actual Scene Task in environment preflight, and can select a
fresh approval identity only for an unchanged original execution snapshot.

[Offline results and review scope](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#complete-offline-preflight-and-separate-pass-one-review--2026-10-18)
record Request 20 as unconsumed/unexpired at 15:43:24 UTC (expiry 16:01:35 UTC), with
its earlier attempt stopped and owned session closed. It was not reused or extended.
Fresh Request **22**, for **pass 1 only**, is prepared and unissued. Its code, properties
and resource/profile/plugin scope exactly match original Request 20. The new review
manifest SHA-256 is `280f335c69c7cdb10a9019d7254a5b624dc19915a789c6dda6848717653a465e`.
Request 21 remains unissued: separate operator authorization is required only after
all first-pass provider, native-tab and screenshot evidence succeeds.

No Maya launch, code execution, grant issuance or live pass occurred in this checkpoint.
Launch → Open Scene → Prepare Aria → Apply Layout remains explicit; no Movie/recording
scope is added. **117 focused tests / 5 suites**, TypeScript and production build passed
(existing large-chunk warning). All 4,013 canonical baseline hashes, approved profile,
source scene and saved disposable preset remain unchanged. **ATLAS-041 stays In Progress**;
complete-layout live repeatability and later Movie gates remain unverified. No pushes.

### Request 22 — operations verified; screenshot gate blocked — 2026-10-18

Checkpoint `186f078` records the explicitly authorized first pass under Request 22
only. The public Maya plugin launched one owned session (PID 72575), opened the scene,
prepared Aria, and explicitly applied the saved five-step disposable preset. Launch
and layout execution remained independent.

**All five operation receipts verified:** maximized Maya; native Outliner/Perspective
arrangement (`outlinerPanel3` / `modelPanel5`); `persp` camera; visible Aria; registered
native Channel Box tab membership with active Aria and three settled samples. Shared
allocation was 1831×1224, content 1812×1220; no 27% width claim is made. Request 22 was
consumed once, bound to the owned session and exact reviewed code/properties.

**Complete pass-one acceptance remains blocked.** Before taking a screenshot, the
collector incorrectly rejected the provider's hexadecimal native identity as though
it had to be numeric, reporting “main window not maximized” despite the verified
maximized receipt. Provider-native IDs are hex strings; registered docking IDs are
numeric. This is an acceptance-harness defect, not a failed layout operation.
No screenshot or visual acceptance is claimed. Pass two was not authorized or activated;
there was no retry. The owned Maya session closed and its process exited.

[Detailed receipts, diagnosis and cleanup](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#request-22-five-operations-verified-evidence-capture-blocked--2026-10-18)
retain the exact evidence. The bounded collector correction was made offline, with a
regression based on the actual recorded receipts plus invalid-ID rejection. Controlled
replay now reaches the capture boundary; it does not substitute for live capture.
Final verification: **116 focused tests / 4 suites**, TypeScript and production build
passed (existing large-chunk warning). No provider/Core behavior or reviewed code changed.

All 4,013 canonical baseline hashes, approved profile, source scene, disposable preset
and registered definitions remain unchanged. Scene structural digests and dirty flag
were unchanged across the four provider steps; this is not an exhaustive scene-attribute
comparison. Request 22 is consumed and cannot be reused. No Movie or recording ran.
**ATLAS-041 remains In Progress**, pending complete first-pass evidence and repeatability,
then separately authorized Movie acceptance. Neither repository was pushed.

### Request 23 complete first-pass workspace and screenshot verified — 2026-10-18

Implementation evidence checkpoint `7774f4c`, executed from `40763e8`, records the
freshly authorized Request 23 first pass. The public Maya plugin launched owned PID
41212, opened the tutorial scene, prepared Aria, then explicitly applied the saved
five-step disposable preset. Launch and layout application remained independent.

All five operations verified: maximized Maya; `viewPanes` with `outlinerPanel3` and
`modelPanel5`; `persp` camera; visible Aria; native Channel Box shared-tab membership,
active visibility and three settled samples. The corrected collector completed its
identity/geometry/custody checks and retained a 3840×1504 ScreenCaptureKit screenshot.
Assistant visual inspection confirmed the visible Outliner, Perspective viewport and
Aria side-panel arrangement. Shared allocation remained 1831×1224; internal content
1812×1220 is a separate measurement, not a 27% width guarantee.

[Receipts, screenshot and pass-one review boundary](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#request-23-complete-tutorial-pass-one-and-screenshot-verified--2026-10-18)
retain the evidence. Request 23 was consumed once. **Pass one is verified; operator
review and complete-layout repeatability remain pending.** At this checkpoint the
same owned session is open and idle at the existing review prompt, which has not
been released. No second-pass authorization or execution, retry, Movie operation or
recording occurred. A continuation requires separate explicit operator authorization
and a fresh session-identity check; session liveness is not assumed indefinitely.

All 4,013 canonical baseline hashes and approved profile, source scene, disposable
preset and registered definitions remained unchanged. This pass changed evidence
only; plugin, runtime, harness and authorization policy were not modified. The fresh
preparation passed 102 focused tests, following `40763e8`'s 256-test offline checks
and passing TypeScript/build. **ATLAS-041 remains In Progress** pending the second
complete-layout pass and subsequent Movie integration acceptance. ATLAS-039 closeout,
ATLAS-040's assignment, and queued Bumper, Slate, Audio and final Movie work are unchanged.
Neither repository was pushed.

### Request 21 second-pass visual repeatability failure — 2026-10-18

Implementation evidence checkpoint `738f35a` records separately authorized Request 21,
executed in the same owned Maya session as Request 23 (PID 41212, unchanged instance).
The runner resumed from its review prompt and reapplied the same five-step disposable
preset without relaunching Maya, reopening the scene or resetting the workspace.
Request 21 was consumed once at 17:46:22.840 UTC; both pass approvals are now consumed.

**Complete-layout repeatability is not accepted.** All five second-pass receipts verified
and the corrected collector retained a second native screenshot. Maya maximization,
panel/renderer identities, camera, Aria identity, Channel Box shared-tab relationship,
active visibility and settled dock geometry matched. Nevertheless, visual comparison
showed an additional visible Outliner region and a narrower Perspective viewport in
pass two. Matching identities and dock geometry do not establish stable final pane
arrangement. This does not prove that duplicate panel identities were created.

[Full comparison, screenshots, authorization and cleanup evidence](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md#request-21-second-pass-stopped-on-visual-workspace-difference--2026-10-18)
distinguishes verified operation receipts from failed visible workspace repeatability.
The final visual gate rejected the second pass; automatic final comparison was not
reached. Both images captured successfully, so this is not the earlier capture-harness
failure. The precise application-side cause remains undiagnosed in this bounded pass.
No repair or retry was attempted. The runner closed its owned session normally, and
OS inspection confirmed PID 41212 exited. No Movie operation or recording occurred.

All 4,013 canonical baseline hashes, approved profile, source scene, disposable preset
and registered definitions remained unchanged. This checkpoint adds evidence only;
architecture, plugin/runtime code, reviewed Python and authorization policy are unchanged.
**ATLAS-041 remains In Progress**, blocked on complete-layout visual repeatability before
subsequent Movie integration acceptance. Previously accepted three-operation repeatability
remains distinct. Existing roadmap assignments and Bumper, Slate, Audio and final Movie
priorities are unchanged. Neither repository was pushed.

### Maya view reconciliation repair; live repeatability still pending — 2026-10-18

Implementation checkpoint `346cf89` repairs the Maya plugin's unconditional creation
of new Outliner/Perspective panels and its selected-panel-only verification. It reuses
owned controls, reconciles old Outliner containers, and verifies pane allocation,
visible Outliner count, native parents, renderer geometry, camera and settling.
No Core, Movie, registered docking, preset definition or authorization change is included.

[Repair, regression coverage, screenshots and stopped live attempt](../../atlas-041/docs/audits/ATLAS-041-WORKSPACE-RECONCILIATION.md)
distinguish confirmed code defects from the still-unconfirmed native transition that
exposed the extra Outliner on the earlier second pass. Offline cases cover existing,
missing, multiple and docked Outliners, another initial arrangement, repetition, and
rejection of the recorded viewport shrinkage.

The one provider-native diagnostic run used a disposable three-operation preset
(maximize, arrangement, camera), not the complete tutorial or registered docking preset.
Launch and scene opening verified independently. Maximize passed; arrangement failed
before reconciliation during temporary PySide parent-wrapper inspection. The runner
captured failure evidence, stopped without retry, and closed owned PID 54930. **Pass 1
failed; pass 2 was not attempted.** A focused borrowed-wrapper regression then failed
and passed with session-lifetime retention. That final correction is offline-verified
only; no second live launch occurred. No custom-code grant was issued or consumed.

Validation: 106 focused tests passed; final runtime-only rerun 50/50; TypeScript and
production build passed. All 4,013 canonical non-cache files retain their hashes with
no additions/deletions; approved profile, source scene, original disposable preset and
registered definitions are unchanged. Canonical Outliner configuration was preserved.

**ATLAS-041 remains In Progress.** Next: controlled live reconciliation verification,
then complete-layout native-tab repeatability with fresh exact-code authorization,
and subsequently Movie integration. Previous three-operation acceptance is unchanged.
ATLAS-039 closeout, ATLAS-040 assignment, and queued Bumper, Slate, Audio and final Movie
acceptance remain unchanged. Neither repository was pushed.

### Corrected reconciliation live verification stopped on panel identity — 2026-10-18

Evidence checkpoint `9ca082e` ran the unchanged `346cf89` Maya plugin after 108 fresh
focused tests and offline Project/Scene Task/TaskUse/profile/plugin preflight checks.
One public-plugin-owned Maya session (PID 60566) began with a visible Outliner and
Perspective viewport. Launch, scene open and maximize verified independently.

**Test A failed; Test B was not attempted.** Set View Arrangement reached its structural
verifier after reconciliation, then rejected `View panel identity changed`. The earlier
borrowed-wrapper exception did not recur at its original inspection point. The failed
receipt does not retain the affected role or before/after panel pointers, so neither
panel reuse nor final pane arrangement can be accepted from this attempt.

[Full verification report, initial screenshot and native diagnostics](../../atlas-041/docs/audits/ATLAS-041-WORKSPACE-RECONCILIATION-VERIFICATION.md)
separately document the subsequent diagnostic capture rejection: the native main-window
title changed while PID, native identity and bounds stayed equal. No post-application
screenshot was admitted. Existing custody checks remained enforced; no retry occurred.

Owned cleanup produced a bridge stopped receipt but no confirmed host cleanup result.
Maya logged SIGTERM and a shutdown crash; subsequent OS inspection confirmed PID 60566
was absent. No claim of clean shutdown or two-pass acceptance is made. No speculative
repair, second launch, custom-code grant/execution, registered docking, Movie or recording
was performed. All 4,013 canonical non-cache files and protected profile/scene/preset/
registered-definition hashes remain unchanged. This checkpoint changes evidence only.

**ATLAS-041 remains In Progress.** Resolve the native panel-control identity transition
without weakening ownership checks, then verify existing-Outliner/repeated arrangement,
complete-layout native-tab repeatability and subsequent Movie integration. Capture-title
and shutdown limitations remain recorded separately. Roadmap priorities are unchanged.
Neither repository was pushed.

### Supported Maya workspace APIs — 2026-10-18

The [ADR-0068 supported-API amendment](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md#amendment--2026-10-18-supported-application-apis-and-logical-ui-identities)
records: **Application Plugins must prefer supported application APIs over internal UI
manipulation. Application-specific implementations should be achievable by independent
developers using the published Atlas Plugin API and the target application's documented SDK.**

The [command investigation and pending review](../../atlas-041/docs/audits/ATLAS-041-NATIVE-WORKSPACE-API-REVIEW.md)
compares the two visible results, current pointer-dependent verifier, installed Maya 2025
workspace/panel scripts, command documentation and historical harness. The earlier
duplicate-Outliner transition remains unproven; the next attempt specifically failed
pointer equality without identifying the changed role. No new live attempt was made.

Bounded sequence:

1. Prove a command-only candidate: retain Maya's managed native Outliner dock and expose
   one existing Perspective main pane. This candidate representation is explicit; it is
   not silently substituted for two child panes inside `viewPanes`. Use `paneLayout`,
   native Outliner restore, panel/editor queries and command-level workspace ownership.
2. Review fresh exact-code snapshots before executing the proof through the public
   Maya plugin. First pass explicitly exercises quad-to-single reconciliation. Repeat
   has no setup reset and requires successful first-pass evidence and separate approval.
   Preserve camera/settings, exactly one visible Outliner, logical containers and settled
   geometry. Require owned screenshots; reject contradictory visual results.
3. Only after command-level live proof, integrate the minimal proven reconciliation into
   Set View Arrangement inside the plugin. Do not introduce Qt reparenting, persistent raw
   panel pointers, Core exceptions, a new workspace engine, or changes to Movie execution.
4. Resume complete-layout native-tab repeatability and Movie acceptance with their existing
   authorization requirements. Aria tab membership, outer-edge docking and shared-group
   sizing remain separate; the registered docking implementation is unchanged here.

Implementation preparation checkpoint `949b275` created only disposable Project/registered definition/review
preset. Controlled proof cases cover existing/missing/hidden Outliner, already-correct
no-op, another initial arrangement, repeat, extra visible Outliner rejection and unstable
geometry rejection. **129 focused tests passed**, including eight controlled Python cases;
TypeScript and production build passed. These are not live Maya acceptance. All 4,013
canonical non-cache resources and protected profile/scene hashes remain unchanged.

No grants, Maya launch or application dispatch occurred. Production is unchanged while
the fresh exact-code review is pending. Capture-title and shutdown limitations from the
previous run remain recorded. **ATLAS-041 stays In Progress.** ATLAS-039, ATLAS-040,
Bumper, Slate, Audio and final Movie priorities remain unchanged. Neither repository is pushed.

### Native command proof stopped before grant issuance — 2026-10-18

Implementation evidence `b892977` records a host preparation failure after the operator
authorized the first command-proof request. Manifest/preset/plugin/profile offline
preflight passed; 17 focused tests and TypeScript checking passed. The agent's shell
selected Python 3.6.6 for an issuance wrapper using unsupported `capture_output=True`.
It failed before invoking the approval CLI. The runner then rejected the missing approval
file before launch, preserving the existing authorization boundary.

**No grant issued or consumed; no Maya launch, workspace mutation, code dispatch or
screenshot.** No live acceptance result can be inferred. No retry or second-pass grant
occurred. The approved exact payload remains unchanged. The supported host interpreter
is identified, but issuance was not retried under the explicit stop-on-failure instruction.

[Attempt report and evidence](../../atlas-041/docs/audits/ATLAS-041-NATIVE-WORKSPACE-FIRST-ATTEMPT.md)
retain this distinction from a Maya execution failure. Canonical 4,013 non-cache resource
hashes remain unchanged with no additions/deletions; production provider and approved
profile are untouched. **ATLAS-041 remains In Progress**, with command proof, production
integration, complete-layout repeatability and Movie acceptance still pending. Neither
repository was pushed.

### Native workspace first pass: command receipt passed, visual result rejected — 2026-10-18

Evidence checkpoint `0715f64` resumed the exact authorized snapshot after offline verification
of explicit `/usr/bin/python3` 3.9.6 selection, subprocess failure propagation and separated
issuance/launch calls. The existing Node approval CLI issued only the original first request;
the exact one-run authorization was consumed once in an owned public-plugin Maya session.
No reviewed code, properties, Project scope, provider or plugin implementation changed.

The command reported quad setup followed by single Perspective, reusing native
`outlinerPanel1` in `Outliner` and `modelPanel4` in `MainPane`. Camera `persp` and viewport
settings were unchanged. All three samples reported Outliner 260 × 1,203 and Perspective
control 3,241 × 1,218, with one visible Outliner. These are command-level observations.

**First-pass acceptance failed at visual review.** Owned ScreenCaptureKit admission
succeeded, but the screenshot shows a blank Perspective area without visible grid or
ViewCube and a Maya status-line `Invalid object or value` error. The code receipt alone
does not establish a working rendered viewport. The cause of this discrepancy is not yet
established; no extra query, repaint, second capture or retry was performed.

[Command/authorization evidence, screenshot and disposition](../../atlas-041/docs/audits/ATLAS-041-NATIVE-WORKSPACE-FIRST-RESULT.md)
retain the distinction from the earlier capture-title rejection. The visual checkpoint
was rejected, owned cleanup completed at the host boundary, and OS inspection confirmed
PID 27846 absent. Maya logged SIGTERM and a shutdown crash; clean application shutdown is
not claimed. No second-pass grant or execution occurred, and no session remains idle.

All 4,013 canonical non-cache files retain their hashes with no additions/deletions;
approved profile and disposable preset/definition pre/post hashes match. Production code
and canonical resources remain unchanged. **ATLAS-041 stays In Progress.** Resolve the
command-versus-visible-viewport discrepancy before repeat proof and production integration;
complete-layout and Movie acceptance remain pending. No roadmap assignment changed, and
neither repository was pushed.

### Maya-native arrangement proof stopped at panel-parent verification — 2026-10-19

Implementation checkpoint `a635d55` ran one authorized, provider-native live proof using
the approved Maya 2025 — Aria Review profile and disposable Project
`project.9eeb801a-bf62-4dca-9369-b63bf820dfaa`. Profile, scene, preset, registered
operation, public plugin and ownership preflight passed. The launch and tutorial scene
open verified. Set Window State verified maximization. Set View Arrangement stopped
because Maya's queried Perspective panel parent did not equal the main pane identity.
The receipt did not retain the actual parent value or the native-layout pre-check result,
so this run cannot establish whether `SinglePerspectiveViewLayout` was invoked. Set View
Camera was not reached. The before-arrangement screenshot already showed Maya's red
`Error: line 1: Invalid object or value:` status message after scene opening, before the
arrangement operation. The run therefore does not attribute that status message to the
layout operation; stdout/stderr did not contain its text.

The before and after screenshots show a rendered grid, `persp` label, and one visible
Outliner, but the required native parent relationship was not verified. This is a failed
operation verification, not single-pass acceptance. The original disposable profile, scene, preset
and registered-operation file hashes were unchanged; the canonical Project was not used.
Atlas stopped the session and the Maya PID is absent, but shutdown was not cleanly
confirmed: stderr contains SIGTERM and an auto-loader/TbaseApp cleanup stack trace.
Evidence and screenshot: [implementation audit](../../atlas-041/docs/audits/ATLAS-041-MAYA-VIEWPORT-DIAGNOSIS.md#live-proof-attempt--stopped-on-panel-parent-verification)
and [captured artifacts](../../atlas-041/docs/audits/atlas-041-live-plugin/native-arrangement-a635d55/).

**ATLAS-041 remains In Progress; no native workspace acceptance is recorded.** A future
attempt requires offline evidence that captures Maya's actual panel-parent identity and
resolves the mismatch without weakening ownership checks, plus a safe shutdown disposition.
No repeat, custom code, Aria docking, Movie operation, or recording was run. No roadmap
assignment changed, and neither repository was pushed.

### Provider-native arrangement attempt after render/capture repair — 2026-10-19

Implementation checkpoint `11ed9cc` ran the existing one-pass provider-native proof against
the same disposable Project. The manifest was created at `a635d55`, but the runner revalidated
its resource hashes, the approved Maya 2025 profile, public plugin, scene operation, and
ScreenCaptureKit availability before launch. Launch and scene opening verified. Set View
Arrangement then failed its settled-state comparison (`Maya native Perspective workspace did
not settle`). Failure diagnostics still observed Maya's single Perspective pane, `persp`
camera, and one visible Outliner, but there is no accepted operation receipt or post-operation
screenshot. The before-operation screenshot visibly contains the Perspective grid and one
Outliner; it also already shows `Invalid object or value` before layout application.

The failure capture was rejected because ScreenCaptureKit observed the scene-specific Maya
title while the current session inspection still supplied `Maya`. PID and expected bounds
matched; title custody was not bypassed. The owned process was closed and absent afterward.
Profile, scene, source preset, and registered-operation hashes remained unchanged; canonical
Project resources were not used. Evidence and the inspected before screenshot are committed
at [the 11ed9cc live attempt](../../atlas-041/docs/audits/atlas-041-live-plugin/render-title-11ed9cc/README.md).

**ATLAS-041 remains In Progress; single-pass native arrangement is not accepted.** Before
another live attempt, correct the settled-state comparison and resolve the ScreenCaptureKit
title discrepancy while preserving native window ID, process ownership, and geometry checks.
No repeat, custom code, Aria docking, Movie operation, or recording occurred. No roadmap
assignment changed; implementation and planning repositories remain unpushed.

### Normal Studio Movie integration attempt stopped at viewport targeting — 2026-10-19

Using implementation checkpoint `42f3113`, a disposable Project and the normal Studio
Movie execution API, preflight resolved the saved Movie and all six occurrences in order:
Launch Maya, Open File, Open Aria Window, Apply Layout Preset, Select Object, Capture Screen
State. The exact-code approval manifest was `d2db150c40c5a496f7bc34e45f6d079e05ff56b8b979c37c1e60ad8ac09348e6`.
Three one-run approvals were issued for that single execution, expiring at
`2026-10-19T20:01:59.326Z` and dynamically bound by host authority to the resulting owned
Maya session and each occurrence.

The Movie execution was `movie-execution.21ea7cb5-5407-4aa0-be01-3749f9a91f76` in Project
`project.layout-code-review.1a012799-6af7-46a2-9016-eeb40e0e32e4`. Launch, scene opening and
opening Aria all verified in their authored order. The Movie-local `Perspective Grid Proof`
code then ran in the Atlas-owned Maya session (`sessionInstanceId`
`f81d3c27-cf9d-427e-8ba0-1d066fbe2289`) and verified `modelPanel4.grid == false`; its receipt
retains the effective code/property digests and authorization receipt. The Project preset
still specifies grid enabled. The next registered `Configure Maya Viewport` occurrence,
with Movie-local camera `front`, failed before reporting a viewport change:
`Select an explicit viewport: visible perspective target is missing or ambiguous`. Its
authorization was consumed at dispatch; no safe screenshot of the resulting state exists.

The evidence localizes the failure to operation targeting: the implementation selects a
visible model panel by comparing its *current camera* to the requested camera before it
sets that camera. With the requested override `front`, it found no unique already-front
panel. The Movie stopped at Apply Layout Preset as required. The docking operation, Select
Object, Capture Screen State, Movie recording and preview were not reached. The unused
one-run docking approval was revoked; the grid and viewport consumption markers remain.
Atlas marked its owned session stopped and the Maya PID exited; Maya's shutdown log contains
a SIGTERM/auto-loader cleanup stack, so clean native shutdown is not claimed.

This is partial Movie integration evidence: explicit sequencing, normal-runtime registered
dispatch, and the Movie-local code override passed; Movie-local camera application,
successful preset completion, native docking within this Movie, subsequent Task execution,
and capture remain unaccepted. The saved Project preset and registered definitions remain
unchanged; all writes and execution records are in the disposable Project, not canonical
Aria Human Review. No implementation or canonical Movie changed. **ATLAS-041 remains In
Progress.** A future authorized attempt requires a bounded correction or supported explicit
viewport target for the camera override, a new exact-code review and fresh one-run grants;
this failed execution must not be retried or treated as reusable authorization. Bumper,
Slate, Audio and final Movie acceptance remain the next roadmap priorities; no assignment
or delivery date changed. Neither repository was pushed.

### Final milestone closeout — 2026-10-19

**Lifecycle: Closed / Accepted for the bounded ATLAS-041 platform scope.** This closeout
supersedes earlier dated statements that ATLAS-041 remained In Progress. Those entries remain
historical accounts of their then-current blockers; they are not rewritten as successful runs.
The user explicitly authorized formal closeout without additional live Maya acceptance.

**Implementation:** Atlas checkpoint `fe6b42822127c42d78fe5ac648bdf4afc2f45128` on
`feature/atlas-041-layout-subtasks`, verified locally and clean. The branch remains local,
unmerged and unpublished; this closeout does not integrate, push, or remove the implementation
worktree. ATLAS-039 remains Closed and ATLAS-040 retains its Performance & Optimization assignment.
Supporting implementation evidence includes the [Application Plugin audit](../../atlas-041/docs/audits/ATLAS-041-APPLICATION-PLUGINS.md),
[live plugin review](../../atlas-041/docs/audits/ATLAS-041-LIVE-PLUGIN-REVIEW.md),
[authoritative authoring audit](../../atlas-041/docs/audits/ATLAS-041-AUTHORITATIVE-AUTHORING.md),
and the retained final Studio execution/capture identifiers recorded below.

#### Accepted platform capabilities

- The public Application Plugin registry discovers capability-based integrations. The Maya
  first-party reference registers through the same API available to independent plugin developers.
  Atlas Core owns generic persistence, orchestration, exact-code authority, evidence, and Movie
  sequencing; application discovery, launch/bootstrap, sessions, code transport, inspection,
  layout behavior, and verification remain plugin capabilities. No privileged Maya path was added
  to Core.
- Project-owned registered Layout Sub-Task definitions have stable identities and immutable
  revisions, typed properties, implementation/verification code, generated property controls,
  pinned Layout Preset uses, and explicit dependency-aware export/import. Existing geometry-only
  presets remain compatible. Imported or saved executable code does not receive host approval.
- Custom Code and registered operations share exact-snapshot authorization and owned-session
  dispatch. Live Maya evidence verifies embedded Python state changes, a changed code snapshot
  requiring a new one-run approval, and successful retest. Configure Maya Viewport and native Aria
  Channel Box tab docking were executed and verified through the public plugin. The three-operation
  registered preset was applied twice in one session. The persistent authoring workflow changed
  Set View Camera from `persp` to `top`, restored `persp`, and verified all three tests on the same
  PID/session and viewport before explicit close.
- Movie occurrences retain sparse property/code overrides and references to pinned Project
  definitions. Launch Application and Apply Layout Preset remain independent operations. The
  ordinary Studio Movie runtime reached and verified each operation only at its authored position.

#### Final normal Studio Movie evidence

The decisive run used disposable Project
`project.layout-code-review.1a012799-6af7-46a2-9016-eeb40e0e32e4`, Movie
`movie.4f4d7924-8ad1-4d40-8c5a-ce233f940609`, revision
`movie-revision.75303b8f-df17-42ac-ae87-f99d2a249248`, and preset
`layout-preset.af7a47e7-4d56-4c9e-a5b2-93d0a73078a3`. It executed through the normal Studio
Movie runtime as **Launch Maya → Open Scene → Open Aria → Apply Layout Preset → Select Object →
Capture Screen State**. All six occurrence receipts verified; no recording was started.

The Movie-local grid implementation set `modelPanel4.grid` to `false`. Configure Maya Viewport
revision 2 changed the same target panel from `persp` to `front`. The Dock into Maya Side Panel
operation verified Aria in the native Channel Box tab group. Exact one-run approvals were consumed
for only those three effective operations, and receipts retain code/property fingerprints, pinned
definition revisions, plugin identity, and the owned execution session. The Movie occurrence
overrides did not modify the saved Project Layout Preset or registered definitions. The owned
Maya session was closed after execution; active approval entries were cleared.

Retained capture `capture.de445a82-9202-4d2e-8914-10423c4d44b3` is 3840 × 1504, SHA-256
`db761a536edd803bbeb5b033dc629f09190a9f1326a986d45865f911d04dd571`. It visibly shows Aria,
the Outliner, a front-camera viewport, and no visible grid. The selected object is not framed in
the image; model framing or visual tutorial composition is not claimed. No Movie recording or
playback occurred in this ATLAS-041 acceptance. All acceptance writes and retained execution data
were confined to the disposable Project; canonical Aria Human Review resources and Movies were
not modified.

#### Deferred application-specific and Movie production follow-ups

| Follow-up | Intended value | Closeout boundary and dependency | Disposition / candidate |
|---|---|---|---|
| Reliable repeated Outliner/Perspective workspace reconstruction and native saved-layout selection | Make full Maya workspace presets visibly repeatable from differing starting workspaces. | Several full-preset receipts passed, but a two-pass comparison showed a changed visible pane arrangement; it depends on supported Maya workspace/panel reconciliation and stronger visible-state evidence. | Application-specific follow-up; unnumbered candidate, no date. It does not reopen the accepted plugin contract. |
| Precise sizing of shared Maya dock/tab groups | Reproduce intended relative Aria allocation while preserving native tab membership. | Native Channel Box tab membership is accepted; exact shared-group sizing is distinct and not accepted by the final Movie proof. Depends on Maya workspace-control allocation semantics. | Application-specific follow-up; unnumbered candidate, no date. |
| Viewport camera framing and composition | Keep the selected object visibly framed after camera overrides. | The final capture verified `front` and grid-off, but the selected object was not framed. Depends on provider-supported camera/viewport framing controls and visual verification. | Application-specific follow-up; unnumbered candidate, no date. |
| Graceful Maya native shutdown | Avoid Maya shutdown irregularities after Atlas closes an owned session. | Atlas session cleanup and process exit were observed, while some earlier Maya logs recorded shutdown crashes. Depends on Maya/plugin lifecycle behavior; do not weaken session custody. | Application-specific follow-up; unnumbered candidate, no date. |
| Full Movie recording/playback and timing correlation | Verify a complete recorded Movie and its retained preview/timing evidence. | The ATLAS-041 Movie run ended with Capture Screen State and intentionally did not record. Depends on the existing Movie capture pipeline and timing evidence; no recorder redesign is implied. | Queued final Movie acceptance, after Bumper/Slate and Audio; no new milestone identifier or date assigned. |
| Native capture edge-case validation | Maintain reliable owned-window capture across legitimate Maya title/state transitions. | Capture succeeded in this run; historical title/custody edge cases remain recorded. Depends on native window identity/title observation and existing admission safeguards. | Follow-up within final Movie acceptance as evidence warrants; no new milestone/date. |

These qualifications do not negate the accepted public plugin, developer-authoring, registered
operation, or Movie dispatch capabilities. The application remains responsible for application-
specific behavior through the published API; Atlas Core remains application-independent. Project
Launchers, registered definitions, and Layout Presets are reusable Project resources; Movies
reference them and retain occurrence-local overrides. Project import/export never transfers host
execution approval. Launch and layout application remain explicitly separate.

#### Roadmap after ATLAS-041

Proceed in the established order: **Bumper and Slate; Audio; final Movie end-to-end acceptance**.
ATLAS-040 remains assigned Performance & Optimization under the existing roadmap and is not
renumbered or replaced. These priorities receive no new delivery dates or identifiers in this
closeout. Broader providers, plugin marketplace/distribution, shared cross-Project libraries,
universal workspace automation, and other capabilities remain deferred in
[ADR-0066](../decisions/0066-application-layout-deferred-authoring-providers-and-automation.md).
This planning-only closeout did not change Atlas implementation code, execute Maya, or write any
canonical Project resource.
