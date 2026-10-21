# ADR-0074 — Versioned Harvest Candidates and Safe Promotion

**Status:** Accepted architectural requirement; workflow implementation deferred
**Date:** 2026-10-21
**Scope:** Repeatable application harvests and non-destructive baseline updates

## Context

More than one Project Administrator may initiate and review application harvests. Re-harvesting a
changing application must not replace or delete accepted Knowledge, Tutorials, Movies, or
user-authored work. Differences can reflect local installation variation as well as actual source
application changes.

## Decision

A harvest is a staged, versioned proposal:

1. An authorized Project Administrator initiates a harvest.
2. The user's authenticated local execution environment captures source evidence and provenance.
3. Atlas stores an immutable harvest candidate/snapshot, including source application version,
   plugin version, relevant configuration, initiator, and execution provenance.
4. Atlas compares that candidate with the accepted baseline and classifies added, changed, and
   missing evidence without treating local installation differences as application changes by
   default.
5. Administrators review the differences and their impact on dependent authored content.
6. An Administrator explicitly accepts or rejects baseline changes. Promotion checks the current
   baseline revision and refuses stale concurrent promotion.
7. Existing authored content remains intact. Changed or missing dependencies may flag content for
   review; they do not silently rewrite or delete it.

Conflicting simultaneous harvests against one source baseline are limited or serialized. Candidate
creation is not promotion, and authorization to harvest is not authorization to accept the resulting
baseline. Every state change is attributable and revisioned.

## Consequences and deferrals

Harvest evidence, baseline revisions, and accepted authored content have distinct identities and
lifecycle states. Diff quality and dependency impact must be reviewable before promotion. Exact
snapshot formats, merge UI, and conflict presentation are deferred to the Atlas Hosted Platform
initiative. Immediate local Aria production may use existing candidate/review and custody mechanisms
where they suffice; this ADR does not authorize overwriting existing accepted Project content.
