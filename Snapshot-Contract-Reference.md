# Contract shapes in the snapshot

**Current application reference:** [2.9 release](Release-2.9-and-Windows); the following extract is dated 7 December and not updated byte-for-byte to the 2.9 snapshot. v1 business contract remains 0.2.0. See [new Studio read-only endpoints](Corpus-Bridges-and-Native-Qualification).

**Snapshot / référence : 2026-12-07.** Documented contract, not authorization for patient data or production clinical use.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Unified-Episode-Demo) · [Home](Home)

## `contracts/openapi.json`

SHA-256: `5b3b9e29cce3888e3e92eae0e78f1567a2a35fff7d9c96e7473c7b1ad8fbf2ff`

OpenAPI `3.1.0` — MediKristal API — cible documentaire; version `0.2.0`. Routes below are declarations, not live checks.

| Method | Path | Operation / summary | Declared response codes |
|---|---|---|---|
| POST | `/bookings` | requestBooking | 202, default |
| GET | `/bookings/{booking_id}` | getBooking | 200, default |
| POST | `/bookings/{booking_id}/cancellations` | cancelBooking | 202, default |
| POST | `/bookings/{booking_id}/confirmations` | confirmBooking | 202, default |
| GET | `/capabilities` | getCapabilities | 200, default |
| GET | `/care-plans/{plan_id}` | getCarePlan | 200, default |
| POST | `/care-plans/{plan_id}/revisions` | reviseCarePlan | 200, default |
| POST | `/cases` | createCase | 201, default |
| GET | `/cases` | listCases | 200, default |
| GET | `/cases/{case_id}` | getCase | 200, default |
| POST | `/cases/{case_id}/care-plans` | createCarePlan | 200, default |
| GET | `/cases/{case_id}/care-plans` | listCaseCarePlans | 200, default |
| POST | `/cases/{case_id}/evaluations` | evaluateCase | 202, default |
| GET | `/cases/{case_id}/followups` | listCaseFollowUps | 200, default |
| POST | `/cases/{case_id}/observations` | recordObservation | 200, default |
| GET | `/cases/{case_id}/observations` | listObservations | 200, default |
| GET | `/cases/{case_id}/proposals` | listProposals | 200, default |
| POST | `/cases/{case_id}/result-batches` | receiveResultBatch | 200, default |
| POST | `/cases/{case_id}/transitions` | transitionCase | 200, default |
| POST | `/cases/{case_id}/treatment-evaluations` | evaluateTreatments | 202, default |
| GET | `/cases/{case_id}/treatment-options` | listTreatmentOptions | 200, default |
| GET | `/cases/{case_id}/workflows` | listCaseWorkflows | 200, default |
| GET | `/configuration` | getConfiguration | 200, default |
| POST | `/configuration/changes` | changeConfiguration | 200, default |
| POST | `/contributions` | submitContribution | 201, default |
| GET | `/contributions` | listContributions | 200, default |
| GET | `/contributions/{contribution_id}` | getContribution | 200, default |
| POST | `/contributions/{contribution_id}/reviews` | reviewContribution | 200, default |
| POST | `/cost-quotes` | createCostQuote | 201, default |
| GET | `/cost-quotes` | listCostQuotes | 200, default |
| GET | `/evaluations/{evaluation_id}` | getEvaluation | 200, default |
| POST | `/followups` | createFollowUp | 201, default |
| GET | `/followups/{task_id}` | getFollowUp | 200, default |
| POST | `/followups/{task_id}/transitions` | transitionFollowUp | 200, default |
| GET | `/imports/{operation_id}/report` | getImportReport | 200, default |
| POST | `/knowledge/activations` | activateRelease | 202, default |
| GET | `/knowledge/assertions` | searchAssertions | 200, default |
| GET | `/knowledge/concepts` | searchConcepts | 200, default |
| GET | `/knowledge/evidence` | listEvidence | 200, default |
| POST | `/knowledge/exports` | exportKnowledge | 202, default |
| GET | `/knowledge/models` | listModels | 200, default |
| GET | `/knowledge/optimization-policies` | listOptimizationPolicies | 200, default |
| GET | `/knowledge/protocols` | listProtocols | 200, default |
| POST | `/knowledge/releases` | buildRelease | 202, default |
| GET | `/knowledge/releases/{release_id}` | getRelease | 200, default |
| POST | `/knowledge/releases/{release_id}/decisions` | decideRelease | 202, default |
| GET | `/managed-resources` | listManagedResource | 200, default |
| POST | `/managed-resources` | createManagedResource | 201, default |
| GET | `/managed-resources/{item_id}` | getManagedResource | 200, default |
| POST | `/managed-resources/{item_id}/revisions` | reviseManagedResource | 200, default |
| POST | `/observations/{observation_id}/amendments` | amendObservation | 200, default |
| GET | `/operations/{operation_id}` | getOperation | 200, default |
| POST | `/orders` | requestOrder | 202, default |
| GET | `/orders/{order_id}` | getOrder | 200, default |
| POST | `/plans` | comparePlans | 202, default |
| GET | `/plans/{plan_id}` | getPlan | 200, default |
| GET | `/procedure-catalog` | listProcedureEntry | 200, default |
| POST | `/procedure-catalog` | createProcedureEntry | 201, default |
| GET | `/procedure-catalog/{item_id}` | getProcedureEntry | 200, default |
| POST | `/procedure-catalog/{item_id}/revisions` | reviseProcedureEntry | 200, default |
| POST | `/proposals/{proposal_id}/decisions` | decideProposal | 200, default |
| POST | `/providers/policies` | setProviderPolicy | 201, default |
| GET | `/providers/{provider_id}/usage` | getProviderUsage | 200, default |
| POST | `/resource-capabilities` | createResourceCapability | 201, default |
| GET | `/resource-capabilities` | listResourceCapabilities | 200, default |
| GET | `/resource-capabilities/{capability_id}` | getResourceCapability | 200, default |
| GET | `/resource-capabilities/{capability_id}/availability` | getAvailability | 200, default |
| POST | `/resource-capabilities/{capability_id}/availability` | recordAvailability | 201, default |
| POST | `/resource-capabilities/{capability_id}/revisions` | reviseResourceCapability | 200, default |
| GET | `/sites` | listSite | 200, default |
| POST | `/sites` | createSite | 201, default |
| GET | `/sites/{item_id}` | getSite | 200, default |
| POST | `/sites/{item_id}/revisions` | reviseSite | 200, default |
| POST | `/sources` | registerSource | 201, default |
| GET | `/sources` | listSources | 200, default |
| GET | `/sources/{source_id}` | getSource | 200, default |
| POST | `/sources/{source_id}/imports` | importSource | 202, default |
| POST | `/workflows` | createWorkflow | 201, default |
| GET | `/workflows/{workflow_id}` | getWorkflow | 200, default |
| POST | `/workflows/{workflow_id}/transitions` | transitionWorkflow | 200, default |

## `contracts/episode-de-soins-v2.schema.json`

SHA-256: `b1dcfda27e559cd1642a49fda3d79ee05d99bff69c124f44efcc247231d67e6b`

- `$id`: `"urn:medikristal:schema:episode-de-soins:2.0"`
- `title`: `"Projection privée d’un recueil et de son parcours unifié"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="medikristal.episode-de-soins/2.0" |
| `visibility` | yes | const="restricted" |
| `recipe` | yes | const="dossier-medical" |
| `primary_arketype` | yes | const="ARK-19" |
| `supporting_arketypes` | yes | const=["ARK-11","ARK-08"] |
| `episode` | yes | type="object"; additionalProperties=false |
| `observations` | yes | type="array"; items: type="object" |
| `timeline` | yes | type="array"; minItems=1; items: type="object" |
| `handoff` | yes | type="object" |
| `workflow` | yes | type="object" |
| `digest` | yes | type="string"; pattern="^sha256:[a-f0-9]{64}$" |
