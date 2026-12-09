# Check index

Choose a check by ID or open a domain from [the entrypoint](../SKILL.md). Use only numbered rows for a Core 20 review. Base severity is a starting point; release impact depends on the actual site and evidence. A narrow review does not clear the entire launch.

| ID | Check | Base severity | Source | Domain |
| --- | --- | --- | --- | --- |
| SEC-1 | [Exposed API Keys and Secrets in Frontend Code](security-secrets.md#exposed-api-keys-and-secrets-in-frontend-code) | Blocker | 3 | Security and secrets |
| SEC-2 | [Public Keys Are Restricted](security-secrets.md#public-keys-are-restricted) | High | Added | Security and secrets |
| SEC-3 | [Dependencies and Source Maps Are Clean](security-secrets.md#dependencies-and-source-maps-are-clean) | Medium | Added | Security and secrets |
| SEC-4 | [Debug Output and Admin Routes Are Closed](security-secrets.md#debug-output-and-admin-routes-are-closed) | High | Added | Security and secrets |
| SEC-5 | [Cross-Origin and Cookie Settings](security-secrets.md#cross-origin-and-cookie-settings) | Medium | Added | Security and secrets |
| NET-1 | [Enforce HTTPS](transport-headers.md#enforce-https) | Blocker | 4 | Transport and headers |
| NET-2 | [HSTS (Strict-Transport-Security)](transport-headers.md#hsts-strict-transport-security) | Medium | Added | Transport and headers |
| NET-3 | [No Mixed Content](transport-headers.md#no-mixed-content) | High | Added | Transport and headers |
| NET-4 | [Security Headers](transport-headers.md#security-headers) | Medium | Added | Transport and headers |
| NET-5 | [Canonical Hostname and Redirects](transport-headers.md#canonical-hostname-and-redirects) | Low | Added | Transport and headers |
| LEG-1 | [Privacy Policy](legal-privacy.md#privacy-policy) | Blocker | 1 | Legal and privacy |
| LEG-2 | [Terms and Conditions](legal-privacy.md#terms-and-conditions) | High | 2 | Legal and privacy |
| LEG-3 | [Cookie Consent Banner](legal-privacy.md#cookie-consent-banner) | Blocker | 5 | Legal and privacy |
| LEG-4 | [Third-party Script and Embed Inventory](legal-privacy.md#third-party-script-and-embed-inventory) | High | Added | Legal and privacy |
| LEG-5 | [Privacy Contact and Request Path](legal-privacy.md#privacy-contact-and-request-path) | Medium | Added | Legal and privacy |
| ABU-1 | [Form Data Validation](forms-abuse-auth.md#form-data-validation) | High | 17 | Forms, abuse and auth |
| ABU-2 | [Spam and Abuse Protection on Forms](forms-abuse-auth.md#spam-and-abuse-protection-on-forms) | High | 18 | Forms, abuse and auth |
| ABU-3 | [Rate Limiting on Sensitive Endpoints](forms-abuse-auth.md#rate-limiting-on-sensitive-endpoints) | High | Added | Forms, abuse and auth |
| ABU-4 | [Authentication and Authorization](forms-abuse-auth.md#authentication-and-authorization) | Blocker | Added | Forms, abuse and auth |
| ABU-5 | [File Upload Limits](forms-abuse-auth.md#file-upload-limits) | High | Added | Forms, abuse and auth |
| DAT-1 | [Backups and a Tested Restore](data-backups.md#backups-and-a-tested-restore) | High | Added | Data and backups |
| DAT-2 | [Database Access Rules (Row-level Security)](data-backups.md#database-access-rules-row-level-security) | Blocker | Added | Data and backups |
| DAT-3 | [Retention and Deletion](data-backups.md#retention-and-deletion) | Medium | Added | Data and backups |
| OPS-1 | [Production Build and Environment Separation](ops-deploy.md#production-build-and-environment-separation) | High | Added | Operations and deploy |
| OPS-2 | [Rollback and Deploy Path](ops-deploy.md#rollback-and-deploy-path) | High | Added | Operations and deploy |
| OPS-3 | [Domain, DNS and Email Delivery](ops-deploy.md#domain-dns-and-email-delivery) | High | Added | Operations and deploy |
| OPS-4 | [Critical Path Smoke Test](ops-deploy.md#critical-path-smoke-test) | High | Added | Operations and deploy |
| PRF-1 | [Image Compression and Size Optimization](performance.md#image-compression-and-size-optimization) | Medium | 11 | Performance |
| PRF-2 | [Page Load Speed Test](performance.md#page-load-speed-test) | High | 12 | Performance |
| PRF-3 | [JavaScript and CSS Weight](performance.md#javascript-and-css-weight) | Medium | Added | Performance |
| PRF-4 | [Compression and Caching](performance.md#compression-and-caching) | Medium | Added | Performance |
| SEO-1 | [Meta Title and Description](seo-meta.md#meta-title-and-description) | Medium | 6 | SEO and metadata |
| SEO-2 | [Social Share Preview Image (Open Graph)](seo-meta.md#social-share-preview-image-open-graph) | Medium | 7 | SEO and metadata |
| SEO-3 | [Favicon](seo-meta.md#favicon) | Low | 8 | SEO and metadata |
| SEO-4 | [Sitemap and robots.txt](seo-meta.md#sitemap-and-robotstxt) | Medium | 9 | SEO and metadata |
| SEO-5 | [Indexability and Canonical URL](seo-meta.md#indexability-and-canonical-url) | Blocker | Added | SEO and metadata |
| SEO-6 | [Heading Structure](seo-meta.md#heading-structure) | Low | Added | SEO and metadata |
| A11Y-1 | [Image Alt Text](accessibility.md#image-alt-text) | Medium | 10 | Accessibility |
| A11Y-2 | [Color Contrast](accessibility.md#color-contrast) | High | 13 | Accessibility |
| A11Y-3 | [Keyboard and Visible Focus](accessibility.md#keyboard-and-visible-focus) | High | Added | Accessibility |
| A11Y-4 | [Form Labels and Error Messages](accessibility.md#form-labels-and-error-messages) | Medium | Added | Accessibility |
| A11Y-5 | [Language, Zoom and Motion](accessibility.md#language-zoom-and-motion) | Medium | Added | Accessibility |
| UX-1 | [Mobile Responsive Layout](ux-content.md#mobile-responsive-layout) | High | 14 | UX and content |
| UX-2 | [Custom 404 Page](ux-content.md#custom-404-page) | Medium | 15 | UX and content |
| UX-3 | [Broken Link Detection](ux-content.md#broken-link-detection) | Medium | 16 | UX and content |
| UX-4 | [Clear and Consistent Call to Action](ux-content.md#clear-and-consistent-call-to-action) | Medium | 20 | UX and content |
| UX-5 | [Placeholder and Demo Content Removed](ux-content.md#placeholder-and-demo-content-removed) | High | Added | UX and content |
| UX-6 | [Loading, Empty and Error States](ux-content.md#loading-empty-and-error-states) | Medium | Added | UX and content |
| MON-1 | [Website Analytics Configured](monitoring-analytics.md#website-analytics-configured) | Medium | 19 | Monitoring and analytics |
| MON-2 | [Error Tracking](monitoring-analytics.md#error-tracking) | Medium | Added | Monitoring and analytics |
| MON-3 | [Uptime Monitoring](monitoring-analytics.md#uptime-monitoring) | Medium | Added | Monitoring and analytics |
