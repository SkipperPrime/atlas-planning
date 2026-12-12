# Atlas Planning Decisions and ADR References

## Authority boundary

Milestone architecture decisions, roadmap scope, and deferred-capability decisions are
authoritative in this planning repository. Implementation-level technical contracts, amendments,
and supersession history remain authoritative in the Atlas implementation repository’s
[`docs/adr/`](https://github.com/SkipperPrime/atlas/tree/main/docs/adr/), indexed by its
[ADR README](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/README.md). Planning ADRs
record approved direction and boundaries; they do not copy implementation details or replace
Atlas technical ADRs. Milestone records link to both applicable planning decisions and technical
evidence.

The historical implementation ADR set runs from ADR-0001 through ADR-0064; planning ADRs
0065–0077 continue the shared identifier sequence. ADRs 0078 through 0080 are subsequent published technical contracts
in the implementation repository. Accepted [ADR-0081](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0081-media-generation-api-and-execution-queue.md) governs the [Media Generation API and Execution Queue](../milestones/API-003.md). Each record retains its location and authority; identifiers
must not be reused across repositories. The Atlas ADR index remains authoritative for technical
ADRs, and this index for planning ADRs. The historical registry provides milestone-level cross-links.

## Planning governance conventions

The prospective lifecycle and closeout rules are recorded in the [master milestone registry](../roadmap/Atlas_Master_Milestones.md).
They govern planning metadata only. They do not change product architecture, implementation
authorization, or historical acceptance.

Planning records distinguish:

- lifecycle from dependencies and blockers;
- implementation completion from test evidence, fresh verification, live validation, human
  acceptance, and closure;
- planning checkpoint from implementation checkpoint;
- accepted historical scope from later roadmap interpretation.

The implementation branch, commit SHA, audit, and acceptance artifact are recorded only where
primary Atlas evidence establishes them. When evidence is absent or ambiguous, the record says so.

## Relevant accepted technical decisions for ATLAS-038

ATLAS-038 should link to, not amend without cause:

- ADR-0014 and ADR-0015 — separate execution evidence from presentation composition; managed,
  replaceable tutorial media runtime.
- ADR-0018 and ADR-0019 — unified Tutorial source of truth and authoring views/projections.
- ADR-0021 — reusable canonical Task and Scenario authority.
- ADR-0025 and ADR-0026 — Tutorial composition and shared embedded authored-content model.
- ADR-0028 and ADR-0029 — Task/Scenario authoring and execution contracts.
- ADR-0059 and ADR-0060 — project-authored application operations and Tutorial lifecycle/rendering.
- ADR-0064 — independently authored Movies and reviewed product relations.

This list is scoped guidance, not an exhaustive ADR inventory. If implementation discovers a
genuinely new durable implementation contract, first evaluate whether an amendment or clarification
to an existing Atlas ADR is sufficient and follow the Atlas ADR convention.

## Planning ADR index

| ADR | Status | Decision |
|---|---|---|
| [ADR-0065](0065-application-layout-providers-and-project-layout-presets.md) | Accepted planning decision | Separate application startup, provider-owned layout mechanisms, Project-owned desired-state presets, explicit application, and ordered Movie execution. |
| [ADR-0066](0066-application-layout-deferred-authoring-providers-and-automation.md) | Accepted deferred-decision record | Keep broader providers, visual authoring, automation, learning, and advanced execution capabilities discoverable and deferred. |
| [ADR-0067](0067-composable-layout-subtasks.md) | Accepted extension | Composable preset sub-tasks, explicit code authority, independent testing and Movie-local overrides; ATLAS-041 Closed / Accepted 2026-10-19 with qualified application-specific and Movie production follow-ups. The 2026-10-17 amendment clarifies authoritative Project Launcher/Preset authoring, host approval separation and assembly-aware Movie eligibility. |
| [ADR-0068](0068-application-plugins-and-portable-registered-layout-operations.md) | Accepted extension | Public Application Plugin contract; Maya reference registration; Project-pinned registered operations and explicit portability under existing host authority. ATLAS-041 closeout accepts the bounded plugin and normal Movie integration scope; application-specific qualifications are tracked in the milestone. The 2026-10-18 amendment requires supported target-application APIs and logical UI identities, with command-level proof before provider integration. |
| [ADR-0069](0069-reusable-bumper-assets-and-movie-presentation-composition.md) | Accepted planning decision | ATLAS-042 Closed / Accepted 2026-10-20. Atlas- and Project-scoped managed Bumper assets are referenced as an optional Movie presentation component, with cut/dissolve composition and a one-time final-timeline offset that preserves Movie-local timing. Real ExoTools playback was user-confirmed; final Movie end-to-end acceptance remains deferred. |
| [ADR-0070](0070-ordered-movie-presentation-components-and-slates.md) | Accepted planning decision | ATLAS-043 adds one configurable Slate component type to an ordered Movie presentation sequence separate from execution. It reuses managed library images, preserves legacy Movie ordering and the one-Bumper limit, and shares transition timing across preview and export. ATLAS-043 closed with qualified human acceptance of the Movie Studio authoring/layout; mixed Slate-plus-recorded-footage acceptance remains open in the milestone record. |
| [ADR-0071](0071-atlas-hosting-and-deployment-portability.md) | Accepted strategic direction; topology deferred | One Atlas platform must support hosted, public/private cloud, intranet/on-premises, and local development/deployment modes. `lumenetic.co/atlas` is the preferred initial external location; provider and topology remain unselected. |
| [ADR-0072](0072-shared-project-collaboration-and-authorization.md) | Accepted architectural requirement; implementation deferred | Shared Projects support individual identities, lightweight Project roles, revision-aware authoring, conflict protection, and explicit local-execution authority. The two founding Aria authors begin as Project Administrators. |
| [ADR-0073](0073-user-local-application-execution.md) | Accepted architectural requirement; transport deferred | Compatible applications and captures run on each user's computer through an authenticated Atlas Local Runtime Agent; shared Launch Profiles express requirements rather than machine-specific paths. |
| [ADR-0074](0074-versioned-harvest-candidates-and-safe-promotion.md) | Accepted architectural requirement; workflow implementation deferred | Harvests produce immutable, provenance-rich candidates. Differences are reviewed and explicitly promoted; re-harvest never overwrites accepted knowledge or authored content. |
| [ADR-0075](0075-provider-neutral-self-hosted-synthesis.md) | Accepted strategic direction; model/runtime unselected | Runtime synthesis targets commercially permissible open-weight models on hardware Atlas controls, behind a provider-neutral interface. Codex remains a development tool, not a runtime dependency. |
| [ADR-0076](0076-recursive-semantic-graph-architecture-and-level-invariant-synthesis-contract.md) | Accepted architectural direction; recursive aggregation remains experimental | One typed graph schema supports recursive subgraphs, overlapping and cross-level relationships, traceable provenance, and level-invariant synthesis ingestion. ATLAS-044 retains discovery; ATLAS-045 is the proposed implementation successor after successful experimentation and user acceptance. Initial Candidate C is not accepted as this architecture. |
| [ADR-0077](0077-native-media-containers-and-object-centric-visual-production.md) | Accepted planning decision; implementation separately authorized | Passive content-local Media Containers in shared AuthoredContent; canonical Task/Scenario/Movie references, exact retained outputs and placement-specific approval, conservative regeneration preservation, and private lineage with approved public projection. ATLAS-046 is In Progress; see its qualified implementation checkpoint. |
| [ADR-0084](0084-project-development-and-production-lifecycle-modes.md) | Accepted for internal development; production transition deferred | Typed Project lifecycle policy suppresses customer-facing harvest and instructional history during development while retaining the production architecture; Launch Profile approval tracks stable authority while mutable application source is execution provenance. |

ATLAS-039 is governed by [ADR-0065](0065-application-layout-providers-and-project-layout-presets.md)
and links the separate [deferred-capabilities record](0066-application-layout-deferred-authoring-providers-and-automation.md).
ATLAS-042 is governed by [ADR-0069](0069-reusable-bumper-assets-and-movie-presentation-composition.md); it preserves the Movie composition boundary in Atlas [ADR-0064](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0064-independent-authored-movies-and-reviewed-product-relations.md) and scope-owned library conventions in Atlas [ADR-0022](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0022-separate-instructional-library-identity-scope-provider-and-asset-authority.md), [ADR-0023](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0023-persist-scope-owned-instructional-library-definitions-and-compose-a-precedence-free-effective-library-set.md), and [ADR-0060](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0060-instructional-library-ownership-and-tutorial-render-lifecycle.md).

ATLAS-043 is governed by [ADR-0070](0070-ordered-movie-presentation-components-and-slates.md) and the [Movie Slate Composition milestone](../milestones/ATLAS-043.md); it extends the reusable media and Movie presentation boundary established by ATLAS-042 and ADR-0069.

The deferred [Atlas Hosted Platform initiative](../initiatives/Atlas_Hosted_Platform.md) is governed by ADR-0071 through ADR-0075. These strategic records establish direction and constraints, not deployment or implementation authorization. The immediate local Aria production path is planned separately in [ATLAS-044](../milestones/ATLAS-044.md).

## Atlas Link v0 — original technical contract, 2026-11-13

[ADR-0078 — Atlas Link v0 Source Annotations and Harvest Binding](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md)
is authoritative in Atlas's technical ADR system. It records explicit, repeated `@atlas` IDs,
`label`/`icon` extraction by bounded adapters, active-harvest resolution and preservation of reviewed
and published values. It narrowly supersedes the annotation deferral in ADR-0027 and historical
`atlas href` terminology/refresh scope in ADR-0031. It preserves ADR-0074 and ADR-0077; no second
annotation contract is defined here. At that historical checkpoint implementation awaited separate
authorization; the accepted closeout below supersedes that status.

The initial Aria cases are TUT-000, TUT-001 and the established TUT-008 (Creating Split Maps).
See the [forward roadmap reconciliation](../roadmap/Atlas_Forward_Roadmap.md#atlas-link-v0-contract-reconciliation--2026-11-13).

## Atlas Link v0 — accepted implementation amendment, 2026-11-17

[ATLAS-047](../milestones/ATLAS-047.md) is Closed / Accepted. The dated amendment to technical
[ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md)
records extensible ID/property pairs, explicit literal-string values, bounded Python/TypeScript/C++
context extraction, property precedence, secondary evidence and first-class Link inspection.
The technical contract remains in Atlas; no duplicate ADR is created in this repository. The
milestone records the local documentation checkpoint, authoritative acceptance receipt and
nonblocking follow-ups. Historical ADR-0027/0031 reconciliation and ADR-0074/0077 authority remain intact.
