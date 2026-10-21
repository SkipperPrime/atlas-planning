# ADR-0073 — User-Local Application Execution

**Status:** Accepted architectural requirement; transport and distribution deferred
**Date:** 2026-10-21
**Scope:** Running application-backed Atlas work on each user's computer

## Context

Atlas must author and review centrally without requiring a special central workstation for Maya or
other application-backed work. The established application provider, Project Launch Profile, and
Application Plugin boundaries provide the foundation.

## Decision

Application-backed operations run on an authenticated **Atlas Local Runtime Agent** on the user's
computer. The agent is responsible for compatible local application discovery; resolving portable
Project Launch Profiles to local installations; reporting application/plugin versions and
capabilities; running authorized Tasks and Scenarios; applying Layout Presets; capturing evidence
and Movie footage; and transferring authorized evidence/media to the central Project with custody
and provenance intact.

A shared Launch Profile expresses required applications, versions, provider/plugin capabilities,
and configuration requirements. It does not prescribe another user's executable path, local
credentials, or machine-specific installation location. The local agent resolves those requirements
and reports compatibility or a specific unmet requirement.

The agent authenticates to Atlas and enforces Project membership, operation authority, local trust,
exact-code authorization, session ownership, and evidence custody. Prefer outbound authenticated
connections. Do not expose a general public execution endpoint on the user's network. Transport,
agent installation/update, enrollment, offline behavior, and revocation remain future design work.

The local execution agent and any LLM inference worker are distinct logical services and security
boundaries even when they run on the same physical computer.

## Consequences and deferrals

ATLAS-036B, ATLAS-039, and ATLAS-041 are the architectural foundation; their accepted contracts
remain in force. Central hosting does not move application execution into a server process. The
Atlas Hosted Platform initiative defers implementation, transport selection, packaging, distribution,
and deployment policy until explicitly activated.
