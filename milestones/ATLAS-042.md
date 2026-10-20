# ATLAS-042 — Bumper Library & Movie Integration

**Status:** Closed / Accepted — 2026-10-20
**Authorization:** Explicit user ATLAS Bumper Library & Movie Integration implementation kickoff, 2026-10-19.  
**Owner/reviewer:** User and Codex  
**Implementation branch:** `feature/atlas-042-bumpers`
**Final implementation checkpoint:** `3b5db6feab1b107d036d7972cc01689e955380db`
**Planning baseline:** `35f2d20c4f053e259d0b217877b7dee2e1935041`  
**Dependencies:** Existing Atlas media custody and inspection, Movie revisions, preview, renderer, and export. ATLAS-040 remains Performance & Optimization.  
**Blockers:** None for the bounded Bumper Library & Movie Integration scope. Slate, Audio, and final Movie end-to-end acceptance remain separate roadmap work.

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
| Atlas and Project Bumper resources persist independently | Import/reload, cross-Project scope, source-file independence tests; Studio showed both library scopes | Verified |
| Movie Bumper is optional and non-executable | Studio add/replace/remove and no-execution regression | Verified |
| Referenced assets cannot be deleted silently | Dependency-aware refusal test and actionable UI | Verified |
| Cut and dissolve are valid and deterministic | Duration validation and frame-level boundary tests; Studio preview played cut and dissolve | Verified |
| Preview and export share composition timing | Studio preview plus rendered frame inspection and FFprobe duration checks | Verified |
| Movie-local overlays remain unchanged | Byte-identical timing through add/dissolve/replace/remove; rendered timing regression | Verified |
| Existing Movies without a Bumper remain compatible | No-Bumper rendering and existing Movie regressions | Verified |

## Canonical decisions and evidence

- Governing planning decision: [ADR-0069](../decisions/0069-reusable-bumper-assets-and-movie-presentation-composition.md).
- Existing Movie authority and composition: Atlas [ADR-0064](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0064-independent-authored-movies-and-reviewed-product-relations.md); implementation references include Atlas [ADR-0014](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0014-separate-tutorial-execution-evidence-from-presentation-composition.md) and [ADR-0015](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0015-managed-backend-neutral-tutorial-media-runtime.md).
- Library ownership: Atlas [ADR-0022](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0022-separate-instructional-library-identity-scope-provider-and-asset-authority.md), [ADR-0023](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0023-persist-scope-owned-instructional-library-definitions-and-compose-a-precedence-free-effective-library-set.md), and [ADR-0060](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0060-instructional-library-ownership-and-tutorial-render-lifecycle.md).
- ATLAS-041 Application Plugin platform closeout is preserved: [ATLAS-041](ATLAS-041.md), implementation `fe6b42822127c42d78fe5ac648bdf4afc2f45128`.
- ATLAS-038/036 establish Movie synthesis and rendering foundations; see their milestone records and implementation evidence.

## Verification and disposition

- Implementation completed: Yes for the bounded ATLAS-042 scope. Initial implementation checkpoint `20c575bb01e5bbf83d9388ebbe59116f2a662402`; final playback correction at `3b5db6feab1b107d036d7972cc01689e955380db` on `feature/atlas-042-bumpers`.
- Tests documented: `vitest run tests/*movie*.test.ts tests/*movie*.test.tsx tests/*bumper*.test.ts tests/*bumper*.test.tsx --reporter=dot` — 59 files and 1,144 tests passed; `npm run check` passed; `npm run build` passed; `git diff --check` passed. The build reports the existing large application chunk warning.
- Freshly verified: Yes against the implementation checkpoint above.
- Live validated: Yes, in disposable Project `project.atlas042-bumper-acceptance` through Studio Movies. Atlas Bumper `bumper.ac749e7a-ae3a-41b4-8b31-cae0d4e36074` (0.8 s) and Project Bumper `bumper.1a782963-ef70-441e-921d-3662c5b292fc` (0.5 s) were browsed and attached. The 250 ms dissolve was previewed and exported; replacement rendered the Project asset; removal restored a no-Bumper render. FFprobe reported 2.533333 s, 2.233333 s, and 2.000000 s respectively after frame rounding. Extracted output frames showed the Bumper, blended boundary, and Movie footage. All five saved revisions retained the exact original layer anchor `{segmentId: "segment.acceptance", offsetMs: 500, durationMs: 500}`. Both library assets remained present after Movie removal. No application was launched or Movie execution rerun.
- Human accepted / other disposition: The user visually accepted the real ExoTools Bumper playing through the main Movie presentation on 2026-10-20; formal closeout is recorded below.
- Deferred work: Slate, Audio, multi/closing Bumpers, editing/synthesis, advanced transitions, and final Movie production acceptance remain separate roadmap work.

### Real-world import failure investigation — 2026-10-20

The reported `ExotoolsLogoAnimation_AltPass_v04.mp4` was not present in the Atlas worktrees or
the inspected Downloads directory, so its stream properties and exact Studio submission could not
be inspected. The locally running Studio Vite process on port 5180 was launched from the
ATLAS-041 worktree at `fe6b428`; the prior ATLAS-042 port 5201 was not listening. This is a
runtime mismatch that can explain a failed/unresponsive request, but the browser origin from the
reported attempt was not retained and the specific failure cannot be conclusively attributed.

As a comparable real-media check, `exospline_presentation.mp4` (H.264/AAC MP4, 239,943,338 bytes,
1918×1080, 30 fps, 853 s, square pixels) was uploaded to the disposable ATLAS-042 host on port
5202. The existing binary endpoint returned HTTP 201 in 1.505 s with managed digest
`sha256-47f1e8491fa0b10d4a85f5003b8a02f719ce7a0b4f02423da85090001717d9da` and the expected
metadata. After Studio reload, the asset appeared in the Project Bumper chooser. It was then
removed from the disposable library; its pre-existing `Project Intro` asset remained. This API
upload did not exercise the browser's local-file chooser, preview, or a rendered export for that
long asset. The exact reported MP4 and its original UI submission were unavailable during that
investigation, so the initial import failure could not be reproduced. The later user-confirmed
playback below establishes that the named asset was subsequently available in the Movie
presentation workflow. No import-specific implementation change was justified by the earlier
diagnostic evidence.

### Real-media playback acceptance — 2026-10-20

The user subsequently confirmed visually that the real `ExotoolsLogoAnimation_AltPass_v04.mp4`
plays in the main Movie presentation: the Bumper begins playback, transitions into Movie footage,
and reaches the end without looping or stalling. This accepts the corrected real-media playback
behavior at implementation checkpoint `3b5db6feab1b107d036d7972cc01689e955380db`. The user
confirmation is distinct from the earlier comparable-media tests and closes the real-playback
acceptance gap. The earlier browser import attempt's exact request and original failure cause remain
inconclusive; the later successful playback confirms that the named real asset was available to
the Movie presentation workflow.

## Final milestone closeout — 2026-10-20

**Lifecycle:** Closed / Accepted for the bounded ATLAS-042 scope.

**Implementation branch and checkpoint:** `feature/atlas-042-bumpers`,
`3b5db6feab1b107d036d7972cc01689e955380db` (`3b5db6f`). The implementation worktree was verified
at this commit. No implementation code or Project content was changed during this planning
closeout.

**Accepted functionality:** Atlas-level and Project-level Bumper libraries; imported video stored
as managed media; Add, Replace, and Remove Movie attachment behavior; reference-safe library
deletion; cut and configurable dissolve; aspect-preserving 16:9 preview; continuous Bumper-to-Movie
playback, scrubbing, replay, and Preview/Export composition parity; Movie-local overlay timestamp
preservation; and preservation of the source Movie and its retained recording. The Movie continues
to reference the reusable Bumper resource; Bumper composition does not add an execution occurrence
or rerun Movie Tasks/Scenarios.

**Human acceptance:** The user visually confirmed the real ExoTools MP4 playing through the main
Movie presentation, transitioning to Movie footage and reaching the end without a playback loop or
stall. This is the real-media playback acceptance referenced above. The original Movie-local
overlay timing and source Movie were preserved by the accepted implementation evidence.

**Verification limits:** Focused Movie/Bumper/render verification and the TypeScript/build checks
recorded at the implementation checkpoint passed. The broader implementation test run was not
clean: it reported failures and worker memory exhaustion; this closeout does not claim a full-suite
pass. An unrelated Tasks/Scenarios instructional-library discovery warning was observed and is not
a Bumper regression. The earlier real-import diagnostic could not attribute the initial UI attempt
to a specific failure cause, although the user's subsequent real-media playback confirmation
closes the Bumper playback acceptance gate.

**Deferred work:** Slate, Audio, and final Movie end-to-end acceptance remain separate priorities.
This closeout does not claim full Movie recording/playback acceptance. ATLAS-040 remains assigned to
Performance & Optimization. Further Bumper work should be reopened only if evidence demonstrates a
Bumper regression.

**Planning closeout checkpoint:** Recorded in the planning commit that closes this milestone; see
the repository history for its exact SHA.
