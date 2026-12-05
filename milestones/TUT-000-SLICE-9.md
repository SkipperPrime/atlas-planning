# Slice 9 — Studio Performance & Responsiveness

**Status: Published, human accepted, and complete — 2026-12-05. Relationship Graph, Projection production readiness, and Preview compatibility have explicit human-approved deferrals; none is represented as resolved or verified by this closeout.**

Slice 9B corrected ordinary Knowledge document access; Slice 9C.1 reused existing Project validation results within the established open operation; ADR-0082 and Slice 9C.3 separated bounded Project activation from operation-specific integrity admission; Slice 9C.4 applied scoped readers to Feeders and Projection while retaining authenticated Relationship Graph access. The accepted implementation is published in Atlas main. Production Studio remains bound to the authoritative Aria Project.

## Integrity and implementation record

Project activation establishes identity, storage authority, required control records and ownership boundaries. It does not claim that every semantic or historical material is valid. Existing canonical consumers continue to establish the integrity they require. The aggregate validated semantic projection remains intact for graph-derived authority, curation, synthesis and other evidence-dependent operations. No persistent validation cache, parallel Project store, competing registry or unconditional background aggregate validation was introduced.

Feeders inventory/configuration and Projection entry now use their scoped canonical readers. Harvest execution, graph-derived semantic operations, Library Curation and Relationship Graph continue to enforce their established checks. The graph response is scoped to graph data but still authenticates current and protected supporting evidence. Four prior rollback tests were repaired to intercept the actual atomic rename boundary; 27 graph persistence tests passed, including accepted-state preservation and successful subsequent publication after injected faults.

The completed publication gate ran 39 files / 697 tests: 691 passed and the exact six failures reproduced on the accepted Slice 9C.3 baseline. A separate diagnostic assertion also reproduces on published main. These are retained by exact test identity and log in the Atlas `acceptance/tut-000-slice-9d/` evidence directory; they are not generalized as harmless. TypeScript and the production build passed. The full all-discovered suite was not claimed as passed: a parallel attempt exhausted the configured test process memory, and a serial attempt encountered the previously recorded synchronous title-escaping hang. See the Atlas closeout report for the canonical gate, focused checks and comparison evidence.

## Performance record

Measurement boundaries are kept separate. Slice 9A fresh-browser populated Home was 69.872 seconds median. Slice 9B's cold Studio-to-Article run was 41.180 seconds, including 38.677 seconds operational Project open; after initialization, Settings-to-Article was 489 ms, Tutorial-to-Article 498 ms, Home-to-Article 472 ms and Article-to-Article 55–57 ms. Slice 9C.1 still performed an approximately 932 MB read and 99.9 MB response (38.23-second cold and 38.19-second same-process medians). Slice 9C.3's bounded activation API was 1.931 seconds median over five host-process trials, separate from browser time.

Final Slice 9D cold-browser/new-backend Home trials reached meaningful content in 2.353, 3.118, 4.181, 4.414 and 6.503 seconds (median 4.181); backend process start-to-listen was separately 1.770–2.880 seconds (median 1.999). Fresh browser with warm backend was 0.694–0.767 seconds (median 0.727). Project listing and activation responses were 480 and 605 bytes; activation endpoint duration was approximately 1.4–2.8 ms. The combined cold browser/new process remains above the proposed 2–3 second objective due to cold application/frontend startup and is retained as a follow-up observation. It is not conflated with backend activation or warm-browser readiness.

Slice 9C.4 scoped Feeders reads were 150.1 ms median (5.3 KB); Projection reads were 108.6 ms median (169-byte empty fixture). Relationship Graph remains 58.159 seconds median, 21.65 MB response and approximately 709.7 MB current/protected evidence authentication across 2,027 material files. Graph content, interaction and persistence correctness were verified; its performance was explicitly deferred by human direction.

## Presentation and production preservation

The accepted Slice 1F review Project retains its accepted color/preset catalog. The authoritative production Aria Project's canonical Presentation catalog remains revision 0 with no palettes or presets. Slice 1G did not authorize moving review-only values into production, and no production settings writes were made. The existing Project Settings interface and canonical persistence remain available. The production Project's 5,040-entry (4,603 regular-file) preservation manifest, retained media, editorial selections, Tutorial/Article content and annotation compositions were checked; evidence is retained in `acceptance/tut-000-slice-9d/`.

Production Studio remains at `http://127.0.0.1:5173/`, using its established Node 24.13.0, 12 GiB heap launchd configuration and authoritative Project binding. Maya remained stopped. Aria product source was not changed. No instructional media was generated.

## Production acceptance and human-approved deferrals

Fresh-browser checks confirmed Project activation, Overview, Settings, Feeders inventory/configuration, Knowledge inventory and the nine-section Aria Product Overview, the TUT-000 reader and its existing decoded media, resource catalog access, and the Base Session summary. Relationship Graph completed its authenticated read and rendered 3,703 nodes / 7,079 relationships with controls; its performance remains deferred.

The human accepts the published Slice 9 implementation and authorizes formal closeout. The following production observations are retained and explicitly deferred until the complete TUT-000 instructional media inventory has been properly generated and accepted. These deferrals remove Projection and Preview readiness from Slice 9 closeout; they do not assert either issue was corrected:

1. **Preview:** The separate read-only Tutorial Preview displays “Nothing available to preview yet.” Its retained TUT-000 render cache records operation catalog version 7; published Atlas uses version 9. Do not invalidate, regenerate, migrate, or overwrite this retained cache during closeout. Do not characterize Preview compatibility as resolved. Revisit after the complete TUT-000 media inventory is generated and accepted.
2. **Projection:** Production entry remained at “Loading projection configuration…” while two identical `POST /api/atlas/project/destination-projection` reads were pending for over one minute, then returned HTTP 200. A later entry issued the same pair again. The empty candidate fixture's 108.6 ms result does not establish production readiness. Retain this observation and do not characterize production Projection as verified. Revisit after the complete TUT-000 media inventory is generated and accepted.

The production Project remains intact and exact snapshots/network evidence are retained under `acceptance/tut-000-slice-9d/`.

An isolated Slice 9D.1 candidate and evidence were created before the final closeout authorization. That candidate was not published or accepted; it is archived separately for provenance and does not supersede the published production observations above.

## Deferred Relationship Graph milestone

Further graph development is deferred to a future **unassigned dedicated Atlas milestone**. Do not allocate this to ATLAS-040 and do not treat this scope as an architecture decision. Future investigation may cover graph types and representations; look and feel; interaction/navigation; deterministic data acquisition from authoritative structured Project resources, native Links and bindings, document/Task/Scenario/Media Container relationships; explicit developer-authored relationships; Developer API integration; harvest-derived relationships; optional semantic enrichment as a distinct source; provenance/authority; graph construction and lifecycle; and loading/validation/query/rendering performance and scalability. LLM synthesis is not assumed to be required for graph-data acquisition. Preserve the existing graph implementation and verified persistence integrity. No implementation plan was approved.

## Human closeout decision — 2026-12-05

Slice 9 is **Published, human accepted, and complete**, with the Relationship Graph, Projection, and Preview work above explicitly deferred. The next initiative is completion of the full TUT-000 instructional media inventory using established production Atlas capabilities. Generating and accepting that inventory is the prerequisite for revisiting Projection production readiness and Preview cache compatibility. No Tutorial procedure execution, media generation, or production content authoring occurred during closeout.
