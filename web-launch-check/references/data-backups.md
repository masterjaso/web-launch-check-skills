# Data and backups

Start with which records exist, who can use them and how to recover them. A policy or backup receipt is not proof of a successful restore. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Additional checks

### Backups and a Tested Restore

**ID:** DAT-1 · **Base severity:** High · **Provenance:** Added check

A backup is a retained copy; restore evidence shows it can actually meet recovery goals.

- **Say this to an agent:** “Check whether a recent isolated restore recovered the data and files this app needs. Report recovery goals and compare them with the receipt.”
- **Distinguish:** Rolling back a build restores application code; it does not necessarily recover lost data. See [OPS-2: Rollback and Deploy Path](ops-deploy.md#rollback-and-deploy-path).
- **Verify:** Review coverage of database, uploads and other required state; compare retention and recovery targets to a recent isolated restore receipt.
- **Pass:** A recent representative restore met the stated recovery targets. A confirmed missing plan fails; lack of access to verify a claimed restore is unverified.
- **If it fails:** Automate backups as appropriate and rehearse recovery on disposable infrastructure, never over production.

### Database Access Rules (Row-level Security)

**ID:** DAT-2 · **Base severity:** Blocker · **Provenance:** Added check

Data access rules enforce which records and operations a caller may use; RLS is one implementation.

- **Say this to an agent:** “Read the data-access policy and existing test-owned role receipts. Tell me which access is intentional and which boundaries still need proof.”
- **Distinguish:** Seeing a sign-in screen or button restriction is not evidence that the underlying records are protected. See [ABU-4: Authentication and Authorization](forms-abuse-auth.md#authentication-and-authorization).
- **Verify:** Inspect supported authorization policies, storage scopes and controlled test evidence using approved fixtures and test-owned records. Do not probe live private data.
- **Pass:** Public and signed-in roles have only intended read/write access. Public content may be readable by design; unexpected exposure is not acceptable.
- **If it fails:** Apply least-privilege rules at the database or service boundary and add role/object regression tests.

### Retention and Deletion

**ID:** DAT-3 · **Base severity:** Medium · **Provenance:** Added check

Retention sets how long each data class remains; deletion is the process for removing it where applicable.

- **Say this to an agent:** “Compare what we promise to retain with the actual schedules, storage and deletion evidence. Don't delete anything.”
- **Distinguish:** Removing a live record and aging out recoverable backup copies can follow different timelines. See [DAT-1: Backups and a Tested Restore](data-backups.md#backups-and-a-tested-restore).
- **Verify:** Compare documented retention with database jobs, vendor policies, logs, backups and deletion receipts; use disposable data for an authorized test.
- **Pass:** Observed retention and deletion match owner-approved promises, with legal holds or backup expiry described. Never delete real records as part of review.
- **If it fails:** Document and implement retention and a verifiable request path for each relevant data store.
