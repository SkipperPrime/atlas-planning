# Task & Scenario Property and Widget Authoring Suite

**Closed / Accepted, 2026-11-30.** The owner approved closeout of the Studio property and widget authoring suite for Tasks and Scenarios.

## Accepted workflow

- Authors expand a property inline to edit its definition. Choice widgets use the standard compact controls. The consumer preview has independent state, and Reset restores the preview default without editing the definition.
- Description and Tooltip are optional canonical property metadata. Properties support native Atlas Links, and occurrence summaries expose the configured values. Revision checks protect saved definitions from stale edits.
- Production validation confirmed that **Open Aria View** and **Select Aria Network Node** retained their resource identities, code and defaults after saving the declarative widget metadata. [Resource authoring contract](https://github.com/SkipperPrime/atlas/blob/main/docs/adr/0079-independent-resource-authoring.md)

## Verification

The candidate passed all 568 focused regressions across 36 files and six node-resolver fixture tests. The production build passed. [Atlas implementation](https://github.com/SkipperPrime/atlas/commit/b0d43d93d33780fc49013ea472f2e5b7bc6d2bb7)

The complete suite discovered 7,621 tests in 586 files. Including fixture-corrected and isolated reruns, 7,529 passed, 82 failed, eight were skipped and two did not finish. All 82 failed assertions reproduced on the preceding published Atlas baseline with the same error messages. The legacy Tutorial editor rendering and oversized Knowledge corpus reduction tests also failed to finish on that baseline. These remain repository-wide verification limitations.

Production Studio and the Library registration entry point reopened the Aria Project using the published Atlas checkout. Studio rendered both saved Task revisions, the eleven view choices and the Node Identifier guidance. The runtime switch preserved resource records, retained outputs and existing execution authorizations.

The accepted workflow provides the Studio baseline for [API-002 — GUI Resource Authoring & Production Validation](API-002.md).
