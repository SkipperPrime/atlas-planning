# ADR-0068: Application Plugins and Portable Registered Layout Operations

- Status: Accepted direction under the explicit Application Plugin kickoff
- Recorded: 2026-10-17
- Milestone: [ATLAS-041](../milestones/ATLAS-041.md), remains In Progress
- Extends: [ADR-0067](0067-composable-layout-subtasks.md) and [ADR-0065](0065-application-layout-providers-and-project-layout-presets.md)
- Preserves: implementation ADR-0001 product-neutral Core, ADR-0059 application operations,
  exact-code host authority and the closed ATLAS-039 acceptance

## Decision and dependency direction

Atlas Core owns application-independent contracts, registry, capability discovery,
Project persistence, generic authoring, session orchestration, code authorization,
Task/Scenario/Movie sequencing, evidence and package validation. Application Plugins
implement discovery, compatibility, approved launch/bootstrap, session connection,
code transport, application inspection, layouts, verification and safe shutdown.

Core depends only on the public plugin contract. Plugins depend on that contract.
Only the trusted deployment composition root imports concrete plugins and registers
them. Generic host orchestration and UI must not select Maya by command branch,
special field assumptions or imports. Maya is a first-party implementation of the
same registration API available to a trusted third-party developer. Existing bridge
and runner code may stay in place behind that implementation; moving every file is
not a goal. An architecture test checks the dependency boundary.

The host registry accepts explicit trusted in-process registrations. Project JSON,
imports and browser requests cannot register modules or dynamically import code.
Plugin code has the authority of its host deployment; this is not a sandbox or an
automatic package loader. A mock plugin proves external registration without a
second DCC implementation. Plugin distribution and trust establishment remain the
operator's existing host deployment responsibility.

## Minimal capability contract

Each plugin declares a stable ID, API version, implementation version, supported
application/version metadata, legacy adapter aliases where necessary, and optional
capabilities with stable versioned identifiers. Initial families are discovery,
launch, session, code-execution, layout, inspection, verification and shutdown.
Absent capabilities produce a structured unsupported-capability result, never a
fallback to another application's behavior. Duplicate IDs/aliases and incompatible
API versions fail registration. Metadata is detached from executable handlers.

Discovery returns existing installation records. Approved profile resolution retains
host fingerprint/byte-integrity validation; plugin admission validates its specific
configuration. Launch/session capabilities establish the existing owned-session
identity and lifecycle. Generic execution calls these contracts and retains existing
deadlines, cancellation, ownership, fail-stop and cleanup conventions. Optional
inspection/interaction extensions can reuse the existing provider bindings without
creating a second Task engine. Recording custody stays in Atlas.

Layout is one optional capability, not the plugin's whole identity. Its provider
metadata, supported operation defaults, property schemas and verification mechanisms
are advertised by the plugin. Existing geometry presets and provider identities
remain valid through a Maya-owned compatibility mapping. No canonical Project
migration or Launch Profile fingerprint rewrite is required.

## Code execution and authorization

Custom and registered code use one path: resolve definition and pinned revision,
apply explicit occurrence overrides, validate effective properties, request exact
host authorization, dispatch through the plugin to the owned application session,
verify, and retain evidence. The plugin declares language/mechanism and execution
context and prepares the application-specific payload; Core does not compile Python
or execute it in the host process. The current Maya plugin uses its existing bridge
and embedded Python runtime. Other plugins can declare RPC or other scripting
mechanisms without changing Core's authorization or orchestration algorithms.

Extend the existing exact-code authority's bound context only as necessary for
declared runtime/language/plugin identity. Preserve code, verification, parameters,
Project, profile fingerprint, provider version, session/process lifetime, occurrence,
expiry and one-run consumption checks. No implicit approval, bearer grants in Project
files, or unrestricted scripting endpoint. Existing Python Tasks retain their
semantics. Imported code and Movie code overrides require local exact approval.

## Project ownership and registered definitions

Plugins are host integrations, never Project resources. Project Launcher definitions
reference plugin metadata and retain pending-versus-approved execution distinction.
Layouts remain Project resources associated with compatible Launchers/providers.
Movies consume resources and retain sparse occurrence overrides.

This amendment promotes named registered Layout Sub-Task Definitions into Project
resources, extending ADR-0067's original contained-only scope. A definition contains
stable identity, positive explicit revision, name/description, plugin/capability
compatibility, bounded typed property schema/defaults, implementation/verification,
pinned dependencies and portable provenance. Registration validates strict JSON,
ownership, bounded code/schema, dependency closure and revision conflicts. Revisions
are immutable: same identity/revision with different content is a conflict. A new
revision never changes an earlier use.

Preset uses pin definition identity, revision and digest, with configured properties.
The authoring API resolves the pin for generated controls and inspection; runtime
re-resolves it before authorization. Movie property/code overrides remain sparse,
local to the occurrence and preserve the pin. Existing inline built-ins, custom
sub-tasks and geometry-only presets remain readable and executable unchanged.
Registered definitions appear in the existing operation chooser, not a new library
workspace. Each uses the existing independent Test Sub-Task and Test Layout path.

## Portability

Versioned JSON packages export definitions or presets with complete pinned dependency
closure, schemas, code, compatibility and portable provenance. They exclude host
grants, credentials, runtime sessions and machine configuration. Preset import requires
an explicit compatible destination Launcher association and allocates a destination
Project identity; source preset/Project IDs are provenance, not authority. Definition
identity/revision may be reused only when the immutable content agrees. No overwrite,
silent revision upgrade, plugin installation, code execution or approval on import.

Validate the whole package and destination conflicts before writing. Serialize imports
through the existing Project mutation conventions; incomplete writes must not expose
a usable preset with missing dependencies. Missing required plugins/capabilities are
actionable import failures in this bounded version. Cross-Project shared live libraries
remain deferred; export/import is explicit resource copying.

## Maya reference proof and harness boundary

Reuse the current Maya bootstrap, process bridge, inspection, layout and cleanup.
The historical Tutorial Harness is a reference for actual Python/Qt commands only.
Its `workspaceControl(..., tabToControl=(target, -1))` behavior informs the requested
side-panel tab group. Its executor, recording, stores and unrestricted dispatch are
not imported. The searched local source is under Desktop `aria_docs/tutorial_harness`;
the specifically named Helper ZIP was not found during initial discovery.

Register Configure Maya Viewport and Dock into Maya Side Panel as two Project
definitions. Validate actual modelEditor/renderer semantics before exposing lighting,
textures, shadows or SSAO. Dock verification must identify the actual target tab group
and visible allocation; outer-edge docking or an internal widget width is insufficient.
Unsupported or unreliable arrangements fail with evidence, not a success label.

Mandatory live acceptance uses disposable data and explicit one-run authorization:
visible verified code change, revised code requiring renewed approval, persistence,
full preset application, and Movie-local property/code overrides through the same
plugin. A mock result or Python return value is not live acceptance. Existing full
recording/preview blockers remain separately tracked; no repeated full recording runs
without a specific diagnostic purpose.

## Alternatives and deferrals

A layout-only registry is rejected because it leaves launch, connection and code
transport application-specific in Core. A new universal runtime is rejected because
existing lifecycle, custody and authorization already serve this work. Adapt the
existing executable boundaries and prove the same API with Maya and a mock.

[ADR-0066](0066-application-layout-deferred-authoring-providers-and-automation.md)
retains marketplace, installers, signing, distribution/updates, sandboxing, additional
applications, universal docking, shared libraries and generative automation as deferred.
ATLAS-040 retains Performance & Optimization. Bumper, Slate, Audio and final Movie
acceptance stay queued and are not absorbed into this extension.

## Amendment — 2026-10-18: supported application APIs and logical UI identities

**Application Plugins must prefer supported application APIs over internal UI
manipulation. Application-specific implementations should be achievable by independent
developers using the published Atlas Plugin API and the target application's documented SDK.**

For Maya, use supported workspace, workspace-control, panel, pane-layout and editor
commands to establish and inspect application state. Reuse appropriate existing controls;
recognize an already-correct desired arrangement before mutating it. Panel and workspace
control names are logical application identities subject to Maya's lifecycle. A raw Qt
pointer must not become a durable panel identity across supported layout commands.
Do not manually reparent Maya-owned Qt widgets or build a parallel pane manager.

Qt is permitted only for narrowly justified inspection or a capability unavailable
through supported APIs, with the limitation and lifetime assumptions documented. It is
not an undocumented fallback when supported layout reconciliation cannot be proven.
Report the specific limitation and propose a supported alternative instead. Native
window/process custody and recording admission remain separately enforced; replacing
panel-pointer assumptions does not weaken session ownership or capture safeguards.

Retain Aria's supported `workspaceControl` docking/tab relationships. Outer-edge docking,
membership in the Channel Box / Attribute Editor / Tool Settings group, and shared-group
sizing are distinct postconditions. Do not infer one from another.

The bounded implementation order is command-level proof, visual/native verification on
repeat, then integration into the existing plugin operation. New proof code uses the
same exact-code host approval path as developer code; it gains no first-party exemption.
This amendment refines implementation practice, not the plugin contract or approval
architecture. It preserves the accepted history, ATLAS-039 closeout and deferred scope.
