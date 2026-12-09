# Forms, abuse protection and access control

Separate input quality, abuse controls and access decisions. Prefer existing tests and review of the agreed implementation. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Form Data Validation

**ID:** ABU-1 · **Base severity:** High · **Provenance:** Source item 17

Input validation checks the allowed type, size and shape; output encoding and parameterized queries solve separate problems.

- **Say this to an agent:** “Check our form's server schema and existing boundary tests. Point out missing validation without sending real submissions.”
- **Distinguish:** A valid form can still be spam. Validation checks shape and bounds, not whether a submission is wanted. See [ABU-2: Spam and Abuse Protection on Forms](forms-abuse-auth.md#spam-and-abuse-protection-on-forms).
- **Verify:** Review server schemas and existing boundary tests; use approved non-delivering fixtures for missing, invalid and oversized inputs. Observe useful user-facing errors.
- **Pass:** Server rejects invalid input without unexpected side effects; relevant boundary tests and recoverable error states are evidenced.
- **If it fails:** Validate at the server boundary and handle errors without losing the visitor's valid input.

### Spam and Abuse Protection on Forms

**ID:** ABU-2 · **Base severity:** High · **Provenance:** Source item 18

Abuse protection limits unwanted submissions and their downstream cost; it does not establish ordinary input validity.

- **Say this to an agent:** “Check which controls protect this form before it creates work or sends email. Use existing test evidence, not a live submission burst.”
- **Distinguish:** Rate limits cap volume; abuse controls can also account for workflow cost, user experience and recovery. See [ABU-3: Rate Limiting on Sensitive Endpoints](forms-abuse-auth.md#rate-limiting-on-sensitive-endpoints).
- **Verify:** Review server-side controls and their placement before expensive work. Use existing staging or test-mode evidence rather than submitting a production burst.
- **Pass:** The owner-approved controls are enforced before side effects and evidenced in the intended scope; no one CAPTCHA product is required.
- **If it fails:** Apply proportionate limits, server-side challenge or other verified controls, with monitoring and accessible recovery.

## Additional checks

### Rate Limiting on Sensitive Endpoints

**ID:** ABU-3 · **Base severity:** High · **Provenance:** Added check

Rate limiting caps repeated operations over a defined window and scope.

- **Say this to an agent:** “Read the rate-limit policy and relevant unit tests for sensitive actions. Explain the limit, window and recovery without making repeated live requests.”
- **Distinguish:** A rate policy has a defined scope and window; it does not by itself establish that submissions are legitimate. See [ABU-2: Spam and Abuse Protection on Forms](forms-abuse-auth.md#spam-and-abuse-protection-on-forms).
- **Verify:** Check policy for cost-bearing or sensitive operations, including identity and shared-client behavior. Use unit or approved isolated staging tests, not live bursts or password guessing.
- **Pass:** The expected limit is enforced and recovery is intelligible; record the threshold, window and evidence. HTTP 429 is typical, not the only valid contract.
- **If it fails:** Apply server-side limits that fit the operation and explain how to retry or recover.

### Authentication and Authorization

**ID:** ABU-4 · **Base severity:** Blocker · **Provenance:** Added check

Authentication identifies the caller; authorization decides whether that caller may access the requested record or action.

- **Say this to an agent:** “Review the approved server-side permissions and existing role tests for this feature. Separate who can sign in from what they can access.”
- **Distinguish:** Route or operation checks and record-level access rules are related but need separate evidence. See [DAT-2: Database Access Rules (Row-level Security)](data-backups.md#database-access-rules-row-level-security).
- **Verify:** Review server-side route and operation checks and existing anonymous, wrong-role and cross-user fixtures. Use controlled test accounts and test-owned records only when approved.
- **Pass:** The relevant permission boundaries are enforced at the server and the main authorized flow still works.
- **If it fails:** Enforce role and object permissions at the operation boundary. Do not rely on UI hiding.

### File Upload Limits

**ID:** ABU-5 · **Base severity:** High · **Provenance:** Added check

Upload controls restrict file size, type, storage access and how user files are served.

- **Say this to an agent:** “Review the upload limit, storage rule and serving behavior using source and approved benign test receipts. Don't upload to production.”
- **Distinguish:** Allowed file type and size govern admission; storage permissions govern who can retrieve what was accepted. See [DAT-2: Database Access Rules (Row-level Security)](data-backups.md#database-access-rules-row-level-security).
- **Verify:** Review configured limits, file handling and storage policy. Use benign fixtures in an approved test environment; do not upload executable payloads to live sites.
- **Pass:** Unexpected file types and oversized files are rejected by policy, and stored files are served under the intended access and origin rules.
- **If it fails:** Validate server-side, isolate storage and serving, and apply bounded quotas and cleanup.
