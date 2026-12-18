# Medical Source Orchestration

**2.9 implementation checkpoint.** The five indexed corpora (CIM-11, DPD, HPO, Orphadata, RxNorm) now have an automated inventory-to-native-candidate bridge. The wider source stack below is a target and inventory catalog, not a statement that all sources have been imported. See [current corpus coverage](Corpus-Bridges-and-Native-Qualification).

MediKristal begins from a simple premise: **there is no single “medical database.”** Medicine is already distributed across terminologies, classifications, drug databases, guideline publishers, local protocols, and clinical standards.

MediKristal does not replace those authorities. It creates a traceable semantic layer between them.

## Core source stack

| Source | Primary role in MediKristal | Official link |
|---|---|---|
| **SNOMED CT / SNOMED CT CA** | symptoms, findings, procedures, clinical concepts | [SNOMED International](https://www.snomed.org/) · [Canada Health Infoway](https://infocentral.infoway-inforoute.ca/en/standards/canadian/snomed-ct) |
| **HPO** | phenotype hierarchy and source annotations | [Human Phenotype Ontology](https://hpo.jax.org/) |
| **Orphadata** | rare disease reference records and explicit associations | [Orphadata](https://www.orphadata.com/) |
| **ICD-11** | disease classification and diagnosis grouping | [WHO ICD-11](https://icd.who.int/) |
| **LOINC** | laboratory tests, measurements, observations, panels | [LOINC](https://loinc.org/) |
| **pCLOCD** | Canadian laboratory/observation terminology and mappings | [Canada Health Infoway terminology](https://infocentral.infoway-inforoute.ca/en/standards/canadian/terminology) |
| **CCDD** | normalized Canadian clinical drug terminology | [Canada Health Infoway terminology](https://infocentral.infoway-inforoute.ca/en/standards/canadian/terminology) |
| **Health Canada DPD** | authorized Canadian drug products, DINs, market status, monographs | [Drug Product Database](https://health-products.canada.ca/dpd-bdpp/index-eng.jsp) |
| **RxNorm** | normalized drug concepts and cross-system interoperability | [U.S. NLM RxNorm](https://www.nlm.nih.gov/research/umls/rxnorm/) |
| **WHO Guidelines** | global clinical/public-health recommendations | [WHO Guidelines](https://www.who.int/publications/who-guidelines) |
| **NICE / NICE CKS** | evidence-based recommendations and primary-care guidance | [NICE Guidance](https://www.nice.org.uk/guidance) |
| **CDC guidance** | public-health and clinical guidance | [CDC](https://www.cdc.gov/) |
| **Canadian / provincial / institutional guidelines** | jurisdiction-specific clinical practice | source-specific |
| **CQL** | machine-readable clinical quality/decision logic | [Clinical Quality Language](https://cql.hl7.org/) |
| **FHIR Clinical Reasoning** | computable clinical knowledge artifacts | [HL7 FHIR Clinical Reasoning](https://hl7.org/fhir/clinicalreasoning-module.html) |

## Orchestration is not anonymous merging

A normalized MediKristal concept can point to several source identities while keeping them distinct.

```json
{
  "concept_id": "medikristal:condition/example",
  "external_ids": [
    {"system": "SNOMED_CT_CA", "code": "..."},
    {"system": "ICD_11", "code": "..."}
  ]
}
```

The mapping itself is a medical knowledge claim. It therefore needs provenance, versioning, and review.

## Terminology is not protocol

```text
SNOMED / ICD / LOINC / CCDD / DPD / RxNorm
                    ↓
      names, codes, products, classifications

Guidelines / protocols / validated rules
                    ↓
          what should be considered or done
```

A disease code does not establish a diagnostic rule. A drug record does not establish an indication. A test identifier does not establish when the test should be ordered.

MediKristal keeps these layers separate and then links them explicitly.

## Canadian medication orchestration

```text
CCDD
  → normalized Canadian clinical drug concept

Health Canada DPD
  → authorized product / DIN / market status / monograph

RxNorm
  → international or cross-system mapping

Guideline / formulary / protocol
  → indication / contraindication / dose / monitoring
```

No single source replaces the others.

## Diagnostic investigation orchestration

```text
SNOMED CT CA
  → symptom / sign / finding concepts

ICD-11 + SNOMED CT CA
  → disease identity and classification

LOINC + pCLOCD
  → test and observation identities

Guideline / protocol
  → when a test is relevant and how it changes the pathway
```

## Required source metadata

Every imported source should retain at least:

```text
source identifier
publisher / authority
source type
version / release
retrieval date
jurisdiction
language(s)
license / terms
intended MediKristal use
original record/document reference
```

## Trust is purpose-specific

“Official” does not mean “sufficient for every purpose.”

- SNOMED CT may be authoritative for a concept identifier but not for a treatment rule.
- DPD may be authoritative for Canadian product authorization but not for a full therapeutic recommendation.
- a guideline may support a recommendation but only for a defined population and jurisdiction.
- an institutional protocol may be authoritative locally but not globally.

The relevant question is always:

> **Trusted for what, by whom, for which scope, and under which version?**

## Canadian-first reference stack

```text
Clinical concepts      SNOMED CT CA
Diseases               ICD-11 + SNOMED CT CA
Tests / observations   LOINC + pCLOCD
Medications            CCDD + Health Canada DPD
Cross-system mapping   RxNorm
Protocols              Canadian/provincial + WHO/NICE/CDC where applicable
Logic                   JSON initially → CQL/FHIR-compatible artifacts
```

The objective is not maximum database volume. It is a coherent, traceable medical surface.

## Référence propriétaire — snapshot du 7 décembre 2026

Engineering source model, not a clinical source recommendation.

### Registre des sources

Pour chaque source : identifiant stable, éditeur, type, URL officielle, version, langue, juridiction, domaine, fréquence d'actualisation, méthode d'import, checksum, droits et responsable. Stocker séparément accessibilité gratuite, droit d'utilisation, modification, redistribution, entraînement et export. Le mode gratuit exige absence de coût d'accès obligatoire pour le corpus retenu, pas une présomption de domaine public.

| Famille | Candidats | Usage | Ne fournit pas automatiquement |
|---|---|---|---|
| Terminologie clinique | SNOMED CT / CA | Concepts, signes, procédures | Probabilités diagnostiques |
| Observations | LOINC / pCLOCD | Identité des mesures et panels | Disponibilité locale |
| Classification | ICD-11, ICD-10-CA, CCI selon contrat | Classification maladie/intervention | Protocole clinique détaillé |
| Médicaments | CCDD, DPD Santé Canada, RxNorm | Substances, produits, formes et codes | Moteur complet interactions/doses |
| Liaison de vocabulaire | UMLS et mappings officiels | Correspondances existantes | Équivalence valable partout |
| Phénotypes | HPO, Orphadata, Monarch | Associations et fréquences disponibles | Modèle général calibré |
| Recommandations | OMS, guides locaux et autres sources autorisées | Fondement des règles | Droit automatique de redistribution |
| Preuves | Études et revues de précision diagnostique | Paramètres contextualisés | Table universelle directement exécutable |
| Données de recherche | Cohortes, MIMIC sous conditions | Développement/évaluation | Représentativité de toute population |
| Dispositifs | Catalogues autorisés, AccessGUDID | Description des produits | Inventaire installé et créneaux |

Sources primaires et liens : chapitre 23. Les conditions sont à revérifier pour chaque version et territoire. Une édition disponible gratuitement au Canada ne garantit pas le même droit de déploiement ailleurs.

### Connecteur d'import

Interface : `discover_versions()`, `fetch(version, checkpoint)`, `verify(raw)`, `parse(raw)`, `normalize(records, mapping_version)`, `report()`. Les téléchargements sont facultatifs et désactivés en offline. Accepter l'import manuel d'une archive fournie sous droits appropriés. Reprise sur checkpoint, limites de débit et taille, vérification TLS, aucun contournement de compte/conditions.

Les archives sont vérifiées contre zip-slip, symlinks dangereux, bombe de décompression et fichiers exécutables inattendus. Parser en processus borné. Une source contenant du texte d'instructions n'autorise aucun appel outil. L'import peut réussir techniquement tout en produisant un corpus non admis.

Source du dépôt : `docs/05-sources.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
