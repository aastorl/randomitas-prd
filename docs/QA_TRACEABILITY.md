# Randomitas — QA, Traceability and Release Readiness

**Status:** Retrospective portfolio artifact based on historical 1.0 requirements, the audited 1.1 source at `19a544d` (8 December 2026) and App Store release notes.  
[Case study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS.md) · [Functional analysis](FUNCTIONAL_ANALYSIS.md)

> **Execution distinction:** The private source includes Swift Testing/XCTest test suites, but test presence does not prove execution. The December audit found an isolated iPad simulator smoke log reporting **1 passed / 0 failed** and an executed **6-test mocked Worker suite**; neither establishes a clean full app suite or a deployed service. A September image-pipeline note reports **34 passing tests**, with its original result bundles unavailable for reopening. The 14 QA scenarios below are a traceable regression plan, not 14 claimed passes.

## 1. Validation approach

- **Unit / pure logic:** eligibility, hidden ancestor handling, name validation, favorites/path resolution, roulette state and archive constraints.
- **Integration:** Core Data transactions, image persistence, archive round-trip, invalid/corrupt import and history retention.
- **UI:** create/edit/search, batch mode, favorites navigation, classic/roulette, empty states, Reduce Motion and import preview.
- **Device/release:** camera/photo permissions, large image-rich collections, document sharing, install-over-update and App Store build verification.

Record **app version/build, source SHA, OS/device, locale, scenario ID, fixture, expected result, observed result and evidence**. Test presence must not be conflated with test execution.

## 2. QA scenarios

**Evidence key:** **S** = test source exists; **E** = observed narrow execution; **M** = proposed manual/UAT; **A** = new automation recommended; **R** = release gate. All cases require explicit execution evidence for the signed release candidate.

| ID | Coverage | Scenario and expected result |
| --- | --- | --- |
| **QA-01** | S partial, M | Create/edit nested items, relaunch; reject blank and case-insensitive duplicate sibling names, allow same name elsewhere. |
| **QA-02** | S, M | One visible child among hidden siblings, invalid/hidden paths, all-hidden pool. Only eligible direct child can win; empty pool records nothing. |
| **QA-03** | S partial, M | Hide parent with favorite; descendants become ineligible and favorites are removed; directly hidden descendants remain excluded after parent unhide. |
| **QA-04** | S partial, M | Classic and roulette result lifecycle, rapid taps, cancellation before reveal or during preparation. One revealed result → one history entry; cancelled result → none. |
| **QA-05** | M, A | Relaunch with fresh/expired history; move/delete a referenced item. Apply 24-hour cleanup and UUID path resolution. |
| **QA-06** | S partial, M | Favorites after move/reorder/delete; case-insensitive prefix search including hidden match; root and nested sort/view preferences persist independently. |
| **QA-07** | S, M | Move/copy nested branch; reject same container, self, descendant or disappeared destination; move keeps IDs, copy assigns new IDs. |
| **QA-08** | S partial, M, A | Batch hide/delete/add, collision replacement confirmation/cancel and injected mid-replacement write failure. Characterize partial-write risk rather than claiming atomicity. |
| **QA-09** | S, M | Missing/legacy images, failed replacement, image shared by copied branch, on-demand thumbnails and failed archive export with missing image. |
| **QA-10** | S, M | Backup vs selected-branch share with hidden items, notes, images and favorites; explicit hidden opt-in and overlapping selections. |
| **QA-11** | S, M | Preview/cancel and additive import with case-insensitive root collision; reject invalid/oversized/tampered archive and roll back failed database save. |
| **QA-12** | S, E partial, M | Create/edit/clear 280-character notes; result display, multibyte bounds, move/copy, archive round-trip and legacy store/archive compatibility. |
| **QA-13** | S partial, M, A | Reduce Motion, VoiceOver reveal/cancel, image-heavy Gallery/Grid and roulette threshold above 10 candidates on device. |
| **QA-14** | S, E mock only, R | Confirm Plus/hosted links default off; test any later activation with real entitlements, endpoint, consent, quota and expiry before rollout. |

## 3. Requirement-to-test matrix

| Requirement / story | Acceptance criteria | QA | Audited private source reference |
| --- | --- | --- | --- |
| **FR-01 / US-01** | AC-01a, AC-01b | QA-01 | `FolderNameValidator.swift`, `NewFolderSheet.swift`, `EditElementSheet.swift` |
| **FR-02 / US-02** | AC-02a, AC-02b | QA-02 / QA-03 | `ShuffleVisualStyle.swift`, `FavoritesService.swift`, `ShuffleVisualTests.swift` |
| **FR-03 / US-03** | AC-03a, AC-03b | QA-04 / QA-05 / QA-13 | `ShuffleResultSheet.swift`, `HistoryService.swift`, `ShuffleVisualTests.swift` |
| **FR-04 / US-04** | AC-04a, AC-04b | QA-06 | `FolderTree.swift`, `FolderPreferencesStore.swift`, `FavoritesAndPathTests.swift` |
| **FR-05 / US-05** | AC-05a, AC-05b | QA-07 / QA-08 | `MoveCopySheet.swift`, `FolderRepository.swift`, `SelectionModeTests.swift` |
| **FR-06 / US-06** | AC-06a, AC-06b | QA-09 / QA-13 | `ImageStore.swift`, `FolderImageView.swift`, `ImagePipelineTests.swift` |
| **FR-07 / US-07** | AC-07a, AC-07b | QA-10 / QA-11 | `RandomitasArchive.swift`, `ArchiveImporter.swift`, `ArchiveTests.swift` |
| **FR-08 / US-08** | AC-08a, AC-08b | QA-12 | `ItemNoteField.swift`, `ResultSheet.swift`, `ItemNoteTests.swift` |
| **FR-09 / US-09** | AC-09a, AC-09b | QA-14 | `PlusStore.swift`, `SharedLinksService.swift`, `PlusStoreTests.swift`, `SharedLinksTests.swift` |

Source references are basenames of files in the audited private repository; they are not public code links. See [Functional Analysis](FUNCTIONAL_ANALYSIS.md) for precise workflows and [Requirements](REQUIREMENTS.md) for full acceptance criteria.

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

1. **P0 — Decision trust:** eligible set, hidden ancestry, result/history consistency.
2. **P0 — Data integrity:** persistence, favorites after tree changes, move/copy cycle prevention and **partial-write replacement risk**.
3. **P0 — Portability:** archive validation, additive import, transactional rollback, missing-image cleanup and notes compatibility.
4. **P1 — Visual and accessibility:** roulette cancel/reveal, Reduce Motion, VoiceOver, large candidate sets.
5. **P1 — Images:** thumbnail reuse, Gallery/Grid, legacy migration and device image permissions.
6. **Separate future activation:** hosted links and Plus require deployment/security/billing verification.

## 6. Recorded image-pipeline evidence

The private `docs/image-performance-2026-09-15.md` records a comparison on an **iPhone 16 simulator, iOS 26, Release builds with testability enabled**. The harness used deterministic JPEG fixtures and an in-memory Core Data store.

| Isolated collection load | Baseline | Optimized |
| --- | ---: | ---: |
| 100 items | 11.46 ms | 2.50 ms |
| 1,000 items | 112.39 ms | 31.46 ms |

It also reports **34 passing unit/integration tests** for the image optimization run. These figures do not represent full app startup, total memory or production usage. The 5,000-item baseline was **not run**, and a projected image payload should not be represented as a measured result. Some warm-load and single-item operations were not faster.

## 7. Release-readiness checklist

**Proposed gates, not a historically completed sign-off:**

- [x] App Store Spanish version history lists **1.1 (8 December 2026)** with roulette, file sharing, backup/import, notes and UI refinements.
- [x] Audited source commit `19a544d` declares **1.1/build 2** for the app target.
- [ ] Link signed App Store binary / App Store Connect build record to the exact source SHA.
- [ ] Run and preserve complete Swift Testing / XCTest results for the matching release candidate.
- [ ] Verify on-device install-over-1.0 migration, old images and notes-enabled Core Data model.
- [ ] Test two-device file exchange, malformed archives, cancellation and non-destructive import.
- [ ] Validate VoiceOver, Reduce Motion, localization and camera/photo permissions.
- [ ] Verify optional remote sharing and Plus remain disabled unless separately approved and tested.

## 8. Evidence limits

**Established by reviewed source:** implementation paths for core collection logic, roulette, archive import, item notes, Core Data migration, favorites, image pipeline and tests.

**Reported by an internal test note:** specific simulator timings and 34 passing tests for a September 2026 isolated image-pipeline run.

**Observed narrow execution:** 6 mocked Worker tests and a 1-case iPad simulator smoke log; neither proves a complete release regression. **Not established:** execution of the current full app suite, measured adoption/retention, deployed remote sharing links, active Plus billing or signed-build-to-commit provenance.

---

[Return to case study](../CASE_STUDY.md) · [Read acceptance criteria](REQUIREMENTS.md)
