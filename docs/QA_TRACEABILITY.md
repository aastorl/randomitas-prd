# Randomitas — QA, Traceability and Release Readiness

**Status:** Retrospective portfolio artifact based on historical 1.0 requirements and a private October 2026 source snapshot.  
[Case study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS.md) · [Functional analysis](FUNCTIONAL_ANALYSIS.md)

> **Execution distinction:** Unit/UI test **source** exists in the private repository. A September 2026 image-pipeline note reports **34 passing unit/integration tests in its isolated validation**, but the temporary result bundles were not reopened. The **current full suite and the public 1.1 build were not executed or reconciled in this portfolio audit**. The scenarios below are a traceable regression plan, not 12 claimed passes.

## 1. Validation approach

- **Unit / pure logic:** eligibility, hidden ancestor handling, name validation, favorites/path resolution, roulette state and archive constraints.
- **Integration:** Core Data transactions, image persistence, archive round-trip, invalid/corrupt import and history retention.
- **UI:** create/edit/search, batch mode, favorites navigation, classic/roulette, empty states, Reduce Motion and import preview.
- **Device/release:** camera/photo permissions, large image-rich collections, document sharing, install-over-update and App Store build verification.

Record **app version/build, source SHA, OS/device, locale, scenario ID, fixture, expected result, observed result and evidence**. Test presence must not be conflated with test execution.

## 2. QA scenarios

| ID | Coverage/status | Scenario and expected result |
| --- | --- | --- |
| **QA-01** | **Source and proposed UI validation; execution unverified** | Create a root and nested item, relaunch, edit and delete. Valid items persist; changes render correctly. |
| **QA-02** | **Proposed UI validation; unrun** | Blank/whitespace name, duplicate sibling, canceled image picker and denied camera/photo access. Reject invalid creation and recover without corrupting saved data. |
| **QA-03** | **Existing test source; current execution unverified** | Randomize a mixed visible/hidden set and a branch under a hidden ancestor. No hidden item wins; current-level scope is respected. |
| **QA-04** | **Proposed UI validation; unrun** | Randomize an empty or all-hidden collection, a single candidate and a large set. Empty shows feedback; one candidate returns that item; no false result. |
| **QA-05** | **Existing favorites/path test source; current execution unverified** | Favorite visible item, hide its parent, then unhide. Favorites for hidden branch are removed; hidden descendants cannot be newly favorited. |
| **QA-06** | **Existing favorites/path test source + proposed UI validation; current execution unverified** | Move, reorder and delete a nested favorite. Remaining favorites navigate by resolved UUID/path; stale references do not target the wrong item. |
| **QA-07** | **Existing history/persistence source + proposed relaunch validation; current execution unverified** | Save result, relaunch before/after 24 hours, then delete referenced item. Only valid, unexpired entries appear. |
| **QA-08** | **Existing selection/batch UI test source + proposed conflict validation; current execution unverified** | Batch add/move/copy/hide/delete; attempt move into own descendant; trigger same-name destination conflict. Enforce safety and confirmation. |
| **QA-09** | **Existing `ArchiveTests.swift` source; current execution unverified** | Export backup with nested images, hidden items and favorites; import into a second store. Validate portable images, new IDs, preserved state and root-name suffixes. |
| **QA-10** | **Existing `ArchiveTests.swift` source; current execution unverified** | Corrupt/unsupported file, duplicate IDs, missing/tampered image, over-limit depth/size and failed database save. No partial import; rollback and image cleanup. |
| **QA-11** | **Existing `ShuffleVisualTests.swift` source; current execution unverified** | Classic/roulette choose the same preselected winner; cancel before reveal does not record history; Reduce Motion bypasses spin; style persists per folder. |
| **QA-12** | **Recorded isolated simulator validation + proposed device UAT** | Compare reference-based image loading and thumbnails under controlled fixtures; test large Gallery/Grid, legacy images, copy/delete, relaunch and camera import on device. |

## 3. Requirement-to-test matrix

| Requirement | Story | Acceptance criteria | QA | Source references in private repository |
| --- | --- | --- | --- | --- |
| **FR-01** Collection management | US-01 | AC-01A / B / C | QA-01 / QA-02 | `NewFolderSheet.swift`, `FolderRepository.swift`, `FolderNameValidator.swift` |
| **FR-02** Eligible randomization | US-02 | AC-02A / B / C | QA-03 / QA-04 | `RandomizerService.swift`, `ShuffleVisualStyle.swift`, `FolderDetailView.swift` |
| **FR-03** Favorites/hidden | US-03 | AC-03A / B / C | QA-05 / QA-06 | `FavoritesService.swift`, `HiddenFoldersService.swift`, `FavoritesAndPathTests.swift` |
| **FR-04** Persistence/history | US-04 | AC-04A / B / C | QA-07 / QA-11 | `CoreDataStack.swift`, `HistoryStore.swift`, `ShuffleVisualTests.swift` |
| **FR-05** Organization/batch | US-05 | AC-05A / B / C | QA-08 | `FolderOperationsService.swift`, `MoveCopySheet.swift`, `SelectionModeTests.swift`, `BatchAddModeUITests.swift` |
| **FR-06** Backup/share | US-06 | AC-06A / B / C | QA-09 / QA-10 | `RandomitasArchive.swift`, `ArchiveImporter.swift`, `ArchiveSheet.swift`, `ArchiveTests.swift` |
| **FR-07** Visual/image resilience | US-07 | AC-07A / B / C | QA-11 / QA-12 | `ShuffleResultSheet.swift`, `ImageStore.swift`, `ImagePipelineTests.swift`, `ShuffleVisualTests.swift` |

These paths identify audited **private** source evidence. They are not links to publicly shared code.

## 4. Representative acceptance scenarios

```gherkin
Scenario: Hidden options are not eligible
  Given a collection has visible and hidden children
  When I randomize the current level
  Then the winner is one of the visible direct children
  And no hidden child is selected

Scenario: An unseen roulette result is not recorded
  Given I start a roulette decision
  And the winner is preselected
  When I cancel before the result is revealed
  Then the result is not added to recent history

Scenario: Import does not overwrite existing content
  Given my library already contains "Games"
  And a valid shared archive also contains a root named "Games"
  When I preview and confirm import
  Then the imported root receives a nonconflicting name
  And the existing "Games" remains unchanged
  And the imported items receive new identifiers

Scenario: Invalid archive cannot partially import
  Given an archive has a missing or tampered image
  When I attempt to import it
  Then the archive is rejected
  And no new items or partial images remain in the library
```

These are **test specifications**, not captured execution transcripts.

## 5. Risk-based regression order

1. **P0 — Trust in the decision:** eligible set, hidden ancestry, result/history consistency.
2. **P0 — Data integrity:** create/edit/delete, persistence, move/copy cycle prevention, favorites after tree changes.
3. **P0 — Portability:** archive validation, duplicate handling, transactional import, failed-image cleanup.
4. **P1 — Visual presentation:** roulette cancel/reveal, Reduce Motion, accessibility, large candidate sets.
5. **P1 — Images:** thumbnail reuse, Gallery/Grid, legacy migration and physical-device image permissions.
6. **Separate prototype:** remote link sharing, deployment/security/cost review before release.

## 6. Recorded image-pipeline evidence

The private `docs/image-performance-2026-09-15.md` records a comparison on an **iPhone 16 simulator, iOS 26, Release builds with testability enabled**. The harness used deterministic JPEG fixtures and an in-memory Core Data store.

| Isolated collection load | Baseline | Optimized |
| --- | ---: | ---: |
| 100 items | 11.46 ms | 2.50 ms |
| 1,000 items | 112.39 ms | 31.46 ms |

It also reports **34 passing unit/integration tests** for the image optimization run. These figures do not represent full app startup, total memory or production usage. The 5,000-item baseline was **not run**, and a projected image payload should not be represented as a measured result. Some warm-load and single-item operations were not faster.

## 7. Release-readiness checklist

The following is a **proposed gate**, not an assertion that it was completed for 1.1.

- [ ] Obtain App Store Connect release notes and version/build for Randomitas 1.1.
- [ ] Identify the exact source SHA corresponding to the signed 1.1 build; reconcile the reviewed project marker `MARKETING_VERSION = 1.0`.
- [ ] Confirm which post-1.0 capabilities are in that build: roulette, backup/import, sharing and image pipeline.
- [ ] Run and preserve complete Swift Testing / XCTest results for the matching revision.
- [ ] Test create, hide, favorite, move/copy, shuffle and history flows on supported devices.
- [ ] Test backup/share/import with malformed files and install-over-existing-data migration.
- [ ] Validate Spanish/English UI, accessibility and camera/photo permissions.
- [ ] Confirm no remote link-sharing service is claimed live without deployment evidence.
- [ ] Record known issues, acceptance decisions and App Store distribution evidence.

## 8. Evidence limits

**Established by reviewed source:** implementation paths for core collection logic, roulette, archive import, favorites, image pipeline and tests.

**Reported by an internal test note:** specific simulator timings and 34 passing tests for a September 2026 isolated image-pipeline run.

**Not established by this audit:** execution of the current full suite, measured product adoption/retention, deployed remote sharing links or the exact feature-to-build mapping for the published 1.1 release.

---

[Return to case study](../CASE_STUDY.md) · [Read acceptance criteria](REQUIREMENTS.md)
