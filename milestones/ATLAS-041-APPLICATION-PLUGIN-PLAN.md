# ATLAS-041 Application Plugin Extension Implementation Plan

**Goal:** Expose the existing application lifecycle through a public trusted plugin
contract, and compose pinned Project operations into portable presets and Movies.
**Spec:** [ADR-0068](../decisions/0068-application-plugins-and-portable-registered-layout-operations.md).
**Stack:** Existing TypeScript/React, Node host, Python-in-Maya bridge, Vitest.
**Baseline:** implementation `4d3d57c`, planning `178ba32`; clean existing 041 worktree.
**Execution:** Implement bounded phases below; focused regressions after each, separate
planning/implementation commits, no push. No canonical Project writes or implicit execution.

## Verified reuse inventory

| Existing component | Public boundary | Treatment |
| --- | --- | --- |
| `runners/application-discovery.ts`, `host/application-inventory.ts` | discovery, compatibility metadata | Keep OS inventory utility; move Maya admission/defaults to plugin, compose registered discovery. |
| `runners/application-launch-profile.ts` | generic approval integrity plus plugin admission | Keep fingerprint and byte validation; move Maya-specific validation/bootstrap behind plugin. Preserve old profile bytes. |
| `host/application-operation-provider.ts` | session capabilities and existing operation bindings | Adapt as compatibility surface; optional capabilities, public types, no recorder handles. |
| `host/application-operation-host.ts` | registered launch/session environment | Replace direct Maya imports/adapter branch with registry resolution. |
| `runners/aria-maya/application-operations.ts`, process bridge and runtime | first-party Maya capabilities | Keep working transports/commands; register via public API. |
| `host/task-code-authority.ts`, `layout-code-file-policy.ts` | exact code admission | Extend context to declared mechanism; retain final dispatch, expiry and one-run checks. |
| `host/layout-subtask-execution.ts` | generic authorized code dispatch | Move Python payload preparation to Maya plugin; retain ordering, deadlines, evidence and fail-stop. |
| `host/application-layout.ts`, `layout-preset-authoring.ts` | optional layout/session capabilities | Keep capture/apply/test; remove Maya constructor and metadata assumptions. |
| `core/layout-subtasks.ts`, `project/layout-presets.ts` | inline legacy values plus pinned registered uses | Preserve inline/geometry forms; add strict reference resolution. |
| `core/launcher-drafts.ts`, Launcher editor | Project plugin reference/configuration | Adapt existing definition, retain pending status and immutable approved source. |
| `LayoutSubTasksEditor.tsx`, `LayoutPresets.tsx` | generated registered definition controls | Extend existing chooser, property/code panels, tests and Save/Discard. |
| generic Movie runtime and layout directives | same effective preset path | Keep sequence/recording boundaries; resolve pins before overrides and authority. |
| Tutorial Harness `bootstrap.py` | Maya-only implementation reference | Reuse API knowledge for renderer and `tabToControl`; no executor/store/recording imports. |

## A — Architecture and planning

- [x] Inspect baselines, authorities, runtime and harness reference.
- [x] Allocate ADR-0068 after checking both ADR sets; preserve historical ADRs with append-only amendments.
- [x] Commit ADR, this reuse/implementation plan, indexes and roadmap clarification.

## B — Public plugin and Maya registration

- [x] Add `src/application-plugins/api.ts` and `registry.ts`: immutable metadata,
  optional versioned capabilities, explicit unsupported errors, trusted registration,
  duplicate/API-version rejection. Registry has no concrete plugin imports.
- [x] Add Maya implementation/composition registration; move the existing environment
  factory and profile-specific admission behind it. Host startup registers explicitly.
- [x] Adapt inventory, authoring and Movie environment resolution to registry metadata.
  Preserve legacy profile adapter/provider aliases only in the Maya implementation.
- [x] Add architecture/dependency, Maya/public-registration, mock capability, ownership,
  unsupported and existing launch regression tests. Run those and TypeScript.
- [x] Publish contract and minimal mock registration example with trust limitations.

## C — Authorized code and registered operations

- [x] Adapt existing exact-code dispatch to plugin preparation/dispatch capabilities.
  Keep final host authorization callback, immutable effective context and owned-session checks.
- [x] Add `core/registered-layout-operations.ts`, `project/registered-layout-operations.ts`:
  strict bounded schema, immutable positive revisions, pinned dependencies, Project
  ownership and conflict-safe registration/read/resolve API. Use existing Project store conventions.
- [x] Extend sub-task uses with `definitionRef: {id, revision, digest}`. Resolve exact
  revision before applying sparse overrides; reject stale/missing pins and altered code.
- [x] Extend existing host/resource endpoints and editor chooser/controls. No execution
  from registration, selection or Save. Existing inline definitions remain valid.
- [x] Test schema, revision conflicts, dependency cycles/missing pins, Project isolation,
  generated controls, independent tests, exact-code invalidation and legacy compatibility.

## D — Portable packages

- [x] Add versioned definition/preset package validation and dependency closure. Explicit
  destination profile rebinding; no grants, sessions, secrets or plugin packages.
- [x] Prevalidate all conflicts, use locked Project writes, retain existing revisions,
  expose basic JSON import/export in the existing authoring surface.
- [x] Test round trips, transitive pins, tampered digest, conflicting revision, missing
  plugin, foreign Project, oversized/invalid JSON and no execution/authorization effects.

## E — Maya/Aria operations and live proof

- [x] Research official Maya modelEditor, hardwareRenderingGlobals, workspaceControl
  semantics and compare harness implementation. Record precise supported properties.
- [x] Supply two registerable reference definitions: viewport configuration and side-panel
  tab docking, with code to inspect renderer values, tab ancestry and settled visible allocation.
- [ ] Execute those definitions in live Maya and verify the visible and native results. No authored
  relative-width control is exposed for the shared tab group; its supported semantics remain unproven.
- [ ] In disposable data, explicitly launch approved Maya; prepare exact approval requests
  for code/properties and revised code. Obtain host authorization before dispatch.
- [ ] Test/revise/reapprove/retest, save/reload and apply full preset with visible and queried
  evidence. Report missing authority or unreliable docking as blockers, never simulated success.

## F — Movie, regression and checkpoint

- [ ] Disposable Movie references saved pinned definitions, property/code overrides execute
  through the same plugin, original resources remain unchanged, evidence binds exact effective values.
- [x] Focused plugin/authority/store/UI/import/Movie regressions, TypeScript and build.
- [x] Browser acceptance and canonical before/after hashes; retain host profile and scenes.
- [x] Implementation audit/commit then planning checkpoint separately. Keep 041 open unless
  mandatory live gates pass. Preserve 039 closeout, 040 assignment and remaining Movie priorities.

## Review focus

- A Project import cannot load modules, manufacture approval or replace a host profile.
- A definition revision update cannot alter pinned preset/Movie behavior.
- A plugin/session/runtime mismatch fails before dispatch even when code text matches a grant.
- A partial import cannot publish a preset whose dependency closure is incomplete.
- Geometry/inline legacy data retains its identities and semantics without canonical migration.

## Checkpoint — 2026-10-17

Implementation `00a2942` on `feature/atlas-041-layout-subtasks` is committed locally, not
pushed. Authority preceded implementation in planning commit `f443761`. Evidence:
[`ATLAS-041-APPLICATION-PLUGINS.md`](../../atlas-041/docs/audits/ATLAS-041-APPLICATION-PLUGINS.md).

- Public optional plugin capabilities and trusted registration are implemented; Maya
  uses that public API. A non-Python mock verifies the same authorized dispatch path.
- Registered immutable definitions, pinned dependencies, generated authoring controls,
  preset/Movie overrides, and validated package import/export are implemented.
- 459 tests in 25 suites, TypeScript and production build passed. Browser registration,
  property/code save, export/import, reload and full host restart passed in disposable
  data. Three preset identities and five definition revisions remained unchanged.
- Canonical 11 Movies remained visible in Studio; all 4,013 non-cache Project files
  and the approved host profile matched preflight hashes. Canonical Tutorial Layout
  identity and its five sub-tasks were preserved.
- Eight exact one-run code requests were prepared; explicit execution authorization
  remains pending. No grant or live Maya execution was fabricated. Research snippets
  and controlled Movie tests are not live viewport/docking/override proof.

**Lifecycle remains In Progress.** E and the live part of F are open. Existing
recording/preview blockers remain separately tracked. No marketplace/distribution,
new DCC, shared library system, recorder redesign, Bumper, Slate or Audio was added.

### Incremental live evidence — 2026-10-18

The [milestone's live checkpoints](ATLAS-041.md#live-request-1-evidence--2026-10-17)
now record first embedded-code success, changed-code rejection, separately authorized
retest success, and Request-4 registered viewport settings acceptance (`23d968b`).
Request 4 verified exact session/native viewport identity, camera, renderer, lighting,
textures/shadows and unchanged SSAO; before/after native captures succeeded. This
advances the viewport part of E only. Correct side-panel tabs, complete/repeated
preset and live Movie overrides remain pending separate authorization/execution.
Do not infer whole-phase E/F or ATLAS-041 completion from this partial acceptance.
