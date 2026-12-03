# TUT-000 GUI Task production

Slices 1A–1C were accepted and published on 2026-12-03. Atlas main fast-forwarded from API-003 commit `bc77d1c928c9e9d8a30498318626cb651e98155d` to the exact accepted Slice 1C tree, `045accf6d3fd62a1e741a9e8f49cf8d033e62bac`.

| Slice | Published checkpoint | Capability |
| --- | --- | --- |
| 1A | `fa5fe08c25a7b6090137de8063608ecab238ef3d` | Shared Qt measurement, media geometry and presentation |
| 1B initial | `712fcf7aca400be6b467efe94ca351050a4a86b3` | Reusable Resolve Visual Region Task and native Link inputs |
| 1B production | `1bfdeac2e0fc5ab8a452e90e8b1b04bf848a1f47` | Harvested toolbar target metadata and ordered logical group Links |
| 1C | `24260238c069e1684d7d804802742b833dea0fe4` | Managed parent captures and capture-bound image derivatives |

## Production acceptance

Studio on port 5173 served the complete TUT-000 from the authoritative Aria Project, `project.477e764a-962a-4166-9420-0e47561300c2`. The published Developer API resolved one `task.atlas.resolve-visual-region` from `library.visual-regions`. Its three saved placements reopened with their reviewed generation 7 Links and inherited **Aria Interface Overview** Session. Aria source was `ac80f39d8695ef30abc026efcbfe83b93fc05603` on Python3.

| Production reading view | Saved Link | Decoded image |
| --- | --- | --- |
| Complete toolbar | `aria.toolbar.main` | 1200 × 33 |
| Rendered File New button | `aria.toolbar.file.new` | 27 × 27 |
| File group | `aria.toolbar.file` | 81 × 27 |

A fresh Chrome session displayed all three retained outputs. The individual File New operation and the three queued operations each retained a distinct capture occurrence, observation, parent path and execution receipt. All four 1200 × 600 parent captures and their derivatives passed an independent decoded comparison covering 43,245 pixels with zero differing RGBA bytes. The individual operation prepared one Session and all three queue entries reused it.

All 4,604 authoritative Project files matched the accepted Project manifest before and after publication. The rendered File New placement retained its own output alongside the original source-linked artwork. The generated images retained their unapproved state. The worker profile, authorization store and Studio service configuration also matched their pre-publication hashes.

The published source passed 52 focused tests in 10 files and the TypeScript/Vite production build. The existing Vite chunk-size advisory remains. Production reading required only a restart of the registered Studio service. Maya PID 20826 retained the candidate installation in memory. Before the next live execution from the published checkout, close that dedicated worker normally if it is still running and recover it using the existing production runbook in Atlas at `docs/application-plugins/maya-connectivity.md`.

The acceptance workspace retains browser screenshots, inspector snapshots, receipt checks, decoded pixel results and preservation manifests in `acceptance/tut-000-publication-1a-1c/`. Original captures and generation evidence remain in `acceptance/tut-000-slice-1c/production/recovered-production/`. Slice 1D remains pending.
