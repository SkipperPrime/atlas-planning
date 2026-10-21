# ADR-0072 — Shared Project Collaboration and Authorization

**Status:** Accepted architectural requirement; implementation deferred
**Date:** 2026-10-21
**Scope:** Individual identity, Project membership, revision-aware editing, and lightweight roles

## Context

The future hosted Atlas platform must let multiple authors work in one durable Project without
silently replacing accepted or concurrent work. It needs clear Project-level permissions without
recreating a broad organizational governance system.

## Decision

Users have individual authenticated identities. A shared Project has membership, durable central
content/media/artifact storage, author attribution, version history, and revision-aware edits.
Updates must detect stale revisions or concurrent changes and require conflict resolution; an
ordinary edit or synthesis by one author cannot silently overwrite another author's accepted work.

The initial role model is:

| Role | Membership/settings | Author content | Initiate/review harvest | Local execution |
|---|---|---|---|---|
| Project Administrator | Manage membership and Project settings | Edit | Initiate/re-harvest; review and explicitly promote/reject candidates | May request or perform execution when authorized by the local runtime owner and host policy |
| Author/Editor | No membership administration | Create and edit within Project policy | May prepare content and review assigned work; may not promote a source baseline unless separately delegated by an Administrator | May request or perform execution when authorized by the local runtime owner and host policy |
| Viewer | No | Read-only | Read reviewable results | No authoring execution |

Project role is not machine authority. A remote Project role never silently grants access to a user's
local applications, files, credentials, or execution agent. Every local execution also requires the
local runtime to authenticate the user, verify Project permission, and apply machine-owner policy.

For the initial Aria Project, both founding authors are Project Administrators. Project
Administrator authority is shared and non-exclusive; no individual has exclusive ownership merely
by creating the Project.

## Consequences and deferrals

Membership, editing, harvest promotion, and local execution have separately auditable authority.
An authorization and conflict model must preserve immutable accepted revisions and attributable
changes. Fine-grained policy, organizational hierarchies, and enterprise identity federation are
not selected here. Implementation is deferred under the Atlas Hosted Platform initiative.
