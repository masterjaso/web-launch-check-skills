# Sources and scope

The original 20-item web launch checklist was published by [Shenyuan Wang (@ShenyuanNext)](https://x.com/ShenyuanNext/status/2130310114129371542). The current pack adapts the supplied preview’s mapping and adds 31 checks. The original attribution is retained; this adaptation does not imply endorsement. The table below uses the adapted check titles, not a verbatim translation of the post.

| Source item | Adapted check |
| --- | --- |
| 1 | [LEG-1: Privacy Policy](legal-privacy.md#privacy-policy) |
| 2 | [LEG-2: Terms and Conditions](legal-privacy.md#terms-and-conditions) |
| 3 | [SEC-1: Exposed API Keys and Secrets in Frontend Code](security-secrets.md#exposed-api-keys-and-secrets-in-frontend-code) |
| 4 | [NET-1: Enforce HTTPS](transport-headers.md#enforce-https) |
| 5 | [LEG-3: Cookie Consent Banner](legal-privacy.md#cookie-consent-banner) |
| 6 | [SEO-1: Meta Title and Description](seo-meta.md#meta-title-and-description) |
| 7 | [SEO-2: Social Share Preview Image (Open Graph)](seo-meta.md#social-share-preview-image-open-graph) |
| 8 | [SEO-3: Favicon](seo-meta.md#favicon) |
| 9 | [SEO-4: Sitemap and robots.txt](seo-meta.md#sitemap-and-robotstxt) |
| 10 | [A11Y-1: Image Alt Text](accessibility.md#image-alt-text) |
| 11 | [PRF-1: Image Compression and Size Optimization](performance.md#image-compression-and-size-optimization) |
| 12 | [PRF-2: Page Load Speed Test](performance.md#page-load-speed-test) |
| 13 | [A11Y-2: Color Contrast](accessibility.md#color-contrast) |
| 14 | [UX-1: Mobile Responsive Layout](ux-content.md#mobile-responsive-layout) |
| 15 | [UX-2: Custom 404 Page](ux-content.md#custom-404-page) |
| 16 | [UX-3: Broken Link Detection](ux-content.md#broken-link-detection) |
| 17 | [ABU-1: Form Data Validation](forms-abuse-auth.md#form-data-validation) |
| 18 | [ABU-2: Spam and Abuse Protection on Forms](forms-abuse-auth.md#spam-and-abuse-protection-on-forms) |
| 19 | [MON-1: Website Analytics Configured](monitoring-analytics.md#website-analytics-configured) |
| 20 | [UX-4: Clear and Consistent Call to Action](ux-content.md#clear-and-consistent-call-to-action) |

## References to consult for specific claims

- Accessibility: [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/), including the criteria and exceptions for text/non-text contrast, reflow, target size and focus.
- Performance: [web.dev Core Web Vitals](https://web.dev/articles/vitals) for current thresholds and field versus lab measurement.
- Search: [Google Search Central robots.txt](https://developers.google.com/search/docs/crawling-indexing/robots/intro), [canonicalization](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls), and [favicon guidance](https://developers.google.com/search/docs/appearance/favicon-in-search).
- Sharing: [Open Graph protocol](https://ogp.me/). Check separate platform requirements before using specific image dimensions as gates.
- Transport: [HSTS preload requirements](https://hstspreload.org/) only when preload is in scope. Verify the actual site policy separately.
- Privacy: [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj), [ePrivacy Directive](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:02002L0058-20091219), and [California Attorney General CCPA guidance](https://oag.ca.gov/privacy/ccpa). These examples are not universal thresholds or a legal determination.

## Distribution and verification

The supplied preview did not include an open-source license. This is a review copy, not clearance to distribute. The attributed source remains the work of its author.

These references explain criteria and evidence. They are not evidence that a site was checked or meets a standard. Reconfirm current vendor or jurisdiction rules when they affect a decision.
