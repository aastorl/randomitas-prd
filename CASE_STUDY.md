# Randomitas — Product Case Study

**From recurring decision fatigue to a reusable, offline-first decision tool.**

**Role:** Independent product creator and iOS developer — product scope, workflow design, implementation, functional validation and release iteration  
**Platform:** iOS, Swift, SwiftUI, Core Data  
**App:** [Randomitas on the App Store](https://apps.apple.com/ar/app/randomitas/id6761005880)  
**Evidence:** [Historical 1.0 PRD](README.md) · [Retrospective requirements](docs/REQUIREMENTS.md) · [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md) · [QA traceability](docs/QA_TRACEABILITY.md)

> **Evidence boundary (December 2026).** Randomitas is a published iOS product; its creator confirmed that **version 1.1 is now available on the App Store**. The private GitHub snapshot independently reviewed for this portfolio ends at commit `543bf26` (27 October 2026), and its Xcode project still declares `MARKETING_VERSION = 1.0`. It includes work added after the original 1.0 baseline, but the **exact source revision and feature set shipped in 1.1 were not reconciled against an App Store build**. Accordingly, later capabilities below are identified as **observed in the audited source**, not automatically attributed to the released 1.1 build. The requirements are retrospective; no user research or business KPIs are invented.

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
  → Add named options (including nested groups)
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

## 3. Product evolution visible after the 1.0 baseline

The audited repository records additional work through September–October 2026. These are **source-observed changes**, not a verified list of 1.1 release notes.

| Area | Original product need | Observed evolution and trade-off |
| --- | --- | --- |
| **Decision feedback** | Get a fast, legible result | Classic and roulette visual styles. A winner is selected **before** the wheel animates, so animation presents rather than changes the decision. |
| **Favorites navigation** | Revisit frequently used options | A collapsible hierarchy preserves ancestor context and navigates to the actual favorited item. |
| **Data portability** | Avoid losing valuable personal collections | A portable `.randomitas` backup/import flow preserves nested items, images, hidden states and eligible favorites. |
| **Sharing** | Reuse collections with another person | File-based sharing exports selected branches; hidden content requires explicit opt-in and private favorites are excluded. |
| **Visual performance** | Keep large, image-rich collections usable | Reference-based image loading, thumbnails and lazy gallery cells reduce eager image payload retention. |
| **Optional link sharing** | Make collection transfer easier | Client and service code exist for expiring links, but the repository explicitly says this service is **not deployed or enabled**. It is **not claimed as a live feature**. |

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

The audited limits are **200 MiB, 50,000 items and 64 levels**. These are defensive bounds in the code, not tested production scale guarantees.

For **sharing**, hidden branches are omitted by default, favorites are excluded and hidden content requires explicit opt-in. The distinction between **backup** and **share** is intentional: preserving one's own state is different from exposing a selection to someone else.

### Decision 3 — Optimize the right part of the image pipeline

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
  → optionally add image / favorite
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

I translated the historical PRD and audited later source into **seven retrospective functional requirements**. They connect the user's goal to observable behavior and validation scenarios.

| Requirement | Representative acceptance condition | QA reference |
| --- | --- | --- |
| **FR-01 — Collection management** | Valid item persists; empty/duplicate sibling names are rejected | QA-01 / QA-02 |
| **FR-02 — Eligibility and randomization** | Only visible eligible children participate; empty scope does not produce a result | QA-03 / QA-04 |
| **FR-03 — Favorites, hidden and navigation** | Hiding a parent removes branch favorites; valid favorites resolve to their current path | QA-05 / QA-06 |
| **FR-04 — Persistence and history** | Content survives relaunch; recent valid results remain accessible within 24 hours | QA-07 |
| **FR-05 — Organization and batch operations** | Move/copy respects hierarchy, cycle prevention and destination-name conflicts | QA-08 |
| **FR-06 — Portable backup and sharing** | Valid archive previews and imports additively; corrupt archives do not modify the library | QA-09 / QA-10 |
| **FR-07 — Presentation and image resilience** | Classic/roulette show the same preselected winner; image-rich collections avoid eager payload loading | QA-11 / QA-12 |

**Full artifacts:** [Requirements](docs/REQUIREMENTS.md) · [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md) · [QA traceability](docs/QA_TRACEABILITY.md).

## 6. QA and delivery evidence

The private source contains unit tests, Swift Testing suites and UI-test source for hierarchy/path handling, favorites, selection mode, batch addition, archive round-trips, image pipeline and roulette state. Some tests exercise 1,000 or 10,000 synthetic items; those are **test fixture sizes**, not production user counts.

The September image-pipeline note records 34 passing tests for its isolated validation. The **full current suite was not executed as part of this portfolio audit**, and no complete App Store/TestFlight release evidence was linked to the October source snapshot. Accordingly, the 12-scenario QA matrix is a **traceability and regression plan**, not a declaration that all 12 passed.

The product's public release and owner-confirmed 1.1 availability demonstrate iteration and delivery. A future release-evidence pass should reconcile the shipped Xcode version/build with a commit SHA, capture the 1.1 release notes and confirm which later features were included.

## 7. Outcomes and lessons

### Demonstrated

- Independently created and published an iOS utility product.
- Turned a recurring decision problem into a reusable, offline-first workflow.
- Managed nontrivial business rules around visibility, favorites, hierarchy, move/copy and history.
- Expanded the source implementation with visual choice presentation, portability and non-destructive import safeguards.
- Connected requirements, edge cases, code-level evidence and a regression plan.
- Documented a controlled image-loading optimization with specific test conditions and limitations.

### Not claimed

- Measured user retention, activation, engagement or revenue.
- Validated personas or formal stakeholder interviews.
- A deployed public link-sharing backend.
- That every October source feature shipped in version 1.1.
- Full-suite test execution or production performance results without corresponding evidence.
- Management of an engineering team or formal corporate Product Owner title.

### What I learned

**Simple interfaces can require careful functional rules.** A random result is only trustworthy when hidden ancestors, current scope and state changes are handled consistently. **Data portability is a product feature, not just an export button.** Preview, conflict handling and rollback protect user trust. **Visual delight should not compromise correctness.** The roulette displays an already-selected winner and records it only when revealed. **A published release and an audited source snapshot are different evidence.** Both matter, but they must be reconciled before making exact release claims.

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
- [Retrospective requirements](docs/REQUIREMENTS.md)
- [Functional analysis](docs/FUNCTIONAL_ANALYSIS.md)
- [QA traceability](docs/QA_TRACEABILITY.md)

**Source basis:** historical public PRD; private source snapshot `aastorl/Randomitas` at `543bf26` (27 October 2026), including `RandomitasArchive.swift`, `ArchiveImporter.swift`, `ShuffleVisualStyle.swift`, `ShuffleResultSheet.swift`, `SharedLinksService.swift` and test source; internal `docs/image-performance-2026-09-15.md`. The private source and unpublished artifacts are not exposed here.
