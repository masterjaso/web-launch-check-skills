# Operations, deploy and rollback

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Production Build and Environment Separation

**ID:** OPS-1 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Environment separation keeps production releases, credentials and data distinct from development or staging.
- **Verify:** Compare deployed revision and build evidence with intended release configuration. Compare settings by purpose or reference, not secret values.
- **Pass:** The intended revision is serving and uses the intended resources; test credentials and debugging are absent from production flows.
- **If it fails:** Deploy a reproducible production build and separate credentials and backing services.

### Rollback and Deploy Path

**ID:** OPS-2 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Rollback or forward recovery is the plan for restoring service without corrupting state.
- **Verify:** Inspect the runbook and recent rehearsal receipt, including migration compatibility and who makes the decision. Do not trigger a live rollback.
- **Pass:** Recovery has been rehearsed for relevant app and data changes and the outcome met documented expectations.
- **If it fails:** Rehearse on disposable infrastructure and document when rollback is unsafe and forward recovery is preferred.

### Domain, DNS and Email Delivery

**ID:** OPS-3 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** DNS resolves intended names; sending-domain authentication and actual email delivery are separate concerns.
- **Verify:** Verify the supported hostname records and TLS. If email is part of the product, inspect provider configuration and approved delivery receipts with SPF/DKIM/DMARC evidence as applicable.
- **Pass:** Relevant DNS and email components work as intended; if only one applies or was tested, name it explicitly. DNS records alone do not prove delivery.
- **If it fails:** Correct the applicable records and verify delivery using an approved test recipient without changing live DNS during review.

### Critical Path Smoke Test

**ID:** OPS-4 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** A smoke test demonstrates that a small set of critical user journeys works on a named environment and release.
- **Verify:** Walk read-only production paths and use staging, provider test mode or existing receipts for side-effecting paths unless separately authorized.
- **Pass:** Each stated critical journey has end-to-end evidence for its required environment; staging results do not silently substitute for production.
- **If it fails:** Fix the first broken step and repeat the scoped journey with safe fixtures.
