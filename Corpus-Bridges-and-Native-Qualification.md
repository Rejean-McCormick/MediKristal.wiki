# Corpus inventory and native Kristal bridges

**Current software: MediKristal 2.9.0, 17 December 2026.**

MediKristal reads the pinned medical reference index and existing 2.6 projection without modifying them. It inventories documented source families, validates receipt-shaped raw files and recognized loose copies in configured roots, groups exactly identical bytes by SHA-256, and prepares every supported corpus in a single automated campaign. New source editions, unrecognized copies and unsupported profiles must not be silently admitted.

## Data and authority boundaries

```mermaid
flowchart TD
    R[Local source files and acquisition receipts] --> I[Inventory and SHA-256 deduplication]
    X[Immutable reference index] --> V[Verify source rows and projected occurrences]
    P[Existing derived projection] --> V
    I --> V
    V --> C[Five source-specialized candidate bridges]
    C --> A[Kristal Authoring Kit / medi-connaissances ARK-15]
    A --> Q[Native v9 builds and v11 structural qualification]
    Q --> S[Studio / independent read-only receipt checks]
    Q -. separate admission and review .-> G[Possible future governed admission]
```

The six logical artifacts per workspace are identity registry, semantic graph, external crosswalk, dictionary catalog, source identity attributions and source record sets. Identity namespaces are source- and index-version-specific. The same code observed in multiple corpora is not a proven intersource equivalence. Medical dictionary layers and crosswalks for these reference workspaces are not admitted. Labels, attributes and unsupported relation shapes remain exact source references; no artificial clinical assertions are manufactured.

## Full indexed source coverage

| Source | Rows | Projected occurrences | Contextual identities | Windows campaign status |
| --- | ---: | ---: | ---: | --- |
| CIM-11 | 74,248 | 73,935 | 42,939 | native_build_verified (terminal) |
| DPD / BDPP | 354,638 | 354,638 | 120,922 | native_build_verified (terminal) |
| HPO | 307,133 | 311,087 | 33,362 | native_build_verified (terminal) |
| Orphadata | 8,714 | 233,328 | 13,115 | native_build_verified (terminal) |
| RxNorm (prescribable subset) | 6,226,991 | 553,970 | 82,773 | completed (owner declaration; receipt to inspect) |
| Total | 6,971,724 | 1,526,958 | 293,111 | 5/5 reported complete |

Counts represent different things: rows, source relationship occurrences and source-context identities, not unique medical concepts or independent clinical evidence. The raw index is 2,397,794,304 bytes with SHA-256 `09bebea04d8da9e192a1f03ec64da17e3a93900a557ac7ba9795330d3d9b90e0`.

All source rows have an explicit disposition: 1,297,797 rows with projected relationships, 906 source terms without projected relation, 247,388 source lexical records, 2,040,972 other source relationship records, and 3,384,661 source attribute records. Source row sets preserve references, counts and digests; not all rows become graph assertions.

### Inventory beyond these five

The 19-family catalog includes the five active profiles plus LOINC, CCDD, pCLOCD, SNOMED CT CA, complete RxNorm, ICD-10-CA, CCI, UMLS, Monarch, recommendations, studies, MIMIC, AccessGUDID and UCUM. Presence does not establish licensing or parser qualification. A found but unsupported family is inventoried, not promoted. The engineering snapshot contained 11 indexed source files and four verified raw payloads; local Windows inventory may differ and should be read from its own inventory report.

## Operational evidence and status

- 2.9 source: `scripts/bridge_medical_corpora.py`, `README_2.9.md`, `docs/ETAT_QUALIFICATION.md`, `preuves-2.9/campaign-observation.json`.
- Local outputs: `inventory.json`, `status.json`, `prepared/preparation.json`, `identity-lookup.sqlite`, `receipts/`, `logs/`, `workspaces/`.
- Windows terminal checkpoint at 15:31:25 America/Toronto, 17 December 2026: four verified bridges, 972,988 occurrences already through the native gate; RxNorm in progress. The owner afterwards declared RxNorm complete. No final receipt bytes were provided in the conversation.
- Independent LevelUpDiag-MediKristal 1.3.0 includes MK45 / `corpus`: verify actual local receipts, hashes, counts and qualification records, distinguish absent or incomplete evidence from PASS, do not rerun expensive builds.
- Studio v2 read-only endpoints: `GET /api/v2/studio/corpus-bridges` and `GET /api/v2/studio/corpus-bridges/attributions?code=CODE`.

**Structural verification is not clinical approval.** The five source workspaces have no admission, activation or publication. Simulation-only releases and episodes remain separate. These references cannot alter calculations, recommend care or qualify medical decisions without separate reviewed models, suitability, permissions and applicable validation.

[Release 2.9](Release-2.9-and-Windows) · [Source orchestration](Medical-Source-Orchestration) · [Native lifecycle](Kristal-Lifecycle-in-MediKristal)
