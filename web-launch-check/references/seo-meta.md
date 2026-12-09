# SEO and page metadata

Choose the matching check rather than opening unrelated domains. See the [reporting rules](../SKILL.md#run-and-report) and [check index](check-index.md).

### Meta Title and Description

**ID:** SEO-1 · **Base severity:** Medium · **Provenance:** Source item 6

- **Meaning:** A page title and meta description describe a page; search engines may choose different display text.
- **Verify:** Inspect raw or rendered metadata as appropriate on representative public indexable routes and compare it to the visible content.
- **Pass:** Key indexable pages have meaningful, non-placeholder metadata; a crawler's exact display is not promised.
- **If it fails:** Give important routes distinct, accurate titles and useful descriptions.

### Social Share Preview Image (Open Graph)

**ID:** SEO-2 · **Base severity:** Medium · **Provenance:** Source item 7

- **Meaning:** Open Graph metadata provides share-card information; platforms decide how to display it.
- **Verify:** Inspect raw page metadata and the image response on approved hosts. Verify platform-specific constraints only for selected channels; do not submit private URLs to validators without permission.
- **Pass:** Tested share routes expose usable title, description and preview image for the stated channels; wider platform rendering is unverified unless checked.
- **If it fails:** Publish intentional metadata and a public image sized for the target channels.

### Favicon

**ID:** SEO-3 · **Base severity:** Low · **Provenance:** Source item 8

- **Meaning:** A favicon is a site's small identity icon; touch and manifest icons are separate surfaces.
- **Verify:** Inspect declared icon URLs, headers and square image dimensions where required. Check only the browser, search or install surfaces in scope.
- **Pass:** The intended icon resolves with a valid asset and meets the target surface's documented requirements. No automatic requirement for an Apple touch icon.
- **If it fails:** Provide a stable icon URL and add touch or manifest variants when the product needs them.

### Sitemap and robots.txt

**ID:** SEO-4 · **Base severity:** Medium · **Provenance:** Source item 9

- **Meaning:** A sitemap advertises URLs; robots.txt directs cooperative crawlers and is not an access control or reliable deindexing mechanism.
- **Verify:** Read both files if present and sample canonical URLs. Compare crawl rules with the intended production policy and current crawler limits.
- **Pass:** Crawl rules and sitemap coverage match the stated discovery plan; an intentionally absent optional file is not a failure. An accidental crawl block is reported.
- **If it fails:** Fix conflicting crawl rules and submit a sitemap only when it supports the site's discovery needs.

### Indexability and Canonical URL

**ID:** SEO-5 · **Base severity:** Blocker · **Provenance:** Added check

- **Meaning:** Indexability is whether crawlers may index a route; a canonical link is a preference signal, not a redirect or guarantee.
- **Verify:** Inspect HTTP status, robots meta/header and canonical signals on key intended public pages; record staging access controls separately.
- **Pass:** Public pages lack unintended blocking and canonical signals agree with intended destinations. Private staging uses access controls when confidentiality is required.
- **If it fails:** Correct unintended directives or host signals and protect nonpublic environments with authentication.

### Heading Structure

**ID:** SEO-6 · **Base severity:** Low · **Provenance:** Added check

- **Meaning:** Heading structure organizes sections for readers and assistive navigation; exactly one h1 is not a universal SEO rule.
- **Verify:** Review the rendered headings and semantics on representative routes instead of enforcing tag counts.
- **Pass:** The page topic and section relationships are understandable and the semantic structure matches the visible hierarchy.
- **If it fails:** Use descriptive headings and logical nesting; style with CSS rather than choosing tags for size.
