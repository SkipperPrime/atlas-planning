# Atlas HQ — Charter and Project Bootstrap

**Purpose:** Strategic coordination and durable navigation for Atlas product and development work
**Authoritative planning source:** This `atlas-planning` repository
**Status:** Planning workspace foundation; not an application Project or implementation repository

## Charter

Atlas HQ is the strategic planning and coordination workspace for the Atlas product. It is intended
to serve a role analogous to the existing Skipper HQ ChatGPT Project while remaining entirely
independent of Skipper product architecture, milestones, and repositories.

Atlas HQ is not an Atlas application Project, not a new Git repository, and not a replacement for
`atlas-planning`. The planning repository remains authoritative for product vision and principles,
architecture and ADRs, roadmap and milestone registry, strategic initiatives, accepted decisions and
dependencies, deferred work, and milestone summaries/closeout evidence. The Atlas implementation
repository remains authoritative for source code, implementation-level ADRs, technical audits, and
runtime acceptance artifacts.

Atlas HQ should orient work, connect decisions to evidence, and help maintain an accurate view of
priorities. It does not itself authorize code changes, data access, harvesting, hosting, model
installation, merges, publication, or infrastructure operations. A milestone chat carries out only
the scope authorized for that milestone and records durable planning outcomes here.

## Working model

- **Atlas HQ ChatGPT Project:** strategic context, cross-milestone coordination, decision discovery,
  and handoffs. It should link back to planning records instead of becoming a parallel source of
  truth.
- **`atlas-planning`:** canonical governance and durable product/architecture/roadmap records.
- **Atlas implementation repository:** code and implementation verification.
- **Milestone-specific chats/worktrees:** bounded implementation, acceptance, or operational work;
  each reports evidence and checkpoint to the appropriate milestone record.
- **Atlas application Projects:** product data used by Atlas, distinct from the Atlas HQ workspace.

For hosted Atlas strategy, ADR-0071–0075 and the
[Atlas Hosted Platform initiative](../initiatives/Atlas_Hosted_Platform.md) record the future
direction. Hosted-platform implementation is deferred. The immediate proposed product priority is
[ATLAS-044 local Aria harvest and content production](../milestones/ATLAS-044.md), which has no
dependency on hosting or self-hosted inference.

## Bootstrap / handoff for a separate Atlas HQ ChatGPT Project

> You are working on Atlas, an application-independent platform for harvesting software knowledge
> and producing reviewed Knowledge, References, Tasks, Scenarios, Tutorials, Movies, and Projection.
> Use the Atlas planning repository (`atlas-planning`) as the authority for product decisions,
> ADRs, roadmap, milestones, dependencies, and closeout evidence. Use the Atlas implementation
> repository as the authority for code and technical evidence. Milestone chats and isolated
> worktrees execute bounded work; return accepted decisions and evidence to planning rather than
> creating a competing source of truth.
>
> Current status: ATLAS-039, ATLAS-041, ATLAS-042, and ATLAS-043 are closed with their documented
> qualifications. ATLAS-040 remains provisionally assigned to Performance & Optimization. ATLAS-044
> is the next proposed local Aria harvest/content-production priority; planning does not itself
> authorize implementation or harvesting. The post-043 integration candidate has focused checks
> passing but unresolved full-suite/test-baseline failures; do not describe it as all-green.
>
> The Atlas Hosted Platform is deferred. Its accepted direction supports hosted public/private/
> intranet deployments, shared Projects, per-user local application execution, staged non-destructive
> harvest promotion, and provider-neutral self-hosted open-weight synthesis. No hosting topology,
> model, inference runtime, or program milestone is selected. The current Codex-backed synthesis
> workflow may remain a deliberate local transition for Aria delivery. Do not use Skipper's product
> architecture or planning as Atlas authority; only the general HQ planning method is shared.

## Review cadence

When carrying out a milestone, check current branch/worktree and planning authority, state assumptions
and data boundaries, cite evidence precisely, and keep lifecycle separate from test/live/human
acceptance. Do not infer a milestone status from implementation completion. Update this charter only
when the Atlas coordination model materially changes.
