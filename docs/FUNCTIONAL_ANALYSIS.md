# Randomitas — Functional Analysis

**Scope:** Historical 1.0 PRD plus later private source snapshot at `543bf26` (27 October 2026). Retrospective analysis, not a contemporaneous sign-off.  
[Case study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS.md) · [QA traceability](QA_TRACEABILITY.md)

## 1. Actors and systems

| Actor/system | Responsibility |
| --- | --- |
| Decision maker | Creates reusable options, sets visibility, selects an outcome |
| Organizer | Maintains hierarchy, favorites, images, sort/view preferences and batch actions |
| Sender | Creates a portable backup or shares selected branches |
| Recipient | Previews and imports a portable collection without overwriting existing data |
| iOS application | Validates operations, renders results, handles accessibility and error states |
| Core Data / filesystem | Persists tree, favorites, history and images locally |
| Optional link-sharing prototype | Code exists for remote expiring links; **not deployed/enabled** in reviewed repository |

## 2. Workflow A — Build and maintain a collection

```mermaid
flowchart TD
    Open[Open Randomitas] --> Level[Root or nested collection]
    Level --> Create[Create item]
    Create --> Name{Valid nonempty unique sibling name?}
    Name -->|No| Explain[Explain validation problem]
    Explain --> Create
    Name -->|Yes| Image[Optional image or favorite]
    Image --> Save[Persist tree and metadata]
    Save --> Level
    Level --> Organize[Edit / hide / move / copy / batch]
    Organize --> Rules{Operation valid?}
    Rules -->|No| Reject[Show conflict / protected state]
    Rules -->|Yes| Save
```

**Primary behavior**

- A reusable `FolderDetailView` supports root and nested levels.
- The tree is stored in Core Data with parent/child relationships.
- Optional images are stored in Application Support and referenced from the model.
- List, Grid and Gallery presentations share the same underlying items.
- Sort and view preferences are scoped to each folder via UserDefaults.
- Batch add, multi-select and batch actions reduce repetitive management steps.

**Edge cases**

- Blank name, duplicate sibling name, image picker cancellation or permission denial.
- A path changes after moving/deleting a node; resolve stable identity by UUID.
- Move into oneself/descendant would create a cycle; reject.
- Destination-name conflict needs confirmation for move/copy; archive import instead suffixes root names.
- A hidden ancestor prevents certain child operations and randomization.

## 3. Workflow B — Randomize an eligible choice

```mermaid
flowchart TD
    Level[Current visible level] --> Eligible[Build eligible direct children]
    Eligible --> Empty{Any eligible?}
    Empty -->|No| State[Explain empty / hidden-only state]
    Empty -->|Yes| Pick[Select one winner]
    Pick --> Style{Visual preference}
    Style -->|Classic| Result[Show result]
    Style -->|Roulette| Motion{Reduce Motion or one candidate?}
    Motion -->|Yes| Result
    Motion -->|No| Spin[Animate wheel toward preselected winner]
    Spin --> Reveal{Revealed?}
    Reveal -->|Cancel| Cancel[Close without unseen history]
    Reveal -->|Yes| Result
    Result --> History[Record valid recent result]
```

**Eligibility**

- Main UI selects among the current level's visible children.
- Hidden items and descendants of hidden parents are excluded.
- Zero eligible candidates returns an empty state; no result is fabricated.
- A recursive helper exists in the source but is not the primary UI behavior.

**Visual decision logic**

- Later source has Classic and Roulette preferences per folder.
- `PreparedShuffle.prepare` uses reservoir sampling to select a winner from eligible children while preparing optional visual candidates.
- The wheel's final rotation is computed to stop on the already-chosen winner; animation is **presentation, not a second selection**.
- A cancelled wheel cannot reveal afterward or record a result not shown.
- Reduce Motion and single-candidate cases bypass the spin.
- For more than 10 candidates, the wheel uses a Canvas rather than image sectors for every item.

**History**

- Result records include item UUID, name, path context and timestamp.
- The history retention rule is **24 hours**.
- Entries are checked for a still-valid item/path before display.

## 4. Workflow C — Favorites and hidden state

```text
Mark favorite → check current item and ancestors are visible
  → save favorite by stable item UUID
  → show in Favorites hierarchy
  → navigate to item's resolved current path

Hide parent → hide entire branch by context
  → remove favorites for parent and descendants
  → prevent hidden descendants from winning
  → restore visibility later if desired
```

The audited later Favorites UI uses collapsible ancestor rows so users can locate a deeply nested favorite without losing context. Favorited items navigate; non-favorite ancestors act as structure.

**Risk:** if paths are stored as array indices and a collection is reordered, a stale index may lead to the wrong item. The source compensates with UUID-based resolution for favorites and validation for history. Regression checks should exercise reorder, move and delete.

## 5. Workflow D — Portable backup, share and import

```mermaid
flowchart TD
    Start[Backup all or share selected branches] --> Scope[Determine scope and hidden inclusion]
    Scope --> Archive[Build versioned archive with referenced images]
    Archive --> Validate{Archive valid?}
    Validate -->|No| Error[Stop and explain]
    Validate -->|Yes| File[Export .randomitas file via Share Sheet]
    File --> Receiver[Recipient opens file]
    Receiver --> Check[Validate size, format, IDs, images and depth]
    Check -->|Invalid| Error
    Check -->|Valid| Preview[Preview content and name collisions]
    Preview --> Confirm{Confirm additive import?}
    Confirm -->|No| Stop[Leave library unchanged]
    Confirm -->|Yes| Transaction[Create new IDs and save transaction]
    Transaction -->|Success| Added[Show imported count]
    Transaction -->|Failure| Rollback[Rollback DB and clean imported images]
```

**Backup:** includes full tree, images, hidden state and eligible favorites.  
**Shared file:** selected branches, favorites excluded and hidden content omitted unless the sender explicitly opts in.

**Validation constraints in source**

- Format identifier `Randomitas`, archive version 1.
- Maximum **200 MiB**, **50,000 items** and **64 levels**.
- No duplicate item UUIDs or blank names.
- Every referenced image must be present, hash-matched and decodable within image dimension bounds.
- Existing root names are preserved; imported duplicates receive a suffix and **new UUIDs**.
- Database import is transactional; failed saves trigger rollback and image cleanup.

**Optional link mode:** the repository contains client/Worker code for expiring HTTPS links, with a 50 MiB upload cap and seven-day expiry design. Its README explicitly states **not deployed or enabled**. Treat this as a prepared prototype, not an available user journey.

## 6. State and persistence map

| Data | Storage | Integrity rule |
| --- | --- | --- |
| Nested item tree | Core Data `FolderEntity` | Parent/child relationship; IDs stable across edits |
| Favorites | Core Data `FolderFavoritesEntity` | Visible and resolvable items only |
| Recent decisions | Core Data `HistoryEntity` | 24-hour expiry and reference validation |
| Images | Application Support via `ImageStore` | Referenced by stored image key; thumbnail loading on demand |
| Sort, view, shuffle style | UserDefaults per folder/root | Invalid style falls back to Classic |
| Current search/selection/sheets | Ephemeral SwiftUI state | Not assumed persistent |
| Export files | Temporary export folder | Cleanup of old exports; user must save backups externally |

**Architecture:** `RandomitasViewModel` orchestrates `FolderRepository`, `FolderOperationsService`, `FavoritesService`, `HiddenFoldersService`, `HistoryService`, `ImageStore` and archive services. The UI uses `NavigationStack` with numeric paths; UUID-based lookups protect long-lived references.

## 7. Source-level performance and test evidence

The repository includes `docs/image-performance-2026-09-15.md`, recording controlled simulator measurements for collection loading:

| Items | Baseline | Optimized |
| --- | ---: | ---: |
| 100 | 11.46 ms | 2.50 ms |
| 1,000 | 112.39 ms | 31.46 ms |

This measures **isolated collection loading** with deterministic image fixtures on an iPhone 16 simulator (iOS 26), not app startup, UI frame rate or real-user behavior. The same note reports 34 passing tests for the image optimization run, but its temporary `.xcresult` artifacts were not reopened in this portfolio audit.

## 8. Suggested regression priorities

- **P0:** collection persistence, hidden eligibility, favorites integrity, move/copy cycles, backup import safety and history correctness.
- **P1:** visual styles, Reduce Motion, image thumbnails, search and view/sort preferences.
- **Separate prototype:** remote share links, requiring deployment, billing/security and two-device testing before any release claim.

See [QA traceability](QA_TRACEABILITY.md) for scenario IDs and release evidence.
