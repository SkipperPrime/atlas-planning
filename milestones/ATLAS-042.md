# ATLAS-042 — Bumper Library & Movie Integration

**Status:** Authorized / In Progress  
**Authorization:** Explicit user ATLAS Bumper Library & Movie Integration implementation kickoff, 2026-10-19.  
**Owner/reviewer:** User and Codex  
**Implementation branch:** `feature/atlas-042-bumpers` (planned isolated worktree)  
**Implementation checkpoint:** Not established  
**Planning baseline:** `35f2d20c4f053e259d0b217877b7dee2e1935041`  
**Dependencies:** Existing Atlas media custody and inspection, Movie revisions, preview, renderer, and export. ATLAS-040 remains Performance & Optimization.  
**Blockers:** None identified at kickoff; real Preview/Export acceptance is required before closeout.

## Objective

Import reusable opening videos into Atlas-wide or Project-owned libraries and reference one
optional Bumper from a Movie. Preview and export a cut or dissolve through existing Movie
composition while preserving all Movie-local presentation timestamps.

## Scope and boundaries

Included: managed Atlas and Project Bumper resource persistence; video import, metadata inspection,
search, preview and reference-safe deletion; Movie add/replace/remove; cut/dissolve configuration;
existing renderer and preview integration; timeline-offset parity and real media acceptance.

Excluded: Slate, multiple/closing Bumpers, trimming or editing, synthesis, advanced transitions,
audio mixing, timeline redesign, new composition engines, new application integrations, and changes
to Atlas Application Plugins or Movie execution. No Maya launch or Movie re-execution is needed.

Atlas Library assets use the existing trusted host settings/user-scope boundary. Project assets are
owned under that Project's `.atlas` storage. The two scopes remain separate; Project assets are not
silently published to Atlas scope. Library deletion must not break a referencing Movie.

Movie-local timestamps remain authoritative and byte-identical. For Bumper duration `B`, dissolve
duration `D`, and Movie-local timestamp `T`, final presentation time is `B - D + T`, computed once
in the presentation/render boundary.

## Implementation phases

**A — Bumper resource and library persistence:** Scope-owned manifests and managed video bytes,
stable identities, provenance, media metadata, safe import, digest/integrity checks and deletion
reference checks.

**B — Bumper management UI:** Atlas/Project scope browsing, search, import, naming, preview,
metadata display, and protected deletion using current library and host conventions.

**C — Movie attachment and transition properties:** Optional presentation reference; Add, Replace,
Remove; Cut/Dissolve and validated duration; save/cancel and revision compatibility.

**D — Preview, rendering, and export:** Reuse existing Movie composition and artifact pipeline;
deterministic cut/dissolve, correct total duration, overlay offset once, Preview/Export parity.

**E — Acceptance and closeout:** Disposable Project and retained Movie media; Atlas and Project
imports; add/replace/remove; frame inspection at dissolve boundary; immutable Movie-local timing;
test, TypeScript and build evidence. Close only after real Preview and Export are inspected.

## Acceptance criteria

| Criterion | Required evidence | Status |
|---|---|---|
| Atlas and Project Bumper resources persist independently | Import/reload tests, cross-Project scope test, source-file independence | Not started |
| Movie Bumper is optional and non-executable | Add/replace/remove authoring and explicit no-execution regression | Not started |
| Referenced assets cannot be deleted silently | Dependency-aware refusal test and actionable UI | Not started |
| Cut and dissolve are valid and deterministic | Duration validation and frame-level boundary tests | Not started |
| Preview and export share composition timing | Media integration tests plus inspected Preview and exported frames | Not started |
| Movie-local overlays remain unchanged | Byte-identical timing through add/dissolve/replace/remove and no drift in rendered output | Not started |
| Existing Movies without a Bumper remain compatible | Existing Movie regression and preview/export test | Not started |

## Canonical decisions and evidence

- Governing planning decision: [ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md).
- Existing Movie authority and composition: Atlas [ADR-0064](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0064-independent-authored-movies-and-reviewed-product-relations.md); implementation references include Atlas [ADR-0014](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0014-separate-tutorial-execution-evidence-from-presentation-composition.md) and [ADR-0015](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0015-managed-backend-neutral-tutorial-media-runtime.md).
- Library ownership: Atlas [ADR-0022](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0022-separate-instructional-library-identity-scope-provider-and-asset-authority.md), [ADR-0023](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0023-persist-scope-owned-instructional-library-definitions-and-compose-a-precedence-free-effective-library-set.md), and [ADR-0060](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0060-instructional-library-ownership-and-tutorial-render-lifecycle.md).
- ATLAS-041 Application Plugin platform closeout is preserved: [ATLAS-041](ATLAS-041.md), implementation `fe6b42822127c42d78fe5ac648bdf4afc2f45128`.
- ATLAS-038/036 establish Movie synthesis and rendering foundations; see their milestone records and implementation evidence.

## Verification and disposition

- Implementation completed: No.
- Tests documented: Not started.
- Freshly verified: Planning only; implementation verification is pending.
- Live validated: Not started. Required validation uses retained Movie footage and disposable data, without application execution.
- Human accepted / other disposition: Implementation scope explicitly authorized; closeout acceptance pending.
- Deferred work: Slate, Audio, multi/closing Bumpers, editing/synthesis, advanced transitions, and final Movie production acceptance remain separate roadmap work.

## Closeout

Record implementation checkpoint, test/build results, real Preview and Export inspection, and
planning checkpoint. Do not close until boundary frames and overlay timing are verified in both
Preview and Export. Do not push without explicit authorization.
