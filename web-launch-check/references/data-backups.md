# Data and backups

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Backups and a Tested Restore

**ID:** DAT-1 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** A backup is a retained copy; restore evidence shows it can actually meet recovery goals.
- **Verify:** Review coverage of database, uploads and other required state; compare retention and recovery targets to a recent isolated restore receipt.
- **Pass:** A recent representative restore met the stated recovery targets. A confirmed missing plan fails; lack of access to verify a claimed restore is unverified.
- **If it fails:** Automate backups as appropriate and rehearse recovery on disposable infrastructure, never over production.

### Database Access Rules (Row-level Security)

**ID:** DAT-2 · **Base severity:** Blocker · **Provenance:** Added check

- **Meaning:** Data access rules enforce which records and operations a caller may use; RLS is one implementation.
- **Verify:** Inspect supported authorization policies, storage scopes and controlled test evidence using approved fixtures and test-owned records. Do not probe live private data.
- **Pass:** Public and signed-in roles have only intended read/write access. Public content may be readable by design; unexpected exposure is not acceptable.
- **If it fails:** Apply least-privilege rules at the database or service boundary and add role/object regression tests.

### Retention and Deletion

**ID:** DAT-3 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Retention sets how long each data class remains; deletion is the process for removing it where applicable.
- **Verify:** Compare documented retention with database jobs, vendor policies, logs, backups and deletion receipts; use disposable data for an authorized test.
- **Pass:** Observed retention and deletion match owner-approved promises, with legal holds or backup expiry described. Never delete real records as part of review.
- **If it fails:** Document and implement retention and a verifiable request path for each relevant data store.
