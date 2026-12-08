# Protocols and Clinical Logic

## Transactional episode and decision boundaries

The 2.2 synthetic episode separates case revision, evaluation run, proposed actions, resource availability, accepted results, care plan and follow-up. The target module architecture assigns these records to their respective owners; the local demonstrator does not certify every target integration. The protocol example below is illustrative, not medical guidance or a validated clinical rule.

A use case checks principal, tenant, expected revision and invariants, commits state with its outbox, and performs external effects after commit. A delayed return must not overwrite a newer case version. `results.accepted`, `workflow.changed`, `care_plan.changed` and `followup.changed` are described operational events with minimal references, aggregate revisions and event IDs; they do not promise exactly-once cross-system delivery. The reader resolves references under current permission.

Qualification requires independent evidence for clinical logic, operational contracts, security and the actual deployment profile. See [Synthetic Episode and Independent Qualification](Synthetic-Episode-and-Independent-Qualification) and [Private Care Episode](Private-Care-Episode).

### Snapshot code landmarks (static review)

- `backend/medikristal/episodes.py` — `Input`, `Start`, `Observations`, `Order`
- `backend/medikristal/episode_rules.py` — `assessment`, `plans`
- `backend/medikristal/episode_tasks.py` — `acknowledge_simulated_task`
- `backend/medikristal/episode_routing.py` — `load_pathway`, `evaluate_pathway`
- `tests/test_episode_workflow.py` — `command`, `opened`, `collected`, `test_complete_automatic_lab_loop_and_correction`
- `tests/test_contract_runtime_parity.py` — `test_runtime_route_set_matches_contract_exactly`, `test_served_openapi_is_checked_in_contract`, `test_domain_errors_use_problem_json_and_correlation_id`, `test_packaged_runtime_assets_match_repository_sources`
- `tests/test_security_and_modes.py` — `test_at015_cross_tenant_uuid_does_not_leak`, `test_at023_paid_mode_does_not_grant_order_permission`, `test_missing_if_match_is_428`, `test_token_cli_emits_case_grants`

Owner documentation: `docs/02-architecture.md`, `docs/30-operational-contracts.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

MediKristal separates **medical knowledge** from **rules that act on patient context**.

## Why protocols are separate

A medical source may establish that a condition is associated with a symptom. A protocol establishes what should happen under defined conditions.

```text
knowledge assertion
≠ protocol rule
```

## Conceptual rule

```json
{
  "protocol_id": "protocol:adult_pneumonia_initial_assessment",
  "version": "1.0",
  "applies_to": {
    "age_min": 18,
    "jurisdiction": "CA-QC"
  },
  "trigger": {
    "all": [
      {"symptom": "symptom:fever"},
      {"symptom": "symptom:cough"}
    ]
  },
  "then": [
    {"consider_test": "test:oxygen_saturation"},
    {"consider_test": "test:chest_xray"}
  ],
  "provenance_refs": ["source:guideline-example"],
  "status": "under_review"
}
```

## Deterministic does not mean simplistic

MediKristal favors explicit and auditable execution. That can include deterministic rules, thresholds, decision trees, contraindication checks, and validated scoring systems.

Probabilistic medical information can still be represented, but it should remain explicit:

```text
model identity
version
inputs
calibration / evidence
output meaning
applicability
policy governing use
```

The goal is not to ban probability. It is to prevent hidden authority.

## Future standards

MediKristal can begin with simple JSON rules, then move toward standard computable representations:

- [Clinical Quality Language (CQL)](https://cql.hl7.org/)
- [FHIR Clinical Reasoning](https://hl7.org/fhir/clinicalreasoning-module.html)
- `PlanDefinition`
- `ActivityDefinition`
- `Library`
- `ValueSet`

## Required explanation

A protocol output should expose:

```text
which rule fired
which patient facts matched
which assertions were used
which source versions supported them
which warnings or exclusions applied
which Runtime Pack produced the result
```

## Safety boundary

MediKristal can support clinical reasoning without collapsing the distinction between information and professional decision.

```text
validated information / protocol output
≠ automated final clinical decision
```

## What the 2.2 episode runs

The [unified episode](Unified-Episode-Demo) applies a versioned fictitious procedure to answers collected in that episode. It compares available simulated exams, records authorization, reevaluates after an admitted result, and exposes corrections for a decision review. A completed task does not supply a result. See [the exchange boundary](Orgo-and-Result-Return). Real protocols still require admission for their intended scope.
