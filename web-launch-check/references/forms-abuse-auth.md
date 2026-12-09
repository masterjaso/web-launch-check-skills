# Forms, abuse protection and access control

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Form Data Validation

**ID:** ABU-1 · **Base severity:** High · **Provenance:** Source item 17

- **Meaning:** Input validation checks the allowed type, size and shape; output encoding and parameterized queries solve separate problems.
- **Verify:** Review server schemas and existing boundary tests; use approved non-delivering fixtures for missing, invalid and oversized inputs. Observe useful user-facing errors.
- **Pass:** Server rejects invalid input without unexpected side effects; relevant boundary tests and recoverable error states are evidenced.
- **If it fails:** Validate at the server boundary and handle errors without losing the visitor's valid input.

### Spam and Abuse Protection on Forms

**ID:** ABU-2 · **Base severity:** High · **Provenance:** Source item 18

- **Meaning:** Abuse protection limits unwanted submissions and their downstream cost; it does not establish ordinary input validity.
- **Verify:** Review server-side controls and their placement before expensive work. Use existing staging or test-mode evidence rather than submitting a production burst.
- **Pass:** The owner-approved controls are enforced before side effects and evidenced in the intended scope; no one CAPTCHA product is required.
- **If it fails:** Apply proportionate limits, server-side challenge or other verified controls, with monitoring and accessible recovery.

### Rate Limiting on Sensitive Endpoints

**ID:** ABU-3 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Rate limiting caps repeated operations over a defined window and scope.
- **Verify:** Check policy for cost-bearing or sensitive operations, including identity and shared-client behavior. Use unit or approved isolated staging tests, not live bursts or password guessing.
- **Pass:** The expected limit is enforced and recovery is intelligible; record the threshold, window and evidence. HTTP 429 is typical, not the only valid contract.
- **If it fails:** Apply server-side limits that fit the operation and explain how to retry or recover.

### Authentication and Authorization

**ID:** ABU-4 · **Base severity:** Blocker · **Provenance:** Added check

- **Meaning:** Authentication identifies the caller; authorization decides whether that caller may access the requested record or action.
- **Verify:** Review server-side route and operation checks and existing anonymous, wrong-role and cross-user fixtures. Use controlled test accounts and test-owned records only when approved.
- **Pass:** The relevant permission boundaries are enforced at the server and the main authorized flow still works.
- **If it fails:** Enforce role and object permissions at the operation boundary. Do not rely on UI hiding.

### File Upload Limits

**ID:** ABU-5 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Upload controls restrict file size, type, storage access and how user files are served.
- **Verify:** Review configured limits, file handling and storage policy. Use benign fixtures in an approved test environment; do not upload executable payloads to live sites.
- **Pass:** Unexpected file types and oversized files are rejected by policy, and stored files are served under the intended access and origin rules.
- **If it fails:** Validate server-side, isolate storage and serving, and apply bounded quotas and cleanup.
