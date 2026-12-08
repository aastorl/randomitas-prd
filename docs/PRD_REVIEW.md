# Randomitas — PRD Review (1.0 → 1.1)

**Purpose:** Reconcile the historical product specification with the independently audited December 2026 implementation and the public 1.1 release. This is retrospective analysis, not a contemporaneous PRD sign-off.

[Historical 1.0 PRD](../README.md) · [Case Study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS.md) · [Functional Analysis](FUNCTIONAL_ANALYSIS.md) · [QA Traceability](QA_TRACEABILITY.md)

## 1. Original-document provenance

The original public specification is preserved **below the portfolio introduction in the root [README](../README.md)**, under the heading **“Randomitas - Product Requirements Document”**. It describes the 1.0 problem, target-audience hypotheses, core decision journey, requirements, non-functional goals, success metrics, assumptions, risks and future opportunities.

Codex's **local** December audit did not locate an original PRD in its accessible Randomitas application working tree, reachable Git history or nearby project folders. That search limitation does **not** mean no PRD exists: the dedicated public `aastorl/randomitas-prd` repository already contained this historical document. It has been preserved, not silently replaced or backdated.

Other source evidence includes the historical `Randomitas-DeepDive.md` and interview notes, the private app repository, `docs/image-performance-2026-09-15.md`, `docs/RandomitasPlus.md`, `sharing-service/README.md`, and the [Spanish App Store listing](https://apps.apple.com/es/app/randomitas/id6761005880).

## 2. Scope reconciliation

| Original PRD / early product | Audited 1.1 behavior and documentation need | Requirement |
| --- | --- | --- |
| Reusable lists and nested items | Specify nonempty/case-insensitive sibling name validation, UUID identity, move/copy cycle prevention and destination conflicts. | FR-01, FR-05 |
| Random draw from current screen | Clarify eligible **direct** children, hidden ancestry, empty pools, classic vs roulette history timing and cancellation. | FR-02, FR-03 |
| Favorites and hidden items | Specify removal of descendant favorites on hiding and UUID-based navigation after tree changes. | FR-02, FR-04 |
| Search, sort and view modes | Global search uses case-insensitive name-prefix matching and can surface hidden items; view/sort preferences are per collection and do not change the draw pool. | FR-04 |
| Images and local history | Specify image references, thumbnail/legacy handling, 24-hour history cleanup and valid-item resolution. | FR-03, FR-06 |
| Batch management | Record that batch additions save individually; ordinary move/copy replacement can have **partial-write risk**, unlike transactional archive import. | FR-05 |
| Offline local MVP | 1.1 introduces portable backups and selected-branch sharing with preview, hidden-content opt-in and additive import. Archives have size/count/depth limits. | FR-07 |
| No notes in original data model | 1.1 introduces optional notes, a versioned Core Data model, result display and legacy-data compatibility. | FR-08 |
| Future advanced features | Hosted links and Plus/StoreKit preparation exist but are **default-off**, with real deployment/entitlement verification outstanding. | FR-09 |

## 3. Release evidence

- The Spanish App Store lists **1.0 (27 March 2026)** and **1.1 (8 December 2026)**, advertising roulette, file sharing, backup export/import, item notes and UI refinements.
- The private source at `19a544d` (8 December 2026) prepares **1.1/build 2** and adds the notes-enabled Core Data model and compatibility test source.
- The exact signed App Store binary-to-commit mapping remains **unverified**. Source code is not by itself proof of a feature being active in production.
- A separate optional hosted-sharing Worker and Plus preparation should **not** be presented as deployed or commercially active.

## 4. Recommendations for future PRD maintenance

1. Preserve the 1.0 PRD as a historical scope document; do not rewrite its original assumptions into later facts.
2. Maintain [FR-01–FR-09 and AC-01a–AC-09b](REQUIREMENTS.md) as the current retrospective functional baseline, with [QA-01–QA-14](QA_TRACEABILITY.md) as the traceability map.
3. For each future change, record its user need, rule interactions, alternatives, acceptance criteria, release target, source reference and actual test status.
4. Prioritize a transactional or recoverable ordinary move/copy replacement workflow and consistent conflict handling across edit/move/import.
5. Link a future signed build, release notes, source SHA and executed regression evidence in a dedicated release record.
6. Treat KPI targets in the original PRD as **proposals**, not measured acquisition, retention or commercial results.

**Evidence boundary:** No verified user interviews, business KPIs, full-suite 1.1 execution, live hosted links or active Plus purchases are claimed here.
