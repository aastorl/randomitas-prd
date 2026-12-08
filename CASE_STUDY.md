# Randomitas — Product Case Study

**From recurring decision fatigue to a reusable, offline-first decision tool.**

**Role:** Independent product creator and iOS developer — product scope, workflow design, implementation, functional validation and release iteration  
**Platform:** iOS, Swift, SwiftUI, Core Data  
**App:** [Randomitas on the App Store](https://apps.apple.com/ar/app/randomitas/id6761005880)  
**Evidence:** [Historical 1.0 PRD](README.md) · [PRD review](docs/PRD_REVIEW.md) · [Requirements](docs/REQUIREMENTS.md) · [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md) · [QA traceability](docs/QA_TRACEABILITY.md) · [CV evidence](docs/CV_EVIDENCE.md)

> **Evidence boundary (8 December 2026).** The Spanish App Store lists **Randomitas 1.1** and describes roulette, list sharing, backup export/import, item notes and interface improvements. The audited private source is now commit `19a544dcc655f83be8d63d47202c9b86f76cd0ff` (8 December 2026), which updates the app target to **1.1 / build 2**. The store listing and source agree on the major feature set, but the signed App Store binary was not independently linked to that exact commit. Requirements and priorities below are **retrospective portfolio analysis**, not historical Jira records. Test source, isolated execution logs and proposed QA are distinguished throughout. No adoption, revenue or user-research outcomes are invented.

## 1. The problem

Small decisions recur: what to eat, watch, play, do or choose with someone else. The difficulty is rarely that no acceptable option exists. It is the friction of revisiting the same options and making the choice again.

The product question was:

**Can a person build their own reusable decision sets and get a neutral answer with minimal repeated setup?**

A generic random-number generator would not solve the whole problem. Users need to **organize** their options, temporarily **exclude** some of them and **reuse** the result of earlier setup.

### Audience hypotheses

| Audience | Situation | Need |
| --- | --- | --- |
| Everyday decider | Repeated low-stakes choices | Quick decision from familiar options |
| Social planner | Choosing among acceptable group activities | Neutral result without prolonged debate |
| Structured organizer | Maintaining large, nested option sets | Reuse, search, favorites and inclusion control |

These are product hypotheses documented in the historical PRD, not personas verified by interviews or analytics.

## 2. MVP scope: reusable collections before advanced features

The original 1.0 experience established the core loop:

```text
Create a decision collection
  → Add named options (including nested groups and optional notes)
  → Hide anything temporarily ineligible
  → Randomize the current visible level
  → See the result
  → Return to the same collection next time
```

**What made this more than a randomizer:** the app retained the user's organization locally. Its model supports nested collections, item images, favorites, hidden states, list/grid/gallery presentation, sorting, search, batch actions and a 24-hour decision history.

The **offline-first** choice served the main use case: users could make and reuse personal choices without accounts, cloud synchronization or a network connection. The trade-off was that data portability and sharing needed a separate, carefully designed workflow.

### Core business rules

- An item must have a nonempty name; duplicate names within the same container are rejected by the audited creation flow.
- Hidden items and descendants of hidden parents are excluded from selection.
- A hidden item cannot be favorited; hiding a branch removes its favorites.
- Selection operates on the **current visible level** in the primary UI. A recursive selection helper exists in the code, but should not be described as the main UI behavior.
- If there are no eligible options, the app must show an understandable empty state rather than a fabricated result.
- Recent results are stored for **24 hours** and are checked against the current tree when reopened.
- Moving an item into itself or one of its descendants is disallowed; duplicate-name conflicts at a destination require an explicit decision.

These constraints connect product intent to functional validation: a result is useful only if it respects the user's actual eligibility rules.

## 3. Evolution from 1.0 to 1.1

The Spanish App Store version history lists **1.0 (27 March 2026)** and **1.1 (8 December 2026)**. The source history supports a progression from the core local decision flow to roulette presentation, portable file sharing/backup and item notes. The precise signed-build provenance remains unverified.

| Source milestone | Evidence and interpretation |
| --- | --- |
| `4a143bf`, 25 March 2026 | Last reachable source commit before the listed 1.0 release; a **proxy**, not a proven signed-build SHA. |
| `8990e39`, 20 October 2026 | Roulette, hierarchical favorites and image-pipeline/UI changes with expanded test source. |
| `543bf26`, 27 October 2026 | Portable file backup/import and selected-branch sharing; separate remote-link prototype remains disabled. |
| `19a544d`, 8 December 2026 | 1.1/build 2 preparation, item notes, Core Data model evolution, compatibility tests, localization and disabled Plus preparation. |

The App Store 1.1 notes advertise roulette, file sharing, backup/import, item notes and interface improvements. This corroborates the **major released features**, while individual source refinements remain code-level evidence.

| Area | Original product need | Observed evolution and trade-off |
| --- | --- | --- |
| **Decision feedback** | Get a fast, legible result | Classic and roulette visual styles. A winner is selected **before** the wheel animates, so animation presents rather than changes the decision. |
| **Favorites navigation** | Revisit frequently used options | A collapsible hierarchy preserves ancestor context and navigates to the actual favorited item. |
| **Data portability** | Avoid losing valuable personal collections | A portable `.randomitas` backup/import flow preserves nested items, images, hidden states and eligible favorites. |
| **Sharing** | Reuse collections with another person | File-based sharing exports selected branches; hidden content requires explicit opt-in and private favorites are excluded. |
| **Visual performance** | Keep large, image-rich collections usable | Reference-based image loading, thumbnails and lazy gallery cells reduce eager image payload retention. |
| **Item notes (1.1)** | Preserve context beyond an item's title | Optional notes can be edited, shown on the winning result and carried through copies and portable archives; a versioned Core Data model supports existing libraries. |
| **Optional hosted links / Plus** | Explore later distribution and advanced tools | Client, Worker and purchase preparation exist, but default-off configuration and incomplete production verification mean **neither is claimed as a live service or paid feature**. |

### Decision 1 — Randomize first, animate second

The roulette implementation prepares a snapshot of eligible visible candidates and chooses the winner before the animation starts. The wheel then rotates to the already-selected result.

Why this matters:

- The visual experience must not silently change the selection rule.
- The winner and the displayed wheel remain consistent.
- Cancellation should not record a decision that the user never saw.
- Reduce Motion can bypass the animation.
- A wheel with many candidates avoids building thousands of image-backed UI sectors.

The source uses reservoir sampling for the prepared visible candidates. That is an implementation technique supporting **equal chance among eligible items**, not a claim that the product's randomness was statistically audited in production.

### Decision 2 — Make backup and import additive, not destructive

A saved collection is valuable only if the user can trust it. The audited archive workflow:

1. Exports a portable, versioned binary-property-list file.
2. Includes nested items and referenced images; a backup also includes eligible favorites.
3. Validates format, size, item count, tree depth, duplicate identifiers and image integrity.
4. Shows a preview before import.
5. Adds independent copies with new IDs; a name conflict at the root becomes a suffixed name instead of overwriting existing content.
6. Uses a database transaction for imported records and rolls back on failure, with image cleanup.

The audited limits are **200 MiB, 50,000 items and 64 levels**. Version 1.1 archive nodes also carry optional notes. The normal move/copy workflow has a separate **partial-write risk** when a confirmed replacement performs multiple writes; that risk is not the same as the transactional archive importer. These are defensive bounds in the code, not tested production scale guarantees.

For **sharing**, hidden branches are omitted by default, favorites are excluded and hidden content requires explicit opt-in. The distinction between **backup** and **share** is intentional: preserving one's own state is different from exposing a selection to someone else.

### Decision 3 — Add decision context without breaking existing data

Version 1.1 adds optional **item notes**. The audited implementation limits input to **280 characters and 4,096 UTF-8 bytes**, displays saved notes in the result and preserves them through move/copy and portable archives. It includes a new Core Data model version and compatibility test source for older stores and archive nodes. This is a functional product change: the selected option can carry actionable context, not just a label.

### Decision 4 — Optimize the right part of the image pipeline

A September 2026 internal performance note records a controlled **iPhone 16 simulator, iOS 26, Release-build** comparison using image-rich fixtures:

| Isolated collection load | Baseline | Optimized |
| --- | ---: | ---: |
| 100 items | 11.46 ms | 2.50 ms |
| 1,000 items | 112.39 ms | 31.46 ms |

The same note records that the retained image payload represented by 1,000 folder models changed from **259,284,000 bytes** to **64,890 bytes** of references. It also reports **34 unit/integration tests passed** in that specific image-pipeline validation.

**Limitations:** these are recorded simulator harness results, not full-app launch time, scroll FPS, total process memory or live-user performance. The `.xcresult` paths in the note were temporary local paths and were not independently reopened for this portfolio audit. The note also reports some warm-load and single-item operations that were **not faster** after optimization. The benefit was avoiding eager image retention and moving image work off the UI thread, not improving every operation.

## 4. Core user journeys

### Journey A — Create and reuse a decision set

```text
Open app → open/create collection → add item
  → validate name and sibling conflict
  → optionally add image / note / favorite
  → persist to Core Data
  → return to collection later
```

**Alternative paths:** empty or duplicate name; permission denied for camera/photos; interrupted image save; editing or deleting an item that is referenced by favorites/history.

### Journey B — Randomize a valid option

```text
Open a collection → calculate eligible visible children
  → no candidates? show empty state
  → candidates? select winner
  → classic result OR roulette animation
  → reveal result → record recent history
```

**Alternative paths:** current branch or ancestor hidden; one eligible item; cancellation during roulette; Reduce Motion; very large visible set; item removed before a history entry is revisited.

### Journey C — Share or restore a collection

```text
Choose backup or selected branches
  → inspect hidden-content option
  → generate portable file
  → export through iOS Share Sheet
  → recipient opens file
  → validate and preview contents
  → import as independent copies
```

**Alternative paths:** invalid archive, missing or tampered image, unsupported version, too many items, depth limit, duplicate root names, failed Core Data save. An optional server-link pilot exists in source only and is **not presented as deployed**.

## 5. Requirements, acceptance criteria and QA

I reconciled the historical PRD, the December 1.1 source audit and the App Store listing into **nine retrospective functional requirements**. The QA document maps them to **14 scenarios**; proposed scenarios are not automatically passed tests.

| Requirement | Focus | QA |
| --- | --- | --- |
| **FR-01** | Nested item creation, editing and name validation | QA-01 |
| **FR-02** | Hidden ancestry and draw eligibility | QA-02 / QA-03 |
| **FR-03** | Classic/roulette result lifecycle and 24-hour history | QA-04 / QA-05 / QA-13 |
| **FR-04** | Favorites, search and presentation preferences | QA-06 |
| **FR-05** | Batch actions and safe move/copy constraints | QA-07 / QA-08 |
| **FR-06** | Image persistence and loading | QA-09 / QA-13 |
| **FR-07** | File sharing, backup and additive import | QA-10 / QA-11 |
| **FR-08** | Optional notes and legacy-data compatibility | QA-12 |
| **FR-09** | Default-off optional services and feature activation | QA-14 |

**Full artifacts:** [Requirements](docs/REQUIREMENTS.md) · [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md) · [QA traceability](docs/QA_TRACEABILITY.md).

## 6. QA and delivery evidence

The private source contains Swift Testing and UI-test cases for hierarchy/path handling, favorites, selection mode, archives, item-note compatibility, image loading and roulette state. Synthetic 1,000/10,000-item fixtures are **not** user counts.

The December audit found an isolated **iPad simulator smoke log reporting 1 passed / 0 failed** for a note-editor/rotation case, and executed **6 mocked Worker tests**; neither proves a complete app regression pass or deployed sharing service. The September image-pipeline note reports **34 passing tests** for its isolated run, with raw result bundles unavailable for independent reopening. The **current full app suite was not verified as executed**. All 14 scenarios remain a traceability/regression plan with evidence labels, not 14 claimed passes.

A future release-evidence pass should link the App Store 1.1 signed build to its exact source SHA and preserve device acceptance results.

## 7. Outcomes and lessons

### Demonstrated

- Independently created and published an iOS utility product.
- Turned a recurring decision problem into a reusable, offline-first workflow.
- Managed nontrivial business rules around visibility, favorites, hierarchy, move/copy and history.
- Iterated from the 1.0 core loop to a published 1.1 release advertising roulette, portable collection files, optional notes and UI refinements.
- Expanded the source implementation with visual choice presentation, portability, data compatibility and non-destructive archive import safeguards.
- Connected requirements, edge cases, code-level evidence and a regression plan.
- Documented a controlled image-loading optimization with specific test conditions and limitations.

### Not claimed

- Measured user retention, activation, engagement or revenue.
- Validated personas or formal stakeholder interviews.
- A deployed public link-sharing backend.
- That every code-level refinement or optional service was included in the signed 1.1 build; the exact binary-to-commit mapping remains unverified.
- Full-suite test execution or production performance results without corresponding evidence.
- Management of an engineering team or formal corporate Product Owner title.

### What I learned

**Simple interfaces can require careful functional rules.** A random result is only trustworthy when hidden ancestors, current scope and state changes are handled consistently. **Data portability is a product feature, not just an export button.** Preview, conflict handling and rollback protect user trust. **Visual delight should not compromise correctness.** The roulette displays an already-selected winner and records it only when revealed. **A published release and an audited source snapshot are different evidence.** The App Store notes corroborate the major 1.1 features, but a signed build-to-commit mapping remains the strongest release provenance.

## 8. Professional relevance

- **Business / Functional Analysis:** requirements, rule precedence, states, workflows and acceptance criteria.
- **Product Ownership:** MVP scope, feature evolution, trade-offs and user-value framing.
- **Product Operations:** local-data integrity, recovery paths, portability and quality controls.
- **Product Delivery:** release iteration, regression planning, source traceability and evidence boundaries.

These are capabilities demonstrated through **independent product ownership and hands-on delivery**, not invented corporate job titles.

---

### Evidence and links

- [Randomitas on the App Store](https://apps.apple.com/ar/app/randomitas/id6761005880)
- [Historical 1.0 PRD](README.md)
- [PRD review](docs/PRD_REVIEW.md)
- [CV-ready evidence](docs/CV_EVIDENCE.md)
- [Retrospective requirements](docs/REQUIREMENTS.md)
- [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md)
- [QA traceability](docs/QA_TRACEABILITY.md)

**Source basis:** historical public PRD; private source snapshot `aastorl/Randomitas` at `19a544d` (8 December 2026), including `RandomitasArchive.swift`, `ArchiveImporter.swift`, `ShuffleVisualStyle.swift`, `ShuffleResultSheet.swift`, `ItemNoteField.swift`, `SharedLinksService.swift` and test source; internal `docs/image-performance-2026-09-15.md`. The private source and unpublished artifacts are not exposed here.
