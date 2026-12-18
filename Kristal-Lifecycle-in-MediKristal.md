# Kristal Lifecycle in MediKristal

**2.9 implementation checkpoint.** Five local candidate workspaces use the existing medi-connaissances ARK-15, native v11 roles and source record artifacts. Native checks and qualification are structural, not promotion or activation. See [corpus bridges](Corpus-Bridges-and-Native-Qualification).

MediKristal uses the **Kristal** model to turn a medical claim into a portable, inspectable artifact rather than an anonymous row in a database.

- [Kristal Framework repository](https://github.com/Rejean-McCormick/kristal-framework)
- [Kristal in the kOA-Linux Wiki](https://github.com/Rejean-McCormick/kOA-Linux/wiki/Kristal)
- [Portable Knowledge with Kristal](https://github.com/Rejean-McCormick/kOA-Linux/wiki/Portable-Knowledge-with-Kristal)

## What a medical Kristal can carry

Conceptually, a MediKristal artifact can preserve:

```text
assertion identity
subject / predicate / object
source references
source versions
jurisdiction
population / applicability
certainty / uncertainty
status
review history
semantic relations
language representations
reader / disclosure policy
supersession / revocation links
```

## Working knowledge and promoted knowledge

A central design principle is that compiling something does not make it medically authoritative.

```text
working Kristal
    ↓ validate
reviewable Kristal
    ↓ expert review
reviewed Kristal
    ↓ governance decision
promoted Kristal
    ↓ compile
Runtime Pack
```

A working artifact can be useful for research, comparison, testing, or review without being approved for a clinical trust surface.

## Example lifecycle

A new guideline changes the recommended threshold for a test.

1. The new guideline release is imported with source/version metadata.
2. The affected medical assertion is identified.
3. A working Kristal is modified.
4. Automated validation checks structure, provenance, identifiers, and required metadata.
5. Qualified experts review the proposed change.
6. Smart Vote produces one or more reproducible expert readings.
7. A governance authority promotes, rejects, or returns the change for revision.
8. A new knowledge release is compiled.
9. kOA-Linux verifies and activates the Runtime Pack.
10. The previous release remains historically referenceable.

## Runtime Packs

A Runtime Pack is a read-optimized, locally verifiable projection of promoted knowledge.

A MediKristal Runtime Pack may include:

```text
medical graph subset
terminology mappings
protocols
guideline/source metadata
jurisdiction
language artifacts
integrity metadata
release identity
```

The Runtime Pack is not the same thing as the working authoring corpus. This separation allows local systems to consume a stable release while authors and reviewers continue working on the next one.

## Portable knowledge, not central-server dependence

A hospital, clinic, school, research group, or field deployment should be able to carry a verified knowledge package locally rather than depend on a live central server for every query.

This supports:

- offline reference;
- controlled institutional deployment;
- reproducible historical behavior;
- explicit release management;
- local policy overlays;
- safe degradation when networks fail.

## Private episode projection

The [private care episode](Private-Care-Episode) follows a different lifecycle from the publishable knowledge corpus. Its source is the private PostgreSQL record. MediKristal 2.2 provides a versioned JSON dossier, with native Kristal materialization pending.

## Référence propriétaire — snapshot du 7 décembre 2026

Care episode engineering workflow; not clinical guidance.

### Profil privé « Épisode de soins » 1.0

Le profil représente une consultation ou un problème suivi. Il s’appuie sur la recette de conception `dossier-medical` d’Arketype. **ARK-19** (`dossier-suivi`) structure le dossier. **ARK-11** situe la chronologie. **ARK-08** réserve la structure des hypothèses, résultats et décisions. À cette version, les éléments cliniques issus de protocoles sont explicitement non évalués.

### Source et contrat

MediKristal utilise PostgreSQL comme source de référence. Les recueils vivent dans `mk_entities`, type `EpisodeIntake`. Leurs instantanés successifs sont conservés dans `mk_entity_revisions`. La projection est recalculée à la lecture à partir de la révision demandée. Une empreinte SHA-256, calculée par la fonction canonique de MediKristal, identifie le contenu sans l’empreinte elle-même. Il n’y a aucune migration ni deuxième stockage d’épisode dans cette livraison.

Le contrat JSON (`../contracts/episode-de-soins.schema.json`) décrit le format 1.0. Le format est une projection MediKristal du profil Arketype. Sa matérialisation en artefact natif Kristal et sa qualification dans le Framework restent à établir. Le téléchargement n’active aucune publication.

| Section | Contenu en 1.0 |
|---|---|
| Episode | Identifiant stable, révision et version du catalogue. |
| Observations | Motifs déclarés, état non précisé le cas échéant, version du catalogue, rôle source, heure d’enregistrement et révision d’origine. |
| Chronologie | Ajouts, retraits et changements d’état de reprise. Le dossier source contient les révisions complètes. |
| Évaluation | État `not_assessed`, référence de protocole absente, hypothèses, résultats et décision non renseignés. |
| Reprise | État courant et dates d’événements disponibles. |

Source du dépôt : `docs/EPISODE_DE_SOINS.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
