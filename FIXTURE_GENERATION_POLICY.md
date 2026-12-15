CONTINUUM

Fixture Generation Policy

Document: "FIXTURE_GENERATION_POLICY.md"
Project: CONTINUUM — SQLite Migration Assurance
Policy owner: Project engineering
Status: APPROVED — IMPLEMENTATION PENDING
Applies to: "build_fixture.py"
Policy version: 1.0

---

1. Purpose

This policy establishes the requirements governing the generation of the pre-migration SQLite fixture used by CONTINUUM.

The fixture provides a controlled and reproducible source database against which the migration from decimal monetary representation to integer cents can be evaluated.

The fixture generator must produce a known database state without compromising existing data, historical evidence or the integrity of the repository.

The governing principle is:

Fixture generation must establish a trustworthy test input without claiming to establish the correctness of the migration itself.

2. Scope and responsibility

The policy applies to the root-level "build_fixture.py" script.

Its responsibilities are limited to:

1. Creating the approved pre-migration database.
2. Populating it with the approved accounts and transactions.
3. Validating the generated database against its declared fixture contract.
4. Publishing the database safely.
5. Reporting the checks actually performed.

The fixture generator must not:

- Execute the migration.
- Modify "bank_ledger.py".
- Modify the migration or verification scripts.
- Replace existing fixtures.
- Delete historical evidence.
- Generate migration verification certificates.
- Claim that financial correctness has been independently established.
- Modify unrelated repository files.

3. Governing controls

FG-01 — Non-destructive operation

The fixture generator must never overwrite, delete, truncate or modify an existing fixture.

The designated output is:

"fixtures/pre_migration.db"

If the destination already exists, generation must stop.

The existing file must remain unchanged.

The generator must not silently select another filename to bypass this restriction.

Any alternative fixture location or filename requires an explicitly authorised execution configuration.

FG-02 — Atomic publication

The database must be constructed separately from its final destination.

The publication process must satisfy the following conditions:

1. Construction occurs in a temporary file within the designated fixture directory.
2. All required records are inserted.
3. The database is committed and closed.
4. All required fixture validations are performed.
5. The completed database is published atomically.
6. Publication must fail if the destination already exists.

An incomplete or invalid database must never be presented as the approved fixture.

Temporary files must be uniquely associated with their generating execution.

Cleanup may affect only temporary artifacts created by that execution.

The implementation must account for concurrent attempts to publish the same destination.

FG-03 — Deterministic logical contents

Identical approved inputs must produce identical logical fixture contents.

Determinism includes:

- Schema definitions.
- Account identities.
- Account attributes.
- Transaction identities.
- Transaction values.
- Transaction descriptions.
- Timestamps.
- Record counts.

Timestamps must be fixed rather than generated dynamically.

The primary acceptance requirement is logical reproducibility.

Byte-identical SQLite database files are not assumed and must not be claimed unless separately demonstrated.

FG-04 — Legacy schema fidelity

The fixture must represent the approved pre-migration database schema.

The expected legacy tables are:

Accounts

Column| SQLite type| Constraint
account_id| TEXT| PRIMARY KEY
balance| REAL| NOT NULL
status| TEXT| NOT NULL
opening_balance| REAL| NOT NULL
customer_id| TEXT| Nullable
created_at| TEXT| Nullable

Ledger

Column| SQLite type| Constraint
tx_id| INTEGER| PRIMARY KEY AUTOINCREMENT
account_id| TEXT| NOT NULL
amount| REAL| NOT NULL
type| TEXT| NOT NULL
related_account_id| TEXT| Nullable
timestamp| TEXT| NOT NULL
description| TEXT| Nullable

The fixture must not contain migration-only schema structures unless explicitly included in a subsequently approved schema amendment.

The implementation must preserve the distinction between the legacy monetary representation and the migrated integer-cents representation.

Schema fidelity must be established by inspection of the generated database, not inferred from successful script execution.

FG-05 — Population integrity

The approved fixture contains three accounts and six transactions.

Expected account identities:

- ACC-A
- ACC-B
- ACC-C

Expected transaction population:

- Six ledger records.
- No unexpected records.
- No duplicate account identities.
- Transaction identities preserved and reproducible.

The builder must validate the actual database population against the approved dataset.

FG-06 — Monetary integrity

Monetary values must be validated using exact decimal arithmetic.

The implementation must not rely on floating-point tolerances as its principal financial validation mechanism.

Requirements:

1. Monetary inputs must be explicitly defined.
2. Monetary values must be representable in whole cents.
3. Null, boolean, invalid and sub-cent monetary inputs must be rejected.
4. Conversion and comparison must use exact decimal arithmetic.
5. Invalid monetary data must cause generation to fail.

The legacy database may store monetary values using SQLite REAL because that is the representation under migration.

However, validation must not inherit the precision limitations of binary floating-point arithmetic.

FG-07 — Financial reconciliation

Every account must reconcile independently.

The governing equation is:

Closing balance = Opening balance + Sum of ledger movements

Expected account results:

Account| Opening balance| Net movements| Closing balance
ACC-A| R0.00| +R1,250.00| R1,250.00
ACC-B| R0.00| +R500.00| R500.00
ACC-C| R0.00| R0.00| R0.00

Reconciliation must be performed against the actual generated database.

A discrepancy must prevent publication.

This validation establishes consistency with the approved fixture data. It does not independently establish the correctness of a production banking ledger.

FG-08 — Transfer integrity

The fixture contains one reciprocal transfer.

Expected entries:

Attribute| Transfer out| Transfer in
Account| ACC-B| ACC-A
Amount| -R250.00| +R250.00
Related account| ACC-A| ACC-B
Type| Transfer Out| Transfer In

The generator must establish that:

- Both entries exist.
- Their account references are reciprocal.
- Their amounts have equal absolute values.
- Their signs are opposite.
- Their transaction types are correct.
- Their timestamps and other required relationship attributes satisfy the approved transfer contract.

A missing, duplicated or inconsistent transfer entry must prevent publication.

FG-09 — SQLite integrity

Before publication, the generated database must pass:

"PRAGMA integrity_check"

The expected result is:

"ok"

The implementation must also execute:

"PRAGMA foreign_key_check"

Any returned violations must be treated as a failure.

The absence of declared foreign keys in the approved legacy schema must not be misrepresented as proof of referential integrity.

Where relationships are not enforced by database constraints, they must be checked through explicit application-level validation.

FG-10 — Failure containment

The builder must fail closed.

If construction or validation fails:

- No incomplete destination fixture may be published.
- Existing fixtures must remain unchanged.
- Unrelated files must remain unchanged.
- Only temporary files created by the current execution may be removed.
- The failure must be reported clearly.

The builder must not suppress exceptions that indicate failed validation.

Failure cleanup must not become a mechanism for deleting historical artifacts.

FG-11 — Scope containment

The builder must operate within its designated project directory.

The approved destination is:

"fixtures/pre_migration.db"

The generator must not:

- Write to arbitrary locations.
- Modify source code outside its authorised scope.
- Delete existing directories.
- Clean unrelated temporary files.
- Modify Git history.
- Commit or push repository changes.

The creation of the fixture directory is permitted where it does not already exist.

FG-12 — Evidence discipline

The builder must distinguish between:

- Fixture construction.
- Fixture validation.
- Migration execution.
- Independent migration verification.

Its output may report:

- Fixture creation success or failure.
- Destination path.
- Account count.
- Transaction count.
- Schema validation result.
- Reconciliation result.
- Transfer validation result.
- SQLite integrity result.

It must not report:

- Migration success.
- Migration correctness.
- Independent verification.
- Production readiness.
- Financial-system assurance.

Those claims require separate evidence.

4. Approved fixture data contract

The initial fixture must contain the following dataset.

4.1 Accounts

Account ID| Opening balance| Closing balance| Status
ACC-A| R0.00| R1,250.00| Active
ACC-B| R0.00| R500.00| Active
ACC-C| R0.00| R0.00| Active

Customer identifiers:

- ACC-A: CUST-ACC-A
- ACC-B: CUST-ACC-B
- ACC-C: CUST-ACC-C

4.2 Transactions

Account| Amount| Type| Related account| Description
ACC-A| +R1,000.00| Deposit| NULL| Initial deposit
ACC-B| +R750.00| Deposit| NULL| Initial deposit
ACC-B| -R250.00| Transfer Out| ACC-A| Transfer to A
ACC-A| +R250.00| Transfer In| ACC-B| Transfer from B
ACC-A| -R250.00| Withdrawal| NULL| ATM
ACC-A| +R250.00| Deposit| NULL| Refund

4.3 Timestamp

All fixture timestamps must use the approved fixed UTC timestamp:

"2026-01-01T00:00:00+00:00"

This applies to account creation timestamps and ledger transaction timestamps.

Changing the timestamp requires a fixture contract amendment.

5. Acceptance criteria

The implementation must satisfy all applicable acceptance tests.

Test ID| Test| Required result
FG-T01| Initial construction| Approved fixture is created.
FG-T02| Existing destination| Generation refuses to overwrite.
FG-T03| Existing fixture preservation| Existing fixture hash remains unchanged.
FG-T04| Atomic publication| Incomplete construction is not published.
FG-T05| Schema fidelity| Actual schema matches approved legacy schema.
FG-T06| Account population| Exactly three approved accounts exist.
FG-T07| Transaction population| Exactly six approved transactions exist.
FG-T08| Monetary validation| Invalid and sub-cent inputs are rejected.
FG-T09| Account reconciliation| All three accounts reconcile.
FG-T10| Transfer integrity| Reciprocal transfer validation passes.
FG-T11| SQLite integrity| Integrity check returns "ok".
FG-T12| Foreign-key integrity| No foreign-key violations are returned.
FG-T13| Determinism| Repeated clean builds produce identical logical contents.
FG-T14| Failure containment| Failed construction leaves no published incomplete fixture.
FG-T15| Scope containment| Unrelated files remain unchanged.
FG-T16| Evidence discipline| Output reports only checks actually performed.

Every test must have an inspectable execution result.

A test that was not executed must be labelled NOT TESTED.

A test that fails must be recorded as FAIL.

A script that parses successfully must not be labelled functionally verified.

6. Implementation constraints

The implementation must:

1. Use the Python standard library unless an additional dependency is justified.
2. Preserve the approved legacy schema.
3. Use exact decimal arithmetic for financial validation.
4. Separate construction from publication.
5. Fail safely when the destination exists.
6. Avoid destructive cleanup.
7. Produce inspectable validation results.
8. Remain independent of the migration implementation.

The builder must not import migration logic to establish its own fixture validity.

7. Verification independence

Fixture validation and migration verification are separate responsibilities.

"build_fixture.py" establishes the source fixture.

"migrate_to_cents.py" performs the migration.

"verify_migration.py" independently evaluates the migration result.

The fixture builder must not determine migration success by inspecting the migration output.

The independent verifier must not rely exclusively on assertions made by the fixture builder or migration script.

8. Change control

Any change to the following requires explicit review:

- Fixture accounts.
- Transaction population.
- Monetary values.
- Schema definitions.
- Timestamp policy.
- Reconciliation rules.
- Transfer relationships.
- Publication behaviour.
- Validation requirements.

Historical fixtures must remain preserved.

Changes to the fixture contract must not silently redefine previously generated evidence.

9. Governance sequence

The project must follow this sequence:

Stage 1 — Policy

Establish and approve fixture-generation requirements.

Stage 2 — Implementation

Implement "build_fixture.py" against the approved requirements.

Stage 3 — Verification

Execute the acceptance tests and inspect the resulting evidence.

Stage 4 — Integration

Connect the verified fixture builder to the existing analytical pipeline.

No stage may be treated as complete merely because the subsequent stage has begun.

10. Current disposition

Stage| Status
Policy definition| APPROVED
Implementation| NOT STARTED
Verification| NOT STARTED
Integration| NOT STARTED

Policy conclusion:

The fixture generator is an assurance component. Its purpose is to establish a controlled, non-destructive and reproducible source database whose properties can be independently inspected.

Successful fixture generation is a prerequisite for migration testing, not evidence that migration correctness has been established.

---

End of policy document.
