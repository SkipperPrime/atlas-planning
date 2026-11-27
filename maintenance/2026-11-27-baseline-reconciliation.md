# Atlas baseline reconciliation, 2026-11-27

Atlas main is published at `52d9fc468d45f42239f9c01267510e24fd0ab377`. Planning main incorporates the accepted ATLAS-047 closeout at `a62c990c3154afb57f3ff757777b99a4ca86ca12`. That checkpoint records the human disposition, milestone, ADR index and roadmap references. The [technical ADR index](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/README.md) governs ADR-0001–0064 and ADR-0078, including amendments. The [Planning decision index](../decisions/README.md) governs ADR-0065–0077. The [HQ charter](../hq/Atlas_HQ_Charter.md), [master milestone registry](../roadmap/Atlas_Master_Milestones.md) and [forward roadmap](../roadmap/Atlas_Forward_Roadmap.md) govern authorization, lifecycle and deferred scope.

## ATLAS-044 disposition

[ATLAS-044](../milestones/ATLAS-044.md) retains its existing lifecycle. The November Knowledge production path uses editorial specifications and pinned source evidence. The October partition and overview experiments remain historical. The original cross-layer fixture remains open in the reconciled implementation plan, and ATLAS-045 remains Proposed.

| Retained material | Disposition |
|---|---|
| 16 modified and four untracked files | Fifteen versions already occur verbatim in published Atlas history. These include contracts, provider and receipt diagnostics, Studio presentation, regression tests, the overview plan and the audit narrative. |
| Five other worktree versions | The old checklist predates the status reconciliation in `9940246`. The workflow and host tests use earlier diagnostic handling superseded by `1fa2de2` and `95cf237`. The reporting script and generated Harvest 2 JSON predate the published provider input measurements. All five versions are archived. |
| Pre-ATLAS-044 stash | Twelve tracked paths record diagnostics, tests and checklist edits against `d1628ab`. Six file versions match published history exactly. The remaining versions belong to the earlier partition workflow, test arrangement and checklist. The stash had an unchanged index tree and an empty untracked tree. |
| Ignored worktree files | The generated build, local Superpowers progress notes and the dependency symlink are in the local archive. |

Two **local Atlas archive branches** retain the original Git objects. `archive/atlas-044-efficient-knowledge-planning-20261127` points to `dfbfe00db085e8d7873bcdf2258dbb63dcbe8914` and `archive/pre-atlas-044-stash-20261127` points directly to the three-parent stash commit `7205461b54b2bebd1ab87a75aaef88cde90c0f52`.

The local evidence directory is `/Users/tim/Dev/Atlas/acceptance/final-reconciliation-20261127-zqKMaH/`. Its self-contained `atlas-044.bundle` was fetched into an empty repository and checked against all 20 worktree and 12 stash file versions before retirement. The directory also holds `blob-comparison.txt` and the verified `worktree-local.tgz` for ignored files. The active worktree and stash entry have been retired. The [ATLAS-040 roadmap entry](../roadmap/Atlas_Forward_Roadmap.md#atlas-040--performance--optimization) records the deferred cold-load observation and existing build advisory.
