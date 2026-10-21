# ADR-0075 — Provider-Neutral Self-Hosted Runtime Synthesis

**Status:** Accepted strategic direction; model and inference runtime unselected
**Date:** 2026-10-21
**Scope:** Runtime Knowledge, Tutorial, and Movie synthesis

## Context

Atlas needs a future runtime synthesis service for hosted Projects. It must not depend on an Atlas
developer's Codex installation, Codex login, or IDE. Codex remains independently available for Atlas
software development and may continue as a deliberate transitional tool for immediate local Aria
delivery.

## Decision

The target runtime direction is a suitable pretrained open-weight model served on hardware Atlas
controls, behind a provider-neutral inference interface. Initial use requires no fine-tuning or model
training. Atlas supplies structured semantic input and accepts structured candidate output that
conforms to its content contracts. Atlas, not the model, owns grounding, provenance, validation,
revision, review, and acceptance. One synthesis job may use one or more bounded inference calls;
agentic orchestration is not a requirement.

The target avoids a per-token commercial inference dependency and model/per-user license fees where
the selected model's exact license permits that use. No model is selected. Qwen3 (including a
suitable 14B or smaller variant), IBM Granite open-weight variants, and other commercially
permissible alternatives are evaluation candidates only. Verify exact weight licenses and
distribution terms before selection. Ollama, llama.cpp, and other suitable inference servers are
evaluation options, not mandated infrastructure.

Initial evaluation should consider existing Lumenetic-controlled hardware before proposing hardware
acquisition or paid inference services. Measure memory needs, latency, concurrency, reliability, and
semantic quality against representative Atlas synthesis jobs. Shared inference workers may serve
queued Project jobs. Additional authenticated distributed workers may be added later. Inference
workers remain separate from Local Runtime Agents. Users must be able to author, edit, and review
without owning an inference-capable workstation. Private-cloud/intranet deployments may configure an
approved internal inference endpoint through the same provider-neutral boundary.

Each hosted synthesis job records user, Project, source revisions, model and provider/version,
prompt/schema version, and resulting candidate identity. Runtime authorization and Project policy
remain explicit; no inference provider independently promotes candidate content.

## Consequences and deferrals

The transition keeps current Codex-backed local synthesis usable for Aria delivery without
mistaking it for the intended hosted production architecture. Model selection, license review,
hardware benchmarking, inference service, queue, worker enrollment, and hosted job lifecycle are
deferred in the Atlas Hosted Platform initiative. Fine-tuning, model fees, purchased hardware, and
autonomous-agent frameworks are not authorized by this ADR.
