# ADR-0069 — Reusable Bumper Assets & Movie Presentation Composition

**Status:** Accepted planning decision for ATLAS-042 scope  
**Date:** 2026-10-19  
**Scope:** Reusable opening video Bumpers in Atlas Movies

## Context

Movies already own presentation composition, retained media, preview, rendering, and export.
Authors need to reuse an existing opening video without changing Movie execution or copying a
library asset into every Movie. Bumper composition must preserve the authored Movie timeline and
all existing overlay timing.

## Decisions

### Resource and ownership

A Bumper is an imported, Atlas-managed video asset with a stable identity, human-readable name,
library scope, managed media reference, inspected video metadata, and import provenance. Atlas
preserves imported bytes; it does not generate or edit Bumper footage.

ATLAS-042 uses the existing user-scope Instructional Library boundary for the Atlas Library. Its
resource manifest and managed media are stored under the trusted host settings root already used
for Atlas-wide user resources. A Project Library is owned by that Project and stores its manifest
and managed media under `.atlas`. These are distinct owners. Importing into a Project does not
publish or copy the asset into the Atlas Library, and Atlas-wide assets are not copied into
Projects when referenced. The existing host custody, media inspection, and digest-integrity
conventions apply. Video bytes are files, never embedded in JSON.

### Movie relationship

A Movie may reference zero or one opening Bumper by stable identity and library scope. It stores
the reference and transition configuration, not an independently editable asset copy. Authors
can add, replace, or remove this presentation component. Replace and remove affect only the Movie
draft/revision; deleting a referenced library resource is refused with its referencing Movie
count or identities. Removing a Movie reference never deletes the resource.

A Bumper is presentation media. It is not a Task, Scenario, Movie execution occurrence, or member
of the Ordered Assembly. Bumper changes do not launch applications, execute Movie Tasks/Scenarios,
or regenerate retained footage.

### Transition and timeline semantics

The opening transition is either a cut or a simple dissolve. A zero-duration dissolve is a cut.
Transition duration is validated against the available Bumper and Movie media durations; invalid
configurations fail authoring and rendering with an actionable error. Preview and Export use the
same frame-level transition and duration calculation.

Let `B` be Bumper duration, `D` dissolve duration, and `T` an authored Movie-local time. The Movie
source begins at final presentation time `B - D`; an existing Movie-local overlay at `T` resolves
at `B - D + T`. This is a composition offset only: source Movie timestamps, capture timing,
annotations, callouts, highlights, and all existing Movie layers remain unchanged. The offset is
computed once at the final presentation boundary, never written back into Movie-local timing or
applied twice.

During the dissolve, Bumper and Movie footage blend deterministically over the configured interval.
The Movie-local timeline and presentation overlays continue to use their existing source-time
authority; overlay visibility during the overlap follows the existing composition model and must
not be broadened by this decision.

### Library management and deletion

Authors may browse Atlas and current-Project Bumpers, search, import supported existing video,
name and preview assets, inspect duration/dimensions/frame rate, and delete unreferenced resources.
Media inspection rejects unreadable, unsupported, or invalid-duration inputs with a clear error.
Deleting a referenced resource is refused rather than silently breaking Movies or cascading edits.

## Explicit deferrals

This decision does not include Slate, multiple or sequential Bumpers, closing Bumpers, trimming or
editing Bumper media, Bumper synthesis, advanced transitions, audio mixing/tracks, a general
timeline redesign, a new Movie composition engine, or a new shared-library service. Bumper, Slate,
Audio, and final Movie acceptance remain distinct roadmap work. ATLAS-040 retains Performance &
Optimization.

## Consequences

The existing Movie owns one optional Bumper reference and a small transition value. Existing Movie
content and overlay timestamps remain compatible and unchanged when the reference is absent. Atlas
and Project stores own separate manifests and managed bytes. Preview and Export must call the same
composition timing logic, and acceptance must inspect frames around the dissolve boundary as well
as output metadata.

This is a bounded planning decision. Detailed file schemas, route shapes, and UI composition are
implementation choices within the existing Atlas media, library, and Movie conventions.
