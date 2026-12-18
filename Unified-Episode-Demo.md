# Run the unified episode demonstration

**Current release:** [2.9 Windows setup](Release-2.9-and-Windows). The workflow below remains a historical description of the synthetic unified episode; actual questions and contract versions depend on the installed release.

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Documented contract, not authorization for patient data or production clinical use.

**Snapshot references:** `contracts/openapi.json`, `contracts/episode-de-soins-v2.schema.json`.


Open **Nouveau recueil**, select a reason and choose **Préparer le résumé**. Use several reasons if you want to exercise the multi-selection interface. The reasons you select are recorded as reported information. The demonstration asks separately for its fictitious signs.

1. Select **Démarrer le parcours fictif**. Follow the questions on screen. For the standard two-exam fixture, answer **Non**, **Oui**, then **Non**.
2. Select **Autoriser le test rapide**. MediKristal records the demand. The worker receives it through the local queue and the Orgo double acknowledges it.
3. Select **Marquer la tâche simulée terminée**. The next state still shows a result pending.
4. Open **Laboratoire simulé**, submit **Positif**, and authorize **l’examen de confirmation** when it is presented. Complete the new simulated task and submit its **Positif** result.
5. Choose **Signer et clôturer**. You can then open **Corriger le résultat** on the confirmation, choose **Négatif**, and transmit the correction. The prior decision becomes a decision to review. Its history remains available.
6. Choose **Revenir au dossier d’épisode privé**. The requested revisions, answers, results and decisions belong to the episode created at the start. The export is a private MediKristal JSON projection.

## Useful alternate paths

- **Je ne sais toujours pas** at intake saves an unspecified reason. Missing responses are retained as such.
- **Je ne sais pas** in the fictitious questionnaire opens a review state when the answer is required for the next step.
- A task in the queue remains unacknowledged until the worker records the receipt. Reloading the episode reads the durable state.
- A corrected result is a new version. Replaying the same accepted version with the same content does not add a duplicate result.

[Windows setup](Release-2.2-and-Windows) · [Task and result integration](Orgo-and-Result-Return) · [Private care episode](Private-Care-Episode)

## Episode API v2 — source-defined surface

This is the synthetic engineering lane, distinct from the checked-in legacy API contract. `episodes.py` uses per-operation `episode:*` permissions, tenant/case access and explicit input models; mutation headers include `Idempotency-Key` and `If-Match` where declared. The local fictional demo access is confined to its configured local mode; it is not production authentication or authorization for patient information.

| Method | Route | Handler |
| --- | --- | --- |
| `GET` | `/api/v2/openapi.json` | `episode_schema` |
| `GET` | `/api/v2/catalog` | `catalog` |
| `GET` | `/api/v2/episodes` | `episodes` |
| `POST` | `/api/v2/episodes` | `start` |
| `GET` | `/api/v2/episodes/{episode_id}` | `episode` |
| `GET` | `/api/v2/episodes/{episode_id}/projection` | `episode_projection` |
| `POST` | `/api/v2/episodes/{episode_id}/observations` | `collect` |
| `POST` | `/api/v2/episodes/{episode_id}/grants` | `grant` |
| `POST` | `/api/v2/episodes/{episode_id}/orders` | `order` |
| `POST` | `/api/v2/episodes/{episode_id}/orders/{order_id}/task-completed` | `complete_task` |
| `POST` | `/api/v2/episodes/{episode_id}/orders/{order_id}/result` | `lab_result` |
| `POST` | `/api/v2/episodes/{episode_id}/orders/{order_id}/cancel` | `cancel_order` |
| `POST` | `/api/v2/episodes/{episode_id}/decision` | `decide` |
| `POST` | `/api/v2/episodes/{episode_id}/verified-outcome` | `verify_outcome` |
| `POST` | `/api/v2/episodes/{episode_id}/statistics-consent` | `consent` |
| `GET` | `/api/v2/resources` | `resources` |
| `PUT` | `/api/v2/resources/{code}` | `edit_resource` |
| `GET` | `/api/v2/statistics` | `statistics` |
| `GET` | `/api/v2/hospital-ops` | `hospital_ops` |
| `GET` | `/api/v2/references` | `search_references` |

The operation order is observation → order → task receipt → distinct result → decision. Cancellation, corrected result versions, consent and verified outcome have separate operations. The `task-completed` route is not a result, and the `decision` route is not a verified outcome. The route inventory is a static observation of the code, not proof that every call or deployment was exercised.
