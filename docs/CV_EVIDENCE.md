# Randomitas — CV-ready Evidence

**Independent Product Creator & Developer | Randomitas (iOS)**  
[Case study](../CASE_STUDY.md) · [Requirements](REQUIREMENTS.md) · [Functional Analysis](FUNCTIONAL_ANALYSIS.md) · [QA Traceability](QA_TRACEABILITY.md) · [App Store](https://apps.apple.com/es/app/randomitas/id6761005880)

Select **one or two** bullets per role in a one-page CV. Use the linked portfolio for technical detail, reconstructed requirements and evidence limitations.

## Business Analyst / Functional Analyst

- Analyzed nested collection workflows and translated hidden-item eligibility, favorites and decision-history rules into **retrospective functional requirements and acceptance criteria**. **Evidence:** FR-01–FR-04; QA-01–QA-06.
- Mapped how hiding a parent changes descendant eligibility, favorites and sharing, including negative paths and recovery states. **Evidence:** FR-02, FR-07; QA-02, QA-03, QA-10.
- Documented archive preview, name conflicts and additive import with validation and rollback criteria. **Evidence:** FR-07; QA-10, QA-11; `ArchiveImporter.swift`.

## Product Owner / Product Manager

- Independently created and published Randomitas, an iPhone/iPad product for reusable decision collections and eligible random selection. **Evidence:** App Store 1.0/1.1 history; case study.
- Iterated from the original offline collection-and-draw workflow to a **1.1 release** advertising roulette, item notes, file sharing and backup/import. **Evidence:** App Store 1.1 notes; source commits `8990e39`, `543bf26`, `19a544d`.
- Prioritized data integrity, accessibility and release validation in a **retrospective follow-up backlog**. **Evidence:** Functional Analysis, Proposed Backlog. Do not describe this as historical Jira planning.

## Product Operations Analyst

- Designed and documented distinct backup and sharing rules, including hidden-content defaults, favorites handling, import preview and conflict visibility. **Evidence:** FR-07; QA-10, QA-11.
- Built requirements-to-test traceability across **nine functional requirements and 14 QA scenarios**, explicitly separating test source, observed runs and proposed UAT. **Evidence:** Requirements and QA Traceability.
- Defined release-readiness checks for compatibility, device behavior and optional-service activation without claiming unverified execution. **Evidence:** QA Traceability release checklist.

## Product Delivery / Workflow Coordinator

- Independently delivered a published iOS product and a 1.1 iteration expanding its decision, data-portability and result-context workflows. **Evidence:** App Store version history; case study.
- Implemented a notes-enabled data model with compatibility test source for existing stores and older archives. **Evidence:** `ItemNoteTests.swift`; FR-08; QA-12.
- Added regression test source covering roulette cancellation, invalid imports, failed writes and image retention; documented evidence limits. **Evidence:** `ShuffleVisualTests.swift`, `ArchiveTests.swift`, `ImagePipelineTests.swift`; QA Traceability.

## LinkedIn project description

I created Randomitas, an iPhone and iPad app for organizing reusable choices and making recurring decisions. Its nested collections, hidden-item rules and random draws make it easy to revisit a decision set without starting over. Version 1.1 added roulette results, item notes and portable collection files. My work spans product scope, workflow and business-rule design, implementation, regression-test source and App Store delivery. I documented the requirements, evidence and follow-up priorities as a product and functional analysis case study.

## Claim boundaries

**Supported:** independent product delivery, 1.0/1.1 public release history, observed implementation, requirements/QA documentation and narrow recorded test evidence.

**Not supported:** measured adoption, retention, revenue, user research, formal team management, stakeholder workshops, a deployed hosted-sharing backend, active Plus billing, full-suite 1.1 pass or a signed-build-to-commit mapping.

The CV should emphasize the **user problem, scope decisions, workflows and delivered functionality**. Keep exact code paths, simulator performance methodology, test-evidence distinctions and unresolved risks in the portfolio.
