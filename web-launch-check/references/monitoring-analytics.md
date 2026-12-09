# Monitoring, errors and analytics

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Website Analytics Configured

**ID:** MON-1 · **Base severity:** Medium · **Provenance:** Source item 19

- **Meaning:** Analytics records selected events; it is optional unless a measurement requirement says otherwise.
- **Verify:** Review the intended measurement plan and observe permitted tag behavior across routes and consent states. Use an existing test receipt or owner-approved validation in a test property.
- **Pass:** Required events are evidenced and collection conforms to stated policy and consent behavior. An intentional no-analytics decision is N.A.
- **If it fails:** Fix event scope or consent handling and validate only in an authorized property.

### Error Tracking

**ID:** MON-2 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Error tracking records application failures; alert delivery confirms someone will notice.
- **Verify:** Review instrumentation, redaction and an existing receipt or approved staging test alert. Do not deliberately cause a live failure.
- **Pass:** Expected errors reach the right owner without exposing sensitive data, or delivery is marked unverified if not observed.
- **If it fails:** Configure actionable alerts, safe redaction and routing; test outside production where possible.

### Uptime Monitoring

**ID:** MON-3 · **Base severity:** Medium · **Provenance:** Added check

- **Meaning:** Uptime monitoring checks service availability from outside the application; a dashboard alone does not prove alert delivery.
- **Verify:** Review monitor scope and recent healthy/incident evidence; use an owner-approved test notification without taking the site down.
- **Pass:** Critical endpoints are covered and alert delivery has evidence, where monitoring is in scope.
- **If it fails:** Add actionable checks and confirm the escalation path without creating a real outage.
