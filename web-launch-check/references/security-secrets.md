# Security and secrets

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Exposed API Keys and Secrets in Frontend Code

**ID:** SEC-1 · **Base severity:** Blocker · **Provenance:** Source item 3

- **Meaning:** A secret is a credential intended only for trusted systems, not a value shipped to visitors.
- **Verify:** Review approved source, release artifacts and first-party assets with a redacting scanner. Inspect match classifications locally; check exposure and rotation records without copying values.
- **Pass:** No unresolved private credential exposure in the reviewed release; public identifiers are routed to SEC-2.
- **If it fails:** Move secrets server-side, revoke or rotate exposed credentials, rebuild and redeploy through the owner.

### Public Keys Are Restricted

**ID:** SEC-2 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** A public-by-design key identifies a client or project; it is not an authorization boundary.
- **Verify:** Identify the provider and key type from configuration, then inspect the applicable API, origin, quota or backend authorization controls. Use DAT-2 for browser-facing data.
- **Pass:** Each key has the provider-appropriate controls; no private capability depends on secrecy of a public key.
- **If it fails:** Apply provider-supported restrictions and enforce data permissions on the server.

### Dependencies and Source Maps Are Clean

**ID:** SEC-3 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** A dependency advisory and a public source map are separate findings: one concerns vulnerable code, the other what is exposed.
- **Verify:** Review the production dependency inventory and triage advisories against deployed versions and paths. Review the build manifest and distribution policy for source maps.
- **Pass:** No unresolved material production advisory; any intentionally public maps are reviewed for sensitive content. If only one half was checked, report the other as unverified.
- **If it fails:** Patch or replace affected components; keep unneeded maps private or upload them only to the error tracker.

### Debug Output and Admin Routes Are Closed

**ID:** SEC-4 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** An administrative route may be public-facing but must be protected; debug output must not expose internals.
- **Verify:** Review route guards, production flags and the build artifact allowlist. With authorized fixtures, observe the signed-out response of known routes; a login redirect can be valid.
- **Pass:** Known administrative functions enforce server-side access and production responses do not expose sensitive debug content.
- **If it fails:** Enforce server-side authorization and remove unintended diagnostic routes or verbose production errors.

### Cross-Origin and Cookie Settings

**ID:** SEC-5 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** CORS governs browser access to cross-origin responses; cookie flags and CSRF controls protect different boundaries.
- **Verify:** Review configured origins, credentialed request behavior and session cookies in authorized browser DevTools. Assess CSRF separately for cookie-authenticated mutations.
- **Pass:** Credentialed origins are restricted appropriately; session attributes and CSRF controls match the app's flow. Public, non-credentialed resources may legitimately allow all origins.
- **If it fails:** Limit credentialed CORS, use explicit session cookie attributes, and add CSRF controls appropriate to the flow.
