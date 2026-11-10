# ATLAS-044 — Local Aria Harvest and Content Production Validation

**Status:** In Progress — active product and architectural discovery; not closed
**Authorization:** Prior user-directed experiments and bounded Knowledge production; this 2026-11-10 reconciliation is planning only and authorizes no new implementation, execution or production operation
**Owner/reviewer:** User-led experimental review and acceptance
**Implementation branch:** `main`; isolated bake-off artifacts outside the implementation checkout
**Implementation checkpoint:** Observed baseline `c2b0cb39bce02d40a87fa8d44e275972dbbfa009`; uncommitted implementation work and experimental artifacts are not an accepted recursive architecture
**Planning baseline:** Atlas planning `ac42a8b` before this record
**Dependencies:** Existing application-knowledge pipeline and evidence custody; ADR-0076 governs the historical recursive-graph experiment direction, not the current source-indexed article path
**Research question retained:** Can automatically constructed recursive graphs expose meaningful cross-domain knowledge and decompose into their source-grounded structures?

## Knowledge Production reconciliation — 2026-11-10

The user's subsequent production instructions changed the immediate delivery path from experimental
synthesis to editorially directed, source-grounded Knowledge authoring. The 2026-11-10 read-only
inspection found 29 production specifications and five active candidates across four Aria article
identities (001, 003, 012, 028; two generations of 001). Article 003 has four stable sections and an
editorial overlay. Existing native generation uses compact pinned evidence and one composition pass,
with exact receipts and explicit proposal Save/branch/discard. These are implementation-worktree
observations, not a new accepted checkpoint, fresh runtime test, or ATLAS-044 closeout.

There is no separately numbered Knowledge Production milestone in this planning registry. Preserve
ATLAS-044's existing lifecycle and historical experiment evidence; do not relabel ATLAS-045 or claim
that recursive graph architecture was implemented or accepted. Its proposed scope remains separate.

The user accepted the Native Media Container inspection direction and authorized documentation only.
[ADR-0077](../decisions/0077-native-media-containers-and-object-centric-visual-production.md) records
that decision; [ATLAS-046](ATLAS-046.md) proposes the bounded implementation milestone before further
parallel catalog production. It requires no recursive graph compilation. Existing specification-local
editorial demonstrations are visual requirements, not assumed canonical executable Tasks. All current
articles, receipts, specifications, harvest/source evidence and archives remain protected.

The October direction below is preserved as dated history. This reconciliation does not authorize
additional article generation, re-harvesting, application execution, publication, or candidate migration.

## Architectural discovery — 2026-10-31

ATLAS-044 remains active. Its original local Aria product validation led to an isolated architectural
bake-off; neither that exploration nor this accepted direction closes the milestone.

| Experiment | Established finding | Qualification |
|---|---|---|
| Candidate A | Conservative deterministic domain compilation and inspectable provenance | Insufficient domain connectivity; not general application understanding |
| Candidate B | Substantially richer deterministic semantic harvesting and operational evidence | A useful factual foundation, not proof of complete application semantics |
| Candidate C (initial) | Typed LLM-assisted semantic proposals, persistent graph inspection, and broader context retrieval | Not the required recursive graph-of-subgraphs architecture; interpretive links remain qualified proposals |
| Knowledge comparisons | Semantic annotations did not consistently improve writing quality when original source evidence was equalized | Retrieval improvements were observable; single-run articles do not establish a general quality advantage or human acceptance |
| Architectural discovery | Reusable understanding requires recursively compositional higher-order semantic graphs using one common graph model | Direction accepted in ADR-0076; successful recursive aggregation remains unproven |

The next ATLAS-044 experiment should demonstrate that abstraction in an isolated environment: select
an arbitrary, previously unexamined subject under a neutral objective; automatically build supported
higher-order relationships and recursively encapsulated subgraphs; inspect cross-domain links; and
decompose them back to complete lower-order structures and original evidence. Use the same graph
schema at every level, without application-specific expectations. Graph usefulness and navigability
must be observed, not inferred from record counts or generated prose.

[ATLAS-045 — Recursive Semantic Graph Engine](ATLAS-045.md) reserves the successor implementation
scope. It remains Proposed until successful ATLAS-044 experimentation and explicit user acceptance.
This updates the next-experiment direction without rewriting prior experiment reports or accepting
Candidate C as the implementation.

Local experimental evidence is retained at
[`experiments/atlas-044-bakeoff-20261029/C-COMPARISON.md`](../../experiments/atlas-044-bakeoff-20261029/C-COMPARISON.md),
with the [offline graph viewer](../../experiments/atlas-044-bakeoff-20261029/viewer.html) and
[verification receipt](../../experiments/atlas-044-bakeoff-20261029/verification-c.json).
These are local artifacts outside the planning repository, not published implementation checkpoints.
B/C evidence includes explicitly qualified experimental current-source snapshots as well as accepted
harvest evidence; the experiment does not silently promote those snapshots into Harvest 2.
Existing Projects, accepted evidence, candidates, worktrees, stashes, and experimental baselines
remain preserved. No new provider execution or implementation is part of this planning update.

## Original delivery plan — 2026-10-21 historical scope

The original scope, readiness assumptions, proposed phases, and unassessed acceptance checklist below
are retained as the initial product plan. Their "Not started" and authorization statements describe
that planning snapshot, not the subsequently authorized experiments above. They do not assert that
completed harvesting or Knowledge experiments never occurred, or that wider content-production
acceptance has now been established.

### Original objective

Use the current local Atlas development environment to harvest real Aria application knowledge and
produce reviewable, provenance-backed Knowledge, References, Tasks, Scenarios, Tutorials, and Movies,
then validate their preview, rendering, and Projection path. This restores Aria content production as
the immediate product priority without waiting for hosted collaboration or a self-hosted inference
service.

### Original scope and boundaries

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

### Original proposed phases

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

### Original acceptance checklist (not reconciled as a product closeout)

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

### Original decisions and evidence

- Governing architecture: Atlas technical ADRs governing the current knowledge harvest, candidate
  lifecycle, and Projection; Application Plugin foundation in planning ADR-0068; Movie composition
  boundary in ADR-0070.
- Related planning authority: [ATLAS-039](ATLAS-039.md), [ATLAS-041](ATLAS-041.md),
  [ATLAS-042](ATLAS-042.md), [ATLAS-043](ATLAS-043.md), and the
  [Atlas Hosted Platform initiative](../initiatives/Atlas_Hosted_Platform.md).
- Prior operational baseline: post-043 housekeeping candidate `45f7175`; it is not merged to main
  and has unresolved broad-suite/test-baseline findings. This reference is an input to readiness,
  not an implementation authorization or a claim that tests are green.

### Original verification and disposition

- Implementation completed: No.
- Tests documented: Readiness phase must distinguish focused passing suites from existing, stale,
  candidate-only, environment-dependent, and resource-exhaustion failures; do not weaken assertions.
- Freshly verified: Not established for ATLAS-044.
- Live validated: No real Aria harvest or content-production run is authorized by this plan.
- Human accepted: No.
- Deferred: Hosted collaboration, self-hosted inference, Audio, final Movie end-to-end acceptance,
  and unrelated product redesign.

### Original authorization boundary

This proposal prioritizes and specifies future local Aria work only. It does not authorize harvest,
application execution, Project mutation, source checkout modification, hosting, publication, or
implementation. Those operations require the applicable established authorization when the
milestone is activated.
