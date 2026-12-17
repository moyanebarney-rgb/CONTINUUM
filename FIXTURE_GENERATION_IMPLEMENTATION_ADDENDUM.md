CONTINUUM

Fixture Generation Implementation Specification

Document: FIXTURE_GENERATION_IMPLEMENTATION_SPEC.md
Project: CONTINUUM — SQLite Migration Assurance
Applies to: "build_fixture.py"
Specification version: 1.0
Status: DRAFT — PENDING APPROVAL
Governing document: "FIXTURE_GENERATION_POLICY.md", Version 1.0

---

1. Purpose

This specification translates the approved Fixture Generation Policy into implementable engineering requirements.

The implementation must produce a controlled, reproducible legacy SQLite database while preserving existing fixtures and unrelated repository artifacts.

The implementation must remain independent of migration execution and migration verification.

2. Architectural structure

The implementation should separate six responsibilities.

Component| Responsibility
"validate_fixture_definition()"| Validate approved input definitions
"create_schema()"| Construct the exact legacy schema
"populate_fixture()"| Insert approved accounts and transactions
"validate_database()"| Inspect and validate the completed database
"publish_fixture()"| Safely publish the validated temporary database
"build_fixture()"| Coordinate the complete generation process

These responsibilities should remain independently testable.

3. Monetary representation

All authoritative monetary definitions must use Python "Decimal".

Monetary constants must originate from decimal strings rather than binary floating-point literals.

Example:

"Decimal("1250.00")"

The implementation must reject:

- Null monetary values.
- Boolean values.
- Invalid decimal values.
- Sub-cent values.
- Values that cannot be represented in whole cents.

The SQLite legacy schema must retain "REAL" monetary columns.

Consequently:

1. Decimal definitions remain authoritative.
2. Conversion to SQLite-compatible values occurs only at the storage boundary.
3. Database values are read back and validated.
4. Financial calculations use individually retrieved values converted back to Decimal.
5. SQLite floating-point aggregation must not be the principal reconciliation mechanism.

No floating-point tolerance may substitute for the approved exact-decimal validation.

4. Schema construction

"create_schema()" must create exactly the approved legacy tables.

The implementation must preserve:

- Account column names and order.
- Ledger column names and order.
- Declared SQLite types.
- Primary keys.
- NOT NULL constraints.
- AUTOINCREMENT behaviour.

It must not introduce migration-only structures.

Schema validation must inspect the actual generated database using SQLite metadata.

5. Population

The approved population must be defined in one authoritative location.

Expected accounts:

- ACC-A
- ACC-B
- ACC-C

Expected transactions: six.

Transaction IDs must be reproducible, with the expected initial sequence of 1–6.

Validation must compare actual database records against the approved definitions, not merely compare total record counts.

6. Financial reconciliation

"validate_database()" must independently calculate each account's closing balance.

Governing equation:

Closing balance = Opening balance + Sum of ledger movements.

The calculation must:

1. Retrieve individual ledger movements.
2. Convert their stored representations into validated Decimal values.
3. Sum using Decimal arithmetic.
4. Compare against the approved closing balance.
5. Fail on any discrepancy.

All three accounts must reconcile.

7. Transfer validation

The implementation must explicitly validate the reciprocal transfer.

Required relationship:

- ACC-B: Transfer Out, -R250.00, related account ACC-A.
- ACC-A: Transfer In, +R250.00, related account ACC-B.

Validation must establish:

- Exactly two corresponding transfer entries.
- Correct transaction types.
- Reciprocal account references.
- Opposite signs.
- Equal absolute amounts.
- Matching approved timestamps.
- Correct transaction descriptions.

8. SQLite integrity

Before publication, the database must pass:

"PRAGMA integrity_check"

Expected result: "ok".

The implementation must also execute:

"PRAGMA foreign_key_check"

No violations may be returned.

Because the approved legacy schema does not declare foreign keys, the implementation must separately validate application-level account and transfer relationships.

9. Atomic publication

The final destination is:

"fixtures/pre_migration.db"

The publication process must:

1. Create the fixture directory if necessary.
2. Refuse to proceed if the destination exists.
3. Construct the database in a uniquely named temporary file in the same directory.
4. Populate the temporary database.
5. Commit and close the database connection.
6. Execute all required validations.
7. Publish the completed file atomically.
8. Refuse publication if another execution has already created the destination.
9. Clean up only temporary artifacts belonging to the current execution.

The implementation must not rely exclusively on an initial existence check to prevent concurrent publication.

An atomic no-overwrite publication mechanism must be used and tested on the target Colab filesystem.

A publication failure must not result in a partial destination fixture.

10. Failure containment

All failure paths must preserve:

- Existing fixture files.
- Existing historical evidence.
- Unrelated repository files.
- Source code outside the authorised implementation scope.

Temporary cleanup must be restricted to files created by the current execution.

Validation failures must propagate as failures and must not be suppressed.

11. Evidence output

The builder must report only checks actually performed.

Required output fields:

- Construction result.
- Destination path.
- Account count.
- Transaction count.
- Schema validation.
- Monetary validation.
- Reconciliation.
- Transfer integrity.
- SQLite integrity.
- Foreign-key check.

The output must not claim migration success, migration correctness, independent verification or production readiness.

12. Acceptance-test traceability

Policy test| Implementation responsibility
FG-T01| Construction and publication
FG-T02| No-overwrite protection
FG-T03| Existing-file hash preservation
FG-T04| Atomic publication
FG-T05| Schema validation
FG-T06| Account population validation
FG-T07| Transaction population validation
FG-T08| Decimal input validation
FG-T09| Account reconciliation
FG-T10| Reciprocal transfer validation
FG-T11| SQLite integrity
FG-T12| Foreign-key check
FG-T13| Logical determinism
FG-T14| Failure containment
FG-T15| Scope containment
FG-T16| Evidence discipline

Every acceptance test must have an inspectable result.

Untested requirements must remain labelled NOT TESTED.

13. Implementation boundaries

The implementation is limited to:

"build_fixture.py"

The implementation must not modify:

- "bank_ledger.py"
- "migrate_to_cents.py"
- "migrate_to_cents_patched.py"
- "verify_migration.py"
- Historical evidence.
- Existing fixtures.

No migration execution, Git commit or push is authorised by this specification.

14. Completion criteria

Implementation may be considered complete only when:

1. All six architectural responsibilities are implemented.
2. All twelve policy controls have implementation traceability.
3. All sixteen acceptance tests have been executed.
4. Results have been inspected.
5. Failures have been resolved or explicitly dispositioned.
6. The implementation remains within its authorised scope.

Successful implementation does not itself constitute verification.

15. Current disposition

Stage| Status
Policy| APPROVED
Implementation specification| DRAFT
Implementation| NOT STARTED
Verification| NOT STARTED
Integration| NOT STARTED

End of specification.
