# Randomitas — Retrospective Functional Requirements

**Status:** Retrospective product/functional portfolio artifact, not a contemporaneous approved backlog.  
**Product:** [Randomitas](https://apps.apple.com/ar/app/randomitas/id6761005880)  
**Related:** [Case study](../CASE_STUDY.md) · [Historical 1.0 PRD](../README.md) · [Functional analysis](FUNCTIONAL_ANALYSIS.md) · [QA traceability](QA_TRACEABILITY.md)

## 1. Evidence scope

The public historical PRD documents the **1.0 concept**. The audited private source at `19a544d` (8 December 2026) prepares **1.1 / build 2**; the Spanish App Store lists 1.1 and advertises roulette, file sharing, backup/import, item notes and UI refinements. Exact signed-build-to-commit provenance is unavailable. These requirements reconstruct current behavior and are **not historical approved tickets**.

### Product promise

Enable people to create, organize and reuse personal decision sets, then select an eligible option quickly and transparently. The primary workflow is offline and does not require an account or cloud synchronization.

### Audience hypotheses

Everyday deciders, social planners and structured organizers are defined in the historical PRD. No documented user interviews or analytics were available to validate these segments.

## 2. Functional requirements and acceptance criteria

The IDs below are canonical across [Functional Analysis](FUNCTIONAL_ANALYSIS.md), [QA Traceability](QA_TRACEABILITY.md) and the [Case Study](../CASE_STUDY.md). These are retrospective acceptance specifications; tests are not assumed to have passed.

| Requirement | User story | Acceptance criteria | QA |
| --- | --- | --- | --- |
| **FR-01 — Maintain nested items** | **US-01:** As a collection owner, I want to create and edit items at any branch so that I can organize reusable choices. | **AC-01a:** Save a trimmed, nonempty name under the intended parent and see it after relaunch. **AC-01b:** Reject blank names and case-insensitive sibling duplicates; allow the same name elsewhere. | QA-01 |
| **FR-02 — Visibility and eligibility** | **US-02:** As a decision maker, I want to hide unavailable options so that the draw stays relevant. | **AC-02a:** Draw from eligible visible direct children only; invalid/empty pools create no history. **AC-02b:** Hiding a parent excludes descendants, removes descendant favorites and blocks re-favoriting until visible. | QA-02 / QA-03 |
| **FR-03 — Present and record decisions** | **US-03:** As a returning user, I want result styles and recent history so that I can revisit completed decisions. | **AC-03a:** Classic records on presentation, roulette on reveal; cancel before reveal or during preparation records nothing. **AC-03b:** History persists and is pruned after 24 hours; deleted items cannot be navigated to. | QA-04 / QA-05 / QA-13 |
| **FR-04 — Discover collections** | **US-04:** As a library owner, I want favorites, search and presentation controls so that I can find items in a large tree. | **AC-04a:** Favorites navigate by ID after permitted changes. **AC-04b:** Case-insensitive name-prefix search returns matching paths; root and nested view/sort preferences persist independently. | QA-06 |
| **FR-05 — Restructure and batch** | **US-05:** As a collection owner, I want batch operations so that I can reorganize without recreating options. | **AC-05a:** Reject same-container/self/descendant destinations; move preserves identity and copy creates new IDs. **AC-05b:** Confirm exact-name replacement; batch hide toggles each selected flag; completed batch additions remain after closing. | QA-07 / QA-08 |
| **FR-06 — Visual assets** | **US-06:** As a visual organizer, I want images to survive edits and load responsively so that I can recognize options. | **AC-06a:** Failed replacement preserves prior image; copied branches retain shared image assets. **AC-06b:** On-demand thumbnails and supported legacy images remain readable. | QA-09 / QA-13 |
| **FR-07 — Share and recover** | **US-07:** As a sender/recipient, I want portable files and preview so that I can transfer collections safely. | **AC-07a:** Backup includes hidden nodes/eligible favorites; sharing excludes hidden by default and omits favorites. **AC-07b:** Preview and additive import with new IDs/name suffixes; invalid files and failed DB imports roll back. | QA-10 / QA-11 |
| **FR-08 — Decision context** | **US-08:** As a decision maker, I want optional notes so that useful details are available when an item wins. | **AC-08a:** Save/edit/clear notes and display on results; enforce 280 characters and 4,096 UTF-8 bytes. **AC-08b:** Preserve notes through moves, copies and archives; open older stores/archive nodes. | QA-12 |
| **FR-09 — Conditional activation** | **US-09:** As a user, I want core workflows available when optional services are inactive so that I can keep using my library. | **AC-09a:** Reviewed defaults preserve batch tools and file sharing without purchase or hosted endpoint. **AC-09b:** Real purchase/legacy and hosted-link activation requires separate verified rollout. | QA-14 |

## 3. Business rules

### Hierarchy

- Collections are recursive trees of items/folders.
- Sibling names are unique in the audited creation flow.
- Paths based on array indices are convenient for navigation but can change after insert/delete/sort; stable UUIDs are used for favorites and reference recovery.
- Moving an item into itself or a descendant is not allowed.
- Move/copy into a destination with a conflicting name requires user confirmation; archive **import** follows a different additive, suffix-based rule.

### Eligibility

- Only visible direct children of the current level participate in the primary UI randomization.
- Hidden descendants are excluded through their hidden ancestor.
- A hidden branch cannot be favorited; hiding it removes existing favorites.
- The recursive randomization helper in source is **not the default main-screen action**. Search and sort do not change the draw pool.

### Result lifecycle

- The decision is selected before classic/roulette presentation.
- Roulette animation does not alter the winner.
- Cancel before reveal must not create an unseen history entry.
- History expires after 24 hours and ignores references that no longer resolve. Item notes can be displayed on the result; they are bounded to 280 characters and 4,096 UTF-8 bytes.

### Backup versus share

| Dimension | Backup | Shared file |
| --- | --- | --- |
| Selection | Entire personal collection | Selected branches |
| Hidden items | Included | Excluded by default; explicit opt-in |
| Favorites | Eligible favorites included | Excluded |
| Images | Included | Included for exported nodes |
| Import | Add independent copies | Add independent copies |
| Existing data | Never silently overwritten | Never silently overwritten |

Audited archive constraints: binary property list; versioned format; maximum **200 MiB**, **50,000 items** and **64 levels**. Version 1.1 archives include optional notes; history and app preferences are not exported. Import checks names, UUID uniqueness, image hashes and image decode bounds, then uses a transaction with rollback.

### Optional sharing links

A client and Cloudflare Worker prototype exists for expiring shared links, but its own README states **not deployed or enabled**. StoreKit/Plus preparation also exists with default-off configuration. Neither is claimed as an active paid or hosted service.

## 4. Non-functional requirements and limitations

| Area | Requirement / evidence |
| --- | --- |
| Platform | iOS target 17.6+ in reviewed Xcode project; SwiftUI with UIKit bridges for image picker/haptics. |
| Offline | Core decision flow and local persistence do not require a network connection. Optional remote-link prototype is separate and not enabled. |
| Persistence | Core Data for tree, favorites and history; Application Support for image files; UserDefaults for view/sort/shuffle preferences. |
| Image responsiveness | Lazy gallery, thumbnail decode and reference-based model storage in audited later code. A controlled simulator note records improvements under specific fixtures, not a full-app SLA. |
| Accessibility | Reduce Motion bypass for roulette; accessibility labels/actions in wheel and main controls. Device validation remains required. |
| Data integrity | No silent overwrite on archive import; invalid archives and failed saves must not leave partial data. |
| Privacy | Local-first data by default; explicit share-file action. No deployed remote-sharing claim. |

The historical PRD's **under-300-ms** randomization objective is a **target**, not a measured SLA.

## 5. Retrospective prioritization

**Proposed P0:** FR-01 creation/persistence, FR-02 eligibility and hidden/favorites integrity, FR-03 history consistency, FR-05 destructive/move replacement atomicity, FR-07 import rollback and malformed files.

**Proposed P1:** FR-03 visual preferences, FR-04 discovery, FR-06 image pipeline and large-collection responsiveness, FR-08 notes compatibility. **P2:** FR-09 optional service rollout.

This is a suggested risk-based order for a regression backlog, **not historical Jira evidence**.

## 6. Success measures (proposed, not measured)

The original PRD proposes first-session activation, decisions/session, repeat use, Day-7/Day-30 retention and decision-completion rate. No corresponding production analytics were supplied. A future instrumented release could track these metrics only with an explicit privacy and measurement plan. The historical PRD is retained as a product hypothesis document, not a measured KPI report.

## 7. Release evidence to reconcile

The App Store's Spanish version history lists **1.1 on 8 December 2026** and advertises roulette, collection-file sharing, backup/import, item notes and interface improvements. The latest audited source commit `19a544d` updates the app target to **1.1/build 2** and adds a notes-enabled Core Data model with compatibility test source.

Still to verify for exact release provenance:

- Signed App Store build / App Store Connect build number and matching source SHA.
- Full current Swift Testing/XCTest execution results and device regression for the signed candidate.
- Install-over-existing-data migration, paired-device archive exchange, VoiceOver and permission handling.
- Any later activation of Plus or remote links; neither is claimed live.

**Known functional risk:** a confirmed replacement in ordinary move/copy can perform multiple writes and leave partial changes after a later persistence failure. This differs from the transactional archive importer and is a **proposed P0 improvement**, not a completed fix.

**Next:** [Functional workflows and edge cases](FUNCTIONAL_ANALYSIS.md) · [QA matrix](QA_TRACEABILITY.md) · [PRD review](PRD_REVIEW.md).
