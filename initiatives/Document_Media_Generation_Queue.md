# Document-level Media Generation Queue

**Original status** Deferred pending discussion and explicit approval by the human author.

Authors want to organize and run media generation for a Knowledge Article or Tutorial at document scope. The authoring workflow and execution requirements will be defined separately. The original initiative assumed individual Media Container generation and regeneration.

[API-002 — GUI Resource Authoring & Production Validation](../milestones/API-002.md)

**2026-11-30 disposition** The author approved inserting [API-003 — Media Generation API & Execution Queue](../milestones/API-003.md). That milestone owns the architecture proposal and future acceptance of this initiative.

**2026-12-01 disposition** API-002 published independent generation and prepared provider reuse. API-003 Slice 1 introduces read-only discovery. Durable submission and document controls follow in Slices 2 and 3.

The Slice 2 candidate adds caller-independent single-image execution through Studio and the local Atlas Developer API. Ordered document selections and controls remain in Slice 3.

**Slice 3 baseline.** The accepted single-image execution owner now dispatches a saved document selection in order. Tutorial and Article authors can inspect and control the same durable request as a standalone caller. The milestone records the isolated acceptance evidence and remaining Movie and production gates. The Slice 4 candidate enables an independent local process to acquire one accepted request and reconcile its attempts through the same execution owner.


**Slice 5 candidate.** Studio and an independently launched local worker generate saved Movies and stills through one ordered request. Each Movie has a placement-specific attempt, native artifact and verified receipt. The two-placement Maya/Aria queue demonstration remains in Slice 6.

**2026-12-02 disposition** Closed through accepted API-003, including the production TUT-000 pair and final Studio presentation.
