# Operations, deploy and rollback

Identify the exact revision and environment first. Configuration, delivery and a completed user journey need different proof. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Additional checks

### Production Build and Environment Separation

**ID:** OPS-1 · **Base severity:** High · **Provenance:** Added check

Environment separation keeps production releases, credentials and data distinct from development or staging.

- **Say this to an agent:** “Compare the deployed revision and permitted settings with the approved release. Report mismatches without copying any secret values.”
- **Distinguish:** The right deployment is a prerequisite; a tested journey is evidence that the deployment works. See [OPS-4: Critical Path Smoke Test](ops-deploy.md#critical-path-smoke-test).
- **Verify:** Compare deployed revision and build evidence with intended release configuration. Compare settings by purpose or reference, not secret values.
- **Pass:** The intended revision is serving and uses the intended resources; test credentials and debugging are absent from production flows.
- **If it fails:** Deploy a reproducible production build and separate credentials and backing services.

### Rollback and Deploy Path

**ID:** OPS-2 · **Base severity:** High · **Provenance:** Added check

Rollback or forward recovery is the plan for restoring service without corrupting state.

- **Say this to an agent:** “Show the exact rollback target for this release and the latest rehearsal evidence. Review migration compatibility without deploying or reverting anything.”
- **Distinguish:** A usable rollback target and a recoverable state backup are different safeguards. See [DAT-1: Backups and a Tested Restore](data-backups.md#backups-and-a-tested-restore).
- **Verify:** Inspect the runbook and recent rehearsal receipt, including migration compatibility and who makes the decision. Do not trigger a live rollback.
- **Pass:** Recovery has been rehearsed for relevant app and data changes and the outcome met documented expectations.
- **If it fails:** Rehearse on disposable infrastructure and document when rollback is unsafe and forward recovery is preferred.

### Domain, DNS and Email Delivery

**ID:** OPS-3 · **Base severity:** High · **Provenance:** Added check

DNS resolves intended names; sending-domain authentication and actual email delivery are separate concerns.

- **Say this to an agent:** “Verify the intended domain and email configuration from published records and any provided delivery receipts. Don't send email.”
- **Distinguish:** DNS records, HTTPS reachability and delivery to a real inbox are separate checks. See [NET-1: Enforce HTTPS](transport-headers.md#enforce-https).
- **Verify:** Verify the supported hostname records and TLS. If email is part of the product, inspect provider configuration and approved delivery receipts with SPF/DKIM/DMARC evidence as applicable.
- **Pass:** Relevant DNS and email components work as intended; if only one applies or was tested, name it explicitly. DNS records alone do not prove delivery.
- **If it fails:** Correct the applicable records and verify delivery using an approved test recipient without changing live DNS during review.

### Critical Path Smoke Test

**ID:** OPS-4 · **Base severity:** High · **Provenance:** Added check

A smoke test demonstrates that a small set of critical user journeys works on a named environment and release.

- **Say this to an agent:** “Use the approved test-mode smoke evidence to check the main customer journey end to end. Report any step not verified on this revision.”
- **Distinguish:** An uptime check can pass while a checkout, signup or other multi-step journey fails. See [MON-3: Uptime Monitoring](monitoring-analytics.md#uptime-monitoring).
- **Verify:** Walk read-only production paths and use staging, provider test mode or existing receipts for side-effecting paths unless separately authorized.
- **Pass:** Each stated critical journey has end-to-end evidence for its required environment; staging results do not silently substitute for production.
- **If it fails:** Fix the first broken step and repeat the scoped journey with safe fixtures.
