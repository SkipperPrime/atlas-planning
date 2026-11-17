# ATLAS-047 — Atlas Link v0: Source Annotations and Harvest-Bound Properties

**Status:** Closed / Accepted (2026-11-17)
**Authorization:** Successive explicit user approvals covered preparation, source annotation application, implementation, isolated acceptance and authoritative integration. The final closeout request explicitly accepts the completed milestone and authorizes documentation/closure only.
**Owner/reviewer:** User acceptance; Codex implementation, verification and closeout recording
**Implementation branch:** `feature/atlas-link-context`
**Final implementation checkpoint:** `5da83e3d0ff4ce553a6b55d592a7ec9c3feb97a9`
**Implementation worktree:** `/Users/tim/Dev/Atlas/atlas/.atlas-projects/.worktrees/atlas-link-context`
**Technical ADR amendment checkpoint:** `f4cf5188b2a34adc8b3cb9c139fcec6d9bb686f1`, Atlas branch `docs/atlas-047-closeout`; documentation-only companion, not a new runtime implementation
**Planning baseline:** `d5ac2031a8f561e6b1a0ef57b1733106c6d4a3c7`
**Planning branch/worktree:** `feature/atlas-link-v0`, `/Users/tim/Dev/Atlas/worktrees/atlas-link-v0-planning` in `atlas-planning`
**Planning checkpoint:** This documentation closeout commit; distinct from the implementation checkpoint above
**Dependencies:** Accepted [ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md), including its accepted 2026-11-17 implementation amendment; existing harvest custody, native content, editorial save and [ADR-0077](../decisions/0077-native-media-containers-and-object-centric-visual-production.md) media authority
**Blockers:** None for the accepted scope. Follow-ups below do not prevent closure.

## Accepted objective and scope

Deliver deterministic source-bound properties for existing Knowledge/Tutorial content using durable
Atlas Link IDs, revisioned source evidence and the existing native content lifecycle. The delivered
interface includes source-extracted properties and explicit literal-string metadata, extensible
property names, bounded Python/TypeScript/C++ extraction/context, shared ownership-first resolution,
provenance inspection and authored fallback preservation. ADR-0078 remains the sole technical
contract; this milestone records acceptance, not a duplicate parser specification.

The accepted production case is authoritative **TUT-000 — Aria Interface Overview**, including
its menu Command/Description cells and original toolbar SVG. TUT-001 and TUT-008 acceptance is
explicitly deferred to their subsequent production. No duplicate TUT-002 was created.

Excluded: arbitrary expression execution, general program analysis/graphs, new source/media or
publication systems, automatic prose generation, application execution, broader Tutorial migrations,
and any merge/push or production-publication action. Closing this milestone does not authorize these.

## Implementation and authorization history

The original Phase 1 registration is retained verbatim below. Its source-review stop gate was
subsequently satisfied through the user's explicit approvals; it is historical, not a current blocker.

| Checkpoint | Accepted role |
| --- | --- |
| Phase 1 at `21cf668d4a3b0a8c387f4813656d40653ab60f38` | Isolated inspection and 20-comment annotation proposal. Four source files inspected; three source owners patched; inherited Split Maps consumers identified. |
| `a2ff854fa7cb99fa445414253d0759ab5145c26b` | Initial extraction, custody and source-binding implementation on `feature/atlas-link-v0`. |
| `2da0c3c02d38531afd41044a037490cc07b84ab0` | Inspector/save-path corrections and earlier authoritative TUT-000 integration. |
| `7517e623dd62582f4fcb02c3face3c36506acea9` | Bounded cross-language source context. |
| `d840dc8954fc13dbfb5f062675ae3d4d1e2d9864` | Verified command-equivalent descriptive fallback. |
| `08e2835b1c810ad25ceb2c459cbe4bdd06facfde` | Bounded event/signal and descriptive setter recognition. |
| `5da83e3d0ff4ce553a6b55d592a7ec9c3feb97a9` | Final extensible ID/property/value interface, shared precedence, secondary evidence and inspector presentation; accepted implementation. |

The final authoritative handoff reused the existing host/Project configuration. Studio is running
from the accepted context worktree on port 5173 (PID 11719 at acceptance). No merge into `main` was
needed or authorized. The earlier runtime exited gracefully; rollback snapshots and all worktrees
remain preserved. Worktree retirement is deferred because active/unmerged/dirty work must be retained.

## Acceptance and verification

| Criterion | Evidence and disposition |
| --- | --- |
| Cross-language extraction and shared resolution | 456 focused tests across 31 files passed at the final implementation checkpoint. Covers compatibility, grouped/explicit/custom properties, precedence, conflicts, unresolved ownership and native content/media validation. |
| Production build | `npm run build` passed TypeScript and Vite; existing bundle-size advisory retained. |
| Authoritative harvest | Revision **4**, `harvest.477e764a-962a-4166-9420-0e47561300c2.4`; **21/21 properties resolved**, zero unresolved primary properties. All original 20 plus the explicit description accounted for. Prior evidence revisions preserved. |
| Menu label | `aria.menu.file.new / label` resolves to `New Aria File...` from the QAction source. |
| Menu description | `aria.menu.file.new / description` resolves to `Creates a new Aria file` with explicit origin. No menu/toolbar relationship was fabricated; actual Aria command equivalence remained unproven. |
| Toolbar icon | `aria.toolbar.file.new / icon` resolves to original `fileNew.svg`; fingerprint `sha256-4b075890b41fce8e93f9b325c3b9c2ad366b77ca046005b30669fcf00c0c64f1`, browser natural width 150. |
| Native Tutorial save | Revision-guarded save added only the New Aria File Description cell's binding; authored placeholder remains fallback. Completed in 136.121 seconds. |
| Authoritative browser | Label, explicit description, harvest/provenance inspector, original source-bound SVG and reload persistence passed. Native Media Edit opened the retained placement; dirty edit enabled Save; Cancel restored original purpose without saving media. |
| Source refresh | Isolated cross-language and copied-TUT-000 harvest tests changed explicit values and rendered results without LLM generation, Tutorial derivation or editorial rewrite. Copied TUT-000 revision/bytes remained unchanged across harvests 4→5. The authoritative handoff performed only the approved harvest and read-only reload; no extra authoritative source mutation was used for testing. |
| Preservation | One comment added to Aria `scripts/aria/ui.py`; AST/executable tokens unchanged. Only active-harvest pointer and authorized Tutorial binding changed among existing Project files; normal harvest added evidence/history. Other authored descriptions, rows, structures, native media identities/references, source changes, host settings and other worktrees were preserved. |
| Human disposition | Explicit user acceptance of implementation, authoritative integration and browser acceptance, and approval to close ATLAS-047 and amend ADR-0078 on 2026-11-17. |

Authoritative Tutorial identity: `tutorial-identity.TUT-000`.
Post-binding editorial revision:
`0be409ac80ba9445b85ef6c2032b7e802628bc133f6b9e42d2ee47218c163b9e`.
The binding edit intentionally changed the content digest; subsequent source resolution, Media
Cancel and reload left Tutorial bytes unchanged and created no additional editorial revision.
Successful source resolution may still display `review-required`; this acceptance is not content
publication or automatic approval of source changes.

## Canonical evidence and traceability

- Governing technical [ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md). The amendment is committed locally on `docs/atlas-047-closeout`; no remote merge/push is claimed. Its local review copy is [ADR-0078](/Users/tim/Dev/Atlas/worktrees/atlas-047-closeout-docs/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md#accepted-implementation-amendment--2026-11-17).
- [Authoritative acceptance receipt](/Users/tim/Dev/Atlas/acceptance/atlas-047-property-handoff-20261117/authoritative-acceptance.json): exact harvest/Tutorial revisions, runtime, source application, preservation and browser evidence.
- [Final preservation manifest](/Users/tim/Dev/Atlas/acceptance/atlas-047-property-handoff-20261117/evidence/final-preservation.json), [Description browser evidence](/Users/tim/Dev/Atlas/acceptance/atlas-047-property-handoff-20261117/evidence/description-authoritative.png), [Media editor evidence](/Users/tim/Dev/Atlas/acceptance/atlas-047-property-handoff-20261117/evidence/media-authoritative.png).
- [Committed isolated acceptance report](/Users/tim/Dev/Atlas/atlas/.atlas-projects/.worktrees/atlas-link-context/production/aria/atlas-link-v0/context/explicit-property-acceptance.json): 456 tests/build, supported patterns/limits and cross-harvest refresh proof. [Focused test log](/Users/tim/Dev/Atlas/acceptance/atlas-047-explicit-20261117/evidence/focused-tests-final.txt) and [build log](/Users/tim/Dev/Atlas/acceptance/atlas-047-explicit-20261117/evidence/build.txt).
- Existing `production/aria/atlas-link-v0/phase-1/` inventory/patch/handoff and `context/` command-equivalence, signal/property and explicit-property records remain in the accepted implementation history.
- Aria baseline remains `Python3` at `c15686e4388af196a89f2c9211414c8b84fb9d26`, with separately approved comment additions and unrelated local modifications preserved; no Aria commit/push is implied.

## Nonblocking follow-ups

1. Demonstrate TUT-001 and the established TUT-008 bindings during their own production; no fabricated placements or objects are required for this closeout.
2. Add further bounded adapter patterns only for genuine source requirements, with deterministic proof and negative tests; unsupported forms remain unresolved.
3. Make source resolution status and editorial review status clearer as separate UI concepts. A valid effective value marked `review-required` is not a failed extraction.
4. Address existing cold Project validation/load latency in separately authorized work. Slow cold loads and the measured guarded-save duration are recorded, not hidden or bypassed.

No additional milestone is allocated and no follow-up implementation is authorized by this record.

## Closeout disposition — 2026-11-17

**Implementation completed; test/build evidence recorded; authoritative browser validation passed;
human accepted; Closed / Accepted.** Documentation closeout does not rerun generation, harvest,
Tutorial mutation or media execution. Planning indexes agree with this disposition. Active,
unmerged and dirty worktrees remain intentionally preserved under the registry's safe-cleanup rule.
No merge/push, Studio restart or additional implementation accompanies closure.

## Historical Phase 1 registration — 2026-11-15

The following is the original registration, preserved verbatim. Its pending authorization and
implementation statements describe that checkpoint only and are superseded by the acceptance above.

<details>
<summary>Original Phase 1 record</summary>

# ATLAS-047 — Atlas Link v0: Source Annotations and Harvest-Bound Properties

**Status:** In Progress
**Authorization:** User's 2026-11-15 ADR-0078 Phase 1 request; isolation, targeted inspection, milestone registration and reviewable annotation proposal only. Stop before authoritative Aria edits, extraction/binding implementation, harvest or content changes.
**Owner/reviewer:** Codex preparation; user review and source-application confirmation
**Implementation branch:** `feature/atlas-link-v0`
**Implementation baseline:** `21cf668d4a3b0a8c387f4813656d40653ab60f38`; isolated at `/Users/tim/Dev/Atlas/atlas/.atlas-projects/.worktrees/atlas-link-v0`
**Implementation checkpoint:** No new implementation commit; Phase 1 artifacts uncommitted for review
**Planning baseline:** `d5ac2031a8f561e6b1a0ef57b1733106c6d4a3c7`
**Planning branch/worktree:** `feature/atlas-link-v0`, `/Users/tim/Dev/Atlas/worktrees/atlas-link-v0-planning`
**Planning checkpoint:** Uncommitted review registration; existing planning main untouched
**Dependencies:** Accepted [ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md); existing harvest/evidence, native content and editorial lifecycle
**Blockers:** Phase 2 awaits user approval and confirmation of authoritative annotations. Review the inherited `split_maps_view.py` exception; no extraction work is authorized by this record.

## Objective

Prepare the minimal source annotation set and verified integration handoff for deterministic label/icon reuse in TUT-000, TUT-001 and TUT-008. Preserve source-owned values separately from authored explanations and media production.

## Scope and boundaries

Phase 1 inspects current Atlas and four targeted Aria files, registers this milestone, and produces a comment-only patch outside Aria. Both main checkouts, the dirty ATLAS-044 worktree, active Studio and all Project data remain unchanged. No graph compilation, expression engine, new media/publication framework, code implementation, source application, harvest, synthesis, tutorial migration or application execution.

Subsequent extraction/persistence/resolution and live acceptance remain deferred until the user confirms annotations and authorizes continuation. No automatic advancement from this record.

## Acceptance criteria

| Criterion | Required evidence | Status |
|---|---|---|
| Baselines and isolated worktrees | HEAD/status/worktree and runtime checks | Verified matching requested baselines; separate worktrees created |
| Bounded existing capability vs required change map | Atlas Phase 1 handoff | Prepared; no implementation claimed |
| Exact annotation inventory and patch | Source hashes, values, owners, consumers, caveats | 20 annotations; 4 files inspected, 3 source owners patched; awaiting review |
| No runtime source behavior change | Comment-only additions, identical ASTs, git apply --check | Passed; patch not applied |
| Preserve worktrees/services/content | Preservation receipt and read-only source workflow | Verified within recorded checks; no production writes/execution |
| User approval and authoritative source confirmation | Explicit user disposition | Pending; stop gate |

## Canonical decisions and evidence

- [ADR-0078](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0078-atlas-link-v0-source-annotations-and-harvest-binding.md) is normative; do not duplicate or alter its grammar here.
- Review artifacts in the isolated Atlas worktree: `production/aria/atlas-link-v0/phase-1/{handoff.md,annotation-inventory.md,annotation-inventory.json,aria-annotations.patch,validation.json}`.
- Aria source checkpoint: `c15686e4388af196a89f2c9211414c8b84fb9d26`; existing unrelated dirty files preserved.
- `split_maps_view.py` supplies an inherited consumer; labels/icons are owned by MapsView/PathChooser. It has no suitable static property assignment for this minimal set. Dynamic tooltips and the out-of-scope Preferences instance label are explicitly qualified in the inventory.

## Verification and disposition

- Implementation completed: no; only authorized preparation is complete.
- Tests documented: patch applicability, AST equivalence, annotation pair uniqueness, resource/source hashes and preservation checks in `validation.json`.
- Freshly verified: baseline and local source files, 2026-11-15.
- Live validated: not applicable to Phase 1; no Studio/Maya acceptance or harvesting performed.
- Human accepted: pending annotation review.
- Deferred: all extraction/binding code, source edits, harvest and tutorial acceptance.

## Closeout

Milestone remains In Progress at the explicit source-review gate. No merge, commit, push, worktree removal or service transition occurred. The separate planning worktree prevents mutation of the established planning baseline. TUT-008 remains the Split Maps identity; no TUT-002 is allocated.

</details>
