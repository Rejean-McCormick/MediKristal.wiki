# Private care episode

An episode follows a consultation or problem and its subsequent work. MediKristal stores the current intake under `EpisodeIntake` in `mk_entities` and keeps its revisions in `mk_entity_revisions`. The unified demonstration activates the workflow on that same record. Clinical and operational contexts, corrections and decisions can be read at their relevant revision.

| Arketype candidate | Use in the dossier |
|---|---|
| ARK-19 · dossier-suivi | Organizes reasons, questionnaire answers, exams, results and decisions. |
| ARK-11 · registre-evenementiel | Preserves the chronology and references to individual revisions. |
| ARK-08 · diagnostic-causal | Structures the relationship between hypotheses and the observations or results used to evaluate them. The 2.2 evaluation is synthetic. |

The composition follows the candidate `dossier-medical` recipe. PostgreSQL remains the authoritative record. **Dossier d’épisode privé** derives a view and JSON export from the episode. The export identifies its revision and carries a SHA-256 digest. The payload is available only to actors who have access to the episode and the corresponding read and export rights.

The route is `GET /api/v2/intake/episodes/{id}/casefile`. The optional `revision` parameter selects an earlier view. The optional `version=1|2` selects the profile; by default the current record determines the profile (2 for unified simulation, otherwise 1). Profile 2.0 includes the demonstration workflow. Requesting profile 1 for a revision with unified simulation is rejected. The intake-only projection remains available in profile 1.0. The native route requires read/export rights and scopes access to the episode; the static `contracts/openapi.json` does not list the route. The corresponding 2.0 schema is `contracts/episode-de-soins-v2.schema.json` in the release.

A native Kristal export would require a pinned artifact profile and verification in its intended private reader. Public knowledge publication follows a separate, governed workflow for shareable material.

[Run the episode](Unified-Episode-Demo) · [Knowledge lifecycle](Kristal-Lifecycle-in-MediKristal)

## Episode 2.0 contract divergence — V11, 2026-12-08

Both repositories declare `$id: urn:medikristal:schema:episode-de-soins:2.0` and `format: medikristal.episode-de-soins/2.0`, but `contracts/episode-de-soins-v2.schema.json` is not identical. Klinik adds optional `reported_symptoms` (maximum 180 items, closed item schema with 11 required fields, intensity integer 1–4 or null), plus typed `timeline[].events[]` with 13 allowed event kinds. MediKristal has a closed top-level object without `reported_symptoms` and does not constrain the `events` property of timeline items. The common DTO schema at `urn:medikristal:contracts:domain:0.2.0` differs only in root title; the two v1 episode schema JSON objects are equal despite different raw bytes.

| Synthetic structural case | MediKristal v2 | Klinik v2 |
|---|---|---|
| Minimal common fixture | Accepted | Accepted |
| Add empty `reported_symptoms` | Refused | Accepted |
| Add unknown timeline event kind | Accepted | Refused |
| Add `intake_created` event kind | Accepted | Accepted |

These eight checks were executed with Draft 2020-12 validation and format checking against each actual schema. They are intentionally artificial shape tests: the digest is a placeholder, no application API, identity, patient data, clinical logic or valid casefile digest was tested. The differences are bidirectional; do not treat the shared ID/version as a sufficient compatibility signal. Keep producer identity and exact schema hash in validation and handoff decisions. A new owner-approved version or explicit adapter may be necessary; this wiki update neither changes schemas nor grants clinical authority.


**Sources:** `backend/medikristal/intake.py`, `backend/medikristal/episode_casefile.py`, `contracts/episode-de-soins-v2.schema.json`. The comparative fixture results are from V11; no new clinical or runtime qualification is asserted.
