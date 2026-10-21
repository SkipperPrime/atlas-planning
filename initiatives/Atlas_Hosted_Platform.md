# Atlas Hosted Platform

**Status:** Deferred strategic program
**Activation:** Requires explicit roadmap authorization
**Planning authority:** Atlas planning repository
**Implementation:** Not started; no implementation milestones, branch, dates, deployment, or model selected

## Purpose

Establish a secure, collaborative Atlas platform for centrally hosted authoring and shared Projects
while preserving execution on each user's own computer. This future program records durable
architecture so hosted work can resume without redesign. It does not interrupt the immediate local
Aria delivery path owned by [ATLAS-044](../milestones/ATLAS-044.md).

Atlas planning remains independent of Skipper planning. Atlas HQ borrows the planning and governance
method only; it does not inherit Skipper product architecture, milestones, or repository authority.

## Accepted strategic requirements

- One portable Atlas platform supports public cloud, private/internal cloud, intranet/on-premises,
  and local development/deployment. These are deployment configurations, not separate products.
- Hosted authoring provides individual authentication, shared Projects, durable central persistence,
  membership and authorization, shared media/artifacts, revision-aware editing, and conflict
  protection.
- Application execution, harvest, evidence capture, and Movie footage capture occur on authenticated
  user-local environments. Central hosting is not a special application workstation.
- Re-harvest creates immutable candidates. Differences require review and explicit promotion, and
  accepted/authored content is never silently overwritten or deleted.
- Hosted runtime synthesis uses a provider-neutral interface and, as the strategic target, suitable
  commercially permissible open-weight models on hardware Atlas controls. Exact model, license,
  runtime, and hardware remain unselected.
- Inference workers and application Local Runtime Agents are separate security boundaries.
- Initial two-user Aria collaboration acceptance must demonstrate shared Project administration,
  author attribution, conflict-safe edits, distributed local execution, safe re-harvest, and reviewed
  synthesis candidates.

See [ADR-0071](../decisions/0071-atlas-hosting-and-deployment-portability.md) through
[ADR-0075](../decisions/0075-provider-neutral-self-hosted-synthesis.md). These decisions are
architectural direction; they do not claim operational implementation or acceptance.

## Hosting alternatives to evaluate

The preferred initial external location is `lumenetic.co/atlas`, but routing and deployment are not
selected. Lumenetic and ExoTools currently use SiteGround StartUp; preserve both existing websites
and subscriptions during planning.

1. **Upgrade SiteGround for Lumenetic:** verify current application runtime, database, storage,
   background worker, networking, security, backup, and cost capabilities.
2. **Independent Atlas application server:** preserve the existing website; evaluate a separate
   server and subdomain or `/atlas` path, including origins, routing, cookies, authentication, and
   session behavior.
3. **Existing local hardware:** consider only after availability, reliability, secure remote
   connectivity, backup/recovery, and security are suitable for shared use.

Application hosting and inference hosting are evaluated separately. Verify current provider features,
limits, security, and costs before selecting a topology. No hosting purchase, deployment, account, or
infrastructure change is approved here.

## Deferred workstreams

These are program areas, not allocated implementation milestones. Do not assign sequential IDs until
the program is activated and each scope is dependency-checked.

- Hosting and deployment foundation, including public/private/intranet configuration and recovery.
- Authentication and durable shared Projects/media/artifacts.
- Project membership, roles, attribution, revisions, and conflict-safe collaboration.
- Authenticated Atlas Local Runtime Agent for local applications and portable Launch Profiles.
- Distributed local execution, capture, and evidence/media custody.
- Immutable harvest snapshots, comparison, review, and safe promotion.
- Open-weight model/license/hardware evaluation and provider-neutral inference integration.
- Shared synthesis jobs, candidate validation, review, and provenance.
- Initial two-user Aria collaboration acceptance.

## Activation gates

Before activation, establish the local Aria content-production path and baseline, prioritize the
product work with evidence, validate hosting/provider capabilities and costs, and authorize a bounded
program sequence. Select neither hosting vendor/topology nor inference model/runtime by implication.
