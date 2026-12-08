# Clinical Epistemic States

A core MediKristal object is the **Clinical Epistemic State**: a representation of medical knowledge together with its provenance, scope, uncertainty, review state, and governance history.

## Three separate questions

```text
Does this claim exist in the system?

Is it usable for a defined purpose?

Has it been promoted for a defined trust surface?
```

These are not equivalent.

## Proposed lifecycle

```text
draft
  ↓
under_review
  ↓
working_accepted / disputed
  ↓
promoted for defined scope
  ↓
superseded or revoked when necessary
```

Disputed content may remain represented without being promoted.

## Scope belongs to the claim

Medical assertions often depend on:

- jurisdiction;
- population;
- age range;
- pregnancy applicability;
- care setting;
- product availability;
- guideline version;
- effective date;
- review/expiration date.

Therefore “promoted” should never silently mean “universally true forever.”

## Provenance chain

```text
MediKristal assertion
        ↓ supported_by
Guideline / terminology / government data / protocol
        ↓
source version + date + jurisdiction + original identifier
```

## Historical fidelity

When medical knowledge changes, the new version should not rewrite history.

A system must be able to reconstruct:

> **Why did this node or application produce this result on that date?**

That requires retaining the prior source versions, promoted state, protocol version, Runtime Pack identity, and relevant policy.

## Compile versus promote

```text
compile ≠ approve
```

A proposed mapping, translation, or protocol can be compiled and tested before it is accepted for a clinical trust surface.

## Référence propriétaire — snapshot du 7 décembre 2026

Engineering boundaries only; not clinical validation.

### Final-system boundary: MediKristal as an independent medical-domain application

**Status:** `TARGET_DESIGN` with a **synthetic engineering implementation observed in this source snapshot**. **API:** MediKristal `0.2.0`. **Scope:** FC-20 (medical domain), FC-18 (independent software diagnostics), FC-14 (identity/policy) of the kOA Digital Ecosystem architecture.

### Remaining major qualification steps

- Verify the dependency lock and full application suite in the declared Python 3.12 toolchain. An offline snapshot does not establish the current remote Git revision.
- Run a real PostgreSQL multi-process concurrency/recovery campaign and approved Docker deployment profile.
- Obtain independent security and clinical governance review, including intended use, clinical validation and privacy controls, before patient-facing deployment.
- If future MediKristal→Kristal/other adapter contracts are approved, add pinned producer/consumer fixtures and explicit enforcing policy at both ends.

Source du dépôt : `docs/FINAL_SYSTEM_ENGINEERING_BOUNDARY.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
