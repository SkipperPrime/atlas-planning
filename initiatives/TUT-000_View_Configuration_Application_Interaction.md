# TUT-000 — View Configuration & Application Interaction

**Status: Candidate implementation extended for Project Development Mode and source-independent Launch Profile authority; live Maya execution, Session registration, and candidate media generation remain pending candidate worker authorization. Not published, editorially approved, or complete.**

This candidate continues from accepted Slice 6 and preserves existing Task, Scenario, Tutorial, and Media Container identities. It consolidates application layout and interaction operations, extends selected TUT-000 view Scenarios, and binds the existing Split Maps and Combination Preview placements to their canonical Scenario producers. The candidate is isolated from production and remains available for review at Studio port 61107.

## Candidate scope and identity

- Atlas branch: `candidate/tut-000-view-config`; candidate source commit `71a19ecec261dc06c4ee3a9b0a148b00f58ddf2f`.
- Atlas Planning branch: `candidate/tut-000-view-config`.
- Candidate Project: `/Users/tim/Dev/Atlas/acceptance/tut-000-view-config/isolated/Aria`, Project `project.477e764a-962a-4166-9420-0e47561300c2`.
- Candidate Studio: `http://127.0.0.1:61107/`.
- Candidate discovery: 47 Tasks and 25 Scenarios, with zero Task/Scenario identity collisions or configuration conflicts.
- Production remains on Studio port 5173 and the authoritative Project `/Users/tim/Documents/Atlas Projects/Aria`.

## Implemented candidate capabilities

Atlas now exposes reusable layout preset application and layout state capture/restore Tasks through the same provider operations used in prepared Session configuration. Session Definitions can select a Project-owned, profile-bound Layout Preset, applied after preparation and readiness. The Launcher & Layouts workspace remains the canonical authoring surface for profile-associated presets. Standalone Tasks support partial layout application and explicit state restoration. Qt internal dock sizing uses `resizeDocks()` and verifies actual region proportions, including tab groups.

Atlas GUI operations now include PathChooser value setting with normal commit behavior and optional verification of loaded list entries, stable list-item selection and verification, and active Aria neutral selection. Existing Maya object selection, Aria node selection, view opening, capture, and button operations are reused. The existing Aria node-selection Task supports Replace/Add selection, expands ancestors, scrolls selected rows into view, and verifies the selection.

Scenario cleanup now has explicit layout, Aria transient view, and Split Maps session restoration. A Scenario-created Combination Preview is reset and closed through Aria's dock manager when the captured baseline lacked that view. The Split Maps snapshot restores map path/list state, Maya selection and tool context without saving Maya scenes, Aria documents, preferences, or map data.

The final authoring pass corrected cleanup ordering: Aria view state is captured before instructional views open, and Split Maps cleanup uses its captured pre-Scenario path/map snapshot without a second instructional-path setter. The four revised Scenario revisions are recorded in `scenario-cleanup-canonical-readback-20261212.json`. The Scenario authoring script is idempotent and its six compositions passed duplicate-TaskUse identity checks. Native list `Add` now verifies that Qt retained the exact union of the previous and requested rows; it fails instead of reporting success if a single-selection view discards prior selection. `Replace` verifies that only the requested row remains selected.

## Candidate resources and placements

- New Atlas shared Tasks: `task.atlas.set-path`, `task.atlas.select-list-item`, `task.atlas.select-network-neutral`, `task.atlas.apply-layout-preset`, `task.atlas.capture-layout-state`, `task.atlas.restore-layout-state`, `task.atlas.verify-list-items`, `task.atlas.capture-split-map-session`, `task.atlas.restore-split-map-session`, `task.capture-aria-view-state`, and `task.restore-aria-view-state`.
- Existing Project Task `Select Aria Network Node` was revised in place for Replace/Add selection and Shape View reveal behavior.
- Candidate Layout Presets cover Maya-hosted Aria, standalone Aria, Split Maps, Combination Preview, Shape/Property, and Node Graph arrangements.
- New Project Scenarios: `scenario.tut000.view-split-maps` and `scenario.tut000.view-combination-preview`.
- Existing Shape/Property and Node Graph capture Scenarios were revised in place to capture, apply, and restore per-view layouts.
- Existing TUT-000 placements `media-container.tut000-view-split-maps-view` and `media-container.tut000-view-combination-preview` now use the new Scenario producers and have descriptive candidate caption/alt text. Existing display settings, requirements, outputs, and histories were preserved. Neither placement has a generated or selected output.
- The existing Shape/Property and Node Graph outputs remain selected and retained. Their updated Scenarios have not been regenerated.

## Live execution follow-up (2026-12-12)

The digest mismatch was traced with Atlas `componentDigest` over Git snapshots. The approved review profile `launch-profile.aria-maya-2025-review` revision `revision.20261125.3` pins Aria commit `edfbf9421fe84fa434184305f8e06d51e9fe0ee9` and digest `sha256-aa5e72f67f061e2c62a2b83db0ce67fba449b3b5b2faf4052dba898e1471b751`. The current intended runtime is `/Users/tim/ExoTools/dev/aria/scripts` at `dce4d649eeb1b14f8da4cd64a554071cdbf68457`, digest `sha256-c238839feb90101414a2cac10027e32467907e80faa176265bd05ff6555eaf97`. Nine tracked Python files account for the 207 insertions and 51 deletions between those revisions; the local `licensesystem` and `scripts/aria/prefs/jali.ini` modifications are outside this package digest. The old code is available, but does not include all subsequent stable UI Link updates used by the candidate Targets.

A separately approved production-worker profile covers the current Aria digest, but it binds `/Users/tim/.atlas/workers/aria-maya-2025/socket/maya` and production-scoped sandbox permissions. Its stale PID/socket records were not reused or changed. Current read-only process inspection found neither Maya PID `15885` nor worker PID `45036`; the production worker socket path remains as an unowned filesystem socket. No Maya process was launched.

An isolated candidate worker bootstrap and sandbox are prepared under `/Users/tim/Dev/Atlas/acceptance/tut-000-view-config/isolated/maya-worker`. The sandbox denies writes to the source Maya data, Aria source, split-map data, production Project/Libraries, production worker root, and user Maya preferences. It permits candidate execution-session runtime writes only. The profile draft is `launch-profile.aria-maya-2025-tut000-candidate`, revision `revision.20261212.1`, fingerprint `sha256-cf30c838eb88dddf75df3388ca7f0c900cd406eff673ccdf0a8cebd0f86498f1`, bound to current Aria digest and the private candidate worker socket. It has not been registered or approved. The candidate worker has not been started.

The two canonical Session registration payloads and their Layout Preset bindings are prepared in `candidate-session-registration-plan-20261212.json`. Session registration and preset rebinding remain gated on approval of profile `launch-profile.aria-maya-2025-tut000-candidate`, revision `revision.20261212.1`, fingerprint `sha256-cf30c838eb88dddf75df3388ca7f0c900cd406eff673ccdf0a8cebd0f86498f1`. The candidate worker is prepared but not started. Latest read-only process checks found PID `15885` absent and worker PID `45036` absent; the old production worker's stale files/socket remain untouched. The complete digest report, approval request and readiness checks are retained in the acceptance verification directory.

## Verification and limitations

The final combined focused run after source commit `71a19ecec261dc06c4ee3a9b0a148b00f58ddf2f` passed 14 suites / 255 tests across widget interactions, Aria view state, layout providers, prepared Sessions, Launcher and Studio authoring. Individual runs also passed list-selection runtime 12/12, layout/Session/provider 6 suites / 113 tests, Launcher/Task/Studio editor 5 suites / 64 tests, and isolated production-regeneration 55/55. The Vite production build succeeds. `npm run check` remains blocked by the inherited TypeScript diagnostic in `tests/studio-tutorial-render.test.ts:18` (the mocked session omits `tutorials`).

The configured 39-file serial gate after the final source change completed 864/868 tests, with 76 suites passing and six suites failing. All four failures match the accepted Slice 6 baseline by test identity and first-line diagnostic; there are no new serial-gate regressions. The final 2-worker recheck completed 861/868: the same four baseline failures plus three `STACK_TRACE_ERROR` failures in `production-regeneration.test.ts` (`rejects contradictory fields in a native save decision`, `rejects contradictory fields in a native branch decision`, and `validates the promoted source owner when only the attempt survives`). Those three failures do not reproduce in the isolated serial 55/55 run or the configured serial gate. Machine-readable results and the baseline comparison are retained in the Atlas acceptance verification directory.

No live Maya execution, API-003 generation, artifact selection, or image approval is claimed. Maya PID `15885` is an externally owned instance and must not be connected to, stopped, restarted, or modified. The retained review Launch Profile pins Aria scripts digest `sha256-aa5e72f6…`; the current checkout computes `sha256-c238839f…`. Its approval was not added to the candidate profile and no new approval was fabricated. API-003 preflight for all affected placements reports `Approved Application Launch Profiles host configuration is required.` Session registration for the new view-specific configurations is consequently blocked before persistence.

To enable live acceptance, provide an approved candidate Launch Profile revision for the exact current Aria scripts digest and a dedicated isolated managed Maya worker that does not reuse PID `15885`, or close that external Maya instance normally and establish the managed worker through the approved operating procedure. Then register the two view-specific Session Definitions, rerun Session and Scenario verification, execute API-003 generation for the new placements and affected view captures, and leave outputs as candidates pending human editorial review.

## Evidence

Detailed source, resource, preservation, browser, build, regression, provider integrity, and API-003 preflight evidence is retained under `/Users/tim/Dev/Atlas/acceptance/tut-000-view-config/verification/`. The candidate has not been published or promoted to production.

## Project Development Mode and Launch Authority Reconciliation (2026-12-12)

The accepted lifecycle direction is recorded in [ADR-0079](../decisions/0079-project-development-and-production-lifecycle-modes.md). Atlas candidate commit `b64ddf49` adds typed Project lifecycle mode with legacy Production default, Project Settings editing, Development Mode replacement baseline persistence, failed/incomplete refresh diagnostics, unchanged-refresh suppression, and the explicit `npm run refresh:development -- <project-root>` trigger. The candidate Project `project.477e764a-962a-4166-9420-0e47561300c2` is set to Development Mode through the canonical lifecycle mutation API; the authoritative Project remains unchanged.

The same commit separates mutable Aria source bytes from stable Launch Profile authority, accepts prior digest-coupled approvals and Layout Preset fingerprints compatibly, verifies protected executable/preferences/components as before, and adds current source binding/revision/component digests to prepared execution provenance. No candidate profile was registered or approved. The candidate worker configuration remains prepared-not-started; the profile uses a dedicated candidate socket and filesystem boundary, which requires the existing host authorization procedure if the host does not already authorize that runtime binding.

Focused verification passed 175 tests across lifecycle, harvest persistence, Launch Profile integrity, layout, Session authoring, and movie runtime. The configured 39-file serial gate passed at 864/868, exactly matching the retained 2026-12-11 baseline failure identities and first-line diagnostics; no new gate regressions were found. Direct Vite production build passes with the existing large-chunk warning. TypeScript remains blocked only by the inherited `tests/studio-tutorial-render.test.ts:18` missing `tutorials` prop diagnostic.

The application-source implementation at `/Users/tim/ExoTools/dev/aria` remains at `dce4d649eeb1b14f8da4cd64a554071cdbf68457` with the pre-existing `licensesystem` and `scripts/aria/prefs/jali.ini` modifications intact. No source, scene, Aria document, split-map data, Maya preference, or authoritative Project change was made. Maya PID `15885` is absent at the current check; no Maya worker has been started. The retained Studio on port 61107 remains bound to this candidate worktree and isolated Project. Live TUT-000 Session registration and API-003 media generation remain outstanding pending approved candidate worker runtime authority.
