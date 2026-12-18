# Semantic Medical Graph

**2.9 implementation checkpoint.** Source-context identities and 1,526,958 verified source occurrences are prepared in native candidate graphs; no generated clinical relation, inference model, reviewed dictionary or intersource mapping is implied. The graph below is the design target; [native corpus bridge evidence](Corpus-Bridges-and-Native-Qualification) describes the actual scope.

MediKristal represents medicine as explicit relationships between independently governed objects.

## Core graph

```mermaid
flowchart LR
    PC[Patient context] -->|modifies applicability| S[Symptoms / signs]
    PC --> C[Conditions]
    PC --> T[Tests]
    PC --> M[Treatments]
    S <--> C
    C <--> T
    C <--> M
    T --> C
    G[Guidelines / protocols] --> C
    G --> T
    G --> M
```

## Five domain layers

### Patient context

Patient-specific facts that modify applicability:

- age;
- sex;
- pregnancy status;
- allergies;
- known conditions;
- current medications;
- kidney/liver function;
- geography/jurisdiction;
- travel;
- risk factors.

### Symptoms and signs

Reported or observed clinical phenomena.

### Diseases and diagnoses

Conditions, syndromes, differential possibilities, complications, exclusions, and classifications.

### Tests and investigations

Laboratory tests, measurements, imaging, procedures, indications, limits, and interpretation rules.

### Medications and treatments

Drugs, formulations, dose concepts, contraindications, interactions, adjustments, and non-drug interventions.

## Assertions, not anonymous edges

A graph relation should carry its epistemic context.

```json
{
  "assertion_id": "assertion:pneumonia-fever-001",
  "subject": "condition:pneumonia",
  "predicate": "has_common_symptom",
  "object": "symptom:fever",
  "scope": {
    "jurisdiction": "CA-QC",
    "population": "adult"
  },
  "status": "under_review",
  "provenance": ["source:guideline-example"],
  "review_refs": []
}
```

The semantic relation and the epistemic state remain linked.

## Useful predicates

```text
has_symptom
may_indicate
risk_increased_by
recommended_test
measured_by
supports_diagnosis
argues_against
contraindicated_if
interacts_with
requires_dose_adjustment_if
recommended_treatment
urgent_if
applies_in_jurisdiction
supported_by
supersedes
```

## Concept identity versus labels

A single medical concept may have:

- a MediKristal identity;
- a SNOMED CT code;
- an ICD-11 classification;
- LOINC or drug mappings;
- French and English labels;
- local aliases;
- historical identifiers.

MediKristal should distinguish **what the concept is** from **how a system names or classifies it**.

## Query principle

A MediKristal query should ideally return not only an answer but the path supporting it.

Examples:

- Which conditions are associated with this symptom cluster?
- Which red flags apply in this patient context?
- Which tests are recommended by a named protocol?
- Which medication is contraindicated by this allergy or organ impairment?
- Which source/version justifies the relation?
- Which relations changed between two releases?

```text
result
+ semantic path
+ source chain
+ applicability
+ status
+ release identity
```

## Référence propriétaire — snapshot du 7 décembre 2026

Knowledge representation design; not medical truth by itself.

### Preuve quantitative

Une fiche indique la question, population, inclusion/exclusion, setting, prévalence ou recrutement, méthode, test index, standard de référence, seuil, fenêtre temporelle, nombres, estimateur, intervalle, biais, financement/conflits documentés, source et extraction. Une valeur extraite automatiquement est une proposition. Les tableaux 2×2 TP/FP/FN/TN sont conservés lorsqu'ils existent ; les estimations dérivées enregistrent la formule.

Ne pas moyenner arbitrairement deux études. Les synthèses sont des objets distincts avec méthode, sélection et dépendances. Détecter publications reposant sur une même cohorte pour éviter le double comptage. Préserver désaccords et hétérogénéité ; le modèle choisit ses paramètres selon un protocole explicite.

### Graphe d'impact

Maintenir les dépendances Source→Mapping/Assertion→Model/Protocol→Release→Evaluation→Proposal. Changement ou retrait d'une source produit une liste d'impacts. Les cas historiques restent consultables ; les cas actifs concernés peuvent recevoir une tâche de réévaluation. Ne pas republier automatiquement une révision sans contrôles.

Source du dépôt : `docs/06-knowledge.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
