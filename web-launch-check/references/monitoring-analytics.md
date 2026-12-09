# Monitoring, errors and analytics

Separate receipt of product events, captured errors and availability alerts. Use existing receipts rather than generating production noise. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

## Original checklist

### Website Analytics Configured

**ID:** MON-1 · **Base severity:** Medium · **Provenance:** Source item 19

Analytics records selected events; it is optional unless a measurement requirement says otherwise.

- **Say this to an agent:** “Check whether the named analytics event reached the intended property in the approved test. Record the consent context and don't send new events.”
- **Distinguish:** Delivery establishes that a tool received a measurement in one state; consent review checks whether it should have fired in that state. See [LEG-3: Cookie Consent Banner](legal-privacy.md#cookie-consent-banner).
- **Verify:** Review the intended measurement plan and observe permitted tag behavior across routes and consent states. Use an existing test receipt or owner-approved validation in a test property.
- **Pass:** Required events are evidenced and collection conforms to stated policy and consent behavior. An intentional no-analytics decision is N.A.
- **If it fails:** Fix event scope or consent handling and validate only in an authorized property.

## Additional checks

### Error Tracking

**ID:** MON-2 · **Base severity:** Medium · **Provenance:** Added check

Error tracking records application failures; alert delivery confirms someone will notice.

- **Say this to an agent:** “Review the existing test error receipt. Verify the expected project and version, and note whether sensitive fields were scrubbed.”
- **Distinguish:** Error tracking explains failures captured inside the app; uptime monitoring observes whether a target responds. See [MON-3: Uptime Monitoring](monitoring-analytics.md#uptime-monitoring).
- **Verify:** Review instrumentation, redaction and an existing receipt or approved staging test alert. Do not deliberately cause a live failure.
- **Pass:** Expected errors reach the right owner without exposing sensitive data, or delivery is marked unverified if not observed.
- **If it fails:** Configure actionable alerts, safe redaction and routing; test outside production where possible.

### Uptime Monitoring

**ID:** MON-3 · **Base severity:** Medium · **Provenance:** Added check

Uptime monitoring checks service availability from outside the application; a dashboard alone does not prove alert delivery.

- **Say this to an agent:** “Review the probe, alert destination and existing notification receipt. Distinguish a reachable page from a delivered alert; don't trigger one.”
- **Distinguish:** A passing availability probe does not establish that the full user journey works. See [OPS-4: Critical Path Smoke Test](ops-deploy.md#critical-path-smoke-test).
- **Verify:** Review monitor scope and recent healthy/incident evidence; use an owner-approved test notification without taking the site down.
- **Pass:** Critical endpoints are covered and alert delivery has evidence, where monitoring is in scope.
- **If it fails:** Add actionable checks and confirm the escalation path without creating a real outage.
