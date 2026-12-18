# Roadmap

## December 17, 2026 — massive source bridge checkpoint

The [2.9 release](Release-2.9-and-Windows) delivers the automated five-corpus engineering bridge. The owner reports completion of all five builds; independent receipt verification on Windows remains required. Next: audit inventory for extra sources and rights; add missing parser/bridge profiles and source-bound lexicons; review genuine intersource mappings; build explicit evidence admission and model/protocol linkage; qualify external workflows and eventual clinical use separately. Do not rebuild the same import or treat coverage as a clinical validation. The older phased roadmap below is retained as design/history.

## November 28, 2026 — unified episode checkpoint

The [2.2 release](Release-2.2-and-Windows) delivers the local simulated episode. The next milestones are:

1. Agree the MediKristal-side task and result exchange with Orgo and the result producers, and prove real receipts and safe reconciliation in a test environment.
2. Admit an authorized, versioned Hospital Ops protocol in a defined scope, then test its questions, missing-data branches, exam choices and review gates.
3. Pin the Kristal profile and reader for private dossier materialization and test access and reproducibility.
4. Qualify the clinical workflow within a defined population, intended use and environment.

The phased knowledge architecture below remains relevant to the corpus and publication track.

## October 27, 2026 — historical source checkpoint

The older sections below are retained for context; read the current code-backed checkpoint: [Source-verified code status — October 27, 2026](Code-Status-2026-10-27).

**MediKristal has specification 1.1 and a 0.2.0 reference backend/API, so an entirely future-tense roadmap obscures implemented software; no clinical qualification is implied.**


MediKristal should prove **depth of traceability before breadth of coverage**.

## Phase 0 — Documentation and boundaries

- define MediKristal versus Kristal versus kOA-Linux;
- document source authorities;
- define working/promoted states;
- define initial governance roles;
- document UCKK publication boundary;
- define multilingual safety assumptions.

## Phase 1 — Core schema

Formalize schemas for:

```text
source
concept
external mapping
medical assertion
clinical epistemic state
protocol
review event
Smart Vote reading
promotion event
language realization
Runtime Pack manifest
publication representation
```

## Phase 2 — Small Canadian reference domain

Choose one narrow domain and include, where relevant:

```text
SNOMED CT CA concept
ICD-11 condition
LOINC / pCLOCD test
CCDD / DPD medication
source-backed guideline rule
French + English realization
```

Coverage is not the goal. Traceability is.

## Phase 3 — kOA-Linux authoring environment

Demonstrate the local lifecycle:

```text
import source
→ stage
→ modify working Kristal
→ validate
→ review
→ promote
→ compile
→ verify
→ activate
```

## Phase 4 — Smart Vote governance pilot

Implement one competence-aware review class with:

- credentialed eligibility;
- explicit lens definition;
- reproducible aggregation;
- dissent preservation;
- separate promotion authority.

## Phase 5 — Runtime Pack

Build a signed/versioned read-optimized package for local/offline use.

## Phase 6 — Multilingual deterministic realization

Use SemantiK Architect or compatible language artifacts to demonstrate:

```text
same structured medical meaning
→ French realization
→ English realization
```

without requiring generative AI for canonical output.

## Phase 7 — Query surfaces

Provide access for:

- human reference UI;
- API/software consumers;
- AI retrieval.

All three should access the same governed knowledge objects.

## Phase 8 — UCKK publication

Demonstrate:

```text
promoted MediKristal knowledge
→ authorized publication transform
→ UCKK learning/reference object
→ provenance back to source release
```

## Phase 9 — Clinical validation

Before any direct clinical use:

- expert medical review;
- source licensing review;
- terminology validation;
- protocol validation;
- multilingual safety testing;
- privacy/security review;
- regulatory assessment;
- controlled real-world evaluation.

## What not to optimize for yet

Do not treat these as early success metrics:

- number of diseases imported;
- number of database rows;
- number of connected AI models;
- chatbot fluency;
- number of languages claimed without validation.

A stronger early milestone is:

> **One medical result that can be traced, reproduced, reviewed, translated, updated, rolled back, and safely distributed.**

## Référence propriétaire — snapshot du 7 décembre 2026

Backlog only, not an implementation claim.

### Backlog de réalisation du système final

Les identifiants `MK-SF` servent à ordonner les changements dans le dépôt actuel. Ils complètent les lots L0–L13 et les tickets TKT historiques. Les références AT relient chaque livraison aux scénarios du chapitre 33 (`33-acceptance.md`). À l’ouverture d’un ticket, vérifier les comportements déjà couverts et limiter le changement à l’écart observé.

| Ticket | Dépendances | Livraison | Exigences et acceptation |
| --- | --- | --- | --- |
| **MK-SF-01** | Checkout complet ou écart documenté | Intégrité du socle et exécution reproductible | MK-001, MK-019, MK-032 · AT-001, 019, 032 |
| **MK-SF-02** | MK-SF-01 | Campagne PostgreSQL et reprise locale | MK-010, MK-016, MK-027 · AT-010, 016, 027 |
| **MK-SF-03** | MK-SF-01 pour les tests, MK-SF-02 pour la qualification | Fiche de cas et reprise de l’opération | MK-003, MK-007, MK-015, MK-028, MK-031 · AT-003, 007, 015, 028, 031 |
| **MK-SF-04** | MK-SF-02, MK-SF-03 | Commande distante simulée, réconciliation et protection des claims | MK-010, MK-027, MK-031 · AT-010, 027, 031 |
| **MK-SF-05** | MK-SF-01 et choix du profil consommateur | Premier export local de savoir synthétique | MK-004, MK-014, MK-024, MK-025 · AT-004, 014, 024, 025 |
| **MK-SF-06** | MK-SF-03, MK-SF-05 pour les projections | Revue, révocation et projection bilingue | MK-004, MK-005, MK-012, MK-024 · AT-004, 005, 012, 024 |
| **MK-SF-07** | MK-SF-02 à MK-SF-04 par tranche | Comparaison et ordonnanceur sous concurrence | MK-008, MK-009, MK-022, MK-026, MK-029 · AT-008, 009, 022, 026, 029 |
| **MK-SF-08** | MK-SF-04, contrat partenaire et droits | Connecteurs réseau et modes | MK-002, MK-013, MK-017, MK-023 · AT-002, 013, 017, 023 |
| **MK-SF-09** | MK-SF-02 à MK-SF-08 selon le profil | Exploitation, restauration et régression de performance | MK-019, MK-020, MK-032 · AT-019, 020, 032 |

Le parcours synthétique unifié (`LIVRAISON_UNIFIEE.md`) démontre une tranche complète via un faux Orgo local. Les contrats partenaires et l’admission des protocoles réels restent des lots distincts.

### MK-SF-01 — Reproduire le socle

- **Entrées** · Checkout propriétaire, SBOM, manifeste, verrou, procédure CI, archives fournies. Lire l’audit (`ETAT_2026-11-27.md`).
- **Travail** · Vérifier présence et SHA-256 du verrou. Comparer les fichiers déclarés aux fichiers suivis. Pour `ZmartZnap.pyw`, établir si le fichier fait partie de la livraison dans le checkout propriétaire avant de corriger les règles d’inclusion. Comparer les actifs source aux actifs embarqués. Inventorier les versions de Python, des dépendances et de pytest effectivement utilisées.
- **Tests** · Intégrité, syntaxe, suite applicative, parité des routes, vérification documentaire et tests unitaires du diagnostic sur sa propre révision. Une archive incomplète produit un état bloqué pour la preuve d’intégrité.
- **Sortie** · Commandes rejouables et rapport d’écart avant/après. Le ticket se ferme quand les artefacts et contrôles du checkout complet concordent. Références : démarrage (`DEMARRAGE_IA.md`), qualification (`PROFIL_QUALIFICATION.md`).

Source du dépôt : `docs/BACKLOG_SYSTEME_FINAL.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
