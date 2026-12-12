# ADR-0084 — Project Development and Production Lifecycle Modes

## Status

Accepted for the internal Aria and Atlas development stage; production lifecycle remains governed by the existing accepted decisions.

## Context

Atlas uses persistent Projects, repeatable harvesting, observation continuity, confirmed retirement, regenerative Knowledge, editorial authority, versioned harvest candidates and reviewed promotion. These remain necessary capabilities for deployed customer-facing operation. During initial Atlas and Aria development, ordinary source edits must also be quickly harvestable so authors can refine `@atlas` Links, Tasks, Scenarios and instructional media without creating a customer-facing history for each edit.

## Decision

Project configuration declares a typed lifecycle policy: `development` or `production`. Legacy Projects without the field resolve to `production`, preserving existing behavior.

Development Mode keeps one current harvested application baseline. It uses the existing feeder, semantic, observation-continuity, graph and index pipeline. Successful replacement refreshes do not create application-history generations or automatically version Tutorials or Knowledge, propagate application differences, synthesize Knowledge, or regenerate instructional content. Human-directed authoring, Knowledge synthesis and media generation remain available. A failed refresh leaves the last usable baseline intact and reports diagnostics. Existing authored resources, resource revisions, document history and execution evidence remain independently governed.

Production Mode retains repeatable historical harvests, versioned candidates, difference analysis, impact resolution and reviewed promotion as governed by ADR-0007, ADR-0010, ADR-0031, ADR-0039, ADR-0074 and ADR-0077. Development Mode suppresses selected lifecycle effects; it does not remove their implementation. API-004 resource versioning and distribution are independent of this policy.

Launch Profile authority describes stable application launch and execution authority. Mutable application source revision and digest are execution provenance, not recurring approval inputs. Application applicability and instructional impact remain in the harvest/version/knowledge graph architecture.

## Consequences

- Project lifecycle mode is validated configuration, exposed in Project Settings, and independently configured for authoritative and isolated Projects.
- Development refresh reuses existing harvesting and graph reconciliation components. It must preserve stable identities, authored resources and sufficient custody for observation continuity; incomplete refresh cannot replace the current baseline.
- Source-change refresh is explicitly invocable through development tooling. General repository watchers and push callbacks remain deferred under ADR-0031.
- Production behavior remains the default for legacy Projects and continues to be regression-tested.
- Application source provenance is retained with execution evidence while stable Launch Profile authority remains valid across ordinary source evolution within its approved binding.

## Deferred

Customer-facing repository-push triggers, transition to Production Mode, and release/publication procedures are outside the current implementation scope.
