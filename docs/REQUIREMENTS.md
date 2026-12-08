# Randomitas — Retrospective Functional Requirements

**Status:** Retrospective product/functional portfolio artifact, not a contemporaneous approved backlog.  
**Product:** [Randomitas](https://apps.apple.com/ar/app/randomitas/id6761005880)  
**Related:** [Case study](../CASE_STUDY.md) · [Historical 1.0 PRD](../README.md) · [Functional analysis](FUNCTIONAL_ANALYSIS.md) · [QA traceability](QA_TRACEABILITY.md)

## 1. Evidence scope

The historical PRD documents **1.0**. This document consolidates the core behavior from that PRD and a later **private GitHub source snapshot** at commit `543bf26` (27 October 2026). The creator confirmed a public **1.1 release** in December 2026, but the reviewed Xcode project still declares marketing version 1.0. Consequently, this is a **retrospective functional baseline for observed code**, not a verified list of 1.1 shipped features.

### Product promise

Enable people to create, organize and reuse personal decision sets, then select an eligible option quickly and transparently. The primary workflow is offline and does not require an account or cloud synchronization.

### Audience hypotheses

Everyday deciders, social planners and structured organizers are defined in the historical PRD. No documented user interviews or analytics were available to validate these segments.

## 2. Functional requirements and acceptance criteria

| ID | User story | Acceptance criteria | QA |
| --- | --- | --- | --- |
| **FR-01 — Collection management** | **US-01:** As a user, I want to create and edit reusable collections so I can avoid rebuilding options. | **AC-01A:** A trimmed, nonempty name can be created and persists. **AC-01B:** Empty names and same-container duplicates are rejected; rename/delete reflect in the UI. **AC-01C:** Optional images are retained when a valid save succeeds. | QA-01 / QA-02 |
| **FR-02 — Eligible randomization** | **US-02:** As a user, I want a neutral choice from options I currently allow. | **AC-02A:** The main flow chooses one child of the current level; hidden items or descendants of a hidden ancestor cannot win. **AC-02B:** No eligible children → empty-state feedback. **AC-02C:** The displayed result corresponds to the selected item. | QA-03 / QA-04 |
| **FR-03 — Favorites, hidden and navigation** | **US-03:** As a user, I want to mark frequent choices and exclude others temporarily. | **AC-03A:** A hidden item or item under a hidden ancestor cannot be favorited. **AC-03B:** Hiding a parent clears favorites for that branch. **AC-03C:** A surviving favorite resolves to the current item ID/path after structural changes. | QA-05 / QA-06 |
| **FR-04 — Persistence and recent history** | **US-04:** As a user, I want to reopen my sets and recent outcomes without re-entering them. | **AC-04A:** Items, images and eligible favorites persist across relaunch. **AC-04B:** History retains valid results within the 24-hour rule and excludes expired or invalid references. **AC-04C:** In the roulette flow, cancellation before reveal does not record an unseen result. | QA-07 / QA-11 |
| **FR-05 — Organization and batch actions** | **US-05:** As a user, I want to reorganize multiple options safely. | **AC-05A:** Move/copy and multi-select actions operate on the selected items. **AC-05B:** Moving into oneself/descendants is rejected. **AC-05C:** Duplicate destination names require explicit resolution; no silent overwrite. | QA-08 |
| **FR-06 — Portable backup and sharing** | **US-06:** As a user, I want to export and restore my collections without destroying existing data. | **AC-06A:** Backup exports tree, images, hidden state and eligible favorites; shared file omits favorites and hidden branches by default. **AC-06B:** Import shows a preview, adds independent copies with new IDs and resolves root-name collisions with suffixes. **AC-06C:** Invalid/unsupported/tampered files or a failed database save do not partially modify the library. | QA-09 / QA-10 |
| **FR-07 — Presentation and image resilience** | **US-07:** As a user, I want understandable feedback even for large image-rich collections. | **AC-07A:** Classic and roulette present the same preselected winner. **AC-07B:** Reduce Motion skips the wheel; cancel/reveal are single-use state transitions. **AC-07C:** Image loading uses references/thumbnails rather than eagerly retaining every full image in folder models. | QA-11 / QA-12 |

**Historical scope note:** FR-01–FR-05 originate in the 1.0 concept and audited implementation. FR-06 and the later visual/pipeline details of FR-07 are evidenced in post-1.0 source. The precise inclusion of those changes in the public 1.1 build remains unverified.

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
- The recursive randomization helper in source is **not the default main-screen action**.

### Result lifecycle

- The decision is selected before classic/roulette presentation.
- Roulette animation does not alter the winner.
- Cancel before reveal must not create an unseen history entry.
- History expires after 24 hours and ignores references that no longer resolve.

### Backup versus share

| Dimension | Backup | Shared file |
| --- | --- | --- |
| Selection | Entire personal collection | Selected branches |
| Hidden items | Included | Excluded by default; explicit opt-in |
| Favorites | Eligible favorites included | Excluded |
| Images | Included | Included for exported nodes |
| Import | Add independent copies | Add independent copies |
| Existing data | Never silently overwritten | Never silently overwritten |

Audited archive constraints: binary property list; versioned format; maximum **200 MiB**, **50,000 items** and **64 levels**. Import checks names, UUID uniqueness, image hashes and image decode bounds, then uses a transaction with rollback.

### Optional sharing links

A client and Cloudflare Worker prototype exists for expiring shared links, but its own README states **not deployed or enabled**. It is **outside the verified live product scope**.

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

**Proposed P0:** FR-01 creation/persistence, FR-02 eligibility, FR-03 hidden/favorites integrity, FR-04 history validity, FR-05 destructive/move operations, FR-06 import rollback and malformed files.

**Proposed P1:** FR-07 visual preferences, image pipeline and large-collection responsiveness; optional sharing convenience.

This is a suggested risk-based order for a regression backlog, **not historical Jira evidence**.

## 6. Success measures (proposed, not measured)

The original PRD proposes first-session activation, decisions/session, repeat use, Day-7/Day-30 retention and decision-completion rate. No corresponding production analytics were supplied. A future instrumented release could track these metrics only with an explicit privacy and measurement plan.

## 7. Release evidence to reconcile

To attribute post-1.0 features to **1.1**, capture:

- App Store Connect version/build identifier and release notes.
- Matching source commit and `MARKETING_VERSION` / `CURRENT_PROJECT_VERSION` values.
- TestFlight/App Store distribution evidence for that build.
- Confirmed inclusion or exclusion of backup/import, roulette and any sharing mode.
- Executed test results and device checks for the exact build.

**Next:** [Functional workflows and edge cases](FUNCTIONAL_ANALYSIS.md) · [QA matrix](QA_TRACEABILITY.md).
