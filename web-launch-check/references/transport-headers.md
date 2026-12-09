# Transport, HTTPS and security headers

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Enforce HTTPS

**ID:** NET-1 · **Base severity:** Blocker · **Provenance:** Source item 4

- **Meaning:** HTTPS protects traffic in transit; an HTTP redirect upgrades visitors who first use HTTP.
- **Verify:** Check the approved production hostname and representative paths with normal TLS certificate verification. For example, inspect HTTP then HTTPS with curl -sSI --max-time 10 or an equivalent bounded GET if HEAD is unsupported.
- **Pass:** Expected public entry points use valid HTTPS, and any served HTTP endpoint redirects safely or is intentionally unavailable. No certificate bypass was used.
- **If it fails:** Fix certificate coverage and move traffic to the intended HTTPS destination.

### HSTS (Strict-Transport-Security)

**ID:** NET-2 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** HSTS tells browsers that have received the policy over HTTPS to use HTTPS for subsequent visits; preload is separate.
- **Verify:** Inspect Strict-Transport-Security on HTTPS responses and review the configured scope. Assess preload against current requirements only if requested; a preload directive is not evidence of inclusion.
- **Pass:** The deployed max-age matches the approved rollout; any includeSubDomains or preload scope was explicitly considered and verified when applicable.
- **If it fails:** Roll out HSTS deliberately after verifying HTTPS across the affected names; do not submit for preload as part of review.

### No Mixed Content

**ID:** NET-3 · **Base severity:** High · **Provenance:** Added check

- **Meaning:** Mixed content is an insecure subresource request from a secure page, not merely an HTTP link or a string in a bundle.
- **Verify:** Inspect actual request URLs and console messages on representative rendered journeys, including dynamically loaded resources.
- **Pass:** No insecure resources are loaded, upgraded unexpectedly or blocked on tested pages; a source-only check does not clear browser behavior.
- **If it fails:** Serve resources over HTTPS, replace incompatible dependencies or remove them.

### Security Headers

**ID:** NET-4 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Response headers express distinct policies for content execution, embedding, referrers, MIME interpretation and capabilities.
- **Verify:** Inspect deployed headers on representative HTML and sensitive responses. Distinguish enforced from report-only CSP; check that expected embeds and integrations are compatible.
- **Pass:** Policies meet the site's stated security and embedding needs. Missing optional policies are recommendations unless a relevant requirement makes them necessary.
- **If it fails:** Use the narrow policy accepted by the application and test changes in staging before enforcing them.

### Canonical Hostname and Redirects

**ID:** NET-5 · **Base severity:** Low · **Provenance:** Added check

- **Meaning:** Canonical hostname routing consolidates the hosts the site actually supports; SEO canonical tags are separate.
- **Verify:** List intended host and scheme variants, then check each allowed variant with bounded requests. Inspect redirects before following; do not assume www exists for a subdomain.
- **Pass:** Each supported variant reaches the intended HTTPS URL without loops, unintended host changes or broken path/query behavior.
- **If it fails:** Consolidate platform redirects and retain only the supported hostnames.
