# MediKristal

> **Current release checkpoint · December 17, 2026 — MediKristal 2.9.0.** The final-system documentation reference is 3.0 (design). The implemented Studio includes automated corpus inventory and five native Kristal bridges, in addition to the local synthetic care episode.

- [Release 2.9 and Windows setup](Release-2.9-and-Windows)
- [Corpus inventory and native qualification](Corpus-Bridges-and-Native-Qualification)
- [Run the unified episode (synthetic)](Unified-Episode-Demo)
- [Architecture multilingue cible](Architecture-multilingue-cible)

The Windows owner reports the five corpus bridges complete: 6,971,724 source rows, 1,526,958 verified source occurrences and 293,111 source-context identities. Four completed statuses were shown in the terminal; RxNorm completion was subsequently declared by the owner and still requires independent local receipt verification. Native structure and local software evidence are distinct from scientific or clinical approval.

The historical [2.2 demonstration](Release-2.2-and-Windows) and [October source audit](Code-Status-2026-10-27) remain available. The episode uses a local task double and synthetic content; no patient data should be entered.

## The idea in one view

```mermaid
flowchart TD
    S[Official medical sources] --> N[Normalize and link concepts]
    N --> W[Working MediKristal Kristals]
    W --> R[Qualified expert review]
    R --> V[Smart Vote readings]
    V --> P[Explicit promotion]
    P --> K[Promoted medical knowledge]
    K --> C[Compile Runtime Pack]
    C --> H[Human reference]
    C --> A[Software / API]
    C --> AI[AI retrieval]
    C --> U[Authorized publication to UCKK]
    H --> F[Feedback / revision]
    A --> F
    AI --> F
    U --> F
    F --> W
```

The medical corpus begins with sources that already exist:

- **SNOMED CT / SNOMED CT CA** — symptoms, findings, procedures, clinical concepts;
- **HPO / Orphadata** — phenotype hierarchy, annotations and rare disease associations;
- **ICD-11** — diseases and diagnostic classification;
- **LOINC / pCLOCD** — tests, measurements, observations;
- **CCDD + Health Canada Drug Product Database (DPD)** — Canadian medication concepts and authorized products;
- **RxNorm** — normalized medication identifiers and cross-system interoperability;
- **WHO, NICE, CDC, Canadian, provincial, and institutional guidelines** — recommendations and protocols;
- **CQL / FHIR Clinical Reasoning** — future machine-readable clinical logic.

MediKristal does not replace these sources. It **orchestrates them while preserving where every claim came from**.

## The five medical layers

```text
Patient context
      ↓ modifies
Symptoms / signs ↔ Conditions ↔ Tests ↔ Treatments
                         ↕
                 Guidelines / protocols
```

Patient context is kept separate from medical knowledge. Age, allergies, pregnancy, current medications, geography, organ function, and risk factors modify applicability; they are not themselves medical doctrine.

## The role of Kristal

A **Kristal** is the portable knowledge artifact used to carry a medical assertion together with the information needed to interpret it responsibly: provenance, versions, uncertainty, scope, semantic relations, validation state, and reader policy.

MediKristal uses Kristals so that a medical statement is not just an anonymous database row.

```text
claim
+ source
+ source version
+ jurisdiction
+ applicability
+ status
+ review history
+ language representations
= inspectable medical knowledge artifact
```

See [[Kristal Lifecycle in MediKristal]].

## The role of kOA-Linux

[kOA-Linux](https://github.com/Rejean-McCormick/kOA-Linux/wiki) is the **sovereign operating environment** around this knowledge lifecycle.

It provides the controlled local environment in which MediKristal tools can:

- ingest and stage source data;
- modify and compile working Kristals;
- run schema, provenance, and conformance checks;
- apply identity, trust, and policy boundaries;
- activate, pin, update, and roll back Runtime Packs;
- continue offline;
- preserve audit evidence;
- control import and publication boundaries, including publication toward UCKK.

kOA-Linux does **not** decide what is medically true. The medical authority remains in sources, qualified review, declared governance, and explicit promotion.

See [[MediKristal on kOA-Linux]].

## The role of Smart Vote

MediKristal is intended to evolve through professional review. Smart Vote is not a public popularity vote and does not let an AI promote its own output.

For a medical change, eligibility is tied to **verified relevant competence**: physicians, pharmacists, laboratory specialists, nurses, epidemiologists, terminology experts, or other certified professionals according to the domain under review.

```text
candidate change
→ evidence
→ eligible expert review
→ reproducible Smart Vote reading
→ explicit promotion decision
→ new governed version
```

See [[Governance and Smart Vote]].

## Multilingual by structure

MediKristal separates medical meaning from wording.

```text
Validated medical meaning
          ↓
Structured representation
          ↓
Language-specific realization
```

The same governed knowledge can therefore be rendered in French, English, or another supported language without requiring a generative AI to recreate the underlying meaning.

See [[Multilingual Model]].

## AI is a reader, not the corpus

An AI may query MediKristal, explain a result, compare versions, or help a reviewer inspect evidence. But the AI does not own the medical corpus and cannot silently promote new medical knowledge.

```text
Question → AI/interface → MediKristal query → governed result + provenance → explanation
```

See [[AI and MediKristal]].

## UCKK is a distribution surface

[UCKK](https://uckk.org) can distribute authorized representations of MediKristal knowledge for learning and reference. The canonical MediKristal/Kristal state remains distinct from the published UCKK object.

The kOA-Linux boundary already defines the explicit model:

```text
publish_to_uckk
import_from_uckk
```

There is no hidden database merge or automatic synchronization of authority.

See [[Distribution through UCKK]].

## Two tracks of development

The local synthetic demonstration proves workflow and recordkeeping of a fictitious episode. The five indexed-source bridges now provide local candidate-native references; remaining work includes medical lexicons, additional source profiles, reviewed cross-source mappings, versioned clinical protocols, admission and authorized distribution. The [roadmap](Roadmap) describes the remaining integration and clinical validation steps.

## Start here

- [[What MediKristal Is]]
- [[MediKristal on kOA-Linux]]
- [[Medical Source Orchestration]]
- [[Kristal Lifecycle in MediKristal]]
- [[Semantic Medical Graph]]
- [[Governance and Smart Vote]]
- [[Multilingual Model]]
- [[AI and MediKristal]]
- [[Distribution through UCKK]]
- [[Related Systems and Links]]

## Contrôle des intégrations (27 octobre 2026)

Voir [[Integration-Verification-2026-10-27]] pour les versions et frontières des dépôts satellites, avec preuves et limites.
