# Trust, Provenance, and Versioning

**2.9 checkpoint.** Inventory receipts, exact index and projection digests, native bridge receipts and source row-set commitments are separate evidence. Cross-source mapping, medical review and publication require their own authority. See [current corpus bridge proof](Corpus-Bridges-and-Native-Qualification).

MediKristal treats provenance and versioning as part of medical knowledge itself.

## No recommendation without a traceable chain

A target rule is:

> **No clinical recommendation without an attributable evidence chain and an applicable policy or protocol.**

```text
output
 ↓
protocol rule
 ↓
medical assertion(s)
 ↓
source(s)
 ↓
source version / jurisdiction / date
```

## Version everything that can change

Potentially versioned objects include:

- terminology releases;
- imported source snapshots;
- source-to-source mappings;
- MediKristal assertions;
- guidelines;
- institutional protocols;
- Smart Vote lenses;
- eligibility/competence snapshots;
- language realizations;
- Runtime Packs;
- publication representations sent to UCKK.

## Jurisdiction matters

A recommendation can differ because of:

- approved products;
- formularies;
- test availability;
- public-health rules;
- institutional resources;
- professional regulation;
- local protocols.

Jurisdiction therefore belongs inside the knowledge model.

## Revocation and supersession

Outdated content should normally be **superseded or revoked**, not silently deleted.

This preserves historical auditability.

## Runtime reproducibility

A Runtime Pack should make it possible to identify exactly which knowledge state was in use.

```text
release identity
source versions
promoted assertions
protocol versions
jurisdiction
language artifacts
integrity metadata
```

See:

- [Portable Knowledge with Kristal](https://github.com/Rejean-McCormick/kOA-Linux/wiki/Portable-Knowledge-with-Kristal)
- [Release and Artifact Lifecycle](https://github.com/Rejean-McCormick/kOA-Linux/wiki/Release-and-Artifact-Lifecycle)

## Référence propriétaire — snapshot du 7 décembre 2026

Operational contract; no clinical qualification implied.

### Autorité et version

Les définitions JSON et OpenAPI dans contracts (`../contracts/README.md`) sont générées depuis les scripts du dossier `tools/`. La version 0.2.0 ajoute les ressources ci-dessous au noyau 0.1.0. Ces contrats sont cibles et ne revendiquent pas de backend existant. Toutes les routes héritent des conventions du chapitre 13 : tenant issu du contexte autorisé, idempotence des commandes, erreurs typées, pagination et contrôle d’accès.

### Commandes et invariants

#### Sites, ressources, capacités et actes

Créer, lister, lire et réviser les sites, ressources et actes. Une révision passe par `If-Match`; l’identité de la ressource et son tenant ne changent pas. `retired` empêche les nouvelles utilisations, mais conserve l’historique. Modifier une ressource ou capacité produit une analyse des réservations futures impactées ; ne pas effacer les réservations pour faire réussir la modification.

Les champs administratifs n’ont pas autorité sur les indications cliniques. Références vers politiques/artefacts inconnus : erreur, pas création automatique. Le serveur résout l’ensemble des identifiants et empêche une référence entre tenants.

#### Réception d’un lot de résultats

`ResultBatchInput` contient cas et révision attendue, propriétaire externe, identifiant/version du rapport, digest et observations. L’empreinte est vérifiée sur la représentation canonique convenue par le connecteur ; le digest fourni seul n’est pas une preuve. La transaction applique tout le lot ou met tout le lot en quarantaine ; le premier contrat ne permet pas une acceptation partielle silencieuse.

Même clé externe/version et même digest : retourner le reçu antérieur. Même clé et digest divergent : `source_version_conflict`. Nouvelle version corrigeant un résultat : références `replaces_id` requises pour les éléments remplacés ; conserver ceux non modifiés selon le profil de rapport. Vérifier les liens avant commit. Émettre `results.accepted`, incrémenter la révision du cas une fois, marquer les dépendances périmées et déclencher les réévaluations admissibles.

#### Plan de soins et suivi

Un `CarePlan` relie options thérapeutiques sélectionnées, tâches de suivi et statut. Il ne contient pas un ordre exécutoire et ne prouve aucune administration. La création vérifie les options et le cas/révision. Une révision clinique du plan produit une nouvelle révision avec raison.

Une tâche de suivi passe `open → assigned → completed` ou `cancelled`; `assigned → open` est autorisé lors d’une réaffectation explicite. `overdue` est calculé à partir de l’échéance et de l’état actif, pas écrit comme un état final. Une tâche ne devient completed qu’avec une preuve ou une raison recevable, jamais parce qu’une notification a été envoyée. Le responsable doit accepter le transfert selon la politique ; tant que ce n’est pas fait, le responsable actuel conserve la charge.

Un résultat tardif peut ouvrir une tâche après clôture d’un cas. La réouverture ou création d’un nouvel épisode suit une politique explicite ; ne jamais perdre le résultat parce que le cas est fermé. Sans propriétaire assignable, créer un incident opérationnel visible, pas une tâche supposée surveillée.

#### Contributions et releases

Lister contributions, comparer candidat/version active et retirer une release font partie des parcours. Un rapport de comparaison fournit corpus/version, métriques, différences de comportement et populations, sans prétendre démontrer la supériorité clinique. Retirer une release bloque les nouvelles exécutions concernées et ouvre une analyse des dépendances actives ; l’historique reste lisible.

Source du dépôt : `docs/30-operational-contracts.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
