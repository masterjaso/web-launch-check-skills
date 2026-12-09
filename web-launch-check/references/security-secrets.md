# Security and secrets

Review the approved build, configuration and existing test evidence. Identify whether the finding concerns a credential, exposed source, access rules or a browser boundary. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Exposed API Keys and Secrets in Frontend Code

**ID:** SEC-1 · **Base severity:** Blocker · **Provenance:** Source item 3

A secret is a credential intended only for trusted systems, not a value shipped to visitors.

- **Say this to an agent:** “Check this release's browser assets for private credentials. Report file locations and rotation status, never the values.”
- **Distinguish:** A private credential must stay out of browser assets; a public project identifier can be shipped if its permissions are constrained. See [SEC-2: Public Keys Are Restricted](security-secrets.md#public-keys-are-restricted).
- **Verify:** Review approved source, release artifacts and first-party assets with a redacting scanner. Inspect match classifications locally; check exposure and rotation records without copying values.
- **Pass:** No unresolved private credential exposure in the reviewed release; public identifiers are routed to SEC-2.
- **If it fails:** Move secrets server-side, revoke or rotate exposed credentials, rebuild and redeploy through the owner.

## Additional checks

### Public Keys Are Restricted

**ID:** SEC-2 · **Base severity:** High · **Provenance:** Added check

A public-by-design key identifies a client or project; it is not an authorization boundary.

- **Say this to an agent:** “Identify which client keys are public by design and explain which restrictions apply to each. Redact values and don't change provider settings.”
- **Distinguish:** Key restrictions limit use of a client identifier; data policies decide who may read or change individual records. See [DAT-2: Database Access Rules (Row-level Security)](data-backups.md#database-access-rules-row-level-security).
- **Verify:** Identify the provider and key type from configuration, then inspect the applicable API, origin, quota or backend authorization controls. Use DAT-2 for browser-facing data.
- **Pass:** Each key has the provider-appropriate controls; no private capability depends on secrecy of a public key.
- **If it fails:** Apply provider-supported restrictions and enforce data permissions on the server.

### Dependencies and Source Maps Are Clean

**ID:** SEC-3 · **Base severity:** Medium · **Provenance:** Added check

A dependency advisory and a public source map are separate findings: one concerns vulnerable code, the other what is exposed.

- **Say this to an agent:** “Separate deployed dependency findings from public source-map findings. For each, show what is actually in this build.”
- **Distinguish:** An advisory is about affected code; a source map is about visibility. Neither proves a private credential was exposed. See [SEC-1: Exposed API Keys and Secrets in Frontend Code](security-secrets.md#exposed-api-keys-and-secrets-in-frontend-code).
- **Verify:** Review the production dependency inventory and triage advisories against deployed versions and paths. Review the build manifest and distribution policy for source maps.
- **Pass:** No unresolved material production advisory; any intentionally public maps are reviewed for sensitive content. If only one half was checked, report the other as unverified.
- **If it fails:** Patch or replace affected components; keep unneeded maps private or upload them only to the error tracker.

### Debug Output and Admin Routes Are Closed

**ID:** SEC-4 · **Base severity:** High · **Provenance:** Added check

An administrative route may be public-facing but must be protected; debug output must not expose internals.

- **Say this to an agent:** “Review the production flags and guards for the listed admin pages. Use the existing signed-out evidence; don't try undisclosed routes.”
- **Distinguish:** A publicly reachable login page can be intentional. Admin operations still need authorization after login. See [ABU-4: Authentication and Authorization](forms-abuse-auth.md#authentication-and-authorization).
- **Verify:** Review route guards, production flags and the build artifact allowlist. With authorized fixtures, observe the signed-out response of known routes; a login redirect can be valid.
- **Pass:** Known administrative functions enforce server-side access and production responses do not expose sensitive debug content.
- **If it fails:** Enforce server-side authorization and remove unintended diagnostic routes or verbose production errors.

### Cross-Origin and Cookie Settings

**ID:** SEC-5 · **Base severity:** Medium · **Provenance:** Added check

CORS governs browser access to cross-origin responses; cookie flags and CSRF controls protect different boundaries.

- **Say this to an agent:** “Review the allowed browser origins and session cookie settings for these known flows. Keep cross-origin reads, cookies and request protection separate.”
- **Distinguish:** CORS controls whether browser JavaScript can read another origin's response. Security headers and session settings each govern different behavior. See [NET-4: Security Headers](transport-headers.md#security-headers).
- **Verify:** Review configured origins, credentialed request behavior and session cookies in authorized browser DevTools. Assess CSRF separately for cookie-authenticated mutations.
- **Pass:** Credentialed origins are restricted appropriately; session attributes and CSRF controls match the app's flow. Public, non-credentialed resources may legitimately allow all origins.
- **If it fails:** Limit credentialed CORS, use explicit session cookie attributes, and add CSRF controls appropriate to the flow.
