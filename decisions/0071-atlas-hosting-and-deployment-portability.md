# ADR-0071 — Atlas Hosting and Deployment Portability

**Status:** Accepted strategic direction; topology and implementation deferred
**Date:** 2026-10-21
**Scope:** One Atlas platform across local, hosted, cloud, and private deployments

## Context

Atlas needs an immediate local content-production path and a future hosted collaboration platform.
The hosted direction must not block local Aria delivery or become three separately maintained Atlas
products. Atlas planning is independent of Skipper planning; this decision borrows no Skipper product
architecture, milestones, or repository authority.

## Decision

Atlas will maintain one portable product architecture capable of centrally hosted authoring and
durable Projects in public cloud, private/internal cloud, intranet/on-premises environments, and
individual local development or deployment. Deployment profiles may vary infrastructure and policy,
but must not create three product forks.

The preferred initial external location is `lumenetic.co/atlas`. This is a location preference, not
a deployment selection. The deployment topology is unselected.

The existing Lumenetic and ExoTools websites and SiteGround StartUp subscriptions remain undisturbed
while options are evaluated. The following remain alternatives, not decisions:

1. Upgrade Lumenetic SiteGround hosting if current application requirements can be supported.
2. Keep the website on its existing service and operate Atlas on an independent application server;
   evaluate subdomain and `/atlas` routing, origins, cookies, authentication, and sessions.
3. Use available local hardware for an initial deployment only after availability, remote access,
   security, backup, and recovery are established for shared use.

Application hosting and LLM inference hosting are separate infrastructure concerns. Before selecting
a provider or topology, verify current provider capabilities, resource and networking limits,
security controls, backup/recovery, costs, domains, TLS, routing, and session behavior. No purchase,
account, deployment, or infrastructure change is authorized by this ADR.

## Consequences and deferrals

Deployment portability is a platform requirement. Authentication, shared Project storage, media
custody, collaboration, local execution, and inference are governed by ADR-0072 through ADR-0075.
The [Atlas Hosted Platform initiative](../initiatives/Atlas_Hosted_Platform.md) is Deferred until
explicitly activated. No numbered implementation milestones or delivery dates are assigned.
ATLAS-044's local Aria path has no hosted-platform dependency.
