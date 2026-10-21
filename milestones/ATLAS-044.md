# ATLAS-044 — Local Aria Harvest and Content Production Validation

**Status:** Proposed — immediate local product priority; implementation not authorized
**Authorization:** Planning/documentation only in this record
**Owner/reviewer:** Not assigned
**Implementation branch:** Not established
**Implementation checkpoint:** Not established
**Planning baseline:** Atlas planning `ac42a8b` before this record
**Dependencies:** Current local Atlas application-knowledge pipeline; ATLAS-036, ATLAS-039, ATLAS-041, ATLAS-043; post-043 integrated baseline selection
**Blockers:** Resolve trusted instructional-library settings-root configuration; triage the integrated candidate's unresolved persistence/discovery tests; verify harvest source, versions, inputs, and media custody before live harvest.

## Objective

Use the current local Atlas development environment to harvest real Aria application knowledge and
produce reviewable, provenance-backed Knowledge, References, Tasks, Scenarios, Tutorials, and Movies,
then validate their preview, rendering, and Projection path. This restores Aria content production as
the immediate product priority without waiting for hosted collaboration or a self-hosted inference
service.

## Scope and boundaries

- Establish a reproducible post-043 local development baseline and resolve only blockers that prevent
  safe harvest and content generation. The current integration candidate is
  `integration/post-043-development-baseline` at `45f71753abff1fff30b354d4bd1039239002a16c`; it is
  isolated and not integrated into `main`. Its focused product tests and build pass, while full-suite
  failures, memory exhaustion, and several unresolved candidate-only persistence/discovery results
  remain explicit baseline risks. Select/authorize the implementation baseline before harvest.
- Resolve the trusted instructional-library settings root using established host configuration and
  custody. Do not copy canonical resources into a disposable Project to bypass this boundary.
- Verify the Aria source revision, installed application/plugin versions and capabilities, source
  scene, Project identity, media references, and harvest pipeline inputs before execution.
- Use the existing Atlas application-knowledge pipeline and current local synthesis workflow.
  Codex-backed synthesis may remain a deliberate transitional local workflow; it is not the target
  hosted production architecture described by ADR-0075.
- Create a versioned harvest candidate. Compare and review its evidence; do not overwrite or delete
  accepted Knowledge, References, Tasks, Scenarios, Tutorials, Movies, or user-authored content.
- Generate and review the content families in dependency order: Knowledge/Reference, Tasks/Scenarios,
  Tutorials, then Movies. Preserve source, model/tool, Project, author, and execution provenance.
- Validate Studio preview, final rendering, and Atlas Projection with actual Aria content. Correct
  observed defects incrementally within their owning scopes and record follow-up work where it exceeds
  this bounded validation.

This milestone does not implement hosted Atlas, multi-user collaboration, a Local Runtime Agent
distribution system, self-hosted LLM inference, new application-plugin architecture, or general
performance optimization. It does not absorb ATLAS-040. It does not declare Audio or final Movie
end-to-end acceptance complete; those remain distinct Movie work.

## Proposed phases

**044A — Baseline and harvest readiness:** Select the local implementation baseline; triage blocking
test/configuration failures; verify runtime, trusted settings root, source, Project, and custody.

**044B — Aria harvest candidate:** Capture versioned application evidence through the existing
pipeline with application/plugin/configuration and execution provenance.

**044C — Semantic content production:** Generate Knowledge and Reference, then Tasks and Scenarios,
Tutorials, and Movies from the reviewed harvest candidate.

**044D — Review and safe acceptance:** Compare with accepted content, correct generated candidates,
record authorship/revisions, and explicitly accept or reject each content family without silent
replacement.

**044E — Product-path validation:** Validate editing, preview, rendering, and Projection using the
real accepted Aria content; record defects and evidence-based follow-ups.

## Acceptance criteria

| Criterion | Required evidence | Status |
|---|---|---|
| Reproducible local baseline selected | Branch/checkpoint, runtime/dependency lock, bounded test results and known failures | Not started |
| Harvest readiness and custody verified | Source/application/plugin versions, trusted host root, disposable or designated Project identity, input/media manifest | Not started |
| Real Aria harvest captured | Immutable candidate/snapshot with source and execution provenance | Not started |
| Knowledge and References reviewed | Candidate identities, grounding/source links, review disposition | Not started |
| Tasks and Scenarios reviewed | Persisted resources with source provenance and validation results | Not started |
| Tutorials reviewed | Persisted tutorial candidates and media/evidence references; review disposition | Not started |
| Movies reviewed | Movie candidates reference accepted source content; presentation components and timing are inspected | Not started |
| Accepted content projects through Atlas | Review/promotion record and Projection evidence | Not started |
| Production path validated | Browser/Studio preview, rendered output and Projection checked with actual Aria content | Not started |
| Existing accepted content preserved | Before/after resource identity/revision and custody comparison; no destructive overwrite | Not started |

## Canonical decisions and evidence

- Governing architecture: Atlas technical ADRs governing the current knowledge harvest, candidate
  lifecycle, and Projection; Application Plugin foundation in planning ADR-0068; Movie composition
  boundary in ADR-0070.
- Related planning authority: [ATLAS-039](ATLAS-039.md), [ATLAS-041](ATLAS-041.md),
  [ATLAS-042](ATLAS-042.md), [ATLAS-043](ATLAS-043.md), and the
  [Atlas Hosted Platform initiative](../initiatives/Atlas_Hosted_Platform.md).
- Prior operational baseline: post-043 housekeeping candidate `45f7175`; it is not merged to main
  and has unresolved broad-suite/test-baseline findings. This reference is an input to readiness,
  not an implementation authorization or a claim that tests are green.

## Verification and disposition

- Implementation completed: No.
- Tests documented: Readiness phase must distinguish focused passing suites from existing, stale,
  candidate-only, environment-dependent, and resource-exhaustion failures; do not weaken assertions.
- Freshly verified: Not established for ATLAS-044.
- Live validated: No real Aria harvest or content-production run is authorized by this plan.
- Human accepted: No.
- Deferred: Hosted collaboration, self-hosted inference, Audio, final Movie end-to-end acceptance,
  and unrelated product redesign.

## Authorization boundary

This proposal prioritizes and specifies future local Aria work only. It does not authorize harvest,
application execution, Project mutation, source checkout modification, hosting, publication, or
implementation. Those operations require the applicable established authorization when the
milestone is activated.
