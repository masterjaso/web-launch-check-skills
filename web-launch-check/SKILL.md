---
name: web-launch-check
description: Review launch readiness for a website or browser-based app, investigate a specific release risk, or explain a web launch term. Use for prelaunch checks on security, privacy behavior, deployment, accessibility, performance and discoverability; not for visual design vocabulary or native app and game release reviews.
---

# Web Launch Check

Turn a web release question into a definition, a focused diagnosis, or an evidence-based readiness review. A browser game's public website, login or checkout can qualify; its gameplay, client packaging and store release do not.

## Pick the scope

- **Explain a term:** Find the heading or ID in the [check index](references/check-index.md). Give the meaning, the closest distinction, and a plain example. Do not run checks for a definition request.
- **Diagnose a symptom:** Start with the relevant domain below. Distinguish what was observed from what is only suspected, then identify the smallest check that would tell them apart. Add a neighboring domain only when it helps answer the question.
- **Review for launch:** A broad “is this ready/safe to launch?” means all applicable checks. “Core 20” means source items 1–20 only. For a named domain, run only that domain; for an ID or selected list, run only those checks. A narrow review cannot clear the release as a whole.

For a review, record the authorized URL or checkout, environment, revision if known, and the product's intended audiences and critical journeys. Inventory forms, accounts, payments, uploads, databases, third-party services and monitoring as applicable. Use the inputs already available; if you lack the deployed URL, record code-only limits rather than blocking useful work. If a build, a dashboard or an environment is missing, do not substitute a different one without saying so.

## Find the relevant checks

| Symptom, question or domain | Read |
| --- | --- |
| “Did we leak a key?”, debug behavior, dependencies, cross-origin access or session flags | [Security and secrets](references/security-secrets.md) · SEC |
| Certificate, HTTP redirects, HSTS, browser-blocked resources or embedding policies | [Transport and headers](references/transport-headers.md) · NET |
| “Do we need a cookie banner?”, actual collection, vendor inventory or privacy contact | [Legal and privacy](references/legal-privacy.md) · LEG |
| Spam, malformed input, excessive requests, login/admin access or uploads | [Forms, abuse and auth](references/forms-abuse-auth.md) · ABU |
| Private rows, data retention, deletion or tested recovery | [Data and backups](references/data-backups.md) · DAT |
| Wrong environment, rollback, DNS, delivery or release smoke test | [Operations and deploy](references/ops-deploy.md) · OPS |
| “Feels slow”, heavy pages, image bytes, interaction delays or cache behavior | [Performance](references/performance.md) · PRF |
| “Google can't find it”, wrong share preview, indexability or heading structure | [SEO and page metadata](references/seo-meta.md) · SEO |
| Image alternatives, contrast, keyboard, focus, form labels, zoom or motion | [Accessibility](references/accessibility.md) · A11Y |
| Mobile layout, broken links, error pages, calls to action and empty states | [UX and content](references/ux-content.md) · UX |
| Analytics events, error reporting, uptime and alert delivery | [Monitoring and analytics](references/monitoring-analytics.md) · MON |

## Turn a check into a useful prompt

The references give a short definition, a **Say this to an agent** example, the closest distinction, and the evidence required to pass. Replace the examples’ page, release or flow with the real approved scope. For a narrow request, return only the requested findings and limits; do not pull in the full checklist.

## Distinguish similar requests

- Security for launch is broader than a leaked-key check. For “did the AI expose a key?”, start at [SEC-1](references/security-secrets.md#exposed-api-keys-and-secrets-in-frontend-code), and use SEC-2 if the key is public by design. Check data access separately under DAT-2.
- A tag firing and a visitor agreeing to tracking are separate: MON-1 for measurement, LEG-4 for inventory, and LEG-3 for consent or opt-out.
- A slow-looking layout can be UX-1 or UX-6; measured page speed is PRF-2. Use [design-vocab](https://github.com/masterjaso/design-vocab-skills) for visual vocabulary or a design brief, and [game-vocab](https://github.com/masterjaso/game-vocab-skills) for player experience or game systems. Neither is needed to run this skill.

## Run and report

1. Follow the chosen references, prioritizing customer, data and operational risks. Begin with passive, read-only evidence from the approved source, release artifact, known first-party pages or owner-provided receipts. Keep requests bounded; inspect redirect destinations before following if scope is uncertain. Prefer local tools and note their limits.
2. A request for review is not permission to deploy, change data or settings, submit forms, send email, purchase, issue alerts, or transmit URLs/data to external analyzers. Do not run live bursts, password guessing or vulnerability exploitation. If a result needs stronger proof, propose the smallest approved staging/test-mode action and record it as unverified meanwhile. Do not copy secret values, personal data or raw credential-bearing headers into a report.
3. Give each check one status: **PASS** for sufficient observed evidence in the stated scope, **FAIL** for a concrete unmet applicable criterion, **N.A.** for evidenced nonapplicability, or **UNVERIFIED** for missing evidence (including partially checked requirements). Note covered samples and distinguish project targets from standards, suggestions and current vendor rules.
4. Report scope/environment, coverage, then a table: `ID | Check | Status | Severity | Evidence | Next step`. Put failures and unverified release-critical items first. Explain any severity change. Give counts, prioritized fixes, and what would close each evidence gap.
5. Use **Not ready** for confirmed blocking failures, **Evidence incomplete** for unverified release-critical items, **Ready with follow-ups** for accepted nonblocking issues, or **Ready for the reviewed scope** only when evidence warrants it. If a review is narrow, state that no overall launch verdict was reached. Findings about legal text, consent, or accessibility samples are not legal or conformance certification.

See the [check index](references/check-index.md) for all IDs and [sources and scope](references/sources.md) for attribution and standards.
