# MediKristal 2.9 — governed corpus bridges and local demonstration

**Release checkpoint: 17 December 2026.** Software 2.9.0; business API v1 contract 0.2.0; architecture reference 3.0 is the final-system design, not a clinical qualification. The Studio remains simulation-only for episodes.

## What changed since 2.2

| Software | Capability |
| --- | --- |
| 2.5 | Knowledge Studio, versioned synthetic corpus, reference lookup and operations |
| 2.6 | Verified local semantic projection, native v11 candidate export |
| 2.7 | Real Kristal Authoring Kit handoff and native state reading, reference review |
| 2.8 | Integrated demo, bilingual fixture lexicon, synthetic engineering release lifecycle |
| 2.9 | Corpus inventory, SHA-256 duplicate detection, exhaustive preparation and five automated native corpus bridges, status and source attribution lookup |

## Local installation

The 2.9 package is `MediKristal-2.9.0-Corpus-Bridges.zip`. It contains the application, not a copy of medical databases. Follow the release-specific PowerShell 7 installation block and verify its ZIP hash before extracting. Existing 2.5–2.8 installations, the original index and the projection are not overwritten.

Known installation:

| Item | Path |
| --- | --- |
| Application | `C:\Users\rejea\Documents\MediKristal-2.9` |
| Source index | `C:\mycode\Kristal\MediKristal\MediKristal-Donnees\index-public\5cb776776b58b7ca56019862e4bbf10ffc9291acae1185c7b71c76904456e247.sqlite3` |
| Projection | `C:\Users\rejea\Documents\MediKristal-2.6\.local\reference-projection.sqlite` |
| Local bridge area | `.local/corpus-bridges` under the installed application |
| Studio | `http://127.0.0.1:8010/studio` |

The importer uses the existing pinned index/projection and local tool checkouts: Authoring Kit 4.0.0-draft.4, Framework 11.0.0-draft.4, Integration Pack 0.3.0-alpha.1. It automatically processes the five corpora and preserves successful receipts for retry. Massive qualification can require considerable time and disk space.

## Observed validation

- 132 application tests passed; 289 documentary controls passed; source package integrity passed; six HTTP smoke checks passed.
- Windows installation integrity confirmed in the owner's terminal. Scan covered 6,971,724 records and verified 1,526,958 semantic occurrences.
- Five native bridges completed according to the owner's checkpoint, with the first four explicitly displayed as `native_build_verified` and RxNorm subsequently declared complete by the owner.
- The independent 2.9 diagnostic can verify final local proof files without repeating the import. See [native bridges](Corpus-Bridges-and-Native-Qualification).

A terminal or owner status is not a substitute for a native receipt; the final RxNorm receipt has not been supplied to the documentation update. The sources are medical references only; no real patient data, medical inference, clinical admission, native activation, redistribution or partnership certification is established.

[Home](Home) · [Corpus bridges](Corpus-Bridges-and-Native-Qualification) · [Historical 2.2 release](Release-2.2-and-Windows)

### Independent release gate (LevelUpDiag 1.3.0)

A fresh diagnostic on the extracted 2.9 ZIP passed application, unified episode, contract, migration and regeneration checks. The full release is not qualified: the local medical workspaces are absent from the ZIP (MK45 BLOCKED as expected), a qualified wheel and checksum are absent (MK50 FAIL), and coverage remeasurement was 87.18%, below the existing 90% minimum (MK70 FAIL). These are engineering delivery gates, not medical validity. The owner can run the separate local corpus campaign to verify all real receipts.
